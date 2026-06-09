# 插节：Rust 进阶概念速览——unsafe、裸指针与原子操作

> **阅读提示**：本插节是第 3~12 节的前置知识。如果你对 `NonNull<T>`、`ptr::copy_nonoverlapping`、`AtomicUsize` 等概念已经熟悉，可以跳过。如果你学完《Rust 程序设计语言》后还没有接触过 unsafe Rust，请精读本插节。

---

## 为什么需要这个插节？

hecs 的核心实现大量依赖 Rust 的进阶特性——裸指针操作、手动内存管理、原子操作。这些内容在《Rust 程序设计语言》中仅在最后几章简单提及。第 3 节开始你将频繁遇到这些概念，本插节提供一个快速入门。

---

## 1. `NonNull<T>`——非空裸指针的"安全包装"

`NonNull<T>` 是一个标记为"永不空"的裸指针类型。与 `*mut T` 的区别：

```rust
use std::ptr::NonNull;

// *mut T：可以是 null，编译器不保证非空
let p1: *mut i32 = std::ptr::null_mut();  // 合法

// NonNull<T>：编译期保证不为 null
let p2: NonNull<i32> = NonNull::new(&mut 42).unwrap();  // 从安全引用创建
// let p3: NonNull<i32> = NonNull::dangling();  // 也合法，但指向的值无效

// 相互转换：
let raw: *mut i32 = p2.as_ptr();       // NonNull → *mut
let back: NonNull<i32> = NonNull::new(raw).unwrap();  // *mut → NonNull（需检查非空）
```

**hecs 为什么用 NonNull？** 编译器可以基于"非空"保证做优化（如 `Option<NonNull<T>>` 与 `*mut T` 大小相同）。

---

## 2. 裸指针的基本操作

```rust
use std::ptr::NonNull;

let mut values = [10i32, 20, 30, 40];
let base: NonNull<i32> = NonNull::from(&mut values[0]);

unsafe {
    // .add(offset)：指针算术——前进 offset 个元素
    let p2 = base.as_ptr().add(2);     // 指向 values[2]
    
    // .read()：从指针读取值（不释放所有权）
    let v = p2.read();                  // v = 30，values[2] 仍然有效
    
    // .write()：向指针写入值（不 drop 旧值）
    p2.write(99);                       // values[2] = 99，旧的 30 被覆盖但未 drop
    
    // .cast::<U>()：改变指针所指类型
    let byte_ptr = base.as_ptr().cast::<u8>();  // *mut i32 → *mut u8
    
    // 指针偏移量计算：
    // base.add(n) 等价于 base 地址 + n * sizeof(T)
    // 即 base.add(1) 前进 4 字节（因为 sizeof(i32) = 4）
}
```

> ⚠️ **安全契约**：`add()` 不能越界，`read()` 的目标必须已初始化，`write()` 不能产生别名（不可有另一指针同时读写同一位置）。

---

## 3. `ptr::copy_nonoverlapping` vs `ptr::copy`

```rust
let src = [1i32, 2, 3];
let mut dst = [0i32; 3];

unsafe {
    // copy_nonoverlapping：要求 src 和 dst 内存区域不重叠
    ptr::copy_nonoverlapping(src.as_ptr(), dst.as_mut_ptr(), 3);
    // 等效于 memcpy，高度优化，但 src 和 dst 不能重叠！
    
    // copy：允许 src 和 dst 重叠（类似 memmove）
    ptr::copy(src.as_ptr(), dst.as_mut_ptr(), 3);
    // 会正确处理重叠情况，但略慢
}

// 规则：
// - 确定不重叠 → copy_nonoverlapping（更快）
// - 不确定或可能重叠 → copy（安全但略慢）
// - hecs 在 swap-remove 中使用 copy_nonoverlapping，因为移到最后的位置和当前位置不重叠
```

---

## 4. `mem::forget` 与所有权转移

```rust
use std::mem;

struct Important {
    data: String,
}

impl Drop for Important {
    fn drop(&mut self) {
        println!("Dropping: {}", self.data);
    }
}

let x = Important { data: "hello".into() };

// mem::forget(x) —— 阻止 Drop 调用
// Rust 不会自动释放 x，所有权被"遗忘"
mem::forget(x);
// 程序结束，Important::drop 不会被调用！

// hecs 中的典型用法：
// Bundle::put 将组件所有权转移到 ArcheType 的裸内存中，
// 此时需要 mem::forget 阻止 Rust 的自动 Drop——
// 因为 Drop 的职责已转交给 ArcheType！
```

**安全契约**：`mem::forget` 本身是安全的，但你必须确保被遗忘的值最终会被正确释放（或它的资源被转移到了其他安全管理的容器中）。

---

## 5. `AtomicUsize` 与内存排序

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

let counter = AtomicUsize::new(0);

// 原子加法
let old = counter.fetch_add(1, Ordering::SeqCst);  // old = 0, counter = 1

// 原子比较并交换（CAS）
let result = counter.compare_exchange(
    1,  // 期望的当前值
    5,  // 如果匹配，设置为此值
    Ordering::Acquire,
    Ordering::Relaxed,
);
// result = Ok(1)，counter 现在是 5

// 常用 Ordering 含义（由弱到强）：
// Relaxed：  只保证原子性，不保证顺序。够用于"纯计数器"场景
// Acquire：  后续读写不会被重排到此操作之前。用于"读取-后-使用"场景
// Release：  之前的读写不会被重排到此操作之后。用于"写入-后-发布"场景
// AcqRel：   Acquire + Release 的组合
// SeqCst：   最强保证，全局一致的顺序。最慢，适合不确定时使用

// hecs 中的典型用法：
// AtomicBorrow::borrow() 使用 fetch_add(1, Acquire)——增加计数后检查冲突
// Entities::free_cursor 使用 fetch_sub(N, Relaxed)——纯计数器，只需原子保证
```

> ⚠️ **简单规则**：不确定用哪个 Ordering 时，使用 `SeqCst`（正确但慢）。随着理解加深，逐步降级到 `Acquire`/`Release`。

---

## 6. unsafe 块的安全契约思维

写 unsafe 代码时，不是"这里可能有 bug"，而是：

> **我要向编译器证明，我手动保证了编译器无法自动验证的安全性质。**

每写一个 unsafe 块，问自己三个问题：
1. 我会产生别名 `&mut` 吗？（如果会，不安全）
2. 我访问的内存是有效的吗？（已分配、已初始化、未越界）
3. 被转移所有权的值最终会被正确 drop 吗？

hecs 中的典型安全契约：

```rust
// index2: 同时获取数组中两个不同元素的 &mut 引用
// 安全契约：i != j && i < len && j < len
fn index2<T>(x: &mut [T], i: usize, j: usize) -> (&mut T, &mut T) {
    assert!(i != j);
    let ptr = x.as_mut_ptr();
    unsafe { (&mut *ptr.add(i), &mut *ptr.add(j)) }
}

// ArcheType::put_dynamic: 向裸内存写入组件数据
// 安全契约：目标内存已分配且足够大，类型匹配，不会产生别名
unsafe fn put_dynamic(&mut self, component: *mut u8, ty: TypeId, size: usize, index: u32) {
    let ptr = self.get_dynamic(ty, size, index).unwrap().as_ptr();
    ptr::copy_nonoverlapping(component, ptr, size);
}
```

---

## 后续章节速查

| 概念 | 首次出现的章节 |
|------|--------------|
| `NonNull<T>` | §3.2 Archetype data 数组 |
| `ptr::copy_nonoverlapping` | §3.8 Archetype swap-remove |
| `AtomicUsize` + CAS | §8.3 AtomicBorrow |
| `mem::forget` | §6.3 Bundle::put 实现 |
| 裸指针 `add/read/write` | §5.7 Archetype 列访问 |
| `Ordering::Acquire/Release` | §8.3 AtomicBorrow |
| unsafe 安全契约 | §12 构建自己的 ECS |

---

> **准备好了吗？** 带着这些前置知识，继续进入 [第3节：World 世界容器](./03-world-container.md)。
