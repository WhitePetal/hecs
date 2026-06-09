# 第12节：构建你自己的 ECS 框架

**本节你将学到：**
- 从零开始构建一个最小化但完整的 ECS 框架
- 每个核心组件（Entity、Archetype、World、Query）的实现细节
- 如何为你的 ECS 框架编写测试
- 从 v1.0 到 v2.0 的增量演进策略

本节是全课程的核心实战环节。我们将从零开始，逐步构建一个类似 hecs 的完整 ECS 框架。通过亲手实现，你将彻底理解 ECS 的每一个细节。

---

## 12.1 设计目标

在开始编码前，明确我们的 ECS 框架需要支持什么：

```
v1.0（核心功能）：
✅ 实体创建与销毁
✅ 任意类型作为组件（泛型 + TypeId）
✅ ArcheType 列式存储
✅ 基本查询（&T, &mut T, Entity）
✅ 组合查询（元组）

v2.0（高级功能）：
✅ Option<T> 可选查询
✅ With/Without 过滤器
✅ 运行时借用检查
✅ 批量生成
```

我们使用 **Rust** 实现（因为 hecs 用 Rust），但这里的核心设计思想可以应用到任何支持泛型和类型反射的语言。

---

## 12.2 第一步：Entity 实体

```rust
use std::num::NonZeroU32;
use std::sync::atomic::{AtomicIsize, Ordering};

/// 实体：ID + 代际
#[derive(Clone, Copy, Hash, Eq, PartialEq)]
pub struct Entity {
    id: u32,
    generation: NonZeroU32,
}

/// 实体分配器
pub struct Entities {
    meta: Vec<EntityMeta>,
    pending: Vec<u32>,
    free_cursor: AtomicIsize,
    len: u32,
}

struct EntityMeta {
    generation: NonZeroU32,
    location: Location,
}

#[derive(Clone, Copy)]
struct Location {
    archetype: u32,  // 原型索引
    row: u32,        // 行索引
}

impl Entities {
    pub fn new() -> Self {
        Self {
            meta: Vec::new(),
            pending: Vec::new(),
            free_cursor: AtomicIsize::new(0),
            len: 0,
        }
    }

    /// 分配一个新实体
    pub fn alloc(&mut self) -> Entity {
        // 优先从 freelist 获取
        if let Some(id) = self.pending.pop() {
            let meta = &self.meta[id as usize];
            return Entity { id, generation: meta.generation };
        }
        // 否则分配新 ID
        let id = self.meta.len() as u32;
        self.meta.push(EntityMeta {
            generation: NonZeroU32::new(1).unwrap(),
            location: Location { archetype: 0, row: 0 },
        });
        self.len += 1;
        Entity { id, generation: NonZeroU32::new(1).unwrap() }
    }

    /// 回收实体
    pub fn free(&mut self, entity: Entity) -> bool {
        let meta = &mut self.meta[entity.id as usize];
        if meta.generation != entity.generation {
            return false;  // 代际不匹配
        }
        meta.generation = NonZeroU32::new(
            meta.generation.get().wrapping_add(1)
        ).unwrap();
        self.pending.push(entity.id);
        self.len -= 1;
        true
    }

    /// 获取实体的位置
    pub fn get(&self, entity: Entity) -> Option<Location> {
        let meta = self.meta.get(entity.id as usize)?;
        if meta.generation != entity.generation {
            return None;
        }
        Some(meta.location)
    }
}
```

---

## 12.3 第二步：TypeInfo 类型元信息

```rust
use std::any::{TypeId, type_name};
use std::alloc::Layout;

/// 类型的运行时元信息
#[derive(Debug, Clone)]
pub struct TypeInfo {
    id: TypeId,
    layout: Layout,
    drop_fn: unsafe fn(*mut u8),
    type_name: &'static str,
}

impl TypeInfo {
    pub fn of<T: 'static>() -> Self {
        unsafe fn drop_ptr<T>(x: *mut u8) {
            std::ptr::drop_in_place(x as *mut T);
        }
        Self {
            id: TypeId::of::<T>(),
            layout: Layout::new::<T>(),
            drop_fn: drop_ptr::<T>,
            type_name: type_name::<T>(),
        }
    }

    pub fn id(&self) -> TypeId { self.id }
    pub fn size(&self) -> usize { self.layout.size() }
    pub fn align(&self) -> usize { self.layout.align() }
    
    pub unsafe fn drop(&self, ptr: *mut u8) {
        (self.drop_fn)(ptr);
    }
}

// 注意：TypeInfo 的比较和排序只基于 alignment 和 TypeId
impl PartialOrd for TypeInfo {
    fn partial_cmp(&self, other: &Self) -> Option<std::cmp::Ordering> {
        Some(self.cmp(other))
    }
}

impl Ord for TypeInfo {
    fn cmp(&self, other: &Self) -> std::cmp::Ordering {
        other.layout.align()
            .cmp(&self.layout.align())  // 对齐降序
            .then(self.id.cmp(&other.id))  // TypeId 升序
    }
}

impl PartialEq for TypeInfo {
    fn eq(&self, other: &Self) -> bool {
        self.id == other.id
    }
}

impl Eq for TypeInfo {}
```

---

## 12.4 第三步：Archetype 列式存储

```rust
use std::alloc::{alloc, dealloc};
use std::ptr::NonNull;

pub struct Archetype {
    types: Vec<TypeInfo>,
    type_to_column: Vec<(TypeId, usize)>,  // TypeId → 列索引（有序数组+二分查找）
    len: u32,
    entities: Vec<u32>,
    columns: Vec<Column>,
}

struct Column {
    borrow_state: AtomicBorrow,  // 借用状态机（见下文）
    data: NonNull<u8>,
}

impl Archetype {
    pub fn new(types: Vec<TypeInfo>) -> Self {
        let type_to_column: Vec<_> = types.iter()
            .enumerate()
            .map(|(i, ty)| (ty.id(), i))
            .collect();
        
        let columns: Vec<_> = types.iter().map(|ty| {
            Column {
                borrow_state: AtomicBorrow::new(),
                data: if ty.size() == 0 {
                    NonNull::dangling()
                } else {
                    // 初始分配 64 个元素
                    let layout = Layout::from_size_align(
                        ty.size() * 64, ty.align()
                    ).unwrap();
                    NonNull::new(unsafe { alloc(layout) }).unwrap()
                },
            }
        }).collect();

        Self {
            types,
            type_to_column,
            len: 0,
            entities: Vec::with_capacity(64),
            columns,
        }
    }

    /// 分配一个实体的位置
    pub fn allocate(&mut self, entity_id: u32) -> u32 {
        if self.len as usize == self.entities.capacity() {
            self.grow(64);
        }
        self.entities.push(entity_id);
        let row = self.len;
        self.len += 1;
        row
    }

    /// 获取列的索引（二分查找）
    fn column_index(&self, type_id: TypeId) -> Option<usize> {
        self.type_to_column
            .binary_search_by_key(&type_id, |(id, _)| *id)
            .ok()
    }

    /// 检查是否包含某类型
    pub fn has<T: 'static>(&self) -> bool {
        self.column_index(TypeId::of::<T>()).is_some()
    }

    /// 获取组件数据的指针
    pub unsafe fn component_ptr<T: 'static>(&self, row: u32) -> *mut T {
        let col = self.column_index(TypeId::of::<T>()).unwrap();
        let ty = &self.types[col];
        self.columns[col].data
            .as_ptr()
            .add(row as usize * ty.size()) as *mut T
    }

    /// 获取列数据切片的指针
    pub unsafe fn column_slice<T: 'static>(&self) -> &[T] {
        let col = self.column_index(TypeId::of::<T>()).unwrap();
        std::slice::from_raw_parts(
            self.columns[col].data.as_ptr() as *const T,
            self.len as usize
        )
    }

    /// swap-remove 删除实体
    pub unsafe fn remove(&mut self, row: u32) {
        let last = self.len - 1;
        
        if row != last {
            // 对每种组件类型，移动最后一个到删除位置
            for (i, ty) in self.types.iter().enumerate() {
                let dst = self.columns[i].data.as_ptr()
                    .add(row as usize * ty.size());
                let src = self.columns[i].data.as_ptr()
                    .add(last as usize * ty.size());
                std::ptr::copy_nonoverlapping(src, dst, ty.size());
            }
            // 更新实体 ID
            self.entities[row as usize] = self.entities[last as usize];
        }
        
        self.entities.pop();
        self.len = last;
    }

    /// 扩容
    fn grow(&mut self, additional: u32) {
        let old_cap = self.entities.capacity();
        let new_cap = old_cap + additional as usize;
        
        self.entities.reserve(additional as usize);
        
        for (i, ty) in self.types.iter().enumerate() {
            if ty.size() == 0 { continue; }
            
            let new_layout = Layout::from_size_align(
                ty.size() * new_cap, ty.align()
            ).unwrap();
            let new_data = unsafe { alloc(new_layout) };
            
            unsafe {
                std::ptr::copy_nonoverlapping(
                    self.columns[i].data.as_ptr(),
                    new_data,
                    ty.size() * old_cap
                );
                dealloc(
                    self.columns[i].data.as_ptr(),
                    Layout::from_size_align(
                        ty.size() * old_cap, ty.align()
                    ).unwrap()
                );
            }
            
            self.columns[i].data = NonNull::new(new_data).unwrap();
        }
    }
}
```

---

## 12.5 第四步：AtomicBorrow 借用状态机

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

pub struct AtomicBorrow(AtomicUsize);

const UNIQUE_BIT: usize = 1 << (usize::BITS - 1);
const COUNTER_MASK: usize = !UNIQUE_BIT;

impl AtomicBorrow {
    pub const fn new() -> Self {
        Self(AtomicUsize::new(0))
    }

    /// 尝试共享借用
    pub fn borrow(&self) -> bool {
        let prev = self.0.fetch_add(1, Ordering::Acquire);
        if prev & UNIQUE_BIT != 0 {
            self.0.fetch_sub(1, Ordering::Release);
            false
        } else {
            true
        }
    }

    /// 尝试唯一借用
    pub fn borrow_mut(&self) -> bool {
        self.0
            .compare_exchange(0, UNIQUE_BIT, Ordering::Acquire, Ordering::Relaxed)
            .is_ok()
    }

    /// 释放共享借用
    pub fn release(&self) {
        self.0.fetch_sub(1, Ordering::Release);
    }

    /// 释放唯一借用
    pub fn release_mut(&self) {
        self.0.fetch_and(!UNIQUE_BIT, Ordering::Release);
    }
}
```

---

## 12.6 第五步：World 世界容器

```rust
use std::any::TypeId;
use std::collections::HashMap;

pub struct World {
    entities: Entities,
    archetypes: Vec<Archetype>,
    bundle_to_archetype: HashMap<TypeId, u32>,
}

impl World {
    pub fn new() -> Self {
        let mut world = Self {
            entities: Entities::new(),
            archetypes: Vec::new(),
            bundle_to_archetype: HashMap::new(),
        };
        // 索引 0 是空原型
        world.archetypes.push(Archetype::new(vec![]));
        world
    }

    /// 生成实体
    pub fn spawn(&mut self, components: impl Bundle) -> Entity {
        let entity = self.entities.alloc();
        
        // 确定 ArcheType
        let archetype_id = self.find_or_create_archetype::<T>(components);
        let archetype = &mut self.archetypes[archetype_id as usize];
        
        // 分配位置并写入组件
        let row = archetype.allocate(entity.id);
        unsafe {
            components.write_to_archetype(archetype, row);
        }
        
        // 更新实体位置
        self.entities.update_location(entity.id, Location {
            archetype: archetype_id,
            row,
        });
        
        entity
    }

    /// 查找或创建 ArcheType
    fn find_or_create_archetype(&mut self, type_ids: &[TypeId]) -> u32 {
        // 简化版：线性查找，实际应该用 bundle_to_archetype 缓存
        for (i, arch) in self.archetypes.iter().enumerate() {
            if arch.matches(type_ids) {
                return i as u32;
            }
        }
        // 创建新原型
        let id = self.archetypes.len() as u32;
        let types: Vec<_> = type_ids.iter()
            .map(|&id| TypeInfo::of_raw(id))  // 简化
            .collect();
        self.archetypes.push(Archetype::new(types));
        id
    }
}
```

---

## 12.7 第六步：Query 查询系统

```rust
/// 简化的 Query trait
pub trait Query {
    type Item<'a>;
    
    /// 检查 ArcheType 是否匹配
    fn matches(archetype: &Archetype) -> bool;
    
    /// 从 ArcheType 中获取第 n 个实体的查询结果
    unsafe fn get(archetype: &Archetype, n: u32) -> Self::Item<'_>;
}

// 对 &T 的实现
impl<T: 'static> Query for &T {
    type Item<'a> = &'a T;
    
    fn matches(archetype: &Archetype) -> bool {
        archetype.has::<T>()
    }
    
    unsafe fn get(archetype: &Archetype, n: u32) -> &T {
        &*archetype.component_ptr::<T>(n)
    }
}

// 对 &mut T 的实现
impl<T: 'static> Query for &mut T {
    type Item<'a> = &'a mut T;
    
    fn matches(archetype: &Archetype) -> bool {
        archetype.has::<T>()
    }
    
    unsafe fn get(archetype: &Archetype, n: u32) -> &mut T {
        &mut *archetype.component_ptr::<T>(n)
    }
}

// 对元组的实现
impl<A: Query, B: Query> Query for (A, B) {
    type Item<'a> = (A::Item<'a>, B::Item<'a>);
    
    fn matches(archetype: &Archetype) -> bool {
        A::matches(archetype) && B::matches(archetype)
    }
    
    unsafe fn get(archetype: &Archetype, n: u32) -> Self::Item<'_> {
        (A::get(archetype, n), B::get(archetype, n))
    }
}

impl World {
    /// 执行查询
    pub fn query<Q: Query>(&self) -> Vec<Q::Item<'_>> {
        let mut results = Vec::new();
        
        for archetype in &self.archetypes {
            if Q::matches(archetype) {
                for i in 0..archetype.len() {
                    results.push(unsafe { Q::get(archetype, i) });
                }
            }
        }
        
        results
    }
}
```

---

## 12.8 完整的微型 ECS 示例

```rust
// === 组件定义 ===
struct Position { x: f32, y: f32 }
struct Velocity { dx: f32, dy: f32 }
struct Health(i32);

// === 创建世界并生成实体 ===
let mut world = World::new();

world.spawn((Position { x: 0.0, y: 0.0 }, Velocity { dx: 1.0, dy: 0.5 }));
world.spawn((Position { x: 10.0, y: 5.0 }, Velocity { dx: -0.5, dy: 0.0 }, Health(100)));

// === 移动系统 ===
for (pos, vel) in world.query::<(&mut Position, &Velocity)>() {
    pos.x += vel.dx;
    pos.y += vel.dy;
}

// === 生命值检查 ===
for (pos, hp) in world.query::<(&Position, &Health)>() {
    println!("实体位置: ({}, {}), 生命值: {}", pos.x, pos.y, hp.0);
}
```

---

## 12.9 进阶：添加更多特性

基于上面的基础框架，可以逐步添加以下特性：

1. **Option\<T\> 查询**：`matches()` 永远返回 true，`get()` 返回 `Option`
2. **With/Without 过滤**：包装其他 Query，在 `matches()` 中增加额外条件
3. **运行时借用检查**：在 Query 遍历 ArcheType 时调用 `AtomicBorrow`
4. **查询缓存**：缓存 ArcheType 匹配结果，避免重复检查
5. **批量操作**：预分配 ArcheType 容量，减少扩容次数
6. **CommandBuffer**：记录操作延缓执行
7. **序列化**：导出 ArcheType 列数据

---

## 本节小结

- 一个最小化的 ECS 框架大约需要 **500-800 行代码**（不含宏系统）
- 核心组件：Entity（ID+代际）、Archetype（列式存储）、World（容器）、Query（类型安全查询）
- **AtomicBorrow** 是运行时安全的关键——30 行代码实现无锁借用检查
- **swap-remove** 是 ArcheType 内部保持数组紧凑的核心策略
- 从最小化实现开始，逐步添加特性，是理解和掌握 ECS 的最佳路径

---

## 12.10 从 v1.0 到 v2.0 的增量演进指南

拥有了最小化的 ECS 框架后，你可以按以下阶段逐步增强：

### 阶段1：支持 Option\<T\> 查询
```rust
// 目标：让查询可以处理"可能没有"的组件
for (pos, health) in world.query::<(&Position, Option<&Health>)>() {
    match health {
        Some(hp) => println!("生命值: {}", hp.0),
        None => println!("无敌单位"),
    }
}
```

### 阶段2：添加 With/Without 过滤器
```rust
// 目标：在查询层面过滤实体
world.query::<&mut Position>()
    .with::<&Enemy>()     // 只要敌人
    .without::<&Dead>();  // 排除死亡
```

### 阶段3：运行时借用检查
```rust
// 目标：允许并发查询，运行时报冲突
let q1 = world.query::<&mut Position>();
let q2 = world.query::<&Position>();  // 如果 ArcheType 重叠 → panic!
```

### 阶段4：CommandBuffer
```rust
// 目标：在查询中记录修改，延迟执行
let mut cmd = CommandBuffer::new();
for (entity, hp) in world.query::<(Entity, &Health)>() {
    if hp.0 <= 0 { cmd.despawn(entity); }
}
cmd.run_on(&mut world);
```

### 阶段5：批量操作
```rust
// 目标：高效批量生成实体
world.spawn_batch((0..1000).map(|i| (Position { x: i, y: 0 },)));
```

> **建议**：每完成一个阶段，就添加对应的测试用例。增量开发让你可以在每个阶段验证正确性，而不是到最后才发现基础设计有问题。

---

## 12.11 进阶：从玩具到工业级——集成核心特性

前 11 节深入分析了 hecs 的 Fetch trait、AtomicBorrow、原型边缓存等设计。本节展示如何将这些设计集成到你的 DIY ECS 中，使其从"玩具"升级为接近工业级的框架。

### 12.11.1 Fetch trait 分离设计

最小化 ECS 的 Query trait 将"查什么"和"怎么查"混在一起。hecs 通过 Fetch trait 分离两者：

```rust
/// Query: 定义"查到什么"——完全声明式
pub trait Query {
    type Item<'a>;
    type Fetch: Fetch;
}

/// Fetch: 定义"怎么查"——包含状态机
pub unsafe trait Fetch: Clone + Sized + 'static {
    type State: Copy;  // 缓存的查询状态（如列索引）
    
    fn access(archetype: &Archetype) -> Option<Access>;
    fn prepare(archetype: &Archetype) -> Option<Self::State>;
    fn execute(archetype: &Archetype, state: Self::State) -> Self;
}

// 为什么分离？好处：
// 1. Query 的实现极其简单，只需声明类型关系
// 2. Fetch 包含所有性能敏感的代码，可以独立优化
// 3. State 可以在 PreparedQuery 中缓存，避免重复计算
```

### 12.11.2 原型图边缓存

加快组件插入/删除的 O(1) 查找：

```rust
// 添加三个缓存来加速原型迁移：
struct World {
    // ... 已有字段 ...
    
    /// Bundle 类型 → 原型索引（加速 spawn）
    bundle_to_archetype: HashMap<TypeId, u32>,
    
    /// (源原型, Bundle类型) → (目标原型, replaced列表, retained列表)
    insert_edges: HashMap<(u32, TypeId), InsertTarget>,
    
    /// (源原型, Bundle类型) → 目标原型
    remove_edges: HashMap<(u32, TypeId), u32>,
}

struct InsertTarget {
    archetype_id: u32,
    replaced: Vec<TypeId>,   // 被替换的组件（旧值需要 drop）
    retained: Vec<TypeId>,   // 保留的组件（需要复制到目标）
}

// 使用示例——spawn 路径现在几乎零查找：
fn find_archetype_for_bundle(&mut self, bundle_type: TypeId, type_ids: &[TypeId]) -> u32 {
    *self.bundle_to_archetype.entry(bundle_type).or_insert_with(|| {
        self.create_or_find_archetype(type_ids)
    })
}
```

### 12.11.3 运行时借用检查集成

将 AtomicBorrow 集成到 ArcheType 的组件列中：

```rust
struct Column {
    borrow_state: AtomicBorrow,  // §8 中实现的 AtomicBorrow
    data: NonNull<u8>,
}

impl Archetype {
    /// 查询前检查借用冲突
    fn check_borrow(&self, col_idx: usize, is_write: bool) -> bool {
        if is_write {
            self.columns[col_idx].borrow_state.borrow_mut()
        } else {
            self.columns[col_idx].borrow_state.borrow()
        }
    }
    
    /// 查询结束后释放借用
    fn release_borrow(&self, col_idx: usize, is_write: bool) {
        if is_write {
            self.columns[col_idx].borrow_state.release_mut()
        } else {
            self.columns[col_idx].borrow_state.release()
        }
    }
}
```

### 12.11.4 添加 With/Without/Option 查询修饰符

```rust
/// With<Q, R>: 要求实体同时有 R 的组件，但不访问 R 的数据
pub struct With<Q: Query, R: Query> {
    _marker: PhantomData<(Q, R)>,
}

impl<Q: Query, R: Query> Query for With<Q, R> {
    type Item<'a> = Q::Item<'a>;
    type Fetch = Q::Fetch;  // R 只参与过滤，不参与数据获取
    // access() 中额外检查 R 的兼容性
}

/// Option<T>: 可选组件，即使 ArcheType 不含 T 也返回 None
impl<T: Query> Query for Option<T> {
    type Item<'a> = Option<T::Item<'a>>;
    type Fetch = Option<T::Fetch>;
    // access() 永远返回 Some（不强制 ArcheType 包含 T）
}
```

### 12.11.5 完整 ECS 检查清单

对照你的 DIY ECS 与成熟框架的功能矩阵：

| 功能 | 最小化 ECS (§12.1-12.8) | 进阶 ECS (§12.11) | hecs | Bevy ECS |
|------|------------------------|-------------------|------|----------|
| Entity ID + Generation | ✅ | ✅ | ✅ | ✅ |
| ArcheType 列式存储 | ✅ | ✅ | ✅ | ✅ |
| 基本查询 (&T, &mut T) | ✅ | ✅ | ✅ | ✅ |
| 元组组合查询 | ✅ | ✅ | ✅ | ✅ |
| Fetch trait 分离 | ❌ | ✅ | ✅ | ✅ (SystemParam) |
| 原型边缓存 | ❌ | ✅ | ✅ | ✅ |
| 运行时借用检查 | ❌ | ✅ | ✅ | ✅ (编译时) |
| With/Without/Option | ❌ | ✅ | ✅ | ✅ |
| CommandBuffer | ❌ | ❌ | ✅ | ✅ |
| 批量操作 | ❌ | ❌ | ✅ | ✅ |
| 变更追踪 | ❌ | ❌ | ❌ (仅 by_id) | ✅ |
| 事件系统 | ❌ | ❌ | ❌ (外部) | ✅ |
| 系统调度器 | ❌ | ❌ | ❌ (外部) | ✅ |
| 过程宏派生 | ❌ | ❌ | ✅ | ✅ |
| no_std 支持 | 视实现 | 视实现 | ✅ | ❌ |

> **你的目标是至少覆盖"进阶 ECS"列**。达到这个水平，你的 ECS 框架就具备了在实际游戏中使用的核心能力。

---

## 练习

1. **必做**：用你熟悉的语言实现一个最小化的 ECS 框架，支持：
   - 实体创建/销毁
   - 至少两种组件类型
   - 基本查询（&T, &mut T, (&T, &U)）
   - 单 ArcheType 的列式存储
   - 至少 5 个测试用例验证核心功能

2. **添加 Option\<T\> 查询**：为你实现的框架添加 `Option<T>` 查询支持。写测试验证当组件存在和不存在时的不同行为。

3. **实现运行时借用检查**：为你的框架实现 AtomicBorrow（或语言等价的并发控制机制），并添加测试用例验证并发安全。

4. **基准测试**：使用循环 spawn 和批量 spawn 各生成 10,000 个实体，测量并比较性能差异。分析瓶颈所在。

5. **进阶挑战**：实现 CommandBuffer，支持在查询中记录 spawn/despawn 操作。写测试验证批量执行的正确性和顺序性。

---

下一节：[第13节：ECS 游戏开发实战（上）](./13-game-dev-practice-1.md)

---

下一节：[第13节：ECS 游戏开发实战（上）](./13-game-dev-practice-1.md)
