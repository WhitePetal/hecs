# 第7节：Query 查询系统——类型安全的数据访问

**本节你将学到：**
- Query 和 Fetch 双 trait 的协作机制
- 查询执行的 6 个阶段及每个阶段的作用
- 组合查询（With/Without/Or/Option）的强大过滤能力
- QueryBorrow vs QueryMut 的选择策略
- PreparedQuery 的性能优化原理
- 常见查询模式的实战用法

---

## 7.1 Query 系统的设计目标

Query 系统是 hecs 中最核心、最精妙的部分。它的设计需要同时满足：

1. **类型安全**：编译时确保查询的组件类型正确
2. **性能**：尽可能减少运行时开销
3. **灵活性**：支持组合查询（With、Without、Or、Option）
4. **并发安全**：支持运行时和编译时两种借用检查模式

让我们从最底层开始理解这套系统。

---

## 7.2 Query trait 与 Fetch trait

### 7.2.1 Query trait

```rust
pub trait Query {
    type Item<'a>;           // 查询产生的值的类型
    type Fetch: Fetch;       // 关联的 Fetch 类型

    // 安全要求见文档
    unsafe fn get<'a>(
        meta: &[EntityMeta], 
        fetch: &Self::Fetch, 
        n: usize              // 行索引
    ) -> Self::Item<'a>;
}
```

### 7.2.2 Fetch trait

```rust
pub unsafe trait Fetch: Clone + Sized + 'static {
    type State: Copy + Send + Sync;  // 缓存的查询状态

    fn dangling() -> Self;                          // 哨兵值
    fn access(archetype: &Archetype) -> Option<Access>;  // 检查原型兼容性
    fn borrow(archetype: &Archetype, state: Self::State); // 运行时借用
    fn prepare(archetype: &Archetype) -> Option<Self::State>; // 准备查询状态
    fn execute(archetype: &Archetype, state: Self::State) -> Self; // 构建Fetch
    fn release(archetype: &Archetype, state: Self::State); // 释放借用
    fn for_each_borrow(f: impl FnMut(TypeId, bool)); // 枚举借用情况
}
```

Query 和 Fetch 是成对出现的。Query 负责定义"查到什么"，Fetch 负责"怎么查"。

---

## 7.3 查询执行的六个阶段

每次查询遍历一个 ArcheType 时，都要经历六个阶段（前四个为准备阶段，后两个为执行阶段）：

```mermaid
graph LR
    A["1. access()<br/>检查原型兼容"] --> B["2. prepare()<br/>获取列索引"]
    B --> C["3. borrow()<br/>运行时借用检查"]
    C --> D["4. execute()<br/>构建数据指针"]
    D --> E["5. get() × N<br/>逐行获取数据"]
    E --> F["6. release()<br/>释放借用"]
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#ffcdd2
    style D fill:#c8e6c9
    style E fill:#e1bee7
    style F fill:#ffcdd2
```

### 阶段详解

**access()**：判断 ArcheType 是否匹配此查询。只检查类型 ID，不做任何借用。
```
access::<(&Position, &Velocity)>(archetype) 
    → Some(Access::Read)  // 原型包含两种类型
access::<(&Position, &Velocity)>(archetype_without_vel) 
    → None  // 原型缺少 Velocity
```

**prepare()**：获取查询在该 ArcheType 中的状态（通常是列索引）。
```
prepare::<&Position>(archetype)
    → Some(2)  // Position 在第 2 列
```

**borrow()**：执行运行时借用检查。
```
borrow::<&mut Position>(archetype, column_index=2)
    → 检查第 2 列是否已被其他人唯一借用
    → 如果被唯一借用，panic!
```

**execute()**：构建 Fetch 结构体（包含实际的指针）。
```
execute::<&Position>(archetype, column_index=2)
    → FetchRead { ptr: &archetype.data[2].storage }
```

---

## 7.4 Access 枚举

```rust
pub enum Access {
    Iterate,  // 只读实体 ID，不读组件
    Read,     // 读取组件
    Write,    // 读写组件
}
```

Access 决定了查询对数据的访问级别。它影响：
- 运行时借用检查（Write > Read > Iterate）
- 查询冲突检测（两个 Write 不能共存）

---

## 7.5 Entity 作为 Query

```rust
impl Query for Entity {
    type Item<'q> = Entity;
    type Fetch = FetchEntity;

    unsafe fn get<'q>(meta: &[EntityMeta], fetch: &FetchEntity, n: usize) -> Entity {
        let id = fetch.0.as_ptr().add(n).read();
        Entity {
            id,
            generation: meta.get_unchecked(id as usize).generation,
        }
    }
}
```

`FetchEntity` 只持有实体 ID 数组的指针。`get()` 读取第 n 个 ID，然后从 `meta` 获取对应的 generation。

所有 ArcheType 都满足 `Entity` 查询（因为每个 ArcheType 都有实体 ID 数组），这也是为什么 `access()` 返回 `Some(Access::Iterate)`。

---

## 7.6 &T 与 &mut T 作为 Query

### 7.6.1 &T（共享引用）

```rust
impl<T: Component> Query for &'_ T {
    type Item<'q> = &'q T;
    type Fetch = FetchRead<T>;

    unsafe fn get<'q>(_: &[EntityMeta], fetch: &FetchRead<T>, n: usize) -> &'q T {
        &*fetch.0.as_ptr().add(n)  // 指针偏移后解引用
    }
}

pub struct FetchRead<T>(NonNull<T>);

unsafe impl<T: Component> Fetch for FetchRead<T> {
    type State = usize;  // 状态就是列索引

    fn access(archetype: &Archetype) -> Option<Access> {
        if archetype.has::<T>() { Some(Access::Read) } else { None }
    }

    fn borrow(archetype: &Archetype, state: Self::State) {
        archetype.borrow::<T>(state);  // 共享借用
    }

    fn prepare(archetype: &Archetype) -> Option<Self::State> {
        archetype.get_state::<T>()  // 返回 T 的列索引
    }

    fn execute(archetype: &Archetype, state: Self::State) -> Self {
        Self(archetype.get_base::<T>(state))  // 获取列首地址
    }

    fn release(archetype: &Archetype, state: Self::State) {
        archetype.release::<T>(state);
    }
}
```

### 7.6.2 &mut T（可变引用）

```rust
impl<T: Component> Query for &'_ mut T {
    type Item<'q> = &'q mut T;
    type Fetch = FetchWrite<T>;

    unsafe fn get<'q>(_: &[EntityMeta], fetch: &FetchWrite<T>, n: usize) -> &'q mut T {
        &mut *fetch.0.as_ptr().add(n)
    }
}
```

`FetchWrite<T>` 的结构与 `FetchRead<T>` 几乎相同，但 `access()` 返回 `Access::Write`，`borrow()` 调用 `archetype.borrow_mut::<T>()`（唯一借用检查）。

---

## 7.7 组合查询

### 7.7.1 Option\<T\>：可选组件

```rust
impl<T: Query> Query for Option<T> {
    type Item<'q> = Option<T::Item<'q>>;
    type Fetch = TryFetch<T::Fetch>;

    unsafe fn get<'q>(meta: &[EntityMeta], fetch: &TryFetch<T::Fetch>, n: usize) 
        -> Option<T::Item<'q>> 
    {
        Some(T::get(meta, fetch.0.as_ref()?, n))
    }
}
```

`TryFetch` 包装了一个 `Option<Fetch>`。当原型不包含该组件类型时，内部的 `Option` 是 `None`，`get()` 直接返回 `None`。这使得即使组件不存在，实体也不会被跳过。

```rust
// 查询所有实体，不要求它们都有 Health
for (pos, health) in world.query::<(&Position, Option<&Health>)>() {
    match health {
        Some(hp) => println!("生命值: {}", hp.0),
        None => println!("无敌单位"),
    }
}
```

### 7.7.2 With\<Q, R\>：要求附加条件

```rust
pub struct With<Q, R>(PhantomData<(Q, fn(R))>);

impl<Q: Query, R: Query> Query for With<Q, R> {
    type Item<'q> = Q::Item<'q>;
    type Fetch = FetchWith<Q::Fetch, R::Fetch>;
}

unsafe impl<F: Fetch, G: Fetch> Fetch for FetchWith<F, G> {
    fn access(archetype: &Archetype) -> Option<Access> {
        // 必须同时满足 Q 和 R
        if G::access(archetype).is_some() {
            F::access(archetype)
        } else {
            None
        }
    }
    // borrow/prepare/execute 只处理 F（Q的部分）
    // G 只用来做 access 检查，不实际借用
}
```

`With` 的核心设计：G 只参与 `access()` 判断，不参与实际的数据获取。这样既实现了过滤，又避免了不必要的借用开销。

### 7.7.3 Without\<Q, R\>：排除条件

```rust
impl<F: Fetch, G: Fetch> Fetch for FetchWithout<F, G> {
    fn access(archetype: &Archetype) -> Option<Access> {
        if G::access(archetype).is_some() {
            None  // 如果原型满足 R，跳过它
        } else {
            F::access(archetype)
        }
    }
}
```

### 7.7.4 Or\<L, R\>：任一满足

```rust
pub enum Or<L, R> {
    Left(L),
    Right(R),
    Both(L, R),
}

impl<L: Query, R: Query> Query for Or<L, R> {
    type Item<'q> = Or<L::Item<'q>, R::Item<'q>>;
    type Fetch = FetchOr<L::Fetch, R::Fetch>;
}
```

`Or` 允许查询"有 Position 或有 Velocity"的实体。结果可能是 `Left(pos)`（只有 Position）、`Right(vel)`（只有 Velocity）、或 `Both(pos, vel)`（两者都有）。

### 7.7.5 Satisfies\<Q\>：布尔判断

```rust
impl<Q: Query> Query for Satisfies<Q> {
    type Item<'q> = bool;  // 只返回 true/false
    // ...
}

unsafe impl<F: Fetch> Fetch for FetchSatisfies<F> {
    fn prepare(archetype: &Archetype) -> Option<Self::State> {
        Some(F::prepare(archetype).is_some())  // 只检查是否存在
    }
    // 不执行 borrow/execute！
}
```

极其轻量——不借用任何组件，只返回布尔值。适用于需要遍历所有实体并检查条件的场景。

---

## 7.8 元组组合查询

hecs 通过 `smaller_tuples_too!` 宏为元组实现 Query：

```rust
// 宏展开后相当于：
impl<A: Query, B: Query> Query for (A, B) {
    type Item<'q> = (A::Item<'q>, B::Item<'q>);
    type Fetch = (A::Fetch, B::Fetch);
    // ...
}

impl<A: Query, B: Query, C: Query> Query for (A, B, C) {
    type Item<'q> = (A::Item<'q>, B::Item<'q>, C::Item<'q>);
    type Fetch = (A::Fetch, B::Fetch, C::Fetch);
    // ...
}
// ... 一直到 12 个元素
```

每个元组 Query 的 `Fetch` 也是一个元组。`access()` 取所有子查询中最大的 Access 级别，`borrow()/release()` 对每个子查询分别调用。

---

## 7.9 QueryBorrow vs QueryMut

### 7.9.1 QueryBorrow（共享查询）

```rust
pub struct QueryBorrow<'w, Q: Query> {
    world: &'w World,
    cache: Option<CachedQuery<Q::Fetch>>,
}
```

从 `world.query::<Q>()` 获取。使用**运行时借用检查**（每个 ArcheType 的每列都通过 `AtomicBorrow` 检查）。

支持的方法：
- `iter()` → `QueryIter`：遍历实体
- `view()` → `View`：随机访问
- `iter_batched(size)` → `BatchedIter`：分批迭代（用于线程池）
- `with::<R>()` / `without::<R>()`：过滤转换

### 7.9.2 QueryMut（独占查询）

```rust
pub struct QueryMut<'w, Q: Query> {
    world: &'w mut World,
    archetypes: ArchetypeIter<Q>,
    cache: CachedQuery<Q::Fetch>,
}
```

从 `world.query_mut::<Q>()` 获取。因为 `&mut World` 已经保证了独占访问，所以可以**跳过运行时借用检查**。这也意味着返回的 `QueryMut` 可以直接 `for` 循环遍历。

```rust
// 快速路径：编译时已知安全
for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>() {
    pos.x += vel.dx;
}
```

---

## 7.10 QueryIter 的遍历实现

```rust
pub struct QueryIter<'q, Q: Query> {
    world: &'q World,
    archetypes: ArchetypeIter<Q>,   // 原型迭代器
    iter: ChunkIter<Q>,             // 当前原型内的行迭代器
}
```

遍历过程：
1. `ArchetypeIter` 遍历所有 ArcheType，对每个执行 `access()` 检查
2. 对匹配的 ArcheType，执行 `prepare() → borrow() → execute()` 三阶段
3. `ChunkIter` 在当前 ArcheType 内逐行调用 `Query::get()`
4. ArcheType 遍历完后，`release()` 释放借用

这种设计使得**类型匹配检查每个 ArcheType 只做一次**，而不是每个实体都做。

---

## 7.11 PreparedQuery：缓存查询

对于需要反复执行的查询（如每帧都在游戏循环中运行的系统），`PreparedQuery` 缓存查询状态，避免重复的类型查找：

```rust
pub struct PreparedQuery<Q: Query> {
    cache: CachedQuery<Q::Fetch>,
}

impl<Q: Query> PreparedQuery<Q> {
    pub fn query_mut<'a>(&'a mut self, world: &'a mut World) -> QueryMut<'a, Q> {
        // 复用缓存的 Fetch 状态
        // ...
    }
}
```

```rust
// 典型用法：
let mut motion_query = PreparedQuery::<(Entity, &mut Position, &Velocity)>::default();

fn game_loop(world: &mut World, motion_query: &mut PreparedQuery<...>) {
    for (entity, pos, vel) in motion_query.query_mut(world) {
        // 处理运动
    }
}
```

---

## 7.12 View：随机访问

```rust
pub struct View<'a, Q: Query> {
    meta: &'a [EntityMeta],
    archetypes: &'a [Archetype],
    cache: CachedQuery<Q::Fetch>,
}

impl<Q: Query> View<'_, Q> {
    pub fn get(&self, entity: Entity) -> Option<Q::Item<'_>> {
        // 通过 entity 找到 archetype 和行索引
        // 然后直接调用 Query::get
    }
}
```

View 适合需要随机访问特定实体的场景（如层次结构遍历、父子关系计算）。

---

## 7.13 借用冲突检测

```rust
fn assert_borrow<Q: Query>() {
    // 编译时确保没有两个 &mut 引用同一类型
    let mut unique = TypeIdMap::<()>::default();
    Q::Fetch::for_each_borrow(|id, is_unique| {
        if is_unique {
            assert!(unique.insert(id, ()).is_none(),
                "query contains multiple unique borrows of the same type");
        }
    });
}
```

在 `query_mut()` 被调用时，`assert_borrow` 确保查询中没有重复的 `&mut T` 引用。

---

## 7.14 常见查询模式

### 模式1：遍历所有实体
```rust
for entity in world.query::<Entity>().iter() {
    println!("实体存在: {:?}", entity);
}
```

### 模式2：条件修改（只修改满足条件的实体）
```rust
for (pos, vel, hp) in world.query_mut::<(&mut Position, &Velocity, &mut Health)>() {
    pos.x += vel.dx;
    pos.y += vel.dy;
    if hp.0 <= 0 {
        // 标记死亡（通过 CommandBuffer 更安全）
    }
}
```

### 模式3：分组处理（使用 With/Without）
```rust
// 处理敌方单位的移动
for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>()
    .with::<&Enemy>()
    .without::<&Dead>()
{
    // 只有存活的敌人才会移动
}

// 处理玩家的移动（可能有不同的逻辑）
for (pos, input) in world.query_mut::<(&mut Position, &PlayerInput)>()
    .with::<&Player>()
{
    pos.x += input.dx * PLAYER_SPEED;
}
```

### 模式4：可选组件（优雅处理"可能有也可能没有"的情况）
```rust
for (entity, pos, hp, armor) in world.query::<(Entity, &Position, &Health, Option<&Armor>)>()
    .iter()
{
    let effective_damage = match armor {
        Some(a) => (damage - a.0).max(1),  // 有护甲：减免伤害
        None => damage,                      // 无护甲：全额伤害
    };
}
```

### 模式5：查找单个实体
```rust
// 查找玩家（通常只有一个）
if let Some((entity, pos)) = world.query::<(Entity, &Position)>()
    .with::<&Player>()
    .iter()
    .next()
{
    // 围绕玩家做某些操作
}
```

### 模式6：嵌套查询（慎用——O(n²)）
```rust
// 查找最近的敌人（空间索引会更好，但这是最简方式）
for (id0, pos0) in world.query::<(Entity, &Position)>()
    .with::<&Player>()
    .iter()
{
    let nearest = world.query::<(Entity, &Position)>()
        .with::<&Enemy>()
        .iter()
        .min_by_key(|(_, pos1)| distance(pos0, pos1));
}
```

---

- Query 系统通过 **Query + Fetch 双 trait** 设计，分离了"查什么"和"怎么查"
- 查询执行有 6 个阶段：access → prepare → borrow → execute → get × N → release
- **组合查询**（With/Without/Or/Option/Satisfies）提供了强大的过滤能力
- **QueryBorrow**（共享）使用运行时借用检查，**QueryMut**（独占）跳过检查
- **PreparedQuery** 缓存查询状态，适合频繁执行的系统
- **View** 提供随机实体访问能力

---

## 练习

1. **实现简化版 Query**：实现一个简化版的 Query trait（不需要 Fetch trait），支持 `&T` 和 `(&T, &U)` 查询。写测试验证基本功能。

2. **With 过滤器原理**：解释为什么 `With<Q, R>` 中的 R 只参与 `access()` 而不参与 `borrow()`？如果 R 也参与 borrow，会导致什么问题？

3. **复合查询设计**：设计一个查询，找出所有"有 Position 和 Health，但没有 DeadTag"的实体，并按 Health 从低到高排序。写出完整代码。

4. **动手实验**：创建一个包含 100 个实体的 World（3 种不同的 ArcheType），分别用 `query()` 和 `query_mut()` 执行相同的遍历，使用 `std::time::Instant` 测量两者的性能差异。

5. **思考题**：`PreparedQuery` 缓存的是什么？如果在两次 `query_mut` 调用之间改变了 World 的 ArcheType 结构（如新增原型），缓存的查询状态还有效吗？hecs 如何处理这种情况？

---

下一节：[第8节：借用检查与并发安全](./08-borrow-checking.md)
