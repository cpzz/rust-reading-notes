# 兼容性与元数据 (Compatibility and Meta)

## 原始标识符

原始标识符允许在必要时使用关键字作为标识符。

```rust
fn main() {
    let r#for = 10;
    println!("r#for = {}", r#for);

    let r#match = "hello";
    println!("r#match = {}", r#match);
}
```

### 何时使用原始标识符

- 当使用的外部 crate 包含关键字作为函数或类型名称时
- 当与其他使用关键字的语言交互时

### 与外部 crate 一起使用

```rust
// 假设外部 crate 有一个名为 'match' 的函数
fn main() {
    let result = some_crate::r#match(42);
}
```

## 版本 (Editions)

Rust 使用版本来处理向后兼容性。每个版本都可以使用之前版本的代码。

```toml
# Cargo.toml
[package]
name = "my_package"
version = "0.1.0"
edition = "2021"
```

### 可用版本

- **2015**：最初的 Rust 版本
- **2018**：添加了 async/await、模块系统改进
- **2021**：添加了更多符合人体工程学的特性
- **2024**：最新版本，包含各种改进

## 文档

Rust 包含 `rustdoc`，用于从源代码生成库文档。

### 文档注释

```rust
/// Calculates the sum of two numbers.
///
/// # Examples
///
/// ```
/// let result = add(2, 3);
/// assert_eq!(result, 5);
/// ```
///
/// # Arguments
///
/// * `a` - First number to add
/// * `b` - Second number to add
///
/// # Returns
///
/// The sum of `a` and `b`
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

### 文档属性

```rust
#![doc(html_no_source)]

/// # Example
///
/// ```
/// use my_crate::add;
/// assert_eq!(add(1, 1), 2);
/// ```
#[doc(cfg(test))]
fn example() {}
```

### 生成文档

```bash
# 生成并打开文档
cargo doc --open

# 同时生成依赖项的文档
cargo doc --document-private-items
```

### 模块文档

```rust
//! This module provides arithmetic operations.
//!
//! # Examples
//!
//! ```
//! use my_crate::math::add;
//! assert_eq!(add(1, 1), 2);
//! ```
```

## Playground 集成

可以在文档中集成 Rust Playground。

### 可运行的代码片段

```rust
/// # Example
///
/// ```playground
/// fn main() {
///     println!("Hello, world!");
/// }
/// ```
```
