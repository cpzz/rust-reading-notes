# 测试 (Testing)

Rust 内置了对测试的支持，通过 `#[test]` 属性标记测试函数。

## 单元测试

测试函数使用 `#[test]` 属性标记，通过 `cargo test` 运行。

```rust
fn add_two(a: i32) -> i32 {
    a + 2
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add_two() {
        assert_eq!(4, add_two(2));
    }

    #[test]
    fn another() {
        panic!("Make this test fail");
    }
}
```

## 断言宏

- `assert!(expr)`：如果表达式为 false 则 panic
- `assert_eq!(left, right)`：如果两个值不相等则 panic
- `assert_ne!(left, right)`：如果两个值相等则 panic

```rust
#[test]
fn it_works() {
    assert_eq!(2 + 2, 4);
}

#[test]
fn test_ne() {
    assert_ne!(1, 2);
}
```

## 自定义失败消息

```rust
#[test]
fn with_message() {
    let result = 2 + 2;
    assert_eq!(result, 4, "We expected 4 but got {}", result);
}
```

## 忽略测试

使用 `#[ignore]` 跳过测试。

```rust
#[test]
fn it_works() {
    assert_eq!(2 + 2, 4);
}

#[test]
#[ignore]
fn expensive_test() {
    // 默认跳过此测试
    // 使用 cargo test -- --ignored 运行
}
```

## 运行特定测试

```bash
# 运行所有测试
cargo test

# 运行特定测试
cargo test test_name

# 运行模块中的测试
cargo test module_name::test_name
```

## 并行执行

默认情况下，测试并行运行。要顺序执行：

```bash
cargo test -- --test-threads=1
```

## 显示输出

默认情况下，测试会抑制输出。要查看输出：

```bash
cargo test -- --show-output
```

## 集成测试

在项目根目录的 `tests/` 目录中创建测试文件。

```rust
// tests/integration_test.rs
use my_crate;

#[test]
fn it_adds_two() {
    assert_eq!(4, my_crate::add_two(2));
}
```

## 文档测试

文档注释中的代码块也会作为测试运行。

```rust
/// Adds two numbers.
///
/// # Examples
///
/// ```
/// let result = add(2, 2);
/// assert_eq!(result, 4);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

仅运行文档测试：

```bash
cargo test --doc
```
