# hecs 深度解析：从 ECS 理论到框架实战

> **课程目标**：带你彻底掌握 ECS（实体-组件-系统）架构，从理论基础到 hecs 源码实现，再到构建自己的 ECS 框架并用其开发真实游戏项目。

---

## 课程导读

本课程以 Rust 生态中最优雅的 ECS 库之一——**hecs**（A Handy ECS）为蓝本，逐层深入剖析 ECS 架构的方方面面。无论你是否熟悉 Rust，学完本课程后，你都将具备：

- 透彻理解 ECS 架构的设计哲学与核心原理
- 完整掌握 ArcheType 内存布局与性能优势
- 深入理解 hecs 每一行关键源码的实现细节
- 具备从零搭建成熟 ECS 框架的能力
- 能够使用 ECS 架构进行真实游戏项目开发

## 课程结构

本课程共 **15 大节 + 1 插节**，分为 **6 个篇章**：

### 第一篇：理论基础

| 章节 | 标题 | 核心内容 |
|------|------|---------|
| 第1节 | [ECS 架构概述与设计哲学](./01-ecs-fundamentals.md) | ECS 定义、三要素、与传统架构对比、hecs 设计理念 |
| 第2节 | [ArcheType 原型模式深入](./02-archetype-theory.md) | SoA vs AoS、缓存友好性、原型图、原型迁移 |
| 插节 | [Rust 进阶概念速览](./02b-unsafe-rust-primer.md) | ⚡ unsafe、裸指针、原子操作——第3~12节前置知识 |

### 第二篇：核心架构

| 章节 | 标题 | 核心内容 |
|------|------|---------|
| 第3节 | [World 世界容器](./03-world-container.md) | World 数据结构、原型管理、插入/删除边缓存、flush 机制 |
| 第4节 | [Entity 实体系统](./04-entity-system.md) | ID+Generation 设计、实体分配回收、并发分配、生命周期 |
| 第5节 | [Archetype 数据存储](./05-archetype-storage.md) | 列式存储实现、内存扩容、实体增删、原型合并 |

### 第三篇：组件与查询

| 章节 | 标题 | 核心内容 |
|------|------|---------|
| 第6节 | [Component 与 Bundle](./06-component-bundle.md) | Component trait、动态/静态 Bundle、元组实现、TypeInfo |
| 第7节 | [Query 查询系统](./07-query-system.md) | Query trait、Fetch 机制、组合查询、PreparedQuery、QueryOne |

### 第四篇：高级特性

| 章节 | 标题 | 核心内容 |
|------|------|---------|
| 第8节 | [借用检查与并发安全](./08-borrow-checking.md) | AtomicBorrow 运行时检查、编译时检查、冲突检测、View 系统 |
| 第9节 | [CommandBuffer 延迟操作](./09-command-buffer.md) | 延迟命令架构、组件内存管理、批量提交 |
| 第10节 | [批量操作与序列化](./10-batch-serialization.md) | spawn_batch、ColumnBatch、行列序列化 |
| 第11节 | [过程宏系统](./11-proc-macros.md) | #[derive(Bundle)]、#[derive(Query)] 实现剖析 |

### 第五篇：实战应用

| 章节 | 标题 | 核心内容 |
|------|------|---------|
| 第12节 | [构建你自己的 ECS 框架](./12-build-your-own-ecs.md) | 从零设计→最小实现→集成高级特性（Fetch trait、边缓存、借用检查） |
| 第13节 | [ECS 游戏开发实战（上）](./13-game-dev-practice-1.md) | 游戏架构设计、组件规划、Resources管理、空间哈希、变更追踪 |
| 第14节 | [ECS 游戏开发实战（下）](./14-game-dev-practice-2.md) | 完整游戏案例、事件系统、性能优化、调试工具、迁移指南 |

### 第六篇：扩展（新增）

| 章节 | 标题 | 核心内容 |
|------|------|---------|
| 第15节 | [系统调度器](./15-system-scheduler.md) | 🆕 System trait、依赖图、拓扑排序、阶段调度、并行执行 |

## 学习建议

1. **顺序阅读**：课程内容层层递进，建议按照章节顺序学习
2. **先读插节**：如果你对 unsafe Rust 不熟悉，在进入第 3 节之前先阅读 [Rust 进阶概念速览](./02b-unsafe-rust-primer.md)
3. **动手实践**：每节末尾都有练习任务，不要跳过
4. **对比源码**：建议在阅读时打开 hecs 源码对照学习
5. **重点章节**：第2节（ArcheType理论）、第5节（Archetype存储）、第7节（Query系统）、第12节（构建自己的ECS）、第15节（调度器）是核心

## 前置知识

- 基本的 Rust 语言知识（trait、泛型、生命周期——学完《Rust 程序设计语言》即可）
- ⚡ 第 3 节开始需要 unsafe Rust 基础（裸指针、`NonNull`、原子操作），详见 [插节：Rust 进阶概念速览](./02b-unsafe-rust-primer.md)
- 基本的数据结构知识（数组、哈希表）
- 对游戏开发有基本概念即可

---

准备好了吗？让我们从 **[第1节：ECS 架构概述与设计哲学](./01-ecs-fundamentals.md)** 开始这段旅程吧！
