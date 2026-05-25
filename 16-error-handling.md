# 错误处理 (Error Handling)

错误处理是处理可能失败的过程。Rust 提供了强大而灵活的错误处理机制。

## panic!

`panic!` 是最简单的错误处理机制。它会打印错误信息、开始栈展开并退出程序。

```rust
fn drink(beverage: &str) {
    if beverage == "lemonade" {
        panic!("AAAaaaaa!!!!");
    }
    println!("Some refreshing {} is all I need.", beverage);
}

fn main() {
    drink("water");
    drink("lemonade");
    drink("still water");
}
```

## Option

`Option<T>` 用于表示值可能存在也可能不存在的情况。它有两个变体：

- `Some(T)`：找到了类型为 T 的元素
- `None`：未找到元素

### 显式处理（使用 match）

```rust
fn give_adult(drink: Option<&str>) {
    match drink {
        Some("lemonade") => println!("Yuck! Too sugary."),
        Some(inner) => println!("{}? How nice.", inner),
        None => println!("No drink? Oh well."),
    }
}
```

### 隐式处理（使用 unwrap）

```rust
fn drink(drink: Option<&str>) {
    let inside = drink.unwrap();
    if inside == "lemonade" {
        panic!("AAAaaaaa!!!!");
    }
    println!("I love {}s!!!!!", inside);
}
```

### 使用 expect

`expect` 允许提供自定义的 panic 消息：

```rust
let inside = drink.expect("Expected a drink to be present!");
```

## Result

`Result<T, E>` 是 `Option` 的更丰富版本，它描述可能的错误而非可能的不存在。

- `Ok(T)`：找到了类型为 T 的元素（预期结果）
- `Err(E)`：发现了类型为 E 的错误（非预期结果）

```rust
fn multiply(first_number_str: &str, second_number_str: &str) -> i32 {
    let first_number = first_number_str.parse::<i32>().unwrap();
    let second_number = second_number_str.parse::<i32>().unwrap();
    first_number * second_number
}
```

### 在 main 中使用 Result

```rust
use std::num::ParseIntError;

fn main() -> Result<(), ParseIntError> {
    let number_str = "10";
    let number = match number_str.parse::<i32>() {
        Ok(number) => number,
        Err(e) => return Err(e),
    };
    println!("{}", number);
    Ok(())
}
```

### 使用 `?` 运算符

`?` 运算符是 `match` 的语法糖，用于简化错误传播：

```rust
use std::num::ParseIntError;

fn parse_number(s: &str) -> Result<i32, ParseIntError> {
    let n: i32 = s.parse()?;
    Ok(n * 2)
}

fn main() -> Result<(), ParseIntError> {
    let result = parse_number("10")?;
    println!("Result: {}", result);
    Ok(())
}
```

## 多种错误类型

有时 `Option` 需要与 `Result` 交互，或者不同的 `Result` 类型需要交互。

```rust
fn double_first(vec: Vec<&str>) -> i32 {
    let first = vec.first().unwrap();
    2 * first.parse::<i32>().unwrap()
}
```

## 指南

- 使用 `panic!` 处理测试和不可恢复的错误
- 使用 `Option` 表示值是可选的或不存在不是错误
- 使用 `Result` 表示可能失败且调用者必须处理的情况
- 在生产代码中优先使用显式错误处理而非 `unwrap`
- 使用 `?` 运算符简化错误传播
