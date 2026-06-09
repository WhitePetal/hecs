# 第4节：Entity 实体——身份与生命周期管理

**本节你将学到：**
- Entity 的 ID + Generation 双重标识机制
- 代际如何防止悬垂引用（ABA 问题）
- 并发实体分配的原子操作原理
- 实体的完整生命周期管理
- Entity 序列化与持久化策略

---

## 4.1 Entity 是什么？

在 ECS 中，**实体（Entity）是一个轻量级的"东西"的标识符**。它不包含任何数据，不定义任何行为——只是一个用来指代某个"游戏对象"的句柄（handle）。

在 hecs 中，`Entity` 是一个 8 字节的结构体：

```rust
#[derive(Clone, Copy, Hash, Eq, Ord, PartialEq, PartialOrd)]
pub struct Entity {
    pub(crate) id: u32,                      // 32位唯一ID
    pub(crate) generation: NonZeroU32,       // 32位代际（非零值）
}
```

### 4.1.1 id 字段

`id` 是实体的唯一数字标识符。在任何一个时刻，不会有两个存活的实体共享同一个 `id`。`id` 的取值范围是 0 到 u32::MAX。

### 4.1.2 generation 字段

`generation`（代际）是防止"悬垂实体引用"的关键设计。每次一个 `id` 被回收再利用时，`generation` 都会递增。这意味着：

```
时刻T1: 创建实体，id=5, generation=1 → Entity { id: 5, generation: 1 }
时刻T2: 销毁该实体
时刻T3: 创建新实体，复用 id=5, generation=2 → Entity { id: 5, generation: 2 }

T1创建的Entity句柄 {5, 1} ≠ T3创建的Entity句柄 {5, 2}
```

因此，即使你持有一个已被销毁实体的句柄，当你尝试用它访问 World 时，代际不匹配会导致查找失败——**安全地避免了"ABA 问题"**。

---

## 4.2 Entity 的实用方法

### 4.2.1 to_bits() / from_bits()

用于序列化的紧凑表示：

```rust
pub const fn to_bits(self) -> NonZeroU64 {
    unsafe {
        NonZeroU64::new_unchecked(
            ((self.generation.get() as u64) << 32) | (self.id as u64)
        )
    }
}

pub const fn from_bits(bits: u64) -> Option<Self> {
    Some(Self {
        generation: match NonZeroU32::new((bits >> 32) as u32) {
            Some(g) => g,
            None => return None,  // 代际不能为0
        },
        id: bits as u32,
    })
}
```

64 位编码格式：
```
|<---- 高32位: generation ---->|<---- 低32位: id ---->|
```

这比分别序列化两个 u32 更紧凑，且兼容 `serde::Serialize`（通过 `NonZeroU64`）。

### 4.2.2 id() 方法

```rust
pub const fn id(self) -> u32 {
    self.id
}
```

只提取 id，忽略 generation。适用于在特定快照中紧凑地表示实体（如序列化到磁盘时）。配合 `World::find_entity_from_id` 可以重建完整的 Entity。

### 4.2.3 Entity::DANGLING

一个哨兵值，表示"不指向任何实体"：

```rust
pub const DANGLING: Entity = Entity {
    generation: NonZeroU32::new(u32::MAX).unwrap(),
    id: u32::MAX,
};
```

---

## 4.3 Entities：实体管理器

`Entities` 是 World 内部的实体分配/回收管理器：

```rust
pub(crate) struct Entities {
    pub meta: Vec<EntityMeta>,      // 每个ID的元数据
    pub pending: Vec<u32>,          // 待处理队列
    pub free_cursor: AtomicIsize,    // 空闲游标（原子操作！）
    pub len: u32,                    // 存活实体数量
}

struct EntityMeta {
    pub generation: NonZeroU32,     // 当前代际
    pub location: Location,         // 实体所在的原型+行索引
}

struct Location {
    pub archetype: u32,             // 原型索引
    pub index: u32,                 // 原型内的行索引
}
```

### 4.3.1 pending 和 free_cursor 的工作机制

这是 hecs 中非常精妙的设计。`pending` 数组和 `free_cursor` 指针共同描述了三类实体 ID：

```
pending 数组布局：
+------------------------------------+
|    freelist    |     reserved      |
+------------------------------------+
                ^                   ^
            free_cursor        pending.len()
```

- **freelist**（空闲列表）：已被 `free()` 回收的 ID，可供分配
- **reserved**（已预留）：已被分配出去但尚未通过 `flush()` 写入元数据的 ID

分配流程：

```rust
// 1. reserve_entities 通过原子减法抢占一段ID范围
pub fn reserve_entities(&self, count: u32) -> ReserveEntitiesIterator<'_> {
    let n = self.free_cursor.fetch_sub(count as isize, Ordering::Relaxed);
    // n >= 0: 所有 ID 都来自 freelist
    // n < 0: 部分来自 freelist，部分需要分配新 ID
    // ...
}
```

`fetch_sub` 是原子操作，这意味着**多个线程可以同时分配实体 ID**，这是 hecs 支持并发的核心机制。

### 4.3.2 flush() 的完整逻辑

`flush()` 将所有 `reserved` 的 ID 正式写入 `meta` 数组：

```rust
pub fn flush(&mut self, mut alloc: impl FnMut(u32, &mut Location)) {
    let cursor = self.free_cursor.load(Ordering::Relaxed);
    let new_count = self.pending.len() as isize - cursor;
    
    if new_count > 0 {
        // 有新的 ID 需要分配空间
        let old_len = self.meta.len();
        self.meta.resize_with(old_len + new_count as usize, || EntityMeta {
            generation: NonZeroU32::new(1).unwrap(),
            location: Location { archetype: 0, index: 0 },
        });
    }
    
    // 更新所有预留实体的位置信息
    for &id in &self.pending[cursor.max(0) as usize..] {
        alloc(id, &mut self.meta[id as usize].location);
    }
    
    self.free_cursor.store(self.pending.len() as isize, Ordering::Relaxed);
}
```

---

## 4.4 实体分配策略

### 4.4.1 alloc()：单实体分配

```rust
pub fn alloc(&mut self) -> Entity {
    // 优先从 freelist 获取
    let id = self.pending.pop().unwrap_or_else(|| {
        // freelist 为空，分配新 ID
        let id = self.meta.len() as u32;
        self.meta.push(EntityMeta { ... });
        id
    });
    
    Entity {
        id,
        generation: self.meta[id as usize].generation,
    }
}
```

### 4.4.2 alloc_at()：指定 ID 分配

用于 `spawn_at`——保留 Entity 句柄的场景：

```rust
pub fn alloc_at(&mut self, entity: Entity) -> Option<Location> {
    let meta = &mut self.meta[entity.id as usize];
    if meta.generation == entity.generation {
        // 同一代：实体还存活，返回旧位置（用于替换）
        Some(meta.location)
    } else {
        // 不同代：ID 已被回收，重新分配
        meta.generation = entity.generation;
        // 将旧 ID 从 freelist 中移除...
        None
    }
}
```

### 4.4.3 free()：实体回收

```rust
pub fn free(&mut self, entity: Entity) -> Result<Location, NoSuchEntity> {
    let meta = &mut self.meta[entity.id as usize];
    
    // 代际检查：防止使用过期句柄
    if meta.generation != entity.generation {
        return Err(NoSuchEntity);
    }
    
    // 递增代际（下次复用这个 ID 时，代际不同了）
    meta.generation = NonZeroU32::new(
        meta.generation.get().wrapping_add(1)
    ).unwrap();
    
    self.len -= 1;
    
    // 将 ID 放入 freelist（通过 pending）
    // ...
    
    Ok(old_location)
}
```

---

## 4.5 实体生命周期

实体在 hecs 中的完整生命周期：

```mermaid
stateDiagram-v2
    [*] --> 待分配: ID在新世界中<br/>从未使用
    待分配 --> 已预留: reserve_entity()
    已预留 --> 存活: flush() + spawn()
    待分配 --> 存活: spawn()
    存活 --> 存活: insert/remove<br/>组件变更
    存活 --> 已销毁: despawn()/take()
    已销毁 --> 待分配: free()后ID<br/>回到freelist
    已销毁 --> 存活: spawn_at()<br/>保留旧句柄
```

### 4.5.1 代际溢出的处理

`generation` 是一个 `NonZeroU32`，取值范围 1 到 u32::MAX。当实体的代际达到 u32::MAX 后：

```rust
meta.generation = NonZeroU32::new(
    meta.generation.get().wrapping_add(1)
).unwrap();
```

`wrapping_add(1)` 保证了代际会回绕到 1（因为 NonZeroU32 不能为 0，所以 wrapping 实际上是从 u32::MAX 到 1）。

> 一个实体需要被创建/销毁约 42 亿次才会出现代际碰撞。在实际应用中几乎不可能发生。

### 4.5.2 代际溢出的数学分析

`generation` 是 `NonZeroU32`，取值范围 [1, 2³²-1]。每次实体被回收，generation 递增（wrapping）。那么：

- **代际碰撞概率**：两次分配同一 ID 且 generation 相同时才会碰撞
- 假设每秒创建/销毁 100 万个实体（极端高负载游戏）
- 42 亿次操作需要：4,294,967,296 / 1,000,000 ≈ **4,295 秒 ≈ 71 分钟**
- 即使在这种极端情况下，也要连续运行 71 分钟才可能溢出一次
- 实际上游戏每秒创建/销毁的实体通常远少于 1000，所以碰撞概率可忽略不计

> **关键结论**：`u32` 的代际空间对于任何实际游戏来说都是足够的。这不是"可能会溢出"，而是"在实践中不可能成为问题"。

---

## 4.6 实体查找

### 4.6.1 contains()

```rust
pub fn contains(&self, entity: Entity) -> bool {
    self.entities.contains(entity)
}

// Entities::contains
fn contains(&self, entity: Entity) -> bool {
    self.meta
        .get(entity.id as usize)
        .map_or(false, |m| m.generation == entity.generation)
}
```

O(1) 查找，只需检查代际是否匹配。

### 4.6.2 find_entity_from_id()

```rust
pub unsafe fn find_entity_from_id(&self, id: u32) -> Entity {
    self.entities.resolve_unknown_gen(id)
}
```

这是一个 `unsafe` 方法：调用者必须保证 `id` 对应一个当前存活的实体。主要用于序列化恢复——先确保实体存在，再用此方法重建 Entity 句柄。

---

## 4.7 并发实体分配

hecs 的实体分配器通过原子操作支持并发：

```rust
pub fn reserve_entities(&self, count: u32) -> ReserveEntitiesIterator<'_> {
    // 原子减法：一次取出 count 个 ID
    let n = self.free_cursor.fetch_sub(count as isize, Ordering::Relaxed);
    // ...
}
```

这允许以下场景：
- 多个线程同时预留实体 ID
- 后续各线程独立地向各自的预留实体添加组件
- 通过 `flush()` 最终同步

这种设计使得 hecs 可以在多线程环境下高效地并发创建实体。

### 4.7.1 并发实体分配的线程交错分析

考虑两个线程同时调用 `reserve_entity()`：

```
初始状态：free_cursor = 5, pending = [E0, E1, E2, E3, E4] (全部在 freelist)

时间线：
T1: 线程A调用 reserve_entity()
    free_cursor.fetch_sub(1) → 返回值 5（原子操作，线程A获取）
    n = 5, n > 0 → 从 freelist 获取：pending[4] = E4
    free_cursor 现在 = 4

T2: 线程B调用 reserve_entity()
    free_cursor.fetch_sub(1) → 返回值 4（原子操作，线程B获取）
    n = 4, n > 0 → 从 freelist 获取：pending[3] = E3
    free_cursor 现在 = 3

结果：线程A获得 E4，线程B获得 E3，互不冲突！
```

**关键**：`fetch_sub` 是原子的——两个线程永远不会获得相同的返回值，因此也永远不会获得相同的实体 ID。这是无锁并发设计的经典模式。

---

## 4.8 freelist() / set_freelist()：确定性实体 ID

为了支持确定性的序列化/反序列化（即反序列化后的实体 ID 分配与序列化前一致），hecs 提供了自由列表的导出和导入：

```rust
pub fn freelist(&self) -> impl ExactSizeIterator<Item = Entity> + '_ {
    self.entities.freelist()
}

pub fn set_freelist(&mut self, freelist: &[Entity]) {
    self.entities.set_freelist(freelist);
}
```

这样，如果你序列化了 World 的状态（包括自由列表），反序列化时就能精确重现相同的实体 ID 分配。

### 4.8.1 Entity 序列化最佳实践

**场景1：存档系统（需要精确恢复）**
```rust
// 序列化
let entities: Vec<u64> = world.query::<&Entity>()
    .iter()
    .map(|e| e.to_bits().get())  // 保存完整 Entity（id + generation）
    .collect();

// 反序列化
for bits in &entities {
    let entity = Entity::from_bits(*bits).unwrap();
    // 使用 spawn_at 恢复实体
}
```

**场景2：网络同步（只需要 id）**
```rust
// 发送端：只传 id（节省带宽）
let id = entity.id();
send_over_network(id);

// 接收端：根据 id 重建句柄
let entity = unsafe { world.find_entity_from_id(id) };
// 注意：unsafe！调用者必须保证 id 对应的实体仍然存活
```

**场景3：确定性重放（需要 freelist）**
```rust
// 记录 freelist 以确保相同的实体 ID 分配
let freelist: Vec<_> = world.freelist().collect();
save_freelist(&freelist);

// 重放时恢复
world.set_freelist(&freelist);
replay_commands(&mut world);
```

---

## 本节小结

- `Entity = id(u32) + generation(NonZeroU32)`，8 字节的轻量句柄
- **代际机制** 防止了悬垂实体引用问题（ABA 问题）
- `Entities` 使用 `pending` + `AtomicIsize free_cursor` 支持**并发实体分配**
- 实体生命周期：待分配 → 预留 → 存活 → 销毁 → 回收
- `freelist/set_freelist` 支持确定性的实体 ID 分配

---

## 练习

1. **实现实体分配器**：用你熟悉的语言实现一个简化版的 `Entity` 结构体和实体分配器，支持 alloc/free 和代际检查。测试以下场景：
   - 分配 3 个实体，验证它们的 id 不同
   - 释放中间那个实体，再分配一个新实体，验证 ID 被复用但代际不同
   - 用一个"过期"的 Entity 句柄访问分配器，验证被正确拒绝

2. **内存开销计算**：如果游戏中同时有 100 万个实体存活，`Entities::meta` 数组会有多大？查找效率如何？
   
   *提示：每个 EntityMeta 包含 NonZeroU32 (4B) + Location { archetype: u32 (4B), index: u32 (4B) } = 12B。100万 × 12B ≈ 12MB。*

3. **源码分析**：阅读 `alloc_at` 的完整源码（在 `src/entities.rs` 中），理解它在"保留旧句柄"和"检测冲突"之间的权衡。写一个简短的文档解释其设计决策。

4. **动手实验**：编写程序验证 Entity 的 to_bits/from_bits 往返转换：
   - 创建多个实体
   - 使用 to_bits 序列化
   - 使用 from_bits 反序列化
   - 验证反序列化后的 Entity 可以正确访问 World

5. **并发测试**：使用 `std::thread` 创建 4 个线程，每个线程调用 `world.reserve_entity()` 100 次，验证所有预留的实体 ID 都不重复。

---

下一节：[第5节：Archetype 数据存储](./05-archetype-storage.md)
