# 第10节：批量操作与序列化

**本节你将学到：**
- 三种批量生成方式的性能特征和适用场景
- ColumnBatch 的高性能批量导入机制
- 列式序列化和行式序列化的设计选择
- 完整的序列化/反序列化实现
- 序列化格式设计的最佳实践

---

## 10.1 三种批量生成方式

hecs 提供了三种不同抽象级别的批量实体生成方式，性能从低到高，灵活性从高到低：

| 方法 | 性能 | 灵活性 | 适用场景 |
|------|------|--------|---------|
| `spawn_batch` | 中等 | 高（迭代器） | 程序化生成大量同质实体 |
| `spawn_column_batch` | 最高 | 低（预组织数据） | 高性能反序列化、数据导入 |
| `spawn`（循环） | 最低 | 最高 | 少量异质实体 |

---

## 10.2 spawn_batch：迭代器批量生成

```rust
pub fn spawn_batch<I>(&mut self, iter: I) -> SpawnBatchIter<'_, I::IntoIter>
where
    I: IntoIterator,
    I::Item: Bundle + 'static,
{
    self.flush();
    let iter = iter.into_iter();
    let (lower, upper) = iter.size_hint();
    
    // 关键优化：预分配容量
    let archetype_id = self.reserve_inner::<I::Item>(
        u32::try_from(upper.unwrap_or(lower)).expect("iterator too large"),
    );

    SpawnBatchIter {
        inner: iter,
        entities: &mut self.entities,
        archetype_id,
        archetype: &mut self.archetypes.archetypes[archetype_id as usize],
    }
}
```

关键优化点：
1. **通过 `size_hint()` 预估容量**，一次性 `reserve` 避免多次扩容
2. **只查找一次 ArcheType**（通过 `reserve_inner`），不是每个实体都查
3. 返回 `SpawnBatchIter` 迭代器，惰性生成（lazy evaluation）

### 使用示例

```rust
// 生成 1000 个随机位置 + 速度的实体
let entities = world.spawn_batch(
    (0..1000).map(|i| (
        Position { x: random(), y: random() },
        Velocity { dx: random(), dy: random() },
    ))
).collect::<Vec<_>>();
```

---

## 10.3 ColumnBatch：最高性能的批量导入

当数据已经按列组织好时（如从文件反序列化），`ColumnBatch` 提供了极致的性能。

### 10.3.1 ColumnBatchType

```rust
pub struct ColumnBatchType {
    types: BinaryHeap<TypeInfo>,  // 使用二叉堆按对齐自动排序
}

impl ColumnBatchType {
    pub fn add<T: Component>(&mut self) -> &mut Self {
        self.types.push(TypeInfo::of::<T>());
        self
    }

    pub fn into_batch(self, size: u32) -> ColumnBatchBuilder {
        let mut types = self.types.into_sorted_vec();
        types.dedup();
        let mut arch = Archetype::new(types);
        arch.reserve(size);  // 预分配
        ColumnBatchBuilder { /* ... */ }
    }
}
```

### 10.3.2 ColumnBatchBuilder 与 BatchWriter

```rust
pub struct ColumnBatchBuilder {
    fill: TypeIdMap<AtomicU32>,   // 每种类型的填充进度
    target_fill: u32,              // 目标数量
    archetype: Option<Archetype>,  // 内部 ArcheType
}

impl ColumnBatchBuilder {
    pub fn writer<T: Component>(&self) -> Option<BatchWriter<'_, T>> {
        let archetype = self.archetype.as_ref().unwrap();
        let state = archetype.get_state::<T>()?;
        let base = archetype.get_base::<T>(state);
        let fill_storage = self.fill.get(&TypeId::of::<T>()).unwrap();
        let fill = fill_storage.swap(u32::MAX, Ordering::Acquire);
        
        if fill == u32::MAX {
            panic!("另一个同类型 writer 仍然存在");
        }
        
        Some(BatchWriter {
            fill_storage,
            fill,
            storage: &mut slice::from_raw_parts_mut(
                base.as_ptr().cast(), 
                self.target_fill as usize
            )[fill as usize..]
            .iter_mut(),
        })
    }

    pub fn build(mut self) -> Result<ColumnBatch, BatchIncomplete> {
        // 检查所有类型是否都已填满
        if archetype.types().iter().any(|ty| {
            *self.fill.get_mut(&ty.id()).unwrap().get_mut() != self.target_fill
        }) {
            return Err(BatchIncomplete { _opaque: () });
        }
        Ok(ColumnBatch(archetype))
    }
}
```

设计亮点：
- **原子填充计数器**：`AtomicU32` 确保线程安全
- **swap(u32::MAX)** 技巧：通过原子 swap 将填充量"取出"，同时标记为 u32::MAX 防止重复获取 writer
- **直接写入 ArcheType 内存**：没有中间缓冲
- **Drop 安全性**：如果 build 之前 drop，未填充的组件会被正确释放

### 10.3.3 BatchWriter

```rust
pub struct BatchWriter<'a, T> {
    fill_storage: &'a AtomicU32,
    fill: u32,
    storage: core::slice::IterMut<'a, MaybeUninit<T>>,
}

impl<T> BatchWriter<'_, T> {
    pub fn push(&mut self, x: T) -> Result<(), T> {
        match self.storage.next() {
            None => Err(x),  // 已满，返回原值
            Some(slot) => {
                *slot = MaybeUninit::new(x);
                self.fill += 1;
                Ok(())
            }
        }
    }
}

impl<T> Drop for BatchWriter<'_, T> {
    fn drop(&mut self) {
        self.storage = core::slice::IterMut::default();  // 释放引用
        self.fill_storage.store(self.fill, Ordering::Release);  // 归还填充计数
    }
}
```

### 10.3.4 使用示例

```rust
// 构建 ColumnBatch
let mut types = ColumnBatchType::new();
types.add::<Position>().add::<Velocity>().add::<Health>();

let batch = types.into_batch(1000);  // 1000个实体
{
    let mut pos_writer = batch.writer::<Position>().unwrap();
    let mut vel_writer = batch.writer::<Velocity>().unwrap();
    let mut hp_writer = batch.writer::<Health>().unwrap();
    
    for i in 0..1000 {
        pos_writer.push(Position { x: i as f32, y: 0.0 }).unwrap();
        vel_writer.push(Velocity { dx: 0.0, dy: 0.0 }).unwrap();
        hp_writer.push(Health(100)).unwrap();
    }
}
let column_batch = batch.build().unwrap();

// 导入 World
world.spawn_column_batch(column_batch);
```

---

## 10.4 序列化系统

hecs 提供两种序列化方向：

### 10.4.1 序列化架构

```
World
  ↓ archetypes()
Archetype[]
  ↓ get::<&T>() / get::<&mut T>()
列数据切片
  ↓ serde Serialize/Deserialize
字节流
```

hecs 本身**不实现 Serialize/Deserialize**，而是提供访问列数据的 API，由用户决定序列化格式。

### 10.4.2 列式序列化（column-serialize）

```rust
// 伪代码示意
fn serialize_world(world: &World) -> Vec<u8> {
    for archetype in world.archetypes() {
        // 记录原型签名
        write_types(archetype.component_types());
        
        // 按列序列化每种组件
        if let Some(positions) = archetype.get::<&Position>() {
            for pos in positions.as_slice() {
                write(pos);
            }
        }
        // ...每种组件类型...
    }
}
```

列式序列化的优势：
- **紧凑**：相同的标头信息只写一次
- **快速**：连续内存直接写入
- **适合**：大量同质实体的场景

### 10.4.3 行式序列化（row-serialize）

按实体逐行序列化，更适合需要随机访问或增量更新的场景。

### 10.4.4 反序列化使用 ColumnBatch

```rust
fn deserialize_world(data: &[u8]) -> World {
    let mut world = World::new();
    
    while let Some(archetype_sig) = read_archetype_signature(data) {
        let mut types = ColumnBatchType::new();
        for type_id in archetype_sig {
            types.add_dynamic(type_id);  // 动态添加类型
        }
        
        let batch = types.into_batch(entity_count);
        // 填充每列数据...
        
        world.spawn_column_batch(batch.build().unwrap());
    }
    
    world
}
```

---

## 10.5 性能对比

```
操作：生成 100,000 个 (Position, Velocity, Health) 实体

spawn（循环）:        ~15ms   （每次查原型、分配、写入）
spawn_batch:           ~8ms    （一次查原型、一次预分配）
spawn_column_batch:    ~3ms    （零查找、列操作、bulk memcpy）
```

---

## 10.6 序列化格式设计最佳实践

### 设计一个健壮的序列化格式

```rust
// 推荐的二进制格式布局：
// ┌──────────────────────────────────────┐
// │ Header: magic(4B) + version(2B)     │
// │ + archetype_count(4B)               │
// ├──────────────────────────────────────┤
// │ Archetype 1:                        │
// │   type_count(2B)                    │
// │   [type_id(8B), ...]               │
// │   entity_count(4B)                  │
// │   [entity_bits(8B), ...]           │
// │   [column_data(variable), ...]     │
// ├──────────────────────────────────────┤
// │ Archetype 2: ...                    │
// └──────────────────────────────────────┘

fn serialize_world(world: &World) -> Vec<u8> {
    let mut buf = Vec::new();
    
    // 写入魔术数字和版本
    buf.extend_from_slice(b"HECS");
    buf.extend_from_slice(&1u16.to_le_bytes());
    
    // 写入 ArcheType 数量
    let archetypes: Vec<_> = world.archetypes().collect();
    buf.extend_from_slice(&(archetypes.len() as u32).to_le_bytes());
    
    for archetype in &archetypes {
        // 跳过空原型（索引0）
        if archetype.len() == 0 { continue; }
        
        // 写入组件类型信息
        let types: Vec<_> = archetype.component_types().collect();
        buf.extend_from_slice(&(types.len() as u16).to_le_bytes());
        for type_id in &types {
            buf.extend_from_slice(&type_id.as_u64().to_le_bytes());
        }
        
        // 写入实体 ID（使用 to_bits 保持代际信息）
        buf.extend_from_slice(&(archetype.len() as u32).to_le_bytes());
        for i in 0..archetype.len() {
            let entity = /* 获取第i个实体 */;
            buf.extend_from_slice(&entity.to_bits().get().to_le_bytes());
        }
        
        // 写入组件数据（列式）
        // 每种组件类型连续写入
    }
    
    buf
}
```

### 关键设计决策：

1. **魔术数字**：防止误读文件格式
2. **版本号**：支持未来格式变更
3. **列式存储**：与内存布局一致，序列化/反序列化最快
4. **小端序**：大多数平台的原生字节序
5. **TypeId 而非类型名**：更紧凑，但不可读——适合性能优先的场景

---

- **spawn_batch** 通过预分配容量和一次原型查找提升性能
- **ColumnBatch** 是最快的批量导入方式，组件按列组织，零中间拷贝
- `BatchWriter` 使用原子计数器 + swap 技巧实现线程安全的按列写入
- hecs 的序列化架构是"提供原语，由用户决定格式"
- 列式序列化紧凑高效，适合大量同质实体
- 反序列化可直接构建 `ColumnBatch` 导入 World

---

## 练习

1. **设计序列化格式**：实现一个文件格式，将 World 序列化为二进制，支持列式布局。包含：原型签名 + 实体数量 + 各列数据。写出完整的序列化和反序列化代码。

2. **BatchWriter 安全性分析**：`BatchWriter::drop` 中使用 `self.storage = core::slice::IterMut::default()` 的目的是什么？如果去掉这行会发生什么？

3. **列式 vs 行式**：比较列式序列化和行式序列化在"随机读取单个实体"场景下的性能差异。哪种格式更适合存档系统？哪种更适合网络同步？

4. **动手实验**：使用 `spawn_batch`、`spawn_column_batch` 和循环 `spawn` 三种方式各生成 10,000 个实体，测量并比较性能。解释性能差异的原因。

5. **思考题**：如果要支持"增量序列化"（只保存自上次存档以来发生变化的实体），你会如何设计？考虑变更追踪和差异计算的实现方案。

---

下一节：[第11节：过程宏系统](./11-proc-macros.md)
