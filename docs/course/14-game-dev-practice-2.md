# 第14节：ECS 游戏开发实战（下）——完整案例与性能优化

**本节你将学到：**
- Free-For-All 战斗模拟器的完整代码分析
- ECS 中的状态机、事件系统、层级变换等常见模式
- 性能优化的具体策略和基准数据
- 调试 ArcheType 分布和借用冲突的工具
- 从 hecs 迁移到自定义 ECS 的指南
- 课程最终大作业的详细要求

---

## 14.1 完整案例：Free-For-All 战斗模拟器

这是 hecs 官方示例 `ffa_simulation.rs` 的深度解析。这个模拟器演示了一个完整的 ECS 游戏循环。

### 14.1.1 组件定义

```rust
#[derive(Debug)]
struct Position { x: i32, y: i32 }

#[derive(Debug)]
struct Health(i32);

#[derive(Debug)]
struct Speed(i32);

#[derive(Debug)]
struct Damage(i32);

#[derive(Debug)]
struct KillCount(i32);
```

5 个组件，简洁明了。没有"Unit"这种上帝对象。

### 14.1.2 批量生成实体

```rust
fn batch_spawn_entities(world: &mut World, n: usize) {
    let mut rng = rand::rng();

    let to_spawn = (0..n).map(|_| {
        let pos = Position {
            x: rng.random_range(-10..10),
            y: rng.random_range(-10..10),
        };
        let s = Speed(rng.random_range(1..5));
        let hp = Health(rng.random_range(30..50));
        let dmg = Damage(rng.random_range(1..10));
        let kc = KillCount(0);
        (pos, s, hp, dmg, kc)
    });

    world.spawn_batch(to_spawn);
    // spawn_batch 比循环调用 spawn 快约 2x
}
```

### 14.1.3 运动系统

```rust
fn system_integrate_motion(
    world: &mut World,
    query: &mut PreparedQuery<(Entity, &mut Position, &Speed)>,
) {
    let mut rng = rand::rng();

    for (id, pos, s) in query.query_mut(world) {
        let change = (
            rng.random_range(-s.0..s.0),
            rng.random_range(-s.0..s.0),
        );
        pos.x += change.0;
        pos.y += change.1;
        println!("Unit {id:?} moved to {pos:?}");
    }
}
```

关键设计选择：
- **使用 `PreparedQuery`** 缓存查询状态，避免每帧重复准备
- **随机移动**作为示例，实际游戏会使用 A* 寻路或行为树

### 14.1.4 战斗系统（寻找最近敌人并攻击）

```rust
fn system_fire_at_closest(world: &mut World) {
    for (id0, pos0, dmg0, kc0) in
        &mut world.query::<With<(Entity, &Position, &Damage, &mut KillCount), &Health>>()
    {
        // 寻找最近的敌人
        let closest = world
            .query::<With<(Entity, &Position), &Health>>()
            .iter()
            .filter(|(id1, _)| *id1 != id0)
            .min_by_key(|(_, pos1)| manhattan_dist(pos0.x, pos1.x, pos0.y, pos1.y))
            .map(|(entity, _pos)| entity);

        let Some(closest) = closest else {
            println!("{id0:?} is the last survivor!");
            return;
        };

        // 造成伤害
        let mut hp1 = world.get::<&mut Health>(closest).unwrap();
        if hp1.0 > 0 {
            hp1.0 -= dmg0.0;
            if hp1.0 <= 0 {
                kc0.0 += 1;  // 击杀计数+1
                println!("Unit {closest:?} was killed by unit {id0:?}!");
            }
        }
    }
}
```

这个系统展示了几个重要模式：
1. **嵌套查询**：外层遍历"攻击者"，内层查找"最近的敌人"
2. **With 过滤器**：`With<Q, &Health>` 确保实体有生命值（即还活着）
3. **随机访问**：`world.get::<&mut Health>(closest)` 直接修改目标生命值

### 14.1.5 死亡清理

```rust
fn system_remove_dead(world: &mut World) {
    let mut to_remove: Vec<Entity> = Vec::new();
    
    // 先收集，后删除（不能在遍历中删除）
    for (id, hp) in &mut world.query::<(Entity, &Health)>() {
        if hp.0 <= 0 {
            to_remove.push(id);
        }
    }

    for entity in to_remove {
        world.despawn(entity).unwrap();
    }
}
```

**重要模式**：不能在遍历 World 时直接 despawn。必须**先收集要删除的实体，遍历结束后再统一删除**。或者使用 CommandBuffer。

### 14.1.6 完整主循环

```rust
fn main() {
    let mut world = World::new();
    batch_spawn_entities(&mut world, 5);
    
    let mut motion_query = PreparedQuery::<(Entity, &mut Position, &Speed)>::default();

    loop {
        let mut input = String::new();
        io::stdin().read_line(&mut input).unwrap();

        match input.trim() {
            "" => {
                system_integrate_motion(&mut world, &mut motion_query);
                system_fire_at_closest(&mut world);
                system_remove_dead(&mut world);
            }
            "q" => break,
            "?" => print_world_state(&mut world),
            _ => {}
        }
    }
}
```

---

## 14.2 典型 ECS 游戏中的常见模式

### 14.2.1 状态机实现

用组件组合表示状态，而非枚举：

```rust
// ❌ 传统方式：大枚举
enum EnemyState {
    Idle,
    Patrolling { waypoints: Vec<Vec2>, current: usize },
    Chasing { target: Entity },
    Attacking { target: Entity, cooldown: f32 },
}

// ✅ ECS 方式：标签组件 + 数据组件
struct Idle;
struct Patrolling { waypoints: Vec<Vec2>, current: usize }
struct Chasing { target: Entity }
struct Attacking { target: Entity, cooldown: f32 }

// 状态切换 = 添加/删除组件
fn transition_to_chasing(world: &mut World, entity: Entity, target: Entity) {
    world.remove_one::<Idle>(entity);
    world.remove_one::<Patrolling>(entity);
    world.insert_one(entity, Chasing { target });
}
```

### 14.2.2 事件系统完整实现

ECS 中系统间解耦通信的最佳方式——双缓冲事件队列：

```rust
use std::collections::VecDeque;
use std::marker::PhantomData;

// === 1. 事件包装 ===
trait Event: 'static {}
impl<T: 'static> Event for T {}

// === 2. 双缓冲事件队列 ===
pub struct Events<E: Event> {
    writer_buf: Vec<E>,    // 当前帧写入
    reader_buf: Vec<E>,    // 上一帧写入（当前帧读取）
}

impl<E: Event> Events<E> {
    pub fn new() -> Self {
        Self { writer_buf: Vec::new(), reader_buf: Vec::new() }
    }

    /// 帧边界：交换读写缓冲区
    pub fn swap_buffers(&mut self) {
        std::mem::swap(&mut self.writer_buf, &mut self.reader_buf);
        self.writer_buf.clear();  // 清空新的写入缓冲
    }

    /// 写入事件（系统调用）
    pub fn send(&mut self, event: E) {
        self.writer_buf.push(event);
    }

    /// 读取事件（系统调用）
    pub fn iter(&self) -> std::slice::Iter<'_, E> {
        self.reader_buf.iter()
    }

    /// 清空读取缓冲（处理完事件后）
    pub fn clear(&mut self) {
        self.reader_buf.clear();
    }
}

// === 3. 写入器/读取器（用于 Resources 获取） ===
pub struct EventWriter<'a, E: Event> {
    events: &'a mut Events<E>,
}

impl<'a, E: Event> EventWriter<'a, E> {
    pub fn send(&mut self, event: E) {
        self.events.send(event);
    }
}

pub struct EventReader<'a, E: Event> {
    events: &'a Events<E>,
}

impl<'a, E: Event> EventReader<'a, E> {
    pub fn iter(&self) -> impl Iterator<Item = &E> {
        self.events.iter()
    }
}

// === 4. 具体事件类型 ===
#[derive(Debug)]
struct DamageEvent {
    source: Entity,
    target: Entity,
    amount: i32,
}

#[derive(Debug)]
struct DeathEvent(Entity);

// === 5. 使用示例 ===
fn combat_system(world: &mut World, resources: &mut Resources) {
    let mut writer = EventWriter {
        events: resources.get_mut::<Events<DamageEvent>>().unwrap(),
    };
    
    for (attacker, target, dmg) in world.query::<(Entity, &Target, &Damage)>().iter() {
        writer.send(DamageEvent { source: attacker, target: target.0, amount: dmg.0 });
    }
}

fn process_damage_system(world: &mut World, resources: &mut Resources) {
    let reader = EventReader {
        events: resources.get::<Events<DamageEvent>>().unwrap(),
    };
    
    for event in reader.iter() {
        if let Ok(mut hp) = world.get::<&mut Health>(event.target) {
            hp.0 -= event.amount;
        }
    }
}

// === 6. 主循环中的缓冲区交换 ===
fn game_loop(world: &mut World, resources: &mut Resources) {
    loop {
        combat_system(world, resources);        // 写入 DamageEvent
        process_damage_system(world, resources); // 读取 DamageEvent
        
        // 帧边界：交换所有事件队列的缓冲区
        resources.get_mut::<Events<DamageEvent>>().unwrap().swap_buffers();
        resources.get_mut::<Events<DeathEvent>>().unwrap().swap_buffers();
    }
}
```

**为什么使用双缓冲？**
- **避免借用冲突**：写入和读取发生在不同的 Vec 上
- **保证确定性**：同一帧内的事件在帧边界统一"发布"，顺序可预测
- **无需 clone**：直接 `swap` 两个 Vec 的指针，O(1) 开销

```mermaid
sequenceDiagram
    participant Combat as 战斗系统
    participant Events as Events<DamageEvent>
    participant Death as 死亡处理系统
    participant Frame as 帧边界
    
    Combat->>Events: send(DamageEvent{...})
    Note over Events: writer_buf: [ev1, ev2]
    Frame->>Events: swap_buffers()
    Note over Events: reader_buf: [ev1, ev2]<br/>writer_buf: []
    Death->>Events: iter() → ev1, ev2
    Note over Events: 处理完毕
    Frame->>Events: swap_buffers()
    Note over Events: 新一轮开始
```

### 14.2.3 父子关系与层级变换

```rust
struct Parent { entity: Entity, local_transform: Transform }
struct Children(Vec<Entity>);

fn update_world_transforms(world: &mut World) {
    // 自顶向下更新世界变换
    // 对于没有 Parent 的根实体，世界变换 = 局部变换
    for (_, local, world_transform) in world.query_mut::<(
        Without<&Parent>, &Transform, &mut WorldTransform
    )>() {
        *world_transform = WorldTransform(local.0);
    }
    
    // 对于有 Parent 的实体，世界变换 = 父世界变换 × 局部变换
    // （简化版本，实际需要递归）
    // ...
}
```

---

## 14.3 性能优化策略

### 14.3.1 使用 PreparedQuery

```rust
// ❌ 每帧重新准备查询
fn system(world: &mut World) {
    for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>() { ... }
}

// ✅ 缓存查询状态
fn system(world: &mut World, query: &mut PreparedQuery<(&mut Position, &Velocity)>) {
    for (pos, vel) in query.query_mut(world) { ... }
}
```

`PreparedQuery` 避免了每次查询时的 type lookup 和 borrow check 准备。

### 14.3.2 使用 query_mut 而非 query

```rust
// 当不需要并发时，使用 query_mut 跳过运行时借用检查
for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>() {
    // 比 world.query::<...>().iter() 快约 20-30%
}
```

### 14.3.3 合理使用 With/Without

```rust
// 用 With 限制查询范围，减少不必要的 ArcheType 遍历
world.query::<(&mut Position,)>()
    .with::<&Enemy>()     // 只遍历包含 Enemy 组件的 ArcheType
    .without::<&Dead>()   // 排除死亡的实体
```

### 14.3.4 批量生成

```rust
// 需要创建大量实体时，用 spawn_batch 而非循环 spawn
let entities: Vec<_> = world.spawn_batch(
    positions.iter().map(|&pos| (Position(pos), Velocity::default(), Health(100)))
).collect();
```

### 14.3.5 空间索引

当查询涉及"找最近的实体"时，不要用 O(n²) 的嵌套查询。使用空间索引结构（如网格、四叉树）：

```rust
struct SpatialIndex {
    grid: HashMap<(i32, i32), Vec<Entity>>,  // 网格坐标 → 实体列表
    cell_size: f32,
}

impl SpatialIndex {
    fn query_nearby(&self, pos: Vec2, radius: f32) -> Vec<Entity> {
        // 只查询相邻网格中的实体，而非整个 World
    }
}
```

### 14.3.6 性能基准

```
场景：100,000 个 (Position, Velocity, Health, Sprite) 实体
CPU：Apple M1

操作                        | 耗时    | 备注
---------------------------|---------|------------------
spawn (循环)               | 15.2ms  | 每次查找原型
spawn_batch                | 7.8ms   | 一次查找+预分配
spawn_column_batch         | 3.1ms   | 列式批量导入
query_mut::<(&Position,)>  | 0.3ms   | 遍历所有实体
query::<(&Position,)>      | 0.5ms   | 含运行时检查
query + With<&Enemy>       | 0.05ms  | 仅匹配少量原型
```

---

## 14.4 调试与测试

### 14.4.1 断言组件存在

```rust
fn debug_assert_components(world: &World, entity: Entity) {
    let entity_ref = world.entity(entity).unwrap();
    println!("实体 {:?} 的组件类型:", entity);
    for type_id in entity_ref.component_types() {
        println!("  - {:?}", type_id);
    }
}
```

### 14.4.2 单元测试 Query

```rust
#[test]
fn test_movement_system() {
    let mut world = World::new();
    let e = world.spawn((Position { x: 0.0, y: 0.0 }, Velocity { dx: 1.0, dy: 0.0 }));
    
    // 运行系统
    for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>() {
        pos.x += vel.dx;
        pos.y += vel.dy;
    }
    
    let pos = world.get::<&Position>(e).unwrap();
    assert_eq!(pos.x, 1.0);
    assert_eq!(pos.y, 0.0);
}
```

### 14.4.3 使用 bundle_satisfies_query 验证

```rust
#[test]
fn test_query_matches() {
    assert!(bundle_satisfies_query::<(Position, Velocity), &Position>());
    assert!(!bundle_satisfies_query::<(Position,), &Velocity>());
}
```

### 14.4.4 检查原型分布

```rust
fn print_archetype_stats(world: &World) {
    println!("=== ArcheType 统计 ===");
    println!("原型数量: {}", world.archetypes().len());
    
    for (i, archetype) in world.archetypes().enumerate() {
        println!("原型 {}: {} 个实体, 类型: [{}]",
            i,
            archetype.len(),
            archetype.component_types()
                .map(|t| format!("{:?}", t))
                .collect::<Vec<_>>()
                .join(", ")
        );
    }
}
```

---

## 14.5 ECS 的局限与注意事项

### 14.5.1 ECS 不是万能药

- **少量实体类型**：如果游戏只有 3-4 种实体，直接 `Vec<Player>` + `Vec<Enemy>` + `Vec<Bullet>` 可能更简单
- **需要频繁的实体间引用**：ECS 的实体间引用通过 Entity 句柄实现，不如对象指针直观
- **复杂的层次结构**：如 UI 树、骨骼动画层级，用树结构比 ECS 的 Parent/Children 组件更自然

### 14.5.2 常见陷阱

1. **在查询中修改 World**：使用 CommandBuffer 或先收集再批量操作
2. **忘记释放借用**：QueryBorrow 在 Drop 时自动释放，但要确保它在正确的时机 Drop
3. **组件膨胀**：不要把所有数据都放进组件，一些数据用资源（Resources）管理更合适
4. **过多的 ArcheType**：每种组件组合产生一个新原型。如果 N 种组件类型，最多 2^N 个原型。实际游戏中一般可控（10-50 个原型）

---
## 14.6 ECS 调试与诊断工具

在实际开发中，调试 ECS 程序比传统 OOP 程序更依赖工具。以下是一些实用的诊断工具函数。

### 14.6.1 ArcheType 分布分析

```rust
/// 打印 ArcheType 分布统计
fn print_archetype_stats(world: &World) {
    println!("=== ArcheType 统计 ===");
    println!("原型数量: {}", world.archetypes().len());
    println!("实体总数: {}", world.query::<Entity>().iter().count());
    
    let total_entities: u32 = world.archetypes()
        .map(|a| a.len())
        .sum();
    println!("ArcheType 实体总数: {}", total_entities);
    println!();

    for (i, archetype) in world.archetypes().enumerate() {
        if archetype.len() == 0 && i > 0 {
            println!("原型 {}: ⚠️ 空原型（浪费内存，可考虑清理）", i);
            continue;
        }
        let pct = if total_entities > 0 {
            archetype.len() as f32 / total_entities as f32 * 100.0
        } else { 0.0 };
        
        println!("原型 {}: {} 个实体 ({:.1}%)", i, archetype.len(), pct);
        println!("  组件: [{}]", archetype.component_types()
            .map(|t| format!("{:?}", t))
            .collect::<Vec<_>>()
            .join(", "));
    }
}
```

### 14.6.2 Query 冲突调试

```rust
/// 检测两个查询是否会访问同一个 ArcheType
fn queries_conflict<Q1: Query, Q2: Query>(world: &World) -> bool {
    for archetype in world.archetypes() {
        let access1 = Q1::Fetch::access(archetype);
        let access2 = Q2::Fetch::access(archetype);
        
        if access1.is_some() && access2.is_some() {
            // 两个查询都匹配此原型，检查访问冲突
            // 如果任一为 Write 且另一不为 Iterate，则有潜在冲突
            println!("⚠️  原型匹配冲突: 组件 [{}]",
                archetype.component_types()
                    .map(|t| format!("{:?}", t))
                    .collect::<Vec<_>>()
                    .join(", "));
            return true;
        }
    }
    false
}
```

### 14.6.3 实体引用有效性验证

```rust
/// 检查组件内的 Entity 引用是否指向存活实体
fn validate_entity_references(world: &World) -> usize {
    let mut dangling = 0;
    for (entity, target) in world.query::<(Entity, &Target)>().iter() {
        if !world.contains(target.0) {
            println!("⚠️  实体 {:?} 的 Target {:?} 是悬垂引用！", entity, target.0);
            dangling += 1;
        }
    }
    if dangling > 0 {
        println!("发现 {} 个悬垂实体引用", dangling);
    }
    dangling
}
```

### 14.6.4 系统性能计时器

```rust
use std::time::Instant;

/// 基于 RAII 的系统性能计时器
struct SystemTimer {
    name: &'static str,
    start: Instant,
}

impl SystemTimer {
    fn new(name: &'static str) -> Self {
        Self { name, start: Instant::now() }
    }
}

impl Drop for SystemTimer {
    fn drop(&mut self) {
        let elapsed = self.start.elapsed();
        if elapsed.as_millis() > 5 {
            println!("⚠️  {} 耗时 {:?} (>5ms，可能成为瓶颈)", self.name, elapsed);
        }
    }
}

// 使用示例：
fn movement_system(world: &mut World, dt: f32) {
    let _timer = SystemTimer::new("movement_system");
    for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>() {
        pos.x += vel.dx * dt;
        pos.y += vel.dy * dt;
    }
    // timer 在函数退出时自动 drop，打印超时警告
}
```

---
## 14.7 从 hecs 迁移到自定义 ECS 的指南

学完本课程后，你可能会想用自己实现的 ECS 框架替代 hecs。以下是迁移指南：

### API 映射表

| hecs API | 你的 ECS | 注意事项 |
|----------|---------|---------|
| `World::new()` | `World::new()` | 接口相同 |
| `world.spawn(bundle)` | `world.spawn(components)` | 确保 Bundle 排序一致 |
| `world.query::<Q>()` | `world.query::<Q>()` | Query trait 兼容 |
| `world.query_mut::<Q>()` | `world.query_mut::<Q>()` | 可能需要调整借用检查 |
| `world.insert(entity, comp)` | `world.insert(entity, comp)` | 原型迁移逻辑要正确 |
| `world.despawn(entity)` | `world.despawn(entity)` | swap-remove 行为一致 |
| `CommandBuffer` | 自定义实现 | 至少支持 spawn/despawn/insert |

### 迁移步骤

1. **创建适配层**：先用你的 ECS 包装 hecs API，验证接口兼容性
2. **逐步替换**：一个系统一个系统地切换，每次切换后运行测试
3. **性能对比**：在每个阶段做基准测试，确保性能不低于 hecs
4. **处理边界情况**：空实体、ZST 组件、并发查询等特殊场景

### 迁移检查清单

- [ ] 实体创建/销毁的正确性（代际检查）
- [ ] 组件插入/删除后的原型迁移
- [ ] 查询结果的正确性（包括 Option、With、Without）
- [ ] 借用冲突的正确检测
- [ ] CommandBuffer 的执行顺序
- [ ] 序列化/反序列化的往返一致性
- [ ] 性能不低于 hecs 的 80%

---

## 14.8 课程总结

```mermaid
graph TD
    A[阅读 hecs 源码] --> B[理解 ArcheType 和 Query]
    B --> C[实现最小化 ECS]
    C --> D[用 hecs 写简单游戏]
    D --> E[添加高级特性<br/>CommandBuffer, 批量操作]
    E --> F[性能优化<br/>PreparedQuery, 空间索引]
    F --> G[构建自己的 ECS 框架]
    
    style A fill:#e3f2fd
    style G fill:#c8e6c9
```

---

## 课程总结

恭喜你完成了全部 14 节课程！回顾我们走过的路：

1. **理论基础**：ECS 三要素、ArcheType 原理、SoA 内存布局
2. **核心架构**：World、Entity、Archetype、Component、Bundle、Query
3. **高级特性**：借用检查、CommandBuffer、批量操作、序列化、宏系统
4. **实战应用**：从零构建 ECS、游戏架构设计、完整案例、性能优化

你现在应该能够：
- ✅ 深入理解 ECS 架构的设计哲学和性能优势
- ✅ 阅读和理解 hecs 的全部源码
- ✅ 使用 hecs 开发复杂的游戏项目
- ✅ 从零设计并实现自己的 ECS 框架
- ✅ 在项目中正确权衡 ECS 与其他架构的选择

> **ECS 不是银弹，但它是一个极其强大的工具。掌握它，你就拥有了应对复杂游戏逻辑的终极武器。**

### 14.8.1 后续学习路径推荐

学完本课程后，推荐以下进阶方向：

| 方向 | 推荐资源 | 说明 |
|------|---------|------|
| **Bevy ECS** | [bevyengine.org](https://bevyengine.org) | 学习更完整的 ECS 框架——Bevy 的 ECS 内置了调度器、变更追踪、事件系统 |
| **flecs** | [github.com/SanderMertens/flecs](https://github.com/SanderMertens/flecs) | C 语言最快的 ECS 之一，学习 sparse set 存储策略和 C API 设计 |
| **Data-Oriented Design** | Richard Fabian 的《Data-Oriented Design》 | 免费在线书籍，深入 DOD 理论和实践 |
| **ECS 后端** | [ajmmertens.medium.com](https://ajmmertens.medium.com) | flecs 作者的博客，有大量 ECS 设计决策分析 |
| **Rust 并发** | Mara Bos 的《Rust Atomics and Locks》 | 深入理解课程中使用的原子操作和内存排序 |

---

## 课后大作业

设计并实现一个完整的游戏（推荐 Rust + hecs 或自实现的 ECS 框架）：

**选题建议：**
1. **太空射击**：玩家控制飞船，消灭一波波敌人。重点：大量同质实体（子弹）的批量处理
2. **塔防游戏**：放置防御塔，阻止敌人到达终点。重点：空间查询和寻路
3. **Roguelike 地牢**：回合制探索，有战斗、道具、升级。重点：状态管理和事件系统

**技术要求：**
- 使用 hecs（或自己实现的 ECS 框架）
- 至少 5 种不同的组件类型
- 至少 3 个独立的系统
- 使用 CommandBuffer 处理延迟操作
- 使用 PreparedQuery 优化频繁执行的查询

**评分标准：**

| 评分项 | 权重 | 满分要求 |
|--------|------|---------|
| 组件设计 | 15% | 粒度合理，无上帝组件，使用标签组件 |
| 系统架构 | 20% | 管线清晰，系统间低耦合，正确处理依赖 |
| ECS 特性使用 | 25% | 正确使用 Query、CommandBuffer、PreparedQuery |
| 性能优化 | 20% | 使用空间索引，批量操作，避免 O(n²) 查询 |
| 代码质量 | 10% | 注释清晰，结构合理，有测试 |
| 创新性 | 10% | 独特的玩法设计或技术实现 |

**提交内容：**
- 完整的可运行代码（GitHub 仓库链接）
- 组件和系统的设计文档（1-2 页）
- 性能分析报告（原型分布、帧率、瓶颈分析）

---

---

*感谢学习！如有问题，欢迎查阅 hecs 官方文档或在 GitHub 上提问。*
