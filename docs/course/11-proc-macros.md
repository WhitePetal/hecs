# 第11节：过程宏系统——Bundle 与 Query 的派生魔法

**本节你将学到：**
- Rust 过程宏（derive 宏）的基本工作原理
- `#[derive(Bundle)]` 的完整代码生成过程
- `#[derive(Query)]` 对结构体和枚举的处理差异
- 泛型 Bundle 的特殊处理
- 常见宏使用错误和解决方法

---

## 11.1 hecs 的宏系统概览

hecs 提供三个派生宏，通过 `macros` feature 启用：

| 宏 | 用途 | 适用对象 |
|-----|------|---------|
| `#[derive(Bundle)]` | 让结构体成为 Bundle | 结构体（不支持枚举） |
| `#[derive(Query)]` | 让结构体/枚举成为 Query | 结构体和枚举 |
| `#[derive(DynamicBundleClone)]` | 让 Bundle 可克隆 | 实现了 Bundle 的结构体 |

这些宏在编译时展开，生成 trait 实现的代码，消除了大量样板代码。

### 11.1.1 过程宏基础速成

如果你只使用过声明宏（`macro_rules!`），过程宏可能看起来很陌生：

```rust
// 声明宏：模式匹配 + 替换（编译时文本替换）
macro_rules! my_vec {
    ($($x:expr),*) => { vec![$($x),*] };
}

// 过程宏：操作 TokenStream（编译时执行 Rust 代码来生成代码）
#[proc_macro_derive(MyTrait)]
pub fn derive_my_trait(input: TokenStream) -> TokenStream {
    // input: 被标注的类型定义的 AST
    // 解析 → 分析 → 生成新代码
}
```

**关键区别**：
- 声明宏是"代码模板替换"
- 过程宏是"执行 Rust 代码来分析输入并生成输出"
- 过程宏可以做复杂的类型分析（如检查字段类型是否实现某个 trait）

**过程宏的编译流程**：
```
1. Rust 编译器遇到 #[derive(Bundle)]
2. 编译器解析结构体定义 → DeriveInput AST
3. 编译并执行 hecs_macros crate 中的过程宏函数
4. 函数分析字段、泛型等，生成 trait 实现代码
5. 编译器将生成的代码追加到原始类型定义之后
```

> **关键认知**：过程宏在编译时运行，生成的代码与手写代码没有任何性能差异——只是自动化的样板代码生成！

---

## 11.2 Rust 过程宏基础

hecs 的宏是 **derive 宏**（派生宏），属于 Rust 过程宏（procedural macros）的一种。

```rust
// proc-macro crate 入口
extern crate proc_macro;

#[proc_macro_derive(Bundle)]
pub fn derive_bundle(input: TokenStream) -> TokenStream {
    let input = parse_macro_input!(input as DeriveInput);
    match bundle::derive(input) {
        Ok(ts) => ts,
        Err(e) => e.to_compile_error(),
    }.into()
}
```

流程：
1. 编译器将标注了 `#[derive(Bundle)]` 的结构体解析为 `DeriveInput`
2. 宏代码分析结构体的字段、泛型等
3. 生成对应的 trait 实现代码（`TokenStream`）
4. 编译器将生成的代码合并到原始代码中

---

## 11.3 #[derive(Bundle)] 的实现

### 11.3.1 代码生成概览

`#[derive(Bundle)]` 为一个结构体生成两个 trait 的实现：

1. **DynamicBundle**：运行时的组件集合接口
2. **Bundle**：编译时的组件集合接口

### 11.3.2 DynamicBundle 实现生成

```rust
fn gen_dynamic_bundle_impl(
    ident: &syn::Ident,
    generics: &syn::Generics,
    field_members: &[syn::Member],
    tys: &[&syn::Type],
) -> TokenStream2 {
    quote! {
        unsafe impl #impl_generics ::hecs::DynamicBundle for #ident #ty_generics #where_clause {
            fn has<__hecs__T: ::hecs::Component>(&self) -> bool {
                // 展开为：false || TypeId::of::<Field1>() == TypeId::of::<T>() || ...
                false #(|| ::core::any::TypeId::of::<#tys>() == ::core::any::TypeId::of::<__hecs__T>())*
            }

            fn key(&self) -> ::core::option::Option<::core::any::TypeId> {
                ::core::option::Option::Some(::core::any::TypeId::of::<Self>())
            }

            unsafe fn put(mut self, mut f: impl ::core::ops::FnMut(*mut u8, ::hecs::TypeInfo)) {
                #(
                    f(
                        (&mut self.#field_members as *mut #tys).cast::<u8>(),
                        ::hecs::TypeInfo::of::<#tys>()
                    );
                    ::core::mem::forget(self.#field_members);
                )*
            }
        }
    }
}
```

`put()` 方法的核心逻辑：
1. 对每个字段，取地址并转为 `*mut u8`
2. 通过回调 `f` 将指针和类型信息传递给 ArcheType
3. `mem::forget` 阻止自动 drop——所有权已转移

### 11.3.3 Bundle 实现生成

```rust
fn gen_bundle_impl(...) -> TokenStream2 {
    // with_static_ids: 生成排序后的 TypeId 列表
    let with_static_ids_inner = quote! {
        {
            let mut tys = [#((::core::mem::align_of::<#tys>(), 
                             ::core::any::TypeId::of::<#tys>())),*];
            tys.sort_unstable_by(|x, y| {
                ::core::cmp::Ord::cmp(&x.0, &y.0)
                    .reverse()
                    .then(::core::cmp::Ord::cmp(&x.1, &y.1))
            });
            let mut ids = [::core::any::TypeId::of::<()>(); #num_tys];
            for (id, info) in ::core::iter::Iterator::zip(ids.iter_mut(), tys.iter()) {
                *id = info.1;
            }
            ids
        }
    };

    // 如果没有泛型参数，缓存为 static 变量
    let with_static_ids_body = if generics.params.is_empty() {
        quote! {
            static ELEMENTS: ::hecs::spin::lazy::Lazy<[TypeId; #num_tys]> = 
                ::hecs::spin::lazy::Lazy::new(|| { #with_static_ids_inner });
            f(&*ELEMENTS)
        }
    } else {
        quote! { f(&#with_static_ids_inner) }
    };

    // get 方法：从原始指针重建组件
    quote! {
        unsafe fn get(mut f: impl FnMut(TypeInfo) -> Option<NonNull<u8>>) 
            -> Result<Self, MissingComponent> 
        {
            #(
                let #field_idents = f(TypeInfo::of::<#tys>())
                    .ok_or_else(MissingComponent::new::<#tys>)?
                    .cast::<#tys>()
                    .as_ptr();
            )*
            Ok(Self { #( #field_members: #field_idents.read(), )* })
        }
    }
}
```

### 11.3.4 静态缓存优化

对于**无泛型参数**的结构体：

```rust
#[derive(Bundle)]
struct PlayerBundle {
    position: Position,
    velocity: Velocity,
    health: Health,
}
```

生成的 `with_static_ids` 使用 `spin::lazy::Lazy` 将排序后的 TypeId 列表缓存为**全局静态变量**。这意味着每次 spawn `PlayerBundle` 时，TypeId 列表不需要重新计算。

对于**有泛型参数**的结构体，由于每个具体类型可能有不同的 TypeId 组合，无法使用静态缓存，每次调用时重新计算。

### 11.3.5 自动添加 trait bound

```rust
fn add_additional_bounds_to_generic_params(mut generics: syn::Generics) -> syn::Generics {
    generics.type_params_mut().for_each(|tp| {
        tp.bounds.push(syn::TypeParamBound::Trait(
            make_component_trait_bound()  // + ::hecs::Component
        ))
    });
    generics
}
```

自动为所有泛型参数添加 `Component` bound，确保类型安全。

---

## 11.4 #[derive(Query)] 的实现

### 11.4.1 结构体 Query

```rust
#[derive(Query)]
struct MotionQuery<'a> {
    pos: &'a mut Position,
    vel: &'a Velocity,
}
```

展开后生成三个部分：

**1. Fetch 结构体**

```rust
struct MotionQueryFetch {
    pos: <&'a mut Position as Query>::Fetch,  // FetchWrite<Position>
    vel: <&'a Velocity as Query>::Fetch,       // FetchRead<Velocity>
}
```

**2. State 结构体**

```rust
#[derive(Clone, Copy)]
struct MotionQueryState {
    pos: <FetchWrite<Position> as Fetch>::State,  // usize (列索引)
    vel: <FetchRead<Velocity> as Fetch>::State,    // usize (列索引)
}
```

**3. Query 实现**

```rust
impl<'a> Query for MotionQuery<'a> {
    type Item<'q> = MotionQuery<'q>;
    type Fetch = MotionQueryFetch;

    unsafe fn get<'q>(meta: &[EntityMeta], fetch: &Self::Fetch, n: usize) 
        -> Self::Item<'q> 
    {
        let pos = <&'a mut Position as Query>::get(meta, &fetch.pos, n);
        let vel = <&'a Velocity as Query>::get(meta, &fetch.vel, n);
        MotionQuery { pos, vel }
    }
}
```

### 11.4.2 Fetch 实现

为生成的 Fetch 结构体实现 `Fetch` trait：

```rust
unsafe impl Fetch for MotionQueryFetch {
    type State = MotionQueryState;

    fn access(archetype: &Archetype) -> Option<Access> {
        let mut access = Access::Iterate;
        // 取每个子查询的最大 access 级别
        access = max(access, <FetchWrite<Position>>::access(archetype)?);
        access = max(access, <FetchRead<Velocity>>::access(archetype)?);
        Some(access)
    }

    fn borrow(archetype: &Archetype, state: Self::State) {
        <FetchWrite<Position>>::borrow(archetype, state.pos);
        <FetchRead<Velocity>>::borrow(archetype, state.vel);
    }

    fn prepare(archetype: &Archetype) -> Option<Self::State> {
        Some(MotionQueryState {
            pos: <FetchWrite<Position>>::prepare(archetype)?,
            vel: <FetchRead<Velocity>>::prepare(archetype)?,
        })
    }

    fn execute(archetype: &Archetype, state: Self::State) -> Self {
        Self {
            pos: <FetchWrite<Position>>::execute(archetype, state.pos),
            vel: <FetchRead<Velocity>>::execute(archetype, state.vel),
        }
    }

    fn release(archetype: &Archetype, state: Self::State) {
        <FetchWrite<Position>>::release(archetype, state.pos);
        <FetchRead<Velocity>>::release(archetype, state.vel);
    }

    fn for_each_borrow(mut f: impl FnMut(TypeId, bool)) {
        <FetchWrite<Position>>::for_each_borrow(&mut f);
        <FetchRead<Velocity>>::for_each_borrow(&mut f);
    }
}
```

每个 Fetch 方法的实现都是**对子查询的 Fetch 方法的组合调用**。这体现了 Fetch trait 设计的组合性。

### 11.4.3 枚举 Query

`#[derive(Query)]` 也支持枚举：

```rust
#[derive(Query)]
enum MyQuery<'a> {
    Moving(&'a mut Position, &'a Velocity),
    Static(&'a Position),
    Dead,  // 无字段变体——匹配所有实体
}
```

枚举 Query 的语义：**按变体出现的顺序匹配第一个满足条件的变体**。对于无字段变体，总是匹配成功。

---

## 11.5 #[derive(DynamicBundleClone)]

为 Bundle 结构体生成 `DynamicBundleClone` 实现：

```rust
unsafe impl DynamicBundleClone for MyBundle {
    unsafe fn put_with_clone(self, mut f: impl FnMut(*mut u8, TypeInfo, DynamicClone)) {
        // 对每个字段，使用 DynamicClone 克隆后传递
        f(
            (&mut self.field.clone() as *mut FieldType).cast::<u8>(),
            TypeInfo::of::<FieldType>(),
            DynamicClone::new::<FieldType>()
        );
        mem::forget(self.field);
    }
}
```

---

## 11.6 元组展开宏

hecs 使用两个精巧的宏来处理元组的通用实现：

```rust
// reverse_apply!：反转参数列表
macro_rules! reverse_apply {
    ($m: ident [] $($reversed:tt)*) => {
        $m!{$($reversed),*}
    };
    ($m: ident [$first:tt $($rest:tt)*] $($reversed:tt)*) => {
        reverse_apply!{$m [$($rest)*] $first $($reversed)*}
    };
}

// smaller_tuples_too!：生成从空到N的所有子元组
macro_rules! smaller_tuples_too {
    ($m: ident, $next: tt) => {
        $m!{}        // 调用 m!()
        $m!{$next}   // 调用 m!(A)
    };
    ($m: ident, $next: tt, $($rest: tt),*) => {
        smaller_tuples_too!{$m, $($rest),*}         // 递归
        reverse_apply!{$m [$next $($rest)*]}         // m!(A, B, C, ...)
    };
}
```

例如 `smaller_tuples_too!(tuple_impl, A, B, C)` 展开为：
```
tuple_impl!{}
tuple_impl!{A}
tuple_impl!{A, B}
tuple_impl!{A, B, C}  ← 通过 reverse_apply!
```

这确保了 2 元素的元组 Query 包含了 1 元素和 0 元素的所有 trait 实现。

---

## 本节小结

- hecs 提供三个派生宏：`Bundle`、`Query`、`DynamicBundleClone`
- `#[derive(Bundle)]` 生成 `DynamicBundle` + `Bundle` 实现，无泛型时使用静态缓存
- `#[derive(Query)]` 生成 Fetch 结构体 + State 结构体 + Query 实现，支持结构体和枚举
- 宏通过组合子查询的 Fetch 方法来实现组合查询
- `smaller_tuples_too!` 宏递归生成元组的所有子集的实现
- 自动添加 `Component` trait bound 确保泛型安全

---

## 练习

1. **手写 Bundle 实现**：为以下结构体手写 `Bundle` 和 `DynamicBundle` 的完整实现（不依赖宏）：
   ```rust
   struct Enemy {
       position: Position,
       health: Health,
       ai_behavior: AIBehavior,
   }
   ```
   验证它可以用于 `world.spawn()`。

2. **代码量分析**：分析 `#[derive(Query)]` 生成的代码量：对一个有 5 个字段的结构体，大约生成多少行代码？列出生成的主要部分。

3. **枚举匹配顺序**：为什么枚举 Query 的匹配顺序很重要？写出一个包含两个有意重叠变体的枚举 Query，预测匹配结果，然后验证。

4. **动手实验**：使用 `cargo expand`（需要安装 `cargo-expand`）查看 `#[derive(Bundle)]` 生成的完整代码。对比你手写的实现，找出宏还做了哪些额外工作。

5. **思考题**：如果 Rust 支持"变长泛型参数"（variadic generics），元组的 12 元素限制还会存在吗？hecs 的宏系统可以如何简化？

---

下一节：[第12节：构建你自己的 ECS 框架](./12-build-your-own-ecs.md)
