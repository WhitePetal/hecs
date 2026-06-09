# 第13节：ECS 游戏开发实战（上）——架构设计与系统规划

**本节你将学到：**
- ECS 游戏项目的推荐分层架构
- 组件设计的粒度原则和标签组件模式
- 系统的依赖规划和管线设计
- 资源管理器（Resources）的实现
- 空间哈希碰撞检测的完整实现
- 实体工厂模式

---

## 13.1 ECS 游戏项目架构

使用 hecs 开发游戏时，推荐采用以下分层架构：

```mermaid
graph TB
    subgraph "游戏层 Game Layer"
        GM[游戏主循环 Game Loop]
        SC[场景管理 Scene Manager]
    end
    
    subgraph "系统层 Systems"
        S1[输入系统 InputSys]
        S2[物理系统 PhysicsSys]
        S3[AI 系统 AISys]
        S4[战斗系统 CombatSys]
        S5[动画系统 AnimSys]
        S6[渲染系统 RenderSys]
        S7[音频系统 AudioSys]
    end
    
    subgraph "数据层 Data"
        W[hecs World]
        R[资源管理器 Resources]
    end
    
    GM --> S1
    GM --> S2
    GM --> S3
    S2 --> S4
    S4 --> S5
    S5 --> S6
    S7 --> S6
    
    S1 --> W
    S2 --> W
    S3 --> W
    S4 --> W
    S5 --> W
    S6 --> W
    S7 --> W
    
    style W fill:#c8e6c9
    style R fill:#fff3e0
```

核心原则：
- **World + Resources 是数据层**，所有系统通过它们交换数据
- **系统之间不应直接通信**，通过组件变化传递信息
- **渲染/音频是终端消费者**，放在管线末端

---

## 13.2 组件设计原则

### 13.2.1 组件粒度

组件应该**尽可能小、尽可能单一职责**：

```rust
// ❌ 不好的设计：组件太大
struct UnitState {
    position: Vec2,
    velocity: Vec2,
    health: i32,
    max_health: i32,
    damage: i32,
    armor: i32,
    team: Team,
    alive: bool,
    // ... 太多字段
}

// ✅ 好的设计：每个概念一个组件
struct Position(Vec2);
struct Velocity(Vec2);
struct Health { current: i32, max: i32 }
struct Damage(i32);
struct Armor(i32);
struct Team(TeamKind);
struct Alive;
```

这样做的好处：
- 系统只访问需要的组件，缓存更高效
- 组合灵活：要做一个"没有位置的伤害源"？不加 Position 就行
- 并行友好：系统之间的数据依赖更清晰

### 13.2.2 标签组件（Tag Component）

零大小的组件用于标记状态：

```rust
// 标签组件——不包含数据，只用于分类/标记
struct Player;           // 标记玩家实体
struct Enemy;            // 标记敌人实体
struct Dead;             // 标记已死亡实体
struct OnGround;         // 标记在地面上的实体
struct Invincible;       // 标记无敌状态
struct Selected;         // 标记被选中的实体
```

标签组件配合 `With`/`Without` 过滤器使用：

```rust
// 只处理存活的敌人
for (pos, hp) in world.query::<(&Position, &Health)>()
    .with::<&Enemy>()
    .without::<&Dead>()
{
    // ...
}
```

### 13.2.3 组件设计清单

对于一个典型的 2D 动作游戏，推荐的组件：

```rust
// === 变换 ===
struct Position { x: f32, y: f32 }
struct Rotation { angle: f32 }
struct Scale { x: f32, y: f32 }
struct Velocity { dx: f32, dy: f32 }
struct AngularVelocity(f32);

// === 战斗 ===
struct Health { current: i32, max: i32 }
struct Damage(i32);
struct Armor(i32);
struct AttackCooldown { timer: f32, interval: f32 }
struct DamageFlash { timer: f32, duration: f32 }

// === 渲染 ===
struct Sprite { texture_id: u32, layer: i32 }
struct Animation { 
    frames: &'static [u32],   // 'static 引用（资源ID）
    current_frame: usize,
    timer: f32,
    fps: f32,
}
struct ParticleEmitter { /* ... */ }

// === 物理/碰撞 ===
struct Collider { width: f32, height: f32 }
struct RigidBody { mass: f32, restitution: f32 }
struct Gravity(f32);

// === AI ===
struct AIBehavior(BehaviorKind);
struct PatrolPath { waypoints: Vec<Vec2>, current: usize }
struct AggroRange(f32);
struct Target(Entity);

// === 标签 ===
struct Player;
struct Enemy;
struct Projectile;
struct Pickup;
struct Dead;
```

---

## 13.3 系统规划

### 13.3.1 系统依赖图

```mermaid
graph TD
    INPUT[输入系统<br/>读取键盘/鼠标]
    PLAYER[玩家控制系统<br/>根据输入更新玩家状态]
    AI[AI 系统<br/>敌人行为决策]
    PHYSICS[物理系统<br/>速度→位置积分]
    COLLISION[碰撞检测系统<br/>检测重叠]
    COMBAT[战斗系统<br/>伤害计算]
    DEATH[死亡处理系统<br/>标记Dead, 掉落战利品]
    ANIM[动画系统<br/>更新动画帧]
    PARTICLE[粒子系统<br/>更新粒子]
    RENDER[渲染系统<br/>绘制精灵]
    
    INPUT --> PLAYER
    PLAYER --> PHYSICS
    AI --> PHYSICS
    PHYSICS --> COLLISION
    COLLISION --> COMBAT
    COMBAT --> DEATH
    DEATH --> ANIM
    ANIM --> RENDER
    PARTICLE --> RENDER
    
    style INPUT fill:#e3f2fd
    style RENDER fill:#fce4ec
```

### 13.3.2 系统实现模板

每个系统遵循统一的模式：

```rust
/// 系统的标准签名
fn system_name(
    world: &mut World,          // ECS 世界
    resources: &mut Resources,  // 全局资源
    dt: f32,                    // 帧间隔
    cmd: &mut CommandBuffer,    // 延迟命令
) {
    // 1. 查询相关实体
    // 2. 处理逻辑
    // 3. 写回结果（或通过 CommandBuffer）
}

// === 具体示例：移动系统 ===
fn movement_system(world: &mut World, _resources: &mut Resources, dt: f32, _cmd: &mut CommandBuffer) {
    for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>() {
        pos.x += vel.dx * dt;
        pos.y += vel.dy * dt;
    }
}

// === 具体示例：AI 系统 ===
fn ai_system(world: &mut World, _resources: &mut Resources, _dt: f32, _cmd: &mut CommandBuffer) {
    // 1. 获取玩家位置
    let player_pos = world.query::<(&Player, &Position)>()
        .iter()
        .next()
        .map(|(_, pos)| *pos);
    
    let Some(player_pos) = player_pos else { return };
    
    // 2. 让所有在警戒范围内的敌人锁定玩家
    for (_, enemy_pos, ai, target) in world.query_mut::<(
        &Enemy, &Position, &AggroRange, &mut Target
    )>() {
        let dist = (enemy_pos.x - player_pos.x).hypot(enemy_pos.y - player_pos.y);
        if dist < ai.0 {
            // 锁定玩家
            target.0 = /* 玩家实体 */;
        }
    }
}
```

### 13.3.3 游戏主循环

```rust
fn game_loop() {
    let mut world = World::new();
    let mut resources = Resources::new();
    let mut cmd = CommandBuffer::new();
    
    // 创建一些预缓存的查询
    let mut motion_query = PreparedQuery::<(Entity, &mut Position, &Velocity)>::default();
    let mut render_query = PreparedQuery::<(&Position, &Sprite)>::default();
    
    let mut last_time = instant::now();
    
    loop {
        let now = instant::now();
        let dt = (now - last_time).as_secs_f32();
        last_time = now;
        
        // === 固定顺序执行系统 ===
        
        // 1. 输入
        input_system(&mut world, &mut resources, dt, &mut cmd);
        
        // 2. 游戏逻辑
        ai_system(&mut world, &mut resources, dt, &mut cmd);
        combat_system(&mut world, &mut resources, dt, &mut cmd);
        death_system(&mut world, &mut resources, dt, &mut cmd);
        
        // 3. 物理
        movement_system(&mut world, &mut resources, dt, &mut cmd);
        collision_system(&mut world, &mut resources, dt, &mut cmd);
        
        // 4. 提交延迟命令
        cmd.run_on(&mut world);
        
        // 5. 视觉效果
        animation_system(&mut world, &mut resources, dt, &mut cmd);
        particle_system(&mut world, &mut resources, dt, &mut cmd);
        
        // 6. 渲染
        render_system(&world, &resources, dt);
        
        // 7. 音频
        audio_system(&world, &resources, dt);
        
        // 再次提交（视觉效果可能也产生了命令）
        cmd.run_on(&mut world);
    }
}
```

---

## 13.4 碰撞检测实现

```rust
fn collision_system(
    world: &mut World, 
    _resources: &mut Resources, 
    _dt: f32, 
    cmd: &mut CommandBuffer,
) {
    // 使用 With/Without 分离不同类型的碰撞对
    
    // 子弹 vs 敌人
    // ⚠️ 注意：嵌套查询是 O(n²) 的！
    // 当实体超过 100 个时，应该使用空间索引（见下文 13.4.1）
    let projectiles: Vec<_> = world.query::<(Entity, &Position, &Collider, &Damage)>()
        .with::<&Projectile>()
        .iter()
        .map(|(e, p, c, d)| (e, *p, *c, d.0))
        .collect();
    
    for (proj_entity, proj_pos, proj_col, damage) in &projectiles {
        for (enemy_entity, enemy_pos, enemy_col, mut hp) in 
            world.query::<(Entity, &Position, &Collider, &mut Health)>()
                .with::<&Enemy>()
                .iter() 
        {
            if rect_overlap(proj_pos, proj_col, enemy_pos, enemy_col) {
                hp.current -= damage;
                cmd.despawn(*proj_entity);
                break;
            }
        }
    }
}
```

### 13.4.1 优化：空间哈希网格碰撞检测

O(n²) 的嵌套查询在实体数量超过 100 时就会成为帧率瓶颈。使用**空间哈希网格**可以将碰撞检测复杂度降到接近 O(n)：

```rust
use std::collections::HashMap;

/// 空间哈希网格——将世界划分为固定大小的格子
struct SpatialGrid {
    cell_size: f32,
    cells: HashMap<(i32, i32), Vec<Entity>>,
}

impl SpatialGrid {
    fn new(cell_size: f32) -> Self {
        Self { cell_size, cells: HashMap::new() }
    }

    /// 每帧重建网格（清除旧数据并重新插入）
    fn rebuild(&mut self, world: &World) {
        self.cells.clear();
        for (entity, pos) in world.query::<(Entity, &Position)>()
            .with::<&Collider>()
            .iter()
        {
            let cell = ((pos.x / self.cell_size).floor() as i32,
                        (pos.y / self.cell_size).floor() as i32);
            self.cells.entry(cell).or_default().push(entity);
        }
    }

    /// 查询指定位置附近的实体（检查相邻 9 个格子）
    fn query_nearby(&self, x: f32, y: f32) -> Vec<Entity> {
        let cx = (x / self.cell_size).floor() as i32;
        let cy = (y / self.cell_size).floor() as i32;
        let mut result = Vec::new();
        for dx in -1..=1 {
            for dy in -1..=1 {
                if let Some(entities) = self.cells.get(&(cx + dx, cy + dy)) {
                    result.extend(entities);
                }
            }
        }
        result
    }
}

// 使用空间索引的碰撞检测：
fn collision_system_optimized(world: &mut World, grid: &mut SpatialGrid, cmd: &mut CommandBuffer) {
    grid.rebuild(world);  // 每帧重建一次
    
    // 对每个子弹，只检查附近格子的实体
    let projectiles: Vec<_> = world.query::<(Entity, &Position, &Damage)>()
        .with::<&Projectile>()
        .iter()
        .map(|(e, p, d)| (e, *p, d.0))
        .collect();
    
    for (proj_entity, proj_pos, damage) in &projectiles {
        for &nearby_entity in &grid.query_nearby(proj_pos.x, proj_pos.y) {
            if let Ok(mut hp) = world.get::<&mut Health>(nearby_entity) {
                hp.current -= damage;
                cmd.despawn(*proj_entity);
                break;
            }
        }
    }
}
```

> **性能对比**：1000 个子弹 + 500 个敌人，O(n²) 需要 500,000 次距离计算，空间哈希约 9,000 次——**快 50 倍以上**！

---

## 13.5 实体工厂模式

```rust
/// 实体工厂——封装常见的实体创建模式
struct EntityFactory;

impl EntityFactory {
    /// 创建玩家
    fn spawn_player(world: &mut World, pos: Vec2) -> Entity {
        world.spawn((
            Player,
            Position { x: pos.x, y: pos.y },
            Velocity { dx: 0.0, dy: 0.0 },
            Health { current: 100, max: 100 },
            Collider { width: 16.0, height: 16.0 },
            Sprite { texture_id: TEX_PLAYER, layer: 10 },
            Gravity(980.0),
        ))
    }
    
    /// 创建敌人
    fn spawn_enemy(world: &mut World, pos: Vec2, kind: EnemyKind) -> Entity {
        let mut builder = EntityBuilder::new();
        builder
            .add(Enemy)
            .add(Position { x: pos.x, y: pos.y })
            .add(Velocity { dx: 0.0, dy: 0.0 })
            .add(Collider { width: 16.0, height: 16.0 })
            .add(Gravity(980.0));
        
        match kind {
            EnemyKind::Grunt => {
                builder
                    .add(Health { current: 50, max: 50 })
                    .add(Damage(10))
                    .add(Sprite { texture_id: TEX_GRUNT, layer: 5 })
                    .add(AIBehavior(BehaviorKind::Patrol));
            }
            EnemyKind::Tank => {
                builder
                    .add(Health { current: 200, max: 200 })
                    .add(Damage(25))
                    .add(Armor(10))
                    .add(Sprite { texture_id: TEX_TANK, layer: 5 })
                    .add(AIBehavior(BehaviorKind::Aggressive));
            }
        }
        
        world.spawn(builder.build())
    }
    
    /// 创建子弹
    fn spawn_projectile(world: &mut World, pos: Vec2, dir: Vec2, speed: f32, damage: i32) -> Entity {
        world.spawn((
            Projectile,
            Position { x: pos.x, y: pos.y },
            Velocity { dx: dir.x * speed, dy: dir.y * speed },
            Damage(damage),
            Collider { width: 4.0, height: 4.0 },
            Sprite { texture_id: TEX_PROJECTILE, layer: 8 },
        ))
    }
}
```

---

## 13.6 资源管理器（Resources）

在 hecs 中，不是所有数据都适合作为组件。全局配置、事件队列、资源缓存等应该放在 World 之外的管理器中：

```rust
use std::any::{Any, TypeId};
use std::collections::HashMap;

/// 全局资源管理器——存储 World 之外的单例/共享数据
pub struct Resources {
    data: HashMap<TypeId, Box<dyn Any>>,
}

impl Resources {
    pub fn new() -> Self {
        Self { data: HashMap::new() }
    }

    /// 插入资源（如果已存在则替换）
    pub fn insert<T: 'static>(&mut self, resource: T) {
        self.data.insert(TypeId::of::<T>(), Box::new(resource));
    }

    /// 获取不可变引用
    pub fn get<T: 'static>(&self) -> Option<&T> {
        self.data
            .get(&TypeId::of::<T>())
            .and_then(|boxed| boxed.downcast_ref::<T>())
    }

    /// 获取可变引用
    pub fn get_mut<T: 'static>(&mut self) -> Option<&mut T> {
        self.data
            .get_mut(&TypeId::of::<T>())
            .and_then(|boxed| boxed.downcast_mut::<T>())
    }

    /// 移除资源并返回
    pub fn remove<T: 'static>(&mut self) -> Option<T> {
        self.data
            .remove(&TypeId::of::<T>())
            .and_then(|boxed| boxed.downcast().ok())
            .map(|boxed| *boxed)
    }
}

// === 使用示例 ===
struct GameConfig {
    gravity: f32,
    max_entities: usize,
}

struct EventQueue(Vec<GameEvent>);
struct DeltaTime(f32);

// 系统签名更新为包含 Resources
fn physics_system(world: &mut World, resources: &Resources) {
    let config = resources.get::<GameConfig>().unwrap();
    let dt = resources.get::<DeltaTime>().unwrap();
    
    for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>() {
        pos.x += vel.dx * dt.0;
        pos.y += vel.dy * dt.0 + 0.5 * config.gravity * dt.0 * dt.0;
    }
}
```

---

- ECS 游戏项目采用**三层架构**：数据层（World + Resources）、系统层、游戏层
- 组件应**尽可能小且单一职责**，避免"上帝组件"
- **标签组件**（零大小类型）用于分类和标记状态
- 系统之间通过**组件变化**进行隐式通信
- 游戏主循环体现**系统管线**：输入→逻辑→物理→提交命令→渲染→音频
- **实体工厂**模式封装创建逻辑，保持代码整洁

---

## 13.7 变更追踪（Change Detection）

实际游戏开发中常见需求："位置变了才更新渲染"、"生命值变了才刷新血条"、"组件新添加时才初始化"。这就是**变更追踪**。

### 基本方案：组件列版本号

```rust
use std::sync::atomic::{AtomicU64, Ordering};

/// 每个组件列维护一个版本号，&mut 访问时递增
pub struct ChangeTracker {
    generation: AtomicU64,
}

impl ChangeTracker {
    pub fn new() -> Self {
        Self { generation: AtomicU64::new(1) }  // 从1开始，区分"从未访问"
    }
    pub fn mark_changed(&self) {
        self.generation.fetch_add(1, Ordering::Release);
    }
    pub fn generation(&self) -> u64 {
        self.generation.load(Ordering::Acquire)
    }
}
```

### Changed\<T\> 查询过滤器

```rust
use std::marker::PhantomData;

pub struct ChangedFilter<T> {
    _marker: PhantomData<T>,
    last_seen: u64,
}

impl<T: Component> ChangedFilter<T> {
    pub fn is_changed(&self, current_gen: u64) -> bool {
        current_gen != self.last_seen
    }
    pub fn refresh(&mut self, current_gen: u64) {
        self.last_seen = current_gen;
    }
}
```

### Added\<T\> 检测新添加

```rust
use std::collections::HashSet;

pub struct AddedTracker<T> {
    prev: HashSet<Entity>,
    _m: PhantomData<T>,
}
impl<T: Component> AddedTracker<T> {
    pub fn snapshot(&mut self, world: &World) {
        self.prev.clear();
        for e in world.query::<Entity>().with::<&T>().iter() {
            self.prev.insert(e);
        }
    }
    pub fn is_added(&self, e: Entity) -> bool {
        !self.prev.contains(&e)
    }
}
```

> **黄金法则**：先不加变更追踪。只有 profiler 证明重复计算是瓶颈时，才引入。

---

## 练习

1. **Roguelike 游戏设计**：为以下游戏设计完整的组件和系统清单：
   - 一个 Roguelike 地牢探索游戏（回合制，有玩家、怪物、物品、陷阱）
   - 列出至少 8 种组件类型和 6 个系统
   - 画出系统管线图

2. **系统管线图**：画出你设计的游戏的系统管线图，标注每个系统访问的组件。使用 Mermaid 图表表示系统间的依赖关系。

3. **实现实体工厂**：为你的游戏实现实体工厂的至少 3 个 spawn 方法（玩家、怪物、道具），每个方法应该接受相关参数并返回 Entity 句柄。

4. **空间索引优化**：实现空间哈希碰撞检测，并与 O(n²) 嵌套查询进行性能对比。在 100、500、1000 个实体下分别测量。

5. **资源管理器**：为你的游戏实现 Resources 管理器，至少包含 GameConfig、EventQueue 和 DeltaTime 三种资源。写测试验证资源的插入、获取和移除。

---

下一节：[第14节：ECS 游戏开发实战（下）](./14-game-dev-practice-2.md)
