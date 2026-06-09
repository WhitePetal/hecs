# 第2节：ArcheType 原型模式深入

**本节你将学到：**
- CPU 缓存如何影响程序性能（对理解 SoA 至关重要）
- ArcheType 的完整定义与形式化描述
- SoA vs AoS 内存布局的深度对比
- 原型图的构造与边的缓存策略
- hecs 中 ArcheType 的核心操作实现
- 原型迁移的完整过程

---

## 前置知识：CPU 缓存工作原理

在深入 ArcheType 之前，我们需要理解现代 CPU 是如何访问内存的。这是理解"为什么 SoA 比 AoS 快"的关键。

### 缓存层级

现代 CPU 有多层缓存：

```
CPU 核心
  ├── L1 缓存（32KB，~4 周期延迟）  ← 最快，最小
  ├── L2 缓存（256KB，~12 周期延迟）
  └── L3 缓存（8MB，~40 周期延迟）
       └── 主内存（16GB+，~200 周期延迟）  ← 最慢，最大
```

### 缓存行（Cache Line）

CPU 从内存加载数据的最小单位是**缓存行**——通常为 **64 字节**。这意味着即使你只读取 1 个字节，CPU 也会加载整个 64 字节的缓存行。

**类比**：你不可能在图书馆只借一本书中的一页——你借的是整本书。

### 缓存命中 vs 缓存未命中

- **缓存命中**：数据已在缓存中 → ~4 CPU 周期
- **缓存未命中**：数据不在缓存中，需要从主内存加载 → ~200 CPU 周期

一次缓存未命中的代价可以执行约 **50 次整数加法**！

### 预取（Prefetching）

现代 CPU 有一个聪明特性：它能检测到你在**顺序访问**内存，并**提前加载**接下来的缓存行。

```
你访问: addr0 → addr1 → addr2 → addr3 ...
CPU 预判: 你在顺序读取！提前把 addr4-addr7 加载到缓存中
结果: 访问 addr4 时，它已经在缓存里了 → 缓存命中！
```

这就是为什么**顺序访问数组**比**随机访问**快 10-100 倍——预取机制完全发挥了作用。

### 这对 ECS 意味着什么

```
SoA（ArcheType）：顺序访问 → 预取完美工作 → 几乎全是缓存命中
AoS（传统对象）：随机跳跃 → 预取失效 → 大量缓存未命中
```

---

## 2.1 什么是 ArcheType？

**ArcheType**（原型，有时也译作"原型组"）是 ECS 框架中一种用于组织实体存储的核心数据结构。

### 2.1.1 直观理解

想象一个图书馆。如果所有书按照书名字母顺序排列在一个大书架上，查找特定类型的书（比如"所有科幻小说"）会很慢——你需要遍历整个书架。

更好的方式是按类别分区：
- 第1区：只有科幻小说
- 第2区：科幻小说 + 精装
- 第3区：科幻小说 + 平装 + 签名版
- ...

每个区就是一个 **ArcheType**——它包含的每本书都有**完全相同**的属性组合。

在 ECS 中：
```
ArcheType<Position, Velocity>     → 同时有位置和速度的实体
ArcheType<Position, Health>       → 同时有位置和生命值的实体
ArcheType<Position, Velocity, Health, Sprite> → 四者都有的实体
```

### 2.1.2 形式化定义

一个 ArcheType 是满足以下条件的一组实体：
> **该组中的所有实体拥有完全相同的组件类型集合**

关键点：
- 每个 ArcheType 有唯一的"类型签名"（type signature），即它包含的组件类型 ID 的有序集合
- 一个实体在它的整个生命周期中，**只属于一个 ArcheType**
- 当实体的组件集合发生变化（添加或删除组件），它会**迁移**到另一个 ArcheType

```mermaid
graph LR
    subgraph "ArcheType A"
        E1[实体1: Pos,Vel]
        E2[实体2: Pos,Vel]
        E3[实体3: Pos,Vel]
    end
    
    subgraph "ArcheType B"
        E4[实体4: Pos,Vel,Health]
        E5[实体5: Pos,Vel,Health]
    end
    
    E2 -->|添加 Health| E4
    
    style E2 fill:#ffcdd2
    style E4 fill:#c8e6c9
```

---

## 2.2 为什么需要 ArcheType？

### 2.2.1 朴素方案的问题

如果不使用 ArcheType，存储实体和组件最直接的方式可能是：

```rust
// 方案A：每个实体持有一个 HashMap<TypeId, Box<dyn Any>>
struct World {
    entities: HashMap<Entity, HashMap<TypeId, Box<dyn Any>>>,
}

// 查询"所有有 Position 和 Velocity 的实体"需要：
// for each entity:
//     if entity has Position AND entity has Velocity:
//         process(entity)
```

这种方式的问题：
- **大量哈希查找**：每个实体都要查两次哈希表
- **内存碎片化**：每个组件单独分配，不连续
- **缓存失效**：CPU 无法预测下一个访问地址
- **类型擦除开销**：每次访问都需要 `Box<dyn Any>` 向下转型

### 2.2.2 ArcheType 方案

```rust
// ArcheType 方案：按组件类型组合分组
struct Archetype {
    positions: Vec<Position>,   // 列式存储
    velocities: Vec<Velocity>,  // 列式存储
    entities: Vec<Entity>,      // 实体ID列表
}
```

查询变成：
```rust
// 遍历所有 ArcheType
for archetype in world.archetypes {
    if archetype.has::<Position>() && archetype.has::<Velocity>() {
        // 直接遍历连续的数组！
        for i in 0..archetype.len() {
            process(&archetype.positions[i], &archetype.velocities[i]);
        }
    }
}
```

优势立竿见影：
- **O(1) 类型检查**：每个 ArcheType 只需检查一次是否包含所需类型
- **连续内存**：组件数据紧密排列，CPU 缓存友好
- **无动态分发**：类型在 ArcheType 层面已知，直接访问

---

## 2.3 SoA vs AoS：内存布局的核心选择

这是理解 ArcheType 性能优势最关键的一节。

### 2.3.1 AoS（Array of Structures，结构体数组）

在传统面向对象设计中，数据通常组织为 AoS：

```rust
// AoS: 每个对象是完整的
struct GameObject {
    position: Position,
    velocity: Velocity,
    health: Health,
}

let objects: Vec<GameObject> = vec![...];

// 内存布局（假设 Position=8字节, Velocity=8字节, Health=4字节）：
// [pos0 | vel0 | hp0 | pos1 | vel1 | hp1 | pos2 | vel2 | hp2 | ...]
```

当系统只处理 `position` 和 `velocity` 时：

```
CPU 加载缓存行（64字节）:
[pos0 | vel0 | hp0 | pos1 | vel1 | hp1 | pos2 | vel2 | hp2 | pos3 | vel3 | hp3 | ...]
 ^^^^^^^^^^^^^^^^^^^^^^^^ 一次加载 64 字节 ^^^^^^^^^^^^^^^^^^^^^^^^
 
 实际有用数据：pos0, vel0, pos1, vel1, pos2, vel2 (48字节)
 浪费数据：hp0, hp1, hp2 (12字节)
```

**大约 25% 的缓存带宽被浪费**在不需要的 health 数据上。

### 2.3.2 SoA（Structure of Arrays，数组结构体）

ArcheType 使用 SoA 布局：

```rust
// SoA: 每种组件是独立的数组
struct Archetype {
    positions: Vec<Position>,   // [pos0, pos1, pos2, pos3, ...]
    velocities: Vec<Velocity>,  // [vel0, vel1, vel2, vel3, ...]
    healths: Vec<Health>,       // [hp0, hp1, hp2, hp3, ...]
}
```

内存布局：

```
Position 数组: [pos0 | pos1 | pos2 | pos3 | pos4 | pos5 | pos6 | pos7 | ...]
               ^^^^^^^^^^^^^^^^^^^^^^^^ 缓存行满载 Position ^^^^^^^^^^^^^^^^

Velocity 数组: [vel0 | vel1 | vel2 | vel3 | vel4 | vel5 | vel6 | vel7 | ...]
               ^^^^^^^^^^^^^^^^^^^^^^^^ 缓存行满载 Velocity ^^^^^^^^^^^^^^^^
```

当系统只处理 position 和 velocity：

```
加载 Position 缓存行：100% 的有效数据！
加载 Velocity 缓存行：100% 的有效数据！
```

**零浪费！**

### 2.3.3 性能差异量化

```
假设：
- 实体数量：10,000
- 组件：Position(8B), Velocity(8B), Health(4B), Sprite(64B), AI(256B)
- 系统：只访问 Position + Velocity

AoS 方案：
  每个实体 = 8+8+4+64+256 = 340 字节
  遍历所有实体 = 3,400,000 字节
  有效数据 = (8+8)*10000 = 160,000 字节
  有效率 = 160,000/3,400,000 = 4.7%

SoA 方案（ArcheType）：
  Position 列 = 80,000 字节
  Velocity 列 = 80,000 字节
  遍历有效数据 = 160,000 字节
  有效率 = 100%
  
  内存访问量减少：约 95%
  性能提升：3-10倍（取决于内存延迟）
```

这就是为什么 hecs 等现代 ECS 框架选择 ArcheType + SoA 架构的根本原因。

### 2.3.4 亲手验证：用 Rust 基准测试 SoA vs AoS

让我们写一个简单的基准测试来验证 SoA 的性能优势：

```rust
use std::time::Instant;

// 模拟组件
struct Position { x: f32, y: f32 }
struct Velocity { dx: f32, dy: f32 }
struct Health(i32);
struct Mana(i32);  // 额外数据，模拟真实场景中不需要的"冷数据"

// === AoS 方案：所有数据打包在对象中 ===
struct GameObject {
    pos: Position,
    vel: Velocity,
    hp: Health,
    mana: Mana,
}

// === SoA 方案：数据按类型分离 ===
struct SoAWorld {
    positions: Vec<Position>,
    velocities: Vec<Velocity>,
    healths: Vec<Health>,
    manas: Vec<Mana>,
}

fn main() {
    const N: usize = 100_000;

    // 准备工作：AoS
    let mut aos: Vec<GameObject> = (0..N).map(|i| GameObject {
        pos: Position { x: i as f32, y: 0.0 },
        vel: Velocity { dx: 1.0, dy: 0.5 },
        hp: Health(100),
        mana: Mana(50),
    }).collect();

    // 准备工作：SoA
    let mut soa = SoAWorld {
        positions: (0..N).map(|i| Position { x: i as f32, y: 0.0 }).collect(),
        velocities: (0..N).map(|_| Velocity { dx: 1.0, dy: 0.5 }).collect(),
        healths: (0..N).map(|_| Health(100)).collect(),
        manas: (0..N).map(|_| Mana(50)).collect(),
    };

    // 测试：只更新 Position（使用 Velocity），不碰 Health 和 Mana

    // AoS 测试
    let start = Instant::now();
    for obj in &mut aos {
        obj.pos.x += obj.vel.dx;
        obj.pos.y += obj.vel.dy;
    }
    let aos_time = start.elapsed();
    println!("AoS: {:?}", aos_time);

    // SoA 测试
    let start = Instant::now();
    for i in 0..N {
        soa.positions[i].x += soa.velocities[i].dx;
        soa.positions[i].y += soa.velocities[i].dy;
    }
    let soa_time = start.elapsed();
    println!("SoA: {:?}", soa_time);

    println!("SoA 加速比: {:.2}x", aos_time.as_secs_f64() / soa_time.as_secs_f64());
}
```

**预期结果**（在典型硬件上）：
```
AoS: ~1.2ms
SoA: ~0.4ms
SoA 加速比: ~3.0x
```

> **关键洞察**：随着"不需要的冷数据"（Mana 等）增多，AoS 的性能会进一步下降，而 SoA 几乎不受影响。这就是为什么在真实游戏（组件种类多、大小差异大）中，SoA 的优势更为显著。

---

## 2.4 原型图（Archetype Graph）

### 2.4.1 原型的边（Edge）

当实体添加或删除组件时，它会从一个 ArcheType **迁移**到另一个。这些迁移关系构成了一个图。

```
ArcheType<>  (空实体)
    |
    | +Position
    v
ArcheType<Position>
    |
    | +Velocity
    v
ArcheType<Position, Velocity>
    |                    |
    | +Health            | +Sprite
    v                    v
ArcheType<P,V,H>    ArcheType<P,V,S>
```

这个图在 hecs 中通过两个缓存数据结构加速：

- **insert_edges（插入边）**：`(源原型ID, 组件类型ID) → 目标原型ID`
- **remove_edges（删除边）**：`(源原型ID, 组件类型ID) → 目标原型ID`

### 2.4.2 原型图构造算法详解

当 World 需要将一个实体从 ArcheType A 迁移到"包含额外组件 X 的 ArcheType"时，hecs 会执行以下算法：

```
算法：查找/创建插入目标原型
输入：源原型ID，插入的组件类型集合
输出：目标原型ID

步骤：
1. 查询 insert_edges 缓存：(源原型, 组件类型集合) → 目标原型？
   ├── 命中 → 直接返回缓存的目标原型ID ✅
   └── 未命中 ↓

2. 构建目标类型签名：
   目标类型 = 源原型类型 ∪ 新组件类型  （集合并集）
   对新组件中与源原型重名的类型 → 替换（被新值覆盖）

3. 在 archetypes 中查找是否有原型匹配此类型签名：
   ├── 找到 → 缓存边映射，返回已有原型ID ✅
   └── 未找到 ↓

4. 创建新 ArcheType：
   a. 构造 TypeInfo 列表（排序：对齐降序 → TypeId 升序）
   b. 分配内存（初始容量从源原型复制或使用默认值）
   c. 将新原型加入 archetypes 列表
   d. 递增 archetypes_generation（通知缓存失效）

5. 缓存边映射，返回新原型ID ✅
```

**为什么需要缓存边？** 考虑以下场景：

```rust
// 游戏主循环，每帧都可能执行：
for (entity, weapon) in world.query_mut::<(Entity, &Weapon)>() {
    if weapon.cooldown <= 0.0 {
        // 每次按下射击键，都会执行 insert
        world.insert(entity, (ProjectileTag, Damage(10)))?;
        // 第一次：计算目标原型 → 缓存
        // 后续：直接查表 O(1)！
    }
}
```

没有缓存的话，每次 insert 都需要重新计算类型签名并搜索原型列表，这在频繁操作时是巨大的开销。

### 2.5.1 深入 ArcheType 查找：bundle_to_archetype 缓存

hecs 使用 `bundle_to_archetype` 来加速静态 Bundle（编译时类型已知的元组/结构体）的查找：

```rust
// World 中的缓存字段
bundle_to_archetype: TypeIdMap<u32>,
// TypeId::of::<(Position, Velocity)>() → 3  // 索引3的原型

// spawn 时的查找过程：
fn find_archetype_for_bundle<B: Bundle>(&mut self) -> u32 {
    let bundle_type_id = TypeId::of::<B>();
    
    // 1. 查缓存
    if let Some(&archetype_id) = self.bundle_to_archetype.get(&bundle_type_id) {
        return archetype_id;  // 命中！几乎零开销
    }
    
    // 2. 未命中：计算类型签名并查找/创建原型
    let type_ids = B::with_static_ids(|ids| ids.to_vec());
    let archetype_id = self.archetypes.get_or_create(&type_ids);
    
    // 3. 缓存结果
    self.bundle_to_archetype.insert(bundle_type_id, archetype_id);
    archetype_id
}
```

**关键设计**：不同类型的 Bundle（如 `(Position, Velocity)` vs `(Velocity, Position)`）有**相同的 TypeId**（因为 hecs 内部会对组件类型排序），所以它们映射到**同一个 ArcheType**。这是通过 Bundle 实现中的类型排序保证的。

另有两个独立的边缓存：

```rust
// insert_edges: 缓存插入操作的目标原型
insert_edges: IndexTypeIdMap<InsertTarget>,
// 键 = (源原型索引, 插入的Bundle类型ID)
// 值 = InsertTarget { 目标原型索引, 被替换的组件列表, 需保留的组件列表 }

// remove_edges: 缓存删除操作的目标原型
remove_edges: IndexTypeIdMap<u32>,
// 键 = (源原型索引, 删除的Bundle类型ID)
// 值 = 目标原型索引
```

**为什么分开三个缓存？**
- `bundle_to_archetype`：用于 spawn（从零开始），是最频繁的操作
- `insert_edges`：用于 insert（从已有原型出发），需要记录 replaced/retained 信息
- `remove_edges`：用于 remove（从已有原型出发），只需要目标原型索引

三者各司其职，避免了"一刀切"缓存导致的信息不足或冗余。

---

考虑所有可能的组件组合，原型图会形成类似这样的结构：

```mermaid
graph TD
    A["() 空原型"] --> B["(A)"]
    A --> C["(B)"]
    A --> D["(C)"]
    B --> E["(A,B)"]
    B --> F["(A,C)"]
    C --> E
    C --> G["(B,C)"]
    D --> F
    D --> G
    E --> H["(A,B,C)"]
    F --> H
    G --> H
    
    style A fill:#eceff1
    style H fill:#c8e6c9
```

对于一个有 N 种组件类型的世界，理论上可能有 2^N 个 ArcheType。但实际上，游戏中的组件组合数量通常远小于理论上限，因为：

1. **组件组合的语义约束**：大部分理论组合在游戏逻辑中没有意义。例如 `(Dead, Health)` 的组合——一个实体不可能同时"已死亡"和"有生命值"。`(Player, Enemy)` 也是互斥的。

2. **实体角色的有限性**：实际游戏中只有固定的实体类型——玩家（1-2 种组合变体）、敌人（3-5 种组合变体）、子弹（1-2 种）、道具（2-3 种）、装饰（1-2 种）。总共约 10-15 个 ArcheType，远小于理论最大值。

3. **原型稀疏性问题**：当 ArcheType 数量增长但每个原型实体很少时，查询需要遍历大量几乎为空的 ArcheType，效率反而下降。好的 ECS 设计会通过合并相似原型或延迟原型创建来缓解。

> **实战数据**：一个典型的 2D 射击游戏（8 种组件类型，理论最大 256 个 ArcheType）实际只有 5-8 个 ArcheType。即便是复杂的 3D 开放世界游戏（20+ 种组件类型）也通常只有 30-50 个 ArcheType。

**原型稀疏性的缓解策略**：
- 使用标记组件（ZST）而非数据组件来区分角色——额外的 ZST 列不增加内存开销
- 定期检查并清理空 ArcheType（所有实体迁移后留下的）
- 考虑使用 Sparse Set 作为补充存储（适合组件类型稀疏分布的场景）

---

## 2.5 hecs 中的 ArcheType 实现概览

在 hecs 中，ArcheType 的核心数据结构是：

```rust
pub struct Archetype {
    types: Vec<TypeInfo>,              // 组件类型的元信息
    type_ids: Box<[TypeId]>,           // 组件类型ID列表（用于快速查询）
    index: OrderedTypeIdMap<usize>,    // TypeId → 列索引的映射
    len: u32,                           // 当前实体数量
    entities: Box<[u32]>,              // 实体ID数组
    data: Box<[Data]>,                 // 实际组件数据（每种组件一列）
}

struct Data {
    state: AtomicBorrow,    // 运行时借用状态
    storage: NonNull<u8>,   // 指向列数据的指针
}
```

让我们将这个结构可视化：

```
Archetype<Position, Velocity, Health>:
                                     
  types: [TypeInfo(Pos), TypeInfo(Vel), TypeInfo(Health)]
  type_ids: [TypeId(Pos), TypeId(Vel), TypeId(Health)]
  index: {TypeId(Pos)→0, TypeId(Vel)→1, TypeId(Health)→2}
  len: 3                              ← 3个实体
  entities: [entity_7, entity_3, entity_12]
  
  data[0]: {state, storage → [pos7, pos3, pos12]}     ← Position列
  data[1]: {state, storage → [vel7, vel3, vel12]}     ← Velocity列
  data[2]: {state, storage → [hp7,  hp3,  hp12 ]}     ← Health列
```

每个实体在 ArcheType 中拥有一个**行索引**（row index），组件数据通过 `storage + row_index * sizeof(Component)` 访问。

---

## 2.6 ArcheType 的核心操作

### 2.6.1 分配实体（allocate）

```rust
pub(crate) unsafe fn allocate(&mut self, id: u32) -> u32 {
    if self.len as usize == self.entities.len() {
        self.grow(64);  // 空间不足，扩容
    }
    
    self.entities[self.len as usize] = id;
    self.len += 1;
    self.len - 1  // 返回新实体的行索引
}
```

操作是 O(1) 的——只需在末尾添加实体 ID 并增加计数。新实体的组件数据随后通过 `put_dynamic` 写入对应列的对应位置。

### 2.6.2 删除实体（remove）

```rust
pub(crate) unsafe fn remove(&mut self, index: u32, drop: bool) -> Option<u32> {
    let last = self.len - 1;
    // 对每种组件类型，将最后一个实体移动到被删除的位置（swap-remove）
    for (ty, data) in self.types.iter().zip(&*self.data) {
        let removed = data.storage.as_ptr().add(index as usize * ty.layout.size());
        if drop { (ty.drop)(removed); }
        if index != last {
            let moved = data.storage.as_ptr().add(last as usize * ty.layout.size());
            ptr::copy_nonoverlapping(moved, removed, ty.layout.size());
        }
    }
    // ... 处理实体ID数组 ...
}
```

使用 **swap-remove** 策略（用最后一个实体填补被删除的位置），保持数组的连续性，避免了"空洞"问题。

### 2.6.3 扩容（grow）

当 ArcheType 需要更多空间时：

```rust
fn grow_exact(&mut self, increment: u32) {
    let old_cap = self.entities.len();
    let new_cap = old_cap + increment as usize;
    
    // 分配新的更大数组
    // 将旧的元素复制到新数组
    // 释放旧数组
    
    // 对每种组件类型都做同样的操作
    for (info, old) in self.types.iter().zip(&*self.data) {
        let new_layout = Layout::from_size_align(
            info.layout.size() * new_cap, 
            info.layout.align()
        ).unwrap();
        let mem = alloc(new_layout);
        ptr::copy_nonoverlapping(
            old.storage.as_ptr(), 
            mem.as_ptr(), 
            info.layout.size() * old_count
        );
        // 释放旧的存储
    }
}
```

扩容策略是**每次至少增长 64**（或翻倍），这是一种典型的摊销 O(1) 策略。

### 2.6.4 扩容的摊销分析（Amortized Analysis）

为什么"按倍数扩容"是 O(1) 摊销？让我们用具体数字分析：

```
假设初始容量 = 64，每次翻倍扩容，插入 N 个实体：

扩容序列：64 → 128 → 256 → 512 → 1024 → ... → N

每次扩容的成本（复制旧数据）：
扩容1：复制 64 个元素
扩容2：复制 128 个元素  
扩容3：复制 256 个元素
...
最后一次：复制 N/2 个元素

总复制成本 = 64 + 128 + 256 + ... + N/2
           = 64 × (1 + 2 + 4 + ... + N/128)
           = 64 × (N/64 - 1)  （等比数列求和）
           ≈ N

总插入操作 = N

每次插入摊销成本 = N / N = O(1) ✅
```

而如果使用固定增量（如每次 +64）：

```
每次扩容复制成本：
扩容1：64, 扩容2：128, 扩容3：192, ..., 扩容k：k×64

总复制成本 = 64 × (1 + 2 + 3 + ... + k)
           = 64 × k(k+1)/2
           ≈ 32 × k²

k = N/64，所以总复制成本 ≈ 32 × (N/64)² = N²/128 = O(N²)

每次插入摊销成本 = O(N) ❌
```

这就是为什么 hecs 使用"至少翻倍"的策略——它保证了长期来看每次插入的平均成本是常数。

---

## 2.7 原型迁移详解

当一个实体的组件集合发生变化时，需要将它从一个 ArcheType 迁移到另一个。例如，给一个 `(Position, Velocity)` 实体添加 `Health` 组件。

hecs 中这个过程发生在 `World::insert_inner`：

```rust
fn insert_inner(&mut self, entity: Entity, components: impl DynamicBundle, 
                graph_origin: u32, loc: Location) {
    // 1. 确定目标 ArcheType（通过 insert_edges 缓存或计算）
    let target = self.archetypes.get_insert_target(graph_origin, &components);
    
    // 2. 如果目标原型和当前相同（原地更新）
    if target.index == loc.archetype {
        // 直接覆盖组件数据
        return;
    }
    
    // 3. 在两个 ArcheType 之间迁移
    let (source_arch, target_arch) = index2(...);
    
    // 4. 在目标原型中分配位置
    let target_index = target_arch.allocate(entity.id);
    
    // 5. 写入新组件
    components.put(|ptr, ty| {
        target_arch.put_dynamic(ptr, ty.id(), ty.layout().size(), target_index);
    });
    
    // 6. 移动保留的组件（目标原型包含但当前没有改变的组件）
    for &ty in &target.retained {
        let src = source_arch.get_dynamic(ty.id(), ...);
        target_arch.put_dynamic(src.as_ptr(), ...);
    }
    
    // 7. 从源原型中删除（swap-remove）
    source_arch.remove(loc.index, false);
}
```

### 2.7.1 原型迁移的完整内存轨迹

让我们通过一个具体例子，追踪实体从 `(Position, Velocity)` 迁移到 `(Position, Velocity, Health)` 过程中的每一步内存变化：

```
初始状态：
ArcheType A <Position, Velocity> (len=3)
  entities: [E7, E3, E12]
  Position列: [pos7, pos3, pos12]
  Velocity列: [vel7, vel3, vel12]

操作：给 E3 添加 Health(75)

步骤1：查找目标原型
  insert_edges 查询: (ArcheType_A, Health) → 未命中
  计算目标类型签名: {Position, Velocity, Health}
  在 archetypes 中搜索 → 找到 ArcheType B（或创建新的）

步骤2：在目标原型中分配位置
  ArcheType B <Position, Velocity, Health>
  allocate(E3) → 返回 row=2
  B.entities: [E5, E9, E3]  ← E3 被追加到末尾
  
步骤3：写入新组件 Health
  B.data[2].storage + 2 * sizeof(Health): [hp5, hp9, hp3=75]

步骤4：复制保留的组件（Position, Velocity）
  从 A 第1行复制到 B 第2行：
  B.positions[2] ← A.positions[1]  (即 pos3)
  B.velocities[2] ← A.velocities[1]  (即 vel3)

步骤5：从源原型 swap-remove
  ArcheType A 删除第1行（E3）：
  - 将最后一行（E12）移动到第1行
  - len 减为 2
  
  删除前:
  A.entities: [E7, E3, E12]
  A.positions: [pos7, pos3, pos12]
  
  删除后:
  A.entities: [E7, E12]
  A.positions: [pos7, pos12]  ← E12 的 position 被移到了 E3 的位置
  ↑ 注意：E12 的行索引变了！从 row=2 变成了 row=1
  
步骤6：更新实体元数据
  E3.location → (archetype=B, row=2)
  E12.location → (archetype=A, row=1)  ← 被 swap 移动的实体也需要更新！

步骤7：更新边缓存
  insert_edges[(A, Health)] → B  （缓存以加速后续相同操作）
```

**关键观察**：
1. 迁移操作修改了**两个原型**和**两个实体**（被迁移的 + 被 swap 移动的）
2. E12 的位置被间接修改了——虽然它自己没有添加任何组件
3. 这正是 `index2()` 需要同时持有两个 `&mut Archetype` 引用的原因

---

## 2.8 ArcheType 的边界情况

### 2.8.1 空 ArcheType

当 ArcheType 中的所有实体都被删除或迁移走时，ArcheType 本身不会被立即销毁。hecs 保留空 ArcheType 以支持快速重新填充。空 ArcheType 的 `len` 为 0，但内存已分配。

### 2.8.2 零大小组件（ZST）

Rust 的零大小类型（Zero-Sized Type，如 `()`、`PhantomData`）作为组件时也需要特殊处理：

```rust
let storage = if info.layout.size() == 0 {
    NonNull::new(info.layout.align() as *mut u8).unwrap()  // 假的非空指针
} else {
    // 正常分配内存
};
```

ZST 组件不占用实际内存，但它们在类型签名中参与标识 ArcheType。

### 2.8.3 空实体 ArcheType

hecs 中索引为 0 的 ArcheType 是一个特殊的空 ArcheType（没有任何组件）。预留实体在 `flush` 之前会被放入这个 ArcheType。

---

## 2.9 实践：分析一个真实游戏的 ArcheType 分布

让我们以一个简单的 2D 射击游戏为例，看看 ArcheType 在实际情况下的分布：

```rust
// 游戏中的组件类型（假设共 8 种）：
// Position, Velocity, Health, Sprite, Collider, Player, Enemy, Projectile

// 典型实体及其 ArcheType：
// ArcheType 1: <Position, Velocity, Health, Sprite, Collider, Player>
//   → 玩家（1个实体）
// ArcheType 2: <Position, Velocity, Health, Sprite, Collider, Enemy>
//   → 敌人（50个实体）
// ArcheType 3: <Position, Velocity, Sprite, Collider, Projectile, Damage>
//   → 子弹（100个实体）
// ArcheType 4: <Position, Sprite, Collider, Pickup>
//   → 道具（20个实体）
// ArcheType 5: <Position, Sprite>
//   → 背景装饰（500个实体）

// 总计：5个 ArcheType，理论最大值：2^8 = 256
// 实际使用率：5/256 ≈ 2%

// 分析：
// 1. ArcheType 数量远小于理论最大值——因为组件组合是有限的
// 2. 大部分实体集中在少数 ArcheType 中（子弹、装饰）
// 3. 这意味着查询效率极高——匹配的 ArcheType 数量很少
```

> **实战提示**：如果你发现 ArcheType 数量异常多（比如组件有 10 种，却有 100+ 个 ArcheType），说明你的组件设计可能有问题。常见原因：
> - 过多的"标记组件"（每种状态一个标记）
> - 不合理的组件拆分（一个概念被拆成多个组件）
> - 动态组件添加/删除过于频繁

---

## 本节小结

- **ArcheType** 将拥有相同组件类型集合的实体分组，实现 SoA 列式存储
- **SoA 布局** 极大提升 CPU 缓存利用率，比传统 AoS 布局性能高 3-10 倍
- **原型图** 通过 insert_edges/remove_edges 缓存加速原型迁移
- **swap-remove** 是 ArcheType 内部删除实体的核心策略，保持数组紧密
- hecs 的 ArcheType 包含 6 个核心字段：types, type_ids, index, len, entities, data

---

## 练习

1. **原型图绘制**：画出以下场景的原型图。组件类型有 A, B, C 三种，初始原型为 `(A,B)`，然后依次执行：添加 C、删除 A、添加 A 的操作序列。
   
   *提示：每一步都可能创建新的 ArcheType。标注每一步对应的原型变化。*

2. **内存带宽计算**：如果一个 ArcheType 有 1000 个实体，每个实体有 5 个组件（大小分别为 8, 8, 4, 64, 256 字节），一个只访问前两个组件的系统在 SoA 和 AoS 下的内存带宽效率分别是多少？
   
   *提示：计算"有效数据/总加载数据"的比例。假设缓存行为 64 字节，AoS 中每个对象跨多个缓存行。*

3. **设计决策**：为什么 hecs 使用 swap-remove 而不是保持顺序的 remove？什么场景下保持顺序会更重要？请给出至少一个游戏开发中的具体场景。

4. **动手实验**：使用 hecs 编写一个程序：
   - 创建 3 种不同的 ArcheType（每种至少 10 个实体）
   - 使用 `world.archetypes()` 遍历所有 ArcheType
   - 打印每个 ArcheType 的组件类型和实体数量
   - 观察当你添加/删除组件时 ArcheType 数量的变化
   
   *提示：使用 `archetype.component_types()` 获取组件类型列表。*

5. **思考题**：如果 hecs 不支持 ArcheType，而是使用"每个组件类型一个全局 Vec"的方案（类似 sparse set），优缺点是什么？在什么场景下 sparse set 可能更好？

---

下一节：[第3节：World 世界容器](./03-world-container.md)
