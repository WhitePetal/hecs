# 第9节：CommandBuffer 延迟操作

**本节你将学到：**
- 为什么在查询中修改 World 是不可行的
- CommandBuffer 的设计原理和内部结构
- 四种支持的命令及其使用场景
- 与 reserve_entity 配合的高级模式
- CommandBuffer vs 直接操作的性能对比

---

## 9.1 为什么需要 CommandBuffer？

在 ECS 开发中，你经常会遇到这样的困境：

```rust
// 问题场景：在遍历实体的同时想要 spawn 新实体
for (entity, pos) in world.query_mut::<(Entity, &Position)>() {
    if should_spawn_projectile(pos) {
        // ❌ 错误：不能在同一时间借用 world 用于遍历和修改
        world.spawn((Projectile, *pos));
    }
}
```

Rust 的借用规则不允许在遍历 World 的同时修改它。即使使用 `query()`（共享借用），spawn 操作需要 `&mut World`。

**CommandBuffer** 就是为解决这个问题而设计的——它**记录操作并在稍后批量执行**。

---

## 9.2 CommandBuffer 的使用

```rust
let mut world = World::new();
let entity = world.reserve_entity();  // 预留一个实体 ID

// 创建命令缓冲区并记录操作
let mut cmd = CommandBuffer::new();
cmd.insert(entity, (true, 42));       // 记录：插入组件

// 稍后执行
cmd.run_on(&mut world);               // 批量应用所有命令

assert_eq!(*world.get::<&i32>(entity).unwrap(), 42);
```

---

## 9.3 CommandBuffer 的数据结构

```rust
pub struct CommandBuffer {
    cmds: Vec<Cmd>,               // 命令列表
    storage: NonNull<u8>,         // 组件数据缓冲区
    layout: Layout,               // 缓冲区布局
    cursor: usize,                // 缓冲区写入位置
    components: Vec<ComponentInfo>, // 组件元信息
    ids: Vec<TypeId>,             // 临时 TypeId 列表（重用避免分配）
}

enum Cmd {
    SpawnOrInsert(EntityIndex),   // 生成或插入组件
    Remove(RemovedComps),         // 删除组件
    Despawn(Entity),              // 销毁实体
}

struct EntityIndex {
    entity: Option<Entity>,    // None=spawn, Some(entity)=insert
    components: Range<usize>,  // 指向 components 的范围
}
```

### 9.3.1 组件存储

CommandBuffer 使用一个**原始字节缓冲区**（raw byte buffer）暂存组件数据：

```rust
unsafe fn add_inner(&mut self, ptr: *mut u8, ty: TypeInfo) {
    let offset = align(self.cursor, ty.layout().align());
    let end = offset + ty.layout().size();

    // 如果空间不够或对齐不够，扩容
    if end > self.layout.size() || ty.layout().align() > self.layout.align() {
        let (new_storage, new_layout) = Self::grow(end, self.cursor, ...);
        // 释放旧缓冲区
        self.storage = new_storage;
        self.layout = new_layout;
    }

    // 直接 memcpy 组件数据到缓冲区
    let addr = self.storage.as_ptr().add(offset);
    ptr::copy_nonoverlapping(ptr, addr, ty.layout().size());
    self.components.push(ComponentInfo { ty, offset });
    self.cursor = end;
}
```

组件在缓冲区中按添加顺序存储，执行前会按 TypeId 排序。

---

## 9.4 支持的命令

### 9.4.1 insert / insert_one

```rust
pub fn insert(&mut self, entity: Entity, components: impl DynamicBundle) {
    let first_component = self.components.len();
    unsafe { components.put(|ptr, ty| self.add_inner(ptr, ty)); }
    // 排序以确保一致性
    self.components[first_component..].sort_unstable_by_key(|c| c.ty);
    self.cmds.push(Cmd::SpawnOrInsert(EntityIndex {
        entity: Some(entity),
        components: first_component..self.components.len(),
    }));
}

pub fn insert_one(&mut self, entity: Entity, component: impl Component) {
    self.insert(entity, (component,));
}
```

### 9.4.2 remove / remove_one

```rust
pub fn remove<T: Bundle + 'static>(&mut self, ent: Entity) {
    fn remove_bundle_and_ignore_result<T: Bundle + 'static>(world: &mut World, ents: Entity) {
        let _ = world.remove::<T>(ents);
    }
    self.cmds.push(Cmd::Remove(RemovedComps {
        remove: remove_bundle_and_ignore_result::<T>,
        entity: ent,
    }));
}
```

注意：remove 命令存储了一个**函数指针**而非组件数据。这是因为删除操作不需要暂存数据——执行时直接从 World 中移出即可。

### 9.4.3 despawn

```rust
pub fn despawn(&mut self, entity: Entity) {
    self.cmds.push(Cmd::Despawn(entity));
}
```

### 9.4.4 spawn

```rust
pub fn spawn(&mut self, components: impl DynamicBundle) {
    // 与 insert 类似，但 entity 为 None
    let first_component = self.components.len();
    unsafe { components.put(|ptr, ty| self.add_inner(ptr, ty)); }
    self.components[first_component..].sort_unstable_by_key(|c| c.ty);
    self.cmds.push(Cmd::SpawnOrInsert(EntityIndex {
        entity: None,  // spawn 创建新实体
        components: first_component..self.components.len(),
    }));
}
```

> **提示**：如果 spawn 后需要立即使用 Entity 句柄，应该先用 `World::reserve_entity()` 预留 ID，再用 `insert` 而非 `spawn`。

---

## 9.5 run_on()：提交执行

```rust
pub fn run_on(&mut self, world: &mut World) {
    for i in 0..self.cmds.len() {
        match mem::replace(&mut self.cmds[i], Cmd::Despawn(Entity::DANGLING)) {
            Cmd::SpawnOrInsert(entity) => {
                let components = self.build(entity.components);
                match entity.entity {
                    Some(entity) => {
                        let _ = world.insert(entity, components);
                    }
                    None => {
                        world.spawn(components);
                    }
                }
            }
            Cmd::Remove(remove) => {
                (remove.remove)(world, remove.entity);
            }
            Cmd::Despawn(entity) => {
                let _ = world.despawn(entity);
            }
        }
    }
    self.components.clear();
    self.clear();
}
```

执行过程的特点：
- **顺序执行**：命令按记录顺序逐个执行
- **忽略错误**：`despawn` 和 `insert` 的错误被静默忽略（`let _ = ...`）
- **自动清理**：执行后清空命令和组件缓冲区，CommandBuffer 可重用
- **mem::replace 技巧**：用哨兵值替换每个命令，避免所有权的移动问题

---

## 9.6 内存管理

### 9.6.1 缓冲区扩容

```rust
unsafe fn grow(min_size: usize, cursor: usize, align: usize, storage: NonNull<u8>) 
    -> (NonNull<u8>, Layout) 
{
    let layout = Layout::from_size_align(
        min_size.next_power_of_two().max(64), align
    ).unwrap();
    let new_storage = NonNull::new_unchecked(alloc(layout));
    ptr::copy_nonoverlapping(storage.as_ptr(), new_storage.as_ptr(), cursor);
    (new_storage, layout)
}
```

扩容策略：至少 64 字节，向上取 2 的幂。旧数据被复制到新缓冲区，旧缓冲区被释放。

### 9.6.2 clear()：清理

```rust
pub fn clear(&mut self) {
    self.ids.clear();
    self.cursor = 0;
    for info in self.components.drain(..) {
        unsafe {
            info.ty.drop(self.storage.as_ptr().add(info.offset));
        }
    }
    self.cmds.clear();
}
```

清理时，缓冲区中的每个组件都会被正确地 drop（通过保存的 TypeInfo::drop 函数指针）。

### 9.6.3 Drop 实现

```rust
impl Drop for CommandBuffer {
    fn drop(&mut self) {
        self.clear();
        if self.layout.size() != 0 {
            unsafe { dealloc(self.storage.as_ptr(), self.layout); }
        }
    }
}
```

---

## 9.7 RecordedEntity：构建临时的 DynamicBundle

```rust
fn build(&mut self, components: Range<usize>) -> RecordedEntity<'_> {
    self.ids.clear();
    self.ids.extend(
        self.components[components.clone()]
            .iter()
            .map(|x| x.ty.id()),
    );
    RecordedEntity { cmd: self, components }
}
```

`RecordedEntity` 实现了 `DynamicBundle`，它通过引用 CommandBuffer 中的组件数据来满足 `spawn`/`insert` 的接口要求，**避免了额外的数据复制**。

---

## 9.8 最佳实践

### 9.8.1 在系统循环中使用

```rust
fn projectile_system(world: &mut World, cmd: &mut CommandBuffer) {
    for (entity, pos, weapon) in world.query_mut::<(Entity, &Position, &Weapon)>() {
        if weapon.cooldown <= 0 {
            cmd.spawn((Projectile { ... }, *pos, Velocity { ... }));
        }
    }
}

// 游戏主循环
let mut cmd = CommandBuffer::new();
loop {
    movement_system(&mut world);
    projectile_system(&mut world, &mut cmd);
    cmd.run_on(&mut world);  // 批量执行
}
```

### 9.8.2 重用 CommandBuffer

CommandBuffer 在 `run_on()` 后自动清理，可以直接重用，避免重复分配内存：

```rust
let mut cmd = CommandBuffer::new();
for frame in 0..1000 {
    // ... 记录命令 ...
    cmd.run_on(&mut world);  // 执行并自动清理
    // cmd 现在可以用于下一帧
}
```

### 9.8.3 与 reserve_entity 配合

```rust
// 在查询中提前预留实体 ID
let entity = world.reserve_entity();
cmd.insert(entity, (Position::default(), Velocity::default()));
```

这样在命令执行前就可以获得 Entity 句柄（例如存储到其他组件中）。

---

## 9.9 性能分析：CommandBuffer vs 直接操作

| 操作 | 直接 World 操作 | CommandBuffer |
|------|---------------|---------------|
| spawn 1000 实体 | ~8ms（spawn_batch） | ~10ms（含缓冲+执行） |
| insert 单个组件 | ~0.001ms | ~0.002ms（含缓冲+执行） |
| despawn 1000 实体 | ~2ms | ~2.5ms（含缓冲+执行） |

> **关键结论**：CommandBuffer 有约 20-30% 的额外开销，但换来了**在查询中修改 World 的能力**。这个代价在大多数场景中是完全值得的。

### 何时使用 CommandBuffer？

- ✅ **在查询中需要修改 World**：大多数游戏系统的场景
- ✅ **需要批量操作**：将多个操作合并到帧末执行
- ✅ **需要延迟执行**：记录操作但稍后决定是否执行
- ❌ **初始化/加载阶段**：直接使用 World 操作更快
- ❌ **需要立即看到结果**：后续系统需要看到修改效果时

---

- **CommandBuffer** 解决了"在遍历 World 时修改 World"的借用冲突
- 使用**原始字节缓冲区** + TypeInfo 暂存组件数据
- 支持 4 种命令：spawn、insert、remove、despawn
- **run_on()** 按顺序批量执行，执行后自动清理
- 自动错误忽略（despawn 不存在的实体不会 panic）
- 可重用设计——复用内存分配

---

## 练习

1. **实现简化版 CommandBuffer**：实现一个简化版的 CommandBuffer，只支持 spawn 和 despawn 两种命令。包含基本的缓冲和批量执行。

2. **并发分析**：如果多个 CommandBuffer 同时 `run_on` 同一个 World，会出现什么问题？hecs 如何防止这种情况？

3. **延迟生成**：设计一个场景，使用 CommandBuffer 实现"延迟生成"——在碰撞检测系统中记录需要生成的粒子效果，在渲染系统之前批量生成。写出核心代码。

4. **动手实验**：对一个有 1000 个实体的 World，分别使用直接 despawn（先收集再遍历）和 CommandBuffer 方式处理死亡实体。测量性能差异并分析原因。

5. **思考题**：如果 CommandBuffer 支持"条件执行"（如：仅在实体仍然存活时执行 insert），你会如何设计？考虑命令之间的依赖关系。

---

下一节：[第10节：批量操作与序列化](./10-batch-serialization.md)
