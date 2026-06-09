# 第8节：借用检查与并发安全

**本节你将学到：**
- ECS 中独特的借用挑战以及 hecs 的解决方案
- AtomicBorrow 的无锁借用状态机原理
- CAS（Compare-And-Swap）原子操作的工作方式
- 编译时和运行时两种借用检查策略
- 实际多线程场景下的安全查询模式
- 调试借用冲突的实用技巧

---

## 8.1 ECS 中的借用问题

Rust 的所有权系统在编译时保证了内存安全：不能同时存在对同一数据的可变引用和任何其他引用。但 ECS 带来了独特的挑战：

```rust
// 这段代码在 Rust 中是非法的：
let positions: &mut [Position] = world.get_positions_mut();
let velocities: &[Velocity] = world.get_velocities();
// error: cannot borrow `world` as immutable because it is also borrowed as mutable

// 但实际上这两个引用指向不同的数据，是安全的！
```

ECS 需要一种机制，在**运行时**验证两个查询是否真的访问了相同的数据——这就是 hecs 中 `AtomicBorrow` 的作用。

---

## 8.2 两种借用检查策略

hecs 提供两种借用检查模式：

| 模式 | 触发方式 | 检查时机 | 性能 |
|------|---------|---------|------|
| 编译时 | `world.query_mut::<Q>()` | 编译时确保无重复 `&mut` | 零开销 |
| 运行时 | `world.query::<Q>()` | 每次访问原型时检查 | 有微小开销 |

### 8.2.1 编译时检查

```rust
fn assert_borrow<Q: Query>() {
    let mut unique = TypeIdMap::<()>::default();
    Q::Fetch::for_each_borrow(|id, is_unique| {
        if is_unique {
            assert!(unique.insert(id, ()).is_none(),
                "query contains multiple unique borrows of the same type");
        }
    });
}
```

`for_each_borrow` 遍历查询中所有可能借用的类型。如果发现两个 `&mut T` 引用相同的 T，编译时就会 panic。这确保了单个查询内部的一致性。

但编译时检查**不能**防止两个不同查询之间的冲突：

```rust
// 这在 query_mut 下会编译通过，但实际上不安全（如果 World 中有同时含两种类型的实体）
let mut q1 = world.query_mut::<&mut Position>();
let mut q2 = world.query_mut::<&mut Position>();  // 编译通过！
```

所以 `query_mut()` 的安全性依赖于 `&mut World` ——你不可能同时持有两个 `&mut World`。

### 8.2.2 运行时检查

`world.query::<Q>()` 接受 `&World`（共享引用），允许多个查询共存。安全性通过 `AtomicBorrow` 在运行时保证。

---

## 8.3 AtomicBorrow：运行时的借用状态机

### 8.3.1 数据结构

```rust
pub struct AtomicBorrow(AtomicUsize);

// 最高位：可变借用标志
const UNIQUE_BIT: usize = !(usize::MAX >> 1);  // 0b1000...000
// 剩余位：共享借用计数器
const COUNTER_MASK: usize = usize::MAX >> 1;    // 0b0111...111
```

AtomicBorrow 使用一个 `AtomicUsize` 编码四种状态：

```
状态1: 0b000000...000  →  未被借用，可以接受任何借用
状态2: 0b000000...001  →  被共享借用 N 次（计数器=N）
状态3: 0b100000...000  →  被唯一借用
状态4: 0b100000...001  →  被唯一借用 + 有其他线程尝试共享借用（被拒绝）
```

### 8.3.2 borrow()：共享借用

```rust
pub fn borrow(&self) -> bool {
    // 原子地增加计数器
    let prev_value = self.0.fetch_add(1, Ordering::Acquire);

    // 防止计数器溢出
    if prev_value & COUNTER_MASK == COUNTER_MASK {
        core::panic!("immutable borrow counter overflowed");
    }

    // 如果当前被唯一借用，拒绝并回滚
    if prev_value & UNIQUE_BIT != 0 {
        self.0.fetch_sub(1, Ordering::Release);
        false  // 借用失败
    } else {
        true   // 借用成功
    }
}
```

关键设计：使用 `fetch_add` 原子操作，**先增加计数器再检查**。如果检查失败，用 `fetch_sub` 回滚。这种"乐观增加 + 失败回滚"的模式确保了无锁并发安全。

### 8.3.3 borrow_mut()：唯一借用

```rust
pub fn borrow_mut(&self) -> bool {
    self.0
        .compare_exchange(0, UNIQUE_BIT, Ordering::Acquire, Ordering::Relaxed)
        .is_ok()
}
```

使用 CAS（Compare-And-Swap）原子操作：只有当当前值为 0（未被借用）时，才设置为 `UNIQUE_BIT`。如果失败（当前被借用），直接返回 false。

### 8.3.4 release() / release_mut()：释放

```rust
pub fn release(&self) {
    let value = self.0.fetch_sub(1, Ordering::Release);
    debug_assert!(value != 0, "unbalanced release");
    debug_assert!(value & UNIQUE_BIT == 0, "shared release of unique borrow");
}

pub fn release_mut(&self) {
    let value = self.0.fetch_and(!UNIQUE_BIT, Ordering::Release);
    debug_assert_ne!(value & UNIQUE_BIT, 0, "unique release of shared borrow");
}
```

---

## 8.4 并发查询的安全性分析

### 8.4.1 安全场景

```rust
// 场景1：两个查询访问完全不同的组件类型 → 安全
let mut q1 = world.query::<&Position>();
let mut q2 = world.query::<&mut Velocity>();
// ✅ Position 和 Velocity 是不同的列，不会冲突

// 场景2：两个查询都是只读 → 安全
let mut q1 = world.query::<&Position>();
let mut q2 = world.query::<&Position>();
// ✅ 多个共享引用是允许的
```

### 8.4.2 不安全场景（运行时检测）

```rust
// 场景3：一个查询写，另一个查询读同一类型 → 取决于 World 中实际的实体
let mut q1 = world.query::<&mut Position>();
let mut q2 = world.query::<&Position>();
// ⚠️ 运行时检查：如果 ArcheType 中同时包含两个查询所需的组件，会 panic
```

运行时的检查逻辑：
1. `q1` 遍历 ArcheType A（包含 Position + Velocity）
2. `q1` 调用 `borrow_mut` 获取 Position 列的唯一借用 → 成功
3. `q2` 遍历 ArcheType A（包含 Position + Velocity）
4. `q2` 调用 `borrow` 尝试共享借用 Position 列 → 失败（已被唯一借用）→ **panic!**

### 8.4.3 安全的设计模式

```rust
// 使用 Without 避免重叠
let mut q1 = world.query::<&mut Position>().with::<&PlayerTag>();
let mut q2 = world.query::<&Position>().without::<&PlayerTag>();
// ✅ 两个查询在编译时就确保了它们不会访问同一个实体
```

---

## 8.5 View 系统的并发设计

View 提供了对查询结果的随机访问。在共享 World 模式下：

```rust
let mut query = world.query::<&Position>();
let view = query.view();  // 借用 Position 列

let pos = view.get(entity);  // 随机访问特定实体
```

View 在创建时执行借用检查（`borrow()`），在销毁时释放（`release()`）。在 View 的生命周期内，Position 列被"冻结"，防止冲突的查询。

---

## 8.6 线程安全

hecs 中的关键类型都实现了 `Send` 和 `Sync`：

```rust
unsafe impl Send for World {}
unsafe impl Sync for World {}

unsafe impl<Q: Query> Send for QueryBorrow<'_, Q> 
    where for<'a> Q::Item<'a>: Send {}

unsafe impl<Q: Query> Sync for QueryBorrow<'_, Q> 
    where for<'a> Q::Item<'a>: Send {}
```

这意味着可以在一个线程中持有 `QueryBorrow`，在另一个线程中 drop 它（只要查询结果类型是 Send 的）。

### 8.6.1 并发实体分配

`Entities::free_cursor` 使用 `AtomicIsize`，允许多个线程同时调用 `reserve_entities()`：

```rust
// 线程1
let ids = world.reserve_entities(100);

// 线程2（同时运行）
let ids = world.reserve_entities(50);

// 两个线程获取不重叠的实体 ID 范围
```

---

## 8.7 BatchedIter：工作分发

```rust
pub fn iter_batched(&mut self, batch_size: u32) -> BatchedIter<'_, Q> {
    let cache = self.borrow().clone();
    unsafe { BatchedIter::new(...) }
}
```

`BatchedIter` 将查询结果分成固定大小的批次，每个批次可以独立发送到线程池的一个工作线程：

```rust
let mut query = world.query::<(&mut Position, &Velocity)>();
for batch in query.iter_batched(64) {
    rayon::scope(|s| {
        s.spawn(|_| {
            for (pos, vel) in batch {
                // 在独立线程中处理
            }
        });
    });
}
```

---

## 8.8 调试借用冲突的实用技巧

### 技巧1：理解 panic 信息

```
thread 'main' panicked at 'Position already borrowed uniquely', ...
```

这表示：
- 你已经有一个 `&mut Position` 的查询活跃
- 又尝试创建另一个访问 Position 的查询
- 解决：确保前一个查询已经 Drop（出了作用域），或使用 With/Without 分离

### 技巧2：使用 With/Without 预防冲突

```rust
// ❌ 可能导致运行时 panic
let q1 = world.query::<&mut Position>();
let q2 = world.query::<&Position>();

// ✅ 编译时保证安全
let q1 = world.query::<&mut Position>().with::<&Player>();
let q2 = world.query::<&Position>().without::<&Player>();
// 两个查询访问的实体集合不重叠！
```

### 技巧3：减少查询生命周期

```rust
// ❌ 查询持有时间太长
let mut query = world.query::<&mut Position>();
// ... 很多其他代码 ...
for item in query.iter() { }  // 查询一直持有借用

// ✅ 尽快释放查询
{
    let mut query = world.query::<&mut Position>();
    for item in query.iter() { }
}  // query 在这里 drop，借用释放
// 现在可以创建其他查询了
```

### 技巧4：使用 query_mut 避免运行时检查

当不需要并发时，使用 `query_mut` + `&mut World` 来完全跳过运行时检查：

```rust
// query_mut 要求 &mut World，保证独占访问
for (pos, vel) in world.query_mut::<(&mut Position, &Velocity)>() {
    // 因为 &mut World 是独占的，所以绝对安全
    // 不需要任何运行时借用检查！
}
```

---

- hecs 提供**编译时**（`query_mut`）和**运行时**（`query`）两种借用检查
- `AtomicBorrow` 使用一个 `AtomicUsize` + CAS 操作实现无锁的运行时借用状态机
- 运行时借用检查确保两个查询不会同时访问冲突的组件数据
- `With/Without` 过滤器可以在编译时就消除潜在的查询冲突
- `Entities::free_cursor` 使用原子操作支持并发实体分配
- `BatchedIter` 支持将查询工作分发到线程池

---

## 练习

1. **实现 AtomicBorrow**：用你熟悉的语言（不限于 Rust）实现一个简化版的 `AtomicBorrow`，支持 `borrow()`、`borrow_mut()`、`release()`、`release_mut()`。测试并发场景下的正确性。

2. **CAS 分析**：如果两个线程同时对一个 AtomicBorrow 调用 `borrow_mut()`，会发生什么？CAS 操作如何保证只有一个成功？画出两个线程的时序图。

3. **安全查询设计**：设计一个场景，其中两个 `world.query::<&mut T>()` 是安全的。提示：使用 With/Without 确保它们访问的实体集合不重叠。写出完整代码。

4. **动手实验**：创建一个场景，故意触发借用冲突 panic，观察错误信息。然后修改代码使用 With/Without 消除冲突。记录你的发现。

5. **思考题**：hecs 的 `query()` 使用运行时借用检查，而 `query_mut()` 依赖编译时 `&mut World` 保证。如果 Rust 有"分裂借用"（split borrow）特性，hecs 的设计会如何改变？

---

下一节：[第9节：CommandBuffer 延迟操作](./09-command-buffer.md)
