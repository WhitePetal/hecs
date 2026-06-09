# 第6节：Component 与 Bundle——组件系统的类型魔法

**本节你将学到：**
- Component trait 的自动实现机制
- Send、Sync、'static 三个 trait bound 的含义
- 动态 Bundle vs 静态 Bundle 的区别和使用场景
- EntityBuilder 的内部工作原理
- 手动实现和派生宏实现 Bundle 的方式

---

## 6.1 Component trait

在 hecs 中，组件类型的定义极其简洁：

```rust
/// 所有 Send + Sync + 'static 的类型都自动成为组件
pub trait Component: Send + Sync + 'static {}
impl<T: Send + Sync + 'static> Component for T {}
```

这意味着——**任何满足 `Send + Sync + 'static` 的类型都可以直接作为组件使用**。不需要派生宏，不需要注册，零样板代码。

```rust
// 这些都是合法的组件类型
struct Position { x: f32, y: f32 }    // ← 自动实现了 Component
struct Velocity { dx: f32, dy: f32 }  // ← 自动实现了 Component
enum Team { Red, Blue }               // ← 也自动实现了 Component
struct Health(i32);                   // ← 包括 newtype
```

### 6.1.1 为什么要求 Send + Sync + 'static？

这三个 trait bound 是 Rust 并发安全和内存安全的核心保证：

- **Send**：组件可以安全地在线程间**转移所有权**
  - 例如：`Rc<T>` 不是 Send（引用计数不是原子的），所以不能作为组件
  - 例如：`Arc<T>` 是 Send，可以作为组件被移动到另一个线程

- **Sync**：组件的**共享引用**（`&T`）可以安全地在线程间共享
  - 例如：`RefCell<T>` 不是 Sync（运行时借用检查不是线程安全的），所以不能跨线程共享
  - 例如：`Mutex<T>` 是 Sync，可以在多线程查询中被共享读取
  
- **'static**：组件不包含非静态引用
  - 意味着组件不能借用 World 外部的数据
  - 例如：`struct MyRef<'a> { data: &'a [i32] }` 不能作为组件（它借用外部数据）
  - 但 `struct MyOwned { data: Vec<i32> }` 可以（它拥有自己的数据）

**常见误区**：
```rust
// ❌ 不能作为组件
struct BadComponent<'a> {
    reference: &'a str,  // 非 'static 引用
}

// ✅ 可以作为组件
struct GoodComponent {
    owned_string: String,  // 拥有所有权的数据
}

// ✅ 也可以——Arc 提供共享所有权
use std::sync::Arc;
struct SharedData {
    data: Arc<Vec<i32>>,
}
```

这些要求确保组件可以安全地存储在 World 中，并支持多线程查询。

---

## 6.2 Bundle：组件的集合

**Bundle** 是一组组件的集合，作为实体创建、组件插入/删除的基本单位。

hecs 中定义了三个层级的 Bundle trait：

### 6.2.1 DynamicBundle（动态组合）

```rust
pub unsafe trait DynamicBundle {
    fn key(&self) -> Option<TypeId> { None }   // 静态类型的 TypeId
    fn has<T: Component>(&self) -> bool;        // 是否包含类型T
    fn with_ids<T>(&self, f: impl FnOnce(&[TypeId]) -> T) -> T;  // 遍历TypeId
    fn type_info(&self) -> Vec<TypeInfo>;        // 获取所有TypeInfo
    unsafe fn put(self, f: impl FnMut(*mut u8, TypeInfo));  // 移出所有组件
}
```

`DynamicBundle` 表示"一组类型在运行时才知道的组件"。例如 `EntityBuilder::build()` 返回的 `BuiltEntity` 就是一个动态的 Bundle。

### 6.2.2 Bundle（静态组合）

```rust
pub unsafe trait Bundle: DynamicBundle {
    fn with_static_ids<T>(f: impl FnOnce(&[TypeId]) -> T) -> T;
    fn with_static_type_info<T>(f: impl FnOnce(&[TypeInfo]) -> T) -> T;
    unsafe fn get(f: impl FnMut(TypeInfo) -> Option<NonNull<u8>>) 
        -> Result<Self, MissingComponent>;
}
```

`Bundle` 在 `DynamicBundle` 的基础上添加了**编译期已知类型**的能力。元组 (A, B, C) 和 `#[derive(Bundle)]` 的结构体都实现了 `Bundle`。

### 6.2.3 DynamicBundleClone（可克隆的动态组合）

```rust
pub unsafe trait DynamicBundleClone: DynamicBundle {
    unsafe fn put_with_clone(self, f: impl FnMut(*mut u8, TypeInfo, DynamicClone));
}
```

用于 `EntityBuilderClone`，允许克隆动态 Bundle 中的组件。`DynamicClone` 是类型擦除的克隆函数指针。

---

## 6.3 元组 Bundle 的实现

hecs 通过 `tuple_impl!` 宏为最多 12 个元素的元组实现了 Bundle：

```rust
macro_rules! tuple_impl {
    ($($name: ident),*) => {
        unsafe impl<$($name: Component),*> DynamicBundle for ($($name,)*) {
            fn key(&self) -> Option<TypeId> {
                Some(TypeId::of::<Self>())  // 元组类型本身作为 key
            }
            
            fn with_ids<T>(&self, f: impl FnOnce(&[TypeId]) -> T) -> T {
                Self::with_static_ids(f)
            }

            unsafe fn put(self, mut f: impl FnMut(*mut u8, TypeInfo)) {
                #[allow(non_snake_case)]
                let ($(mut $name,)*) = self;
                $(
                    f(
                        (&mut $name as *mut $name).cast::<u8>(),
                        TypeInfo::of::<$name>()
                    );
                    mem::forget($name);  // 转移所有权，防止 drop
                )*
            }
        }
        // ... Bundle 实现继续
    };
}
```

关键点：
- `put()` 逐个提取元组中的组件，通过回调 `f` 传递原始指针和类型信息
- `mem::forget($name)` 阻止 Rust 的自动 drop——因为所有权已经被转移给 ArcheType
- `key()` 返回元组类型的 TypeId，使得 `bundle_to_archetype` 缓存可以工作

### 6.3.1 类型排序

Bundle 中的组件类型需要按**确定性的顺序**排列，这样才能正确匹配 ArcheType。排序规则：
1. 按**对齐（alignment）降序**
2. 相同对齐则按 **TypeId** 升序

```rust
fn with_static_ids<T>(f: impl FnOnce(&[TypeId]) -> T) -> T {
    let mut xs: [(usize, TypeId); N] = [
        ((mem::align_of::<$name>(), TypeId::of::<$name>())),*
    ];
    xs.sort_unstable_by(|x, y| x.0.cmp(&y.0).reverse().then(x.1.cmp(&y.1)));
    // ...
}
```

为什么按对齐排序？因为这使得 ArcheType 的列数组自然满足对齐要求，避免填充字节的浪费。

---

## 6.4 EntityBuilder：动态构建 Bundle

当组件类型在编译时不确定时（如脚本系统、数据驱动等），使用 `EntityBuilder`：

```rust
pub struct EntityBuilder {
    inner: Common<()>,
}

impl EntityBuilder {
    pub fn add<T: Component>(&mut self, component: T) -> &mut Self {
        self.add_bundle((component,))
    }

    pub fn add_bundle(&mut self, bundle: impl DynamicBundle) -> &mut Self {
        unsafe { bundle.put(|ptr, ty| self.inner.add(ptr, ty, ())); }
        self
    }

    pub fn build(&mut self) -> BuiltEntity<'_> {
        self.inner.info.sort_unstable_by_key(|x| x.0);
        self.inner.ids.extend(self.inner.info.iter().map(|x| x.0.id()));
        BuiltEntity { builder: &mut self.inner }
    }
}
```

`BuiltEntity` 实现了 `DynamicBundle`，可以直接传给 `world.spawn()`。`build()` 返回后，`EntityBuilder` 可以被重用。

### 6.4.1 EntityBuilder 的组件管理

内部使用一个原始的字节缓冲区存储组件数据：

```rust
// 简化表示
struct Common<T> {
    info: Vec<(TypeInfo, usize)>,   // (类型信息, 缓冲区偏移)
    ids: Vec<TypeId>,                // 排序后的TypeId列表
    cursor: usize,                   // 当前缓冲区写入位置
    buffer: NonNull<u8>,             // 组件数据缓冲区
    layout: Layout,                  // 缓冲区布局
}
```

添加组件时，检查缓冲区容量，如果不够则扩容，然后直接 memcpy 到缓冲区中。`build()` 时对类型排序并构建最终的 TypeId 列表。

---

## 6.5 MissingComponent 错误

当查询要求一个实体没有的组件时：

```rust
pub struct MissingComponent(&'static str);

impl MissingComponent {
    pub fn new<T: Component>() -> Self {
        Self(type_name::<T>())  // 存储类型名用于错误信息
    }
}
```

`type_name::<T>()` 在运行时返回类型的字符串表示（如 `"my_game::Position"`），帮助调试。

---

## 6.6 ComponentRef 系列 trait

`ComponentRef` 是对组件引用的抽象，支持 `&T` 和 `&mut T` 两种访问模式：

```rust
// 简化表示
pub trait ComponentRef<'a> {
    type Component: Component;
    type Ref;
    
    fn get_component(entity_ref: EntityRef<'a>) -> Option<Self::Ref>;
    fn from_raw(ptr: *const Self::Component) -> Self;
}

// 对 &T 的实现
impl<'a, T: Component> ComponentRef<'a> for &'a T { ... }

// 对 &mut T 的实现
impl<'a, T: Component> ComponentRef<'a> for &'a mut T { ... }
```

这让 `EntityRef::get::<&T>()` 和 `EntityRef::get::<&mut T>()` 使用相同的接口，但返回不同的引用类型。

---

## 6.7 bundle_satisfies_query：测试辅助

```rust
pub fn bundle_satisfies_query<B: Bundle, Q: Query>() -> bool {
    let arch = B::with_static_type_info(|info| Archetype::new(info.into()));
    Q::Fetch::access(&arch).is_some()
}
```

这是一个编译期测试工具——不需要运行 World，就能验证某个 Bundle 是否满足某个 Query：

```rust
#[test]
fn test_bundle_matches_query() {
    assert!(bundle_satisfies_query::<(Position, Velocity), &Position>());
    assert!(!bundle_satisfies_query::<(Position,), &Velocity>());
}
```

---

## 6.8 Bundle 设计中的类型安全

hecs 的 Bundle 系统的一个重要特性：**相同类型集合、不同顺序的元组被认为是等价的**。

```rust
// 这两个 spawn 会将实体放入同一个 ArcheType！
world.spawn((Position { x: 1.0, y: 2.0 }, Velocity { dx: 0.0, dy: 0.0 }));
world.spawn((Velocity { dx: 0.0, dy: 0.0 }, Position { x: 1.0, y: 2.0 }));
```

因为 Bundle trait 在内部会对组件类型按 alignment + TypeId 排序，所以 (A, B) 和 (B, A) 生成相同的类型签名。

---

## 6.9 常见错误与调试

### 错误1：忘记为 Bundle 结构体派生宏

```rust
// ❌ 编译错误：the trait `Bundle` is not implemented
struct MyComponents {
    pos: Position,
    vel: Velocity,
}
world.spawn(MyComponents { pos, vel });
// error[E0277]: the trait bound `MyComponents: Bundle` is not satisfied

// ✅ 修复：添加 derive
#[derive(Bundle)]
struct MyComponents {
    pos: Position,
    vel: Velocity,
}
```

### 错误2：Bundle 中包含非 Component 类型

```rust
// ❌ Rc 不是 Send，不能作为组件
use std::rc::Rc;
struct BadBundle {
    shared: Rc<String>,  // 编译错误！
}
```

### 错误3：相同类型重复添加

```rust
let mut builder = EntityBuilder::new();
builder.add(Position { x: 1.0, y: 2.0 });
builder.add(Position { x: 3.0, y: 4.0 });  // 第二个会覆盖第一个！
// ArcheType 中每个类型只能有一个实例
```

### 调试技巧：检查 Bundle 的类型签名

```rust
fn print_bundle_types<B: Bundle>() {
    B::with_static_ids(|ids| {
        println!("Bundle 包含 {} 个组件类型:", ids.len());
        for id in ids {
            println!("  - {:?}", id);
        }
    });
}

// 使用：
print_bundle_types::<(Position, Velocity, Health)>();
// 输出：
// Bundle 包含 3 个组件类型:
//   - TypeId { t: ... }  (Position)
//   - TypeId { t: ... }  (Velocity)
//   - TypeId { t: ... }  (Health)
```

---

- **Component** = `Send + Sync + 'static`，自动实现，零样板代码
- **DynamicBundle** = 运行时类型已知的组件集合
- **Bundle** = 编译时类型已知的组件集合（如元组、结构体）
- 元组通过 `tuple_impl!` 宏实现 Bundle，最多支持 12 个元素
- **类型排序**（alignment 降序 → TypeId 升序）确保确定性
- **EntityBuilder** 支持运行时动态构建组件集合
- `#[derive(Bundle)]` 让自定义结构体也能作为 Bundle 使用

---

## 练习

1. **为 ARPG 场景设计组件**：一个 ARPG 游戏中的"可破坏的木桶"——有位置、可被攻击、有生命值、掉落后有战利品。用 hecs 的组件类型和 Bundle 表示这个实体。写出 spawn 调用。

2. **源码分析**：阅读 `tuple_impl!` 宏的完整展开（至少 3 个元素），理解 `mem::forget` 在其中的作用。为什么需要 `mem::forget`？如果去掉会怎样？

3. **设计决策**：为什么 hecs 选择最多 12 个元素的元组？如果超过 12 个组件，应该怎么办？请给出至少两种解决方案。

4. **动手实验**：不使用 `#[derive(Bundle)]`，手动为一个包含 3 个字段的结构体实现 `Bundle` 和 `DynamicBundle` trait。验证它可以用于 `world.spawn()`。

5. **调试练习**：使用 `EntityBuilder` 构建一个包含 5 种组件的 Bundle，编写一个辅助函数检查类型签名，然后用它 spawn 实体并查询验证。

---

下一节：[第7节：Query 查询系统](./07-query-system.md)
