# 第5节：Archetype 数据存储——内存布局的极致优化

**本节你将学到：**
- ArcheType 列式存储的完整内部结构
- 内存对齐对性能的影响以及 hecs 的对齐策略
- 每种核心操作的时间复杂度分析
- ZST（零大小类型）组件的特殊处理
- 扩容策略的摊销分析

---

## 5.1 Archetype 的核心数据结构

```rust
pub struct Archetype {
    types: Vec<TypeInfo>,              // 组件类型元信息列表
    type_ids: Box<[TypeId]>,           // 组件类型ID列表
    index: OrderedTypeIdMap<usize>,    // TypeId → 列索引映射
    len: u32,                          // 当前实体数量
    entities: Box<[u32]>,              // 实体ID数组
    data: Box<[Data]>,                 // 组件数据列（每种组件一列）
}

struct Data {
    state: AtomicBorrow,    // 运行时借用状态机
    storage: NonNull<u8>,   // 列数据首地址
}
```

让我们用一个具体例子来可视化这个结构：

```
Archetype<Position, Velocity, Health>
  len = 3
  
  entities: [entity_7_id, entity_3_id, entity_12_id]
              行0         行1          行2
  
  index: {TypeId(Pos)→0, TypeId(Vel)→1, TypeId(Health)→2}
  
  data[0]: {state, storage → [pos7,  pos3,  pos12]}   ← Position列
  data[1]: {state, storage → [vel7,  vel3,  vel12]}   ← Velocity列
  data[2]: {state, storage → [hp7,   hp3,   hp12 ]}   ← Health列
```

每个实体在 ArcheType 中的位置由**行索引**（row index）标识。所有列的第 i 个元素都属于同一个实体。

---

## 5.2 TypeInfo：类型元信息

`TypeInfo` 封装了运行时的类型信息，是连接编译时泛型和运行时动态分发的桥梁：

```rust
pub struct TypeInfo {
    id: TypeId,                      // 类型的唯一标识
    layout: Layout,                  // 内存布局（大小+对齐）
    drop: unsafe fn(*mut u8),        // drop 函数指针
    #[cfg(debug_assertions)]
    type_name: &'static str,         // 类型名（调试用）
}
```

### 5.2.1 TypeInfo::of\<T\>()

```rust
impl TypeInfo {
    pub fn of<T: 'static>() -> Self {
        unsafe fn drop_ptr<T>(x: *mut u8) {
            x.cast::<T>().drop_in_place()  // 调用 T 的析构函数
        }

        Self {
            id: TypeId::of::<T>(),
            layout: Layout::new::<T>(),
            drop: drop_ptr::<T>,
            #[cfg(debug_assertions)]
            type_name: core::any::type_name::<T>(),
        }
    }
}
```

注意 `drop` 字段：它是一个**函数指针**，接受 `*mut u8` 并调用对应类型的析构函数。这使得 ArcheType 可以在不知道具体类型的情况下安全地删除组件。

### 5.2.2 TypeInfo::from_parts()

对于从 hecs 外部来源获取的类型信息（如 FFI、动态加载等），可以使用：

```rust
pub fn from_parts(id: TypeId, layout: Layout, drop: unsafe fn(*mut u8)) -> Self { ... }
```

### 5.2.3 内存对齐详解

**什么是对齐？** 每种类型在内存中都有一个"对齐"要求——它的起始地址必须是某个值的整数倍。例如：
- `u32` 对齐为 4（地址必须是 4 的倍数）
- `f64` 对齐为 8（地址必须是 8 的倍数）
- 结构体的对齐等于其最大对齐字段的对齐

**为什么对齐很重要？**
- CPU 访问未对齐的数据会变慢（某些架构上甚至会崩溃）
- 对齐的数据可以在一个 CPU 周期内读取
- 未对齐的数据可能需要两个周期（跨越缓存行边界）

**hecs 的对齐策略**：

ArcheType 中的组件列按**对齐降序**排列，这样可以**最小化列之间的填充字节**：

```
✓ 正确排序（对齐降序）：
[f64列(对齐8)] [u32列(对齐4)] [u16列(对齐2)] [u8列(对齐1)]
无填充字节，连续排列

✗ 错误排序（对齐升序）：
[u8列(对齐1)] [u16列(对齐2)] [u32列(对齐4)] [f64列(对齐8)]
  ↑ 后面需要 1 字节填充     ↑ 后面需要 2 字节填充   ↑ 后面需要 4 字节填充
```

| 操作 | 时间复杂度 | 说明 |
|------|-----------|------|
| allocate | O(1) 摊销 | 偶尔扩容时为 O(n) |
| remove (swap) | O(k) | k = 组件类型数 |
| move_to | O(k) | 同上 |
| merge | O(k × n) | n = 被合并实体数 |
| grow | O(k × n) | 需要重新分配所有列 |
| get_dynamic | O(log k) | 二分查找 TypeId |
| put_dynamic | O(log k) | 同上 |

---

## 5.3 TypeIdHasher：零开销哈希

hecs 的一个巧妙优化——`TypeIdHasher`：

```rust
pub struct TypeIdHasher {
    hash: u64,
}

impl Hasher for TypeIdHasher {
    fn write_u64(&mut self, n: u64) {
        debug_assert_eq!(self.hash, 0);
        self.hash = n;  // 直接使用原值，不做任何哈希！
    }
}
```

由于 `TypeId`（在 64 位平台上）本身就是一个 64 位的全局唯一标识符，已经具有良好的分布性，**无需再哈希**。这个优化让 `TypeIdMap<V>` 的操作几乎等同于数组索引。

---

## 5.4 OrderedTypeIdMap：有序二分查找

```rust
struct OrderedTypeIdMap<V>(Box<[(TypeId, V)]>);

impl<V> OrderedTypeIdMap<V> {
    fn new(iter: impl Iterator<Item = (TypeId, V)>) -> Self {
        let mut vals = iter.collect::<Box<[_]>>();
        vals.sort_unstable_by_key(|(id, _)| *id);
        Self(vals)
    }

    fn search(&self, id: &TypeId) -> Option<usize> {
        self.0.binary_search_by_key(id, |(id, _)| *id).ok()
    }
}
```

对于 ArcheType 内部的 TypeId 查找，hecs 使用有序数组+二分查找，而不是 HashMap。原因是：
- ArcheType 的组件类型数量通常很少（1-10 个）
- 对于小集合，二分查找的常数因子远小于哈希查找
- 内存占用更小，缓存友好

---

## 5.5 Archetype 的创建

```rust
pub(crate) fn new(types: Vec<TypeInfo>) -> Self {
    let max_align = types.first().map_or(1, |ty| ty.layout.align());
    Self::assert_type_info(&types);  // 验证类型信息已排序且无重复
    
    let component_count = types.len();
    Self {
        index: OrderedTypeIdMap::new(types.iter().enumerate().map(|(i, ty)| (ty.id, i))),
        type_ids: types.iter().map(|ty| ty.id()).collect(),
        types,
        entities: Box::new([]),
        len: 0,
        data: (0..component_count)
            .map(|_| Data {
                state: AtomicBorrow::new(),
                storage: NonNull::new(max_align as *mut u8).unwrap(),  // 初始假指针
            })
            .collect(),
    }
}
```

创建时，`data` 中的 `storage` 被设置为一个假的非空指针（只有对齐值有效）。实际内存会在第一次扩容时分配。

---

## 5.6 内存分配与扩容

### 5.6.1 allocate()

```rust
pub(crate) unsafe fn allocate(&mut self, id: u32) -> u32 {
    if self.len as usize == self.entities.len() {
        self.grow(64);  // 容量不足，扩容
    }

    self.entities[self.len as usize] = id;
    self.len += 1;
    self.len - 1  // 返回新实体的行索引
}
```

### 5.6.2 grow() 扩容策略

```rust
fn grow(&mut self, min_increment: u32) {
    // 取当前容量和最小增量的最大值（至少翻倍）
    self.grow_exact(self.capacity().max(min_increment))
}

fn grow_exact(&mut self, increment: u32) {
    let old_count = self.len as usize;
    let old_cap = self.entities.len();
    let new_cap = old_cap + increment as usize;
    
    // 1. 分配新的 entity ID 数组
    let mut new_entities = vec![!0; new_cap].into_boxed_slice();
    new_entities[0..old_count].copy_from_slice(&self.entities[0..old_count]);
    self.entities = new_entities;

    // 2. 对每种组件类型，分配新的更大的列
    let new_data = self.types.iter().zip(&*self.data).map(|(info, old)| {
        let storage = if info.layout.size() == 0 {
            // 零大小类型：不需要实际内存
            NonNull::new(info.layout.align() as *mut u8).unwrap()
        } else {
            let layout = Layout::from_size_align(
                info.layout.size() * new_cap,  // 新容量 × 单个组件大小
                info.layout.align()
            ).unwrap();
            let mem = alloc(layout);
            // 复制旧数据
            ptr::copy_nonoverlapping(
                old.storage.as_ptr(), mem.as_ptr(),
                info.layout.size() * old_count
            );
            NonNull::new(mem).unwrap()
        };
        Data { state: AtomicBorrow::new(), storage }
    }).collect::<Box<[_]>>();

    // 3. 释放旧内存（在成功分配新内存之后）
    // ...
    
    self.data = new_data;
}
```

扩容策略分析：
- **每次至少扩容 64**（`grow` 调用 `grow(64)`）
- 或**翻倍**（取 current_capacity 和 min_increment 的最大值）
- 这是典型的摊销 O(1) 策略——类似 `Vec` 的行为

---

## 5.7 核心操作

### 5.7.1 put_dynamic()：写入组件数据

```rust
pub(crate) unsafe fn put_dynamic(
    &mut self,
    component: *mut u8,    // 源数据指针
    ty: TypeId,            // 组件类型
    size: usize,           // 组件大小
    index: u32,            // 行索引
) {
    let ptr = self.get_dynamic(ty, size, index)
        .unwrap()
        .as_ptr();
    ptr::copy_nonoverlapping(component, ptr, size);
}
```

通过 `(TypeId, size, index)` 三元组定位到目标地址，然后直接内存复制。

### 5.7.2 get_dynamic()：读取组件数据

```rust
pub(crate) unsafe fn get_dynamic(
    &self, ty: TypeId, size: usize, index: u32
) -> Option<NonNull<u8>> {
    Some(NonNull::new_unchecked(
        self.data
            .get_unchecked(*self.index.get(&ty)?)    // 找到对应列
            .storage
            .as_ptr()
            .add(size * index as usize)              // 偏移到对应行
    ))
}
```

### 5.7.3 get_base\<T\>()：类型化访问

```rust
pub(crate) unsafe fn get_base<T: Component>(&self, state: usize) -> NonNull<T> {
    debug_assert_eq!(self.types[state].id, TypeId::of::<T>());
    NonNull::new_unchecked(
        self.data.get_unchecked(state).storage.as_ptr().cast::<T>()
    )
}
```

`state` 是列的索引（从 `get_state::<T>()` 获取）。返回 `NonNull<T>`，可以用于构造切片或进行指针偏移。

### 5.7.4 remove()：删除实体（swap-remove）

```rust
pub(crate) unsafe fn remove(&mut self, index: u32, drop: bool) -> Option<u32> {
    let last = self.len - 1;
    
    for (ty, data) in self.types.iter().zip(&*self.data) {
        let removed_ptr = data.storage.as_ptr().add(index as usize * ty.layout.size());
        
        // 如果要求 drop，调用析构函数
        if drop {
            (ty.drop)(removed_ptr);
        }
        
        // swap-remove：将最后一个实体移动到被删除的位置
        if index != last {
            let moved_ptr = data.storage.as_ptr().add(last as usize * ty.layout.size());
            ptr::copy_nonoverlapping(moved_ptr, removed_ptr, ty.layout.size());
        }
    }
    
    self.len = last;
    
    // 同样 swap-remove 实体 ID
    if index != last {
        self.entities[index as usize] = self.entities[last as usize];
        Some(self.entities[last as usize])  // 返回被移动的实体ID
    } else {
        None
    }
}
```

Swap-remove 的优势：
- **O(1)** 时间复杂度（vs O(n) 的顺序删除）
- 保持数组**紧密无空洞**
- 代价是**改变了实体顺序**（但对 ECS 来说，实体顺序通常无关紧要）

### 5.7.5 move_to()：实体迁移

当实体从一个 ArcheType 迁移到另一个时使用：

```rust
pub(crate) unsafe fn move_to(
    &mut self, index: u32,
    mut f: impl FnMut(*mut u8, TypeId, usize),
) -> Option<u32> {
    let last = self.len - 1;
    
    for (ty, data) in self.types.iter().zip(&*self.data) {
        let moved_out = data.storage.as_ptr().add(index as usize * ty.layout.size());
        f(moved_out, ty.id(), ty.layout().size());  // 调用者决定如何处理数据
        if index != last {
            // swap-remove
            let moved = data.storage.as_ptr().add(last as usize * ty.layout.size());
            ptr::copy_nonoverlapping(moved, moved_out, ty.layout.size());
        }
    }
    
    self.len -= 1;
    // ...
}
```

与 `remove()` 的区别是：`move_to()` 通过回调 `f` 让调用者控制数据的去向（而非直接 drop），且**从不 drop**（因为数据正在被迁移）。

### 5.7.6 merge()：合并原型

```rust
pub(crate) unsafe fn merge(&mut self, mut other: Archetype) {
    self.reserve(other.len);
    for ((info, dst), src) in self.types.iter().zip(&*self.data).zip(&*other.data) {
        dst.storage.as_ptr()
            .add(self.len as usize * info.layout.size())
            .copy_from_nonoverlapping(
                src.storage.as_ptr(),
                other.len as usize * info.layout.size()
            );
    }
    self.len += other.len;
    other.len = 0;  // 清空源原型，避免 double-free
}
```

用于 `ColumnBatch` 的批量导入：将整个 ArcheType 的数据追加到已有原型中，O(n) 但常数因子极小（一次 memcpy per 列）。

---

## 5.8 借用管理

每个 `Data` 列都有一个 `AtomicBorrow` 状态机：

```rust
pub(crate) fn borrow<T: Component>(&self, state: usize) {
    if !self.data[state].state.borrow() {
        panic!("{} already borrowed uniquely", type_name::<T>());
    }
}

pub(crate) fn borrow_mut<T: Component>(&self, state: usize) {
    if !self.data[state].state.borrow_mut() {
        panic!("{} already borrowed", type_name::<T>());
    }
}
```

这些方法在 Query 系统遍历每个 ArcheType 时被调用，确保运行时的借用安全性。我们将在第8节详细讨论 `AtomicBorrow` 的内部机制。

---

## 5.9 列式访问

`Archetype::get::<T>()` 允许直接从 ArcheType 获取一整列组件数据的引用：

```rust
pub fn get<'a, T: ComponentRef<'a>>(&'a self) -> Option<T::Column> {
    T::get_column(self)
}
```

这对于序列化特别有用——可以一次获取所有实体的 Position 数据，连续写入文件，无需逐实体访问。

---

## 5.10 ZST 组件的完整处理流程

**ZST（Zero-Sized Type）** 是 Rust 中大小为 0 的类型，如 `()`、`PhantomData<T>`、空结构体等。在 hecs 中，ZST 作为组件（如标签组件 `struct Player;`）需要特殊处理。

```rust
// ArcheType 内部对 ZST 的处理：
let storage = if info.layout.size() == 0 {
    // ZST：不分配实际内存！
    // 使用一个"悬挂指针"——它的值是对齐值，指向的地址无效
    // 但所有 ZST 的指针算术（如 ptr.add(index * 0)）结果总是相同的
    NonNull::new(info.layout.align() as *mut u8).unwrap()
} else {
    // 正常类型：分配实际内存
    let layout = Layout::from_size_align(
        info.layout.size() * capacity, 
        info.layout.align()
    ).unwrap();
    let mem = alloc(layout);
    NonNull::new(mem).unwrap()
};
```

**ZST 组件的关键特性**：
1. **不占用存储空间**：100 万个 `Player` 标签组件不会分配任何内存
2. **不参与数据复制**：swap-remove 和 move_to 操作跳过 ZST 列
3. **但参与类型签名**：`ArcheType<Position, Player>` 和 `ArcheType<Position>` 是不同的原型
4. **drop 是空操作**：ZST 没有析构函数

**为什么使用悬挂指针？**
- 指针算术 `ptr.add(index * 0)` 对所有 index 返回相同的地址
- 不需要为 ZST 分配或释放内存
- `NonNull::dangling()` 不能满足对齐要求（它返回对齐为 1 的指针）

> **实战建议**：大量使用 ZST 标签组件（如 `Player`、`Enemy`、`Dead`）几乎不影响内存使用，但能显著提高代码可读性和 Query 过滤效率。

---

## 本节小结

- ArcheType 使用 **SoA（列式存储）** 组织数据，每种组件一个连续数组
- `TypeInfo` 是编译时类型信息到运行时的桥梁（id + layout + drop 函数指针）
- `TypeIdHasher` 利用 TypeId 本身的高熵特性，实现零开销哈希
- `OrderedTypeIdMap` 对小组件类型集合使用二分查找，比 HashMap 更快
- Swap-remove 保持数组紧密，O(1) 删除但改变顺序
- 扩容策略：至少 64/翻倍，摊销 O(1)
- 每列独立的 `AtomicBorrow` 实现细粒度的运行时借用检查

---

## 练习

1. **实现 SoA 存储**：用你熟悉的语言实现一个简化版的 SoA 存储，支持 allocate、put、get、swap-remove 操作。测试以下场景：
   - 插入 3 个实体，每个有 Position 和 Velocity 组件
   - swap-remove 中间那个实体
   - 验证剩余实体的数据完整性

2. **内存计算**：一个 ArcheType 包含 1000 个 `(Position{f32,f32}, Velocity{f32,f32}, Health{u32})` 实体。
   - SoA 方式：共占用多少内存？
   - AoS 方式：共占用多少内存？（注意对齐填充）
   - 遍历 Position 时，SoA 和 AoS 各需要加载多少缓存行？

3. **设计思考**：为什么 `move_to` 不直接调用 `remove` + 在目标原型中 `allocate`？这种设计的性能优势是什么？提示：考虑"两次 swap-remove"vs"一次 swap + 一次追加"的区别。

4. **动手实验**：创建两个 ArcheType<Position, Velocity>，在一个中插入 100 个实体，使用 `merge()` 将它们合并。观察合并前后两个原型的实体数量和内存使用。

5. **思考题**：如果要在 ArcheType 中支持"按实体 ID 排序"而非"按插入顺序"，swap-remove 策略还能用吗？如果不能，你会如何重新设计删除操作？

---

下一节：[第6节：Component 与 Bundle](./06-component-bundle.md)
