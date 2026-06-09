# 第15节：系统调度器——构建可扩展的 ECS 运行时

**本节你将学到：**
- System trait 的设计与实现
- 系统依赖图的自动构建与拓扑排序
- 阶段（Stage）调度的设计理念
- 无数据依赖系统的并行执行
- 一个可工作的调度器完整实现

---

## 15.1 为什么需要调度器？

回顾 §13 中的游戏主循环——它是**硬编码**的：

```rust
// ❌ 硬编码主循环——不可扩展
loop {
    input_system(&mut world);
    ai_system(&mut world);
    physics_system(&mut world);
    render_system(&world);
}
```

问题：
1. **添加/删除系统需要修改主循环**
2. **系统依赖关系隐藏在注释中**（哪个系统必须等哪个完成？）
3. **无法利用并行化**（AI 和物理系统操作不同组件，可以并行执行）
4. **无法按阶段组织**（启动初始化 vs 每帧更新 vs 渲染后处理）

**调度器（Scheduler）** 将系统注册、依赖分析、执行顺序管理从主循环中分离出来。

---

## 15.2 System trait 设计

```rust
use std::any::TypeId;

/// 定义一个系统——操作 World 的逻辑单元
pub trait System {
    /// 系统名称（调试用）
    fn name(&self) -> &'static str;

    /// 该系统读取的组件类型
    fn reads(&self) -> Vec<TypeId>;

    /// 该系统写入的组件类型
    fn writes(&self) -> Vec<TypeId>;

    /// 执行系统逻辑
    fn run(&mut self, world: &mut World, resources: &mut Resources);
}

// === 具体系统示例 ===
struct MovementSystem;

impl System for MovementSystem {
    fn name(&self) -> &'static str { "movement" }
    
    fn reads(&self) -> Vec<TypeId> {
        vec![TypeId::of::<Velocity>()]
    }
    
    fn writes(&self) -> Vec<TypeId> {
        vec![TypeId::of::<Position>()]
    }
    
    fn run(&mut self, world: &mut World, _: &mut Resources) {
        for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>() {
            pos.x += vel.dx;
            pos.y += vel.dy;
        }
    }
}

struct RenderSystem;

impl System for RenderSystem {
    fn name(&self) -> &'static str { "render" }
    
    fn reads(&self) -> Vec<TypeId> {
        vec![TypeId::of::<Position>(), TypeId::of::<Sprite>()]
    }
    
    fn writes(&self) -> Vec<TypeId> { vec![] }
    
    fn run(&mut self, world: &mut World, _: &mut Resources) {
        for (pos, sprite) in world.query::<(&Position, &Sprite)>().iter() {
            draw_sprite(sprite, pos);
        }
    }
}
```

**依赖关系的推导规则**：
- 如果系统 A 写入 T，系统 B 读取或写入 T → B 依赖 A（B 必须在 A 之后执行）
- 如果两个系统没有共享的读写组件 → 它们可以并行执行

---

## 15.3 依赖图构建

```rust
use std::collections::{HashMap, HashSet};

/// 为系统列表构建依赖图
pub fn build_dependency_graph(systems: &[Box<dyn System>]) -> Vec<Vec<usize>> {
    let n = systems.len();
    let mut graph: Vec<Vec<usize>> = vec![vec![]; n];  // 邻接表
    
    // 对每对系统 (i, j)，检查 j 是否依赖 i
    for i in 0..n {
        for j in 0..n {
            if i == j { continue; }
            
            // j 依赖 i 的条件：i 写入且 j 读取；i 写入且 j 写入；i 读取且 j 写入
            let i_writes: HashSet<_> = systems[i].writes().into_iter().collect();
            let j_reads: HashSet<_> = systems[j].reads().into_iter().collect();
            let j_writes: HashSet<_> = systems[j].writes().into_iter().collect();
            
            let j_depends_on_i = 
                i_writes.intersection(&j_reads).next().is_some() ||  // i 写 → j 读
                i_writes.intersection(&j_writes).next().is_some() ||  // i 写 → j 写
                systems[i].reads().iter().any(|t| j_writes.contains(t));  // i 读 → j 写
            
            if j_depends_on_i {
                graph[j].push(i);  // j 依赖 i（j 必须在 i 之后执行）
            }
        }
    }
    
    graph
}
```

---

## 15.4 拓扑排序（Kahn 算法）

```rust
/// Kahn 算法——按拓扑顺序排列系统
pub fn topological_sort(graph: &[Vec<usize>]) -> Vec<Vec<usize>> {
    let n = graph.len();
    
    // 计算每个节点的入度（入边数量）
    let mut in_degree: Vec<usize> = vec![0; n];
    for edges in graph {
        for &dep in edges {
            in_degree[dep] += 1;
        }
    }
    
    // 收集入度为 0 的节点
    let mut queue: Vec<usize> = (0..n).filter(|&i| in_degree[i] == 0).collect();
    let mut result: Vec<Vec<usize>> = Vec::new();
    let mut visited = 0;
    
    while !queue.is_empty() {
        // 当前层级的所有节点（可并行执行）
        result.push(queue.clone());
        
        let mut next_queue = Vec::new();
        for &node in &queue {
            visited += 1;
            // 减少所有后继节点的入度
            for &successor in &graph[node] {
                in_degree[successor] -= 1;
                if in_degree[successor] == 0 {
                    next_queue.push(successor);
                }
            }
        }
        queue = next_queue;
    }
    
    if visited != n {
        panic!("循环依赖检测到！依赖图包含环。");
    }
    
    result
}
```

---

## 15.5 阶段（Stage）调度

阶段是系统的逻辑分组，每个阶段内部是一个独立的依赖图：

```mermaid
graph TB
    subgraph "Startup 阶段"
        S1[资源初始化]
        S2[实体预生成]
    end
    
    subgraph "PreUpdate 阶段"
        S3[输入采集]
    end
    
    subgraph "Update 阶段"
        S4[AI系统]
        S5[物理系统]
        S6[战斗系统]
    end
    
    subgraph "PostUpdate 阶段"
        S7[动画更新]
        S8[粒子更新]
    end
    
    subgraph "Render 阶段"
        S9[渲染系统]
        S10[UI系统]
    end
    
    S2 --> S3
    S3 --> S4
    S3 --> S5
    S4 --> S6
    S5 --> S6
    S6 --> S7
    S7 --> S9
    S8 --> S9
    S9 --> S10
```

```rust
/// 执行阶段——系统组 + 依赖图
pub struct Stage {
    name: &'static str,
    systems: Vec<Box<dyn System>>,
    execution_order: Vec<Vec<usize>>,  // 拓扑排序结果（内层 Vec 可并行）
}

impl Stage {
    pub fn new(name: &'static str, systems: Vec<Box<dyn System>>) -> Self {
        let graph = build_dependency_graph(&systems);
        let execution_order = topological_sort(&graph);
        Self { name, systems, execution_order }
    }

    pub fn execute(&mut self, world: &mut World, resources: &mut Resources) {
        for parallel_group in &self.execution_order {
            // 同一组内的系统可以并行执行（无数据依赖）
            for &system_idx in parallel_group {
                self.systems[system_idx].run(world, resources);
            }
        }
    }
}
```

---

## 15.6 并行调度基础

利用 `rayon` 在同一组内并行执行无依赖的系统：

```rust
use rayon::prelude::*;

impl Stage {
    /// 带并行调度的阶段执行
    pub fn execute_parallel(&mut self, world: &mut World, resources: &mut Resources) {
        // 注意：并行运行需要 World 支持并发访问（通过 query() + AtomicBorrow）
        // 如果使用 query_mut()，则只能串行执行
        for parallel_group in &self.execution_order {
            parallel_group.par_iter().for_each(|&system_idx| {
                // ⚠️ 实际使用需要线程安全的 World 访问
                // self.systems[system_idx].run(world, resources);
            });
        }
    }
}
```

> ⚠️ **并行注意事项**：要让系统真正做到并行执行，需要：
> 1. 每个线程拥有独立的 World 视图（如 `unsafe` 共享裸指针 + AtomicBorrow 防护）
> 2. 或者使用 `hecs` 的 `query()` + `iter_batched()` + `rayon` 模式（仅数据并行）

---

## 15.7 完整调度器

```rust
/// ECS 调度器——管理阶段和系统执行
pub struct Scheduler {
    stages: Vec<Stage>,
    /// 不在任何阶段中的独立系统（每帧执行）
    loose_systems: Vec<Box<dyn System>>,
}

impl Scheduler {
    pub fn new() -> Self {
        Self { stages: Vec::new(), loose_systems: Vec::new() }
    }

    /// 添加一个执行阶段
    pub fn add_stage(&mut self, stage: Stage) {
        self.stages.push(stage);
    }

    /// 添加一个松散系统（不属于任何阶段）
    pub fn add_system(&mut self, system: Box<dyn System>) {
        self.loose_systems.push(system);
    }

    /// 执行所有阶段和系统
    pub fn run(&mut self, world: &mut World, resources: &mut Resources) {
        // 先执行松散系统
        for system in &mut self.loose_systems {
            system.run(world, resources);
        }
        
        // 按阶段依次执行
        for stage in &mut self.stages {
            stage.execute(world, resources);
        }
    }
}

// === 使用示例 ===
fn setup_game_scheduler() -> Scheduler {
    let mut scheduler = Scheduler::new();
    
    // 启动阶段（只执行一次）
    scheduler.add_stage(Stage::new("startup", vec![
        Box::new(SpawnSystems),
    ]));
    
    // 更新阶段（每帧执行）
    scheduler.add_stage(Stage::new("update", vec![
        Box::new(InputSystem),
        Box::new(MovementSystem),
        Box::new(CollisionSystem),
        Box::new(CombatSystem),
    ]));
    
    // 渲染阶段
    scheduler.add_stage(Stage::new("render", vec![
        Box::new(AnimationSystem),
        Box::new(RenderSystem),
    ]));
    
    scheduler
}

// 简化的主循环
fn main_loop(world: &mut World, resources: &mut Resources, scheduler: &mut Scheduler) {
    loop {
        scheduler.run(world, resources);
    }
}
```

---

## 本节小结

- **调度器** 将系统注册、依赖分析、执行顺序与主循环解耦
- **System trait** 通过 `reads()`/`writes()` 声明组件访问模式
- **依赖图 + 拓扑排序** 自动推导系统执行顺序
- **阶段（Stage）** 是系统的逻辑分组，不同阶段有清晰的语义边界
- **并行调度** 依赖无重叠的组件访问模式（编译时或运行时保证）
- 即使不实现完整调度器，理解这些概念也能帮你设计更好的主循环

---

## 练习

1. **实现调度器**：基于本节代码实现一个完整可工作的 `Scheduler`，至少包含 2 个 Stage 和 4 个 System。验证拓扑排序结果正确。

2. **循环依赖检测**：故意创建一组存在循环依赖的系统（A→B→C→A），验证拓扑排序能正确检测并报告错误。

3. **阶段设计**：为你理想的游戏设计阶段划分方案。每个阶段包含哪些系统？为什么这样划分？

4. **并行化尝试**：在安全的前提下，尝试让同一 `execution_order` 组内的系统使用 `rayon` 并行执行。记录遇到的 Rust 借用问题及解决方案。

5. **思考题**：hecs 有意不提供调度器。如果要为 hecs 设计一个外部调度器 crate，你会如何利用 hecs 现有的 API（查询、借用检查等）来实现？

---

> **恭喜！** 你已经学完了全部 15 节课程。回顾从 ECS 基础理论到构建完整调度器的旅程——你现在具备了从零设计并实现生产级 ECS 框架的能力。
