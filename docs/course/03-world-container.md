# 第3节：World 世界容器——ECS 的心脏

**本节你将学到：**
- World 的完整内部结构和每个字段的作用
- 实体生成（spawn）的完整流程
- 查询系统的双模式设计（编译时 vs 运行时检查）
- 组件插入/删除时原型迁移的细节
- `index2()` 的安全设计原理
- World 在实际项目中的使用模式

---

## 3.1 World 是什么？

`World` 是 hecs 中**一切的中心**。它是整个 ECS 世界的容器，负责管理所有实体、所有组件、所有 ArcheType，以及它们之间的关系。

在 hecs 的设计中，`World` 是唯一需要 `&mut` 访问才能修改的数据结构。理解 `World` 的内部结构，是理解整个 hecs 框架的关键。

### 3.1.1 World 的生命周期

World 的完整生命周期可以分为三个阶段：

```rust
// === 阶段1：创建与初始化 ===
let mut world = World::new();
// 此时 World 内部：
// - entities: 空（meta=[], pending=[], free_cursor=0, len=0）
// - archetypes: [空原型（索引0）]  ← 预留实体存放处
// - bundle_to_archetype: {}  ← 空缓存
// - insert_edges: {}, remove_edges: {} ← 空边缓存

// === 阶段2：运行期 ===
// 生成实体、执行查询、增删组件...
let e = world.spawn((Position { x: 0.0, y: 0.0 },));
world.query_mut::<(&mut Position,)>();

// === 阶段3：清理 ===
// 当 World 被 Drop 时：
// 1. 遍历所有 ArcheType
// 2. 对每个 ArcheType，遍历所有组件列
// 3. 调用每个组件的 drop 函数
// 4. 释放所有分配的内存
// 这一切都是自动的——Rust 的 RAII 保证了无泄漏！
```

> **注意**：World **没有实现 Clone**。如果你需要"复制"一个 World，需要使用序列化/反序列化或 `EntityBuilderClone`。这是有意为之——深拷贝整个 ECS 世界的代价极高。

---

## 3.2 World 的数据结构

```rust
pub struct World {
    entities: Entities,                              // 实体分配器
    archetypes: ArchetypeSet,                        // 原型集合
    bundle_to_archetype: TypeIdMap<u32>,             // Bundle类型 → 原型索引
    insert_edges: IndexTypeIdMap<InsertTarget>,      // 插入边缓存
    remove_edges: IndexTypeIdMap<u32>,               // 删除边缓存
    #[cfg(feature = "std")]
    query_cache: QueryCache,                         // 查询缓存
    id: u64,                                         // 世界唯一标识
}
```

让我们逐个理解每个字段：

### 3.2.1 entities: Entities

实体分配器。负责分配和回收实体 ID，管理每个实体的元数据（代际 + 位置）。

```rust
struct Entities {
    meta: Vec<EntityMeta>,      // 每个实体的元数据
    pending: Vec<u32>,          // 待处理的分配
    free_cursor: AtomicIsize,   // 空闲列表游标（原子操作！）
    len: u32,                   // 当前存活的实体数量
}
```

`free_cursor` 使用原子操作，意味着**可以并发分配实体 ID**——这是 hecs 支持多线程的关键设计之一。

### 3.2.2 archetypes: ArchetypeSet

原型集合。管理所有 ArcheType，提供查找和创建原型的接口。

在 hecs 源码中，`ArchetypeSet` 不是一个独立的公开类型，而是 `World` 的内部实现细节。它的核心是：

```rust
// 实际的内部结构（在 world.rs 中）
struct ArchetypeSet {
    archetypes: Vec<Archetype>,  // 所有原型，索引0是空原型
    generation: u32,             // 代数——任何修改都会递增
}
```

`generation` 字段是关键：每次 ArcheType 集合发生变化（新增原型、原型长度变化等），它都会递增。这用于检测缓存失效——如果某个查询缓存的 generation 与当前不同，就需要重新计算。

### 3.2.3 bundle_to_archetype: TypeIdMap\<u32\>

这是一个缓存映射：给定一个 Bundle 类型（在 Rust 中，每个唯一的元组类型都有一个 `TypeId`），直接找到对应的 ArcheType 索引。

```rust
// 例如：
// TypeId::of::<(Position, Velocity, Health)>() → 3  // 索引3的原型
```

这个缓存使得 `world.spawn((pos, vel, hp))` 几乎无需查找——直接通过 TypeId 就能定位到正确的 ArcheType。

### 3.2.4 insert_edges / remove_edges

这是原型图的**边缓存**。

```rust
// insert_edges: (源原型索引, 插入的Bundle类型) → InsertTarget
// remove_edges: (源原型索引, 删除的Bundle类型) → 目标原型索引
```

`InsertTarget` 结构记录了迁移的更多细节：

```rust
struct InsertTarget {
    index: u32,              // 目标原型索引
    replaced: Vec<TypeInfo>, // 被新组件替换的旧组件（用于drop）
    retained: Vec<TypeInfo>, // 保留的旧组件（需要复制过去）
}
```

为什么需要区分 `replaced` 和 `retained`？考虑以下操作：

```
实体有 (A, B, C)，插入 (B', D)
- replaced: [B]    → 旧的 B 需要被 drop，新的 B' 写入
- retained: [A, C] → A 和 C 保持不变，需要复制到新原型
- 新增: [D]        → D 是新组件，直接写入
```

### 3.2.5 id: u64

世界的唯一标识符。通过全局的原子计数器分配：

```rust
static ID: Mutex<u64> = Mutex::new(1);
let id = { /* 原子递增 */ };
```

这个 ID 用于 `memo()` 方法，帮助 `CachedQuery` 检测 World 是否发生了变化。

### 3.2.6 archetypes_generation 变更检测机制

`archetypes_generation` 是一个轻量级的变更检测机制：

```rust
pub fn archetypes_generation(&self) -> ArchetypesGeneration {
    ArchetypesGeneration(self.archetypes.generation())
}
```

**工作原理**：
1. ArcheTypeSet 内部维护一个 `generation: u32` 计数器
2. 任何时候 ArcheType 集合发生**结构性变化**（新增原型、原型删除、原型实体数变化），generation 递增
3. 外部代码可以保存之前的 generation 值，通过比较来检测变化

**典型使用场景**：

```rust
// 缓存 ArcheType 匹配结果
struct CachedArchetypeList {
    generation: ArchetypesGeneration,
    matching: Vec<u32>,  // 匹配的 ArcheType 索引
}

impl CachedArchetypeList {
    fn update(&mut self, world: &World, query_type_id: TypeId) {
        let current_gen = world.archetypes_generation();
        if self.generation == current_gen {
            return;  // 没有变化，缓存有效
        }
        
        // 重新计算匹配的 ArcheType
        self.matching.clear();
        for (i, arch) in world.archetypes().enumerate() {
            if arch.satisfies_query(query_type_id) {
                self.matching.push(i as u32);
            }
        }
        self.generation = current_gen;
    }
}
```

> **设计细节**：为什么 generation 使用 `wrapping_add` 而非饱和加法？因为在实践中，generation 溢出的概率极低（u32 范围是 42 亿），而 wrapping 避免了溢出检查的分支开销。即使溢出后值相等，也只会导致一次不必要的缓存刷新，不会造成安全问题。

---

## 3.3 World 的创建

```rust
impl World {
    pub fn new() -> Self {
        static ID: Mutex<u64> = Mutex::new(1);
        let id = {
            let mut id = ID.lock();
            let next = id.checked_add(1).unwrap();
            *id = next;
            next
        };
        Self {
            entities: Entities::default(),
            archetypes: ArchetypeSet::new(),
            bundle_to_archetype: HashMap::default(),
            insert_edges: HashMap::default(),
            remove_edges: HashMap::default(),
            query_cache: QueryCache::default(),
            id,
        }
    }
}
```

注意：`ArchetypeSet::new()` 会创建一个**索引为 0 的空原型**。这个空原型专门用于存放尚未分配组件的预留实体。

---

## 3.4 实体的生成（spawn）

`spawn` 是 World 中最常用的操作之一，让我们跟踪它的完整流程：

```rust
pub fn spawn(&mut self, components: impl DynamicBundle) -> Entity {
    self.flush();                          // 步骤1：刷新预留实体
    let entity = self.entities.alloc();    // 步骤2：分配实体ID
    self.spawn_inner(entity, components);  // 步骤3：内部生成
    entity
}
```

### 步骤1：flush()

`flush()` 将所有调用 `reserve_entity()` 预留但尚未分配组件的实体，放入索引 0 的空原型中：

```rust
pub fn flush(&mut self) {
    let arch = &mut self.archetypes.archetypes[0];  // 空原型
    self.entities.flush(|id, location| {
        location.index = unsafe { arch.allocate(id) };
    });
}
```

这使得预留实体可以被查询到（它们存在于空原型中），但又没有实际组件。

### 步骤2：alloc()

从 `Entities` 中分配一个新的实体 ID。如果空闲列表中有回收的 ID，优先使用；否则分配新 ID。

### 步骤3：spawn_inner()

```rust
fn spawn_inner(&mut self, entity: Entity, components: impl DynamicBundle) {
    // 3a. 确定 ArcheType
    let archetype_id = match components.key() {
        Some(k) => {
            // 静态 Bundle（如元组）有固定的 TypeId，走缓存
            *self.bundle_to_archetype.entry(k).or_insert_with(|| {
                components.with_ids(|ids| archetypes.get(ids, || components.type_info()))
            })
        }
        None => {
            // 动态 Bundle（如 EntityBuilder 构建的）直接查找
            components.with_ids(|ids| self.archetypes.get(ids, || components.type_info()))
        }
    };

    // 3b. 在原型中分配位置
    let archetype = &mut self.archetypes.archetypes[archetype_id as usize];
    let index = archetype.allocate(entity.id);

    // 3c. 写入组件数据
    components.put(|ptr, ty| {
        archetype.put_dynamic(ptr, ty.id(), ty.layout().size(), index);
    });

    // 3d. 更新实体元数据
    self.entities.meta[entity.id as usize].location = Location {
        archetype: archetype_id,
        index,
    };
}
```

关键点：`bundle_to_archetype` 缓存让静态 Bundle 的生成操作几乎零查找开销。

---

## 3.5 查询系统的方法族

World 提供了丰富的查询方法，分为两大类：

### 3.5.1 共享世界访问（&self）

> **前置知识**：如果你还未学习第 7 节（Query 系统），可以先浏览本节的方法概览，详细用法见 §7。

这些方法接受 `&World`，使用**运行时借用检查**（通过 `AtomicBorrow`）：

| 方法 | 用途 | 返回类型 |
|------|------|---------|
| `query::<Q>()` | 遍历查询 | `QueryBorrow<'_, Q>` |
| `view::<Q>()` | 随机访问 | `ViewBorrow<'_, Q>` |
| `query_one::<Q>(entity)` | 单实体查询 | `QueryOne<'_, Q>` |
| `get::<T>(entity)` | 获取单个组件 | `Result<T::Ref, _>` |
| `entity(entity)` | 获取实体引用 | `Result<EntityRef<'_>, _>` |

### 3.5.2 独占世界访问（&mut self）

这些方法接受 `&mut World`，可以跳过运行时检查（因为 `&mut` 已经保证了独占性）：

| 方法 | 用途 | 返回类型 |
|------|------|---------|
| `query_mut::<Q>()` | 遍历查询（快速路径） | `QueryMut<'_, Q>` |
| `view_mut::<Q>()` | 随机访问（快速路径） | `View<'_, Q>` |
| `query_one_mut::<Q>(entity)` | 单实体查询（快速路径） | `Result<Q::Item<'_>, _>` |
| `query_disjoint_mut::<Q, N>(entities)` | 多实体查询 | `[Result<...>; N]` |

### 3.5.3 query() vs query_mut() 的区别

```rust
// query() - 共享访问，运行时借用检查
let mut query = world.query::<(&mut Position, &Velocity)>();
for (pos, vel) in query.iter() {
    // 运行时检查确保没有其他查询同时写 Position
}

// query_mut() - 独占访问，编译时保证安全
for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>() {
    // 编译器保证 world 被独占借用，不需要运行时检查
}
```

`query_mut()` 更快，但不能与其他操作并发。`query()` 慢一些（每次迭代都要检查借用），但允许多个查询共享 World。

### 3.5.4 查询方法的性能特征

| 方法 | 借用检查 | 相对性能 | 并发支持 | 适用场景 |
|------|---------|---------|---------|---------|
| `query_mut` | 编译时 | 100%（基准） | 单线程 | 主游戏循环 |
| `query` | 运行时 AtomicBorrow | ~85% | 多线程共享 | 并行系统 |
| `query_one` | 同 query | ~95% | 单实体 | 组件检查 |
| `view` | 运行时 | ~90% | 随机访问 | 层级遍历 |

> **实战建议**：游戏主循环中大部分系统使用 `query_mut`（性能最优），只在需要并行处理时使用 `query` + `iter_batched`。

---

## 3.6 组件的插入与删除

### 3.6.1 insert()

```rust
pub fn insert(&mut self, entity: Entity, components: impl DynamicBundle) 
    -> Result<(), NoSuchEntity> 
{
    self.flush();
    let loc = self.entities.get(entity)?;
    self.insert_inner(entity, components, loc.archetype, loc);
    Ok(())
}
```

`insert_inner` 是最复杂的操作之一：

```mermaid
graph TD
    A[开始 insert] --> B{目标原型 ==<br/>当前原型?}
    B -->|是| C[原地更新组件]
    B -->|否| D[在目标原型分配位置]
    D --> E[写入新组件]
    E --> F[复制保留的组件]
    F --> G[源原型 swap-remove]
    G --> H[更新实体元数据]
    C --> H
    H --> I[完成]
```

### 3.6.2 remove()

```rust
pub fn remove<T: Bundle + 'static>(&mut self, entity: Entity) 
    -> Result<T, ComponentError> 
{
    self.flush();
    let loc = self.entities.get_mut(entity)?;
    
    // 1. 从源原型提取组件（构建 Bundle 返回给调用者）
    let bundle = unsafe {
        T::get(|ty| source_arch.get_dynamic(ty.id(), ty.layout().size(), old_index))?
    };
    
    // 2. 找到目标原型（通过 remove_edges 缓存）
    let target = Self::remove_target::<T>(...);
    
    // 3. 如果原型变了，迁移实体
    if loc.archetype != target {
        // move_to: 将保留的组件复制到目标原型
        source_arch.move_to(old_index, |src, ty, size| {
            target_arch.put_dynamic(...);
        });
    }
    
    Ok(bundle)
}
```

### 3.6.3 exchange()

`exchange` 是 `remove + insert` 的优化版本，跳过中间原型：

```rust
pub fn exchange<S: Bundle, T: DynamicBundle>(&mut self, entity: Entity, components: T) 
    -> Result<S, ComponentError> 
{
    // 先计算删除后的中间原型
    let intermediate = Self::remove_target::<S>(...);
    // 然后以中间原型为起点执行 insert
    self.insert_inner(entity, components, intermediate, loc);
}
```

### 3.6.4 组件迁移的边界情况

**情况1：删除后实体变成空实体**
```rust
// 实体只有 Position 组件
world.remove::<(Position,)>(entity)?;
// 实体会被迁移到 ArcheType<>（索引0的空原型）
// 实体仍然"存活"，但没有任何组件
// 查询 Entity（不加任何组件过滤）仍然能找到它
```

**情况2：插入重复组件类型**
```rust
world.insert(entity, (Position { x: 5.0, y: 5.0 },))?;
// 如果实体已有 Position，旧的会被 drop，新的写入
// 实体不会迁移到新原型（因为类型签名没变）
// 但如果新旧 Position 导致了原型变化（比如同时插入了新类型），则会迁移
```

**情况3：大规模迁移**
```rust
// 给 1000 个实体同时添加同一组件
for entity in &entities {
    world.insert(entity, (NewComponent,))?;
}
// 每个实体都会单独执行一次原型迁移
// 使用 CommandBuffer + run_on 可能更高效（避免中间状态的多次生成）
```

---

## 3.7 批量操作

### 3.7.1 spawn_batch()

```rust
pub fn spawn_batch<I>(&mut self, iter: I) -> SpawnBatchIter<'_, I::IntoIter>
where
    I: IntoIterator,
    I::Item: Bundle + 'static,
{
    self.flush();
    let iter = iter.into_iter();
    let archetype_id = self.reserve_inner::<I::Item>(capacity);
    
    SpawnBatchIter { ... }
}
```

关键优化：**预分配容量**（`reserve_inner`），避免逐个生成时反复扩容。

### 3.7.2 spawn_column_batch()

最高性能的批量生成方式。组件数据预先按列组织好，直接整块写入 ArcheType：

```rust
pub fn spawn_column_batch(&mut self, batch: ColumnBatch) -> SpawnColumnBatchIter<'_> {
    self.flush();
    let (archetype_id, base) = self.archetypes.insert_batch(batch.0);
    // ...
}
```

---

## 3.8 index2()：同时可变访问两个原型

在原型迁移中，经常需要同时修改源原型和目标原型。但 Rust 的借用规则不允许同时持有两个 `&mut` 引用。`index2()` 是解决这个问题的安全工具：

```rust
fn index2<T>(x: &mut [T], i: usize, j: usize) -> (&mut T, &mut T) {
    assert!(i != j);                 // 确保是不同的索引
    assert!(i < x.len());
    assert!(j < x.len());
    let ptr = x.as_mut_ptr();
    unsafe { 
        (&mut *ptr.add(i), &mut *ptr.add(j)) 
    }
}
```

通过原始指针操作，绕过了 Rust 的借用检查，但通过断言确保了安全性——两个索引一定不同，不会产生别名。

### 3.8.1 为什么不能用 split_at_mut？

你可能会想：Rust 标准库有 `split_at_mut`，为什么 hecs 还要自己实现 `index2`？

```rust
// split_at_mut 需要连续的索引范围：
let (left, right) = slice.split_at_mut(mid);
// left = [0..mid), right = [mid..len)
// 问题：如果需要访问索引 2 和索引 5，它们可能不在同一半！

// 而 index2 可以访问任意两个不同的索引：
let (a, b) = index2(&mut archetypes, 2, 5);
// 只要 2 ≠ 5，就是安全的
```

**为什么 `index2` 是安全的？**
- 断言 `i != j`：确保两个引用指向不同元素
- 断言 `i < len && j < len`：确保索引在范围内
- 通过原始指针创建引用：绕过了借用检查器对"可变引用不能别名"的限制
- 但逻辑上两个引用指向不同元素，所以不存在别名——这是 Rust 的"unsafe 内核 + safe 外壳"模式

---

## 3.9 archetypes_generation()：变更检测

```rust
pub fn archetypes_generation(&self) -> ArchetypesGeneration {
    ArchetypesGeneration(self.archetypes.generation())
}
```

任何时候 ArcheType 集合发生变化（新增、删除原型，或原型数量变化），generation 都会递增。外部代码可以存储之前的 generation 值，通过比较来判断是否需要重新计算依赖于原型结构的缓存。

---

## 3.10 take()：跨世界迁移实体

```rust
pub fn take(&mut self, entity: Entity) -> Result<TakenEntity<'_>, NoSuchEntity> {
    self.flush();
    let loc = self.entities.get(entity)?;
    let archetype = &mut self.archetypes.archetypes[loc.archetype as usize];
    Ok(TakenEntity::new(&mut self.entities, entity, archetype, loc.index))
}
```

`TakenEntity` 实现了 `DynamicBundle` trait，可以直接作为参数传给另一个 World 的 `spawn` 方法，实现实体在不同世界间迁移。

---

## 3.11 实际使用模式

### 模式1：标准游戏主循环

```rust
let mut world = World::new();
// 初始化...
loop {
    let dt = get_delta_time();
    // 顺序执行系统（单线程模式）
    input_system(&mut world);
    physics_system(&mut world, dt);
    render_system(&world);
}
```

### 模式2：使用 CommandBuffer 延迟修改

```rust
let mut world = World::new();
let mut cmd = CommandBuffer::new();
loop {
    // 在查询中记录修改，不直接操作 World
    for (entity, hp) in world.query::<(Entity, &Health)>() {
        if hp.0 <= 0 {
            cmd.despawn(entity);  // 延迟执行
        }
    }
    cmd.run_on(&mut world);  // 批量提交
}
```

### 模式3：条件性系统执行

```rust
// 只在特定条件下运行系统
if world.query::<&Player>().iter().next().is_some() {
    // 玩家存在，运行 AI 系统
    ai_system(&mut world);
}
```

### 模式4：使用 PreparedQuery 缓存

```rust
// 创建一次，每帧复用
let mut motion = PreparedQuery::<(&mut Position, &Velocity)>::default();
let mut render = PreparedQuery::<(&Position, &Sprite)>::default();

loop {
    for (pos, vel) in motion.query_mut(&mut world) {
        pos.x += vel.dx;
    }
    for (pos, sprite) in render.query(&world) {
        draw(pos, sprite);
    }
}
```

---

## 本节小结

- `World` 是 hecs 的中央容器，包含 7 个核心字段
- `bundle_to_archetype` 缓存让静态 Bundle 的生成操作几乎零查找
- `insert_edges`/`remove_edges` 是原型图的边缓存，加速组件增删
- `index2()` 是安全同时访问两个原型的核心工具
- 查询方法分为共享（运行时检查）和独占（编译时检查）两类
- 批量操作通过预分配容量实现性能优化

---

## 练习

1. **源码阅读**：阅读 `World::insert_inner` 的完整源码（在 `src/world.rs` 中），画出实体在原型间迁移的完整流程图。标注每一步中哪些数据被复制、哪些被 drop、哪些被移动。

2. **实现 index2**：实现一个简化版的 `index2` 函数，并思考为什么不直接使用 `split_at_mut`。写出至少 3 个测试用例验证其安全性。
   
   *提示：测试场景包括——正常情况（不同索引）、panic情况（相同索引）、边界情况（第一个/最后一个元素）。*

3. **查询访问分析**：如果 World 有 100 个 ArcheType，每个 ArcheType 平均 50 个实体，`query::<(&Position,)>()` 的 `access()` 检查需要执行多少次？
   
   *提示：access() 对每个 ArcheType 执行一次，不是对每个实体执行一次。*

4. **动手实验**：编写程序监控 `archetypes_generation()` 的变化：
   - 创建 World，打印初始 generation
   - spawn 实体，打印 generation（应该变化）
   - 再次 spawn 同类型实体，打印 generation（同原型，是否变化？）
   - insert 新组件到已有实体，打印 generation（可能创建新原型）
   - 观察并解释每次 generation 变化的触发条件

5. **设计思考**：如果要在 hecs 中实现"世界快照"（snapshot）功能——保存世界当前状态以便后续回滚——你会如何设计？考虑原型结构、实体状态、边缓存等因素。

---

下一节：[第4节：Entity 实体系统](./04-entity-system.md)
