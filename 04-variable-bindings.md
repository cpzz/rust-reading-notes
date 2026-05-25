# 变量绑定 (Variable Bindings)

在 Rust 中，变量通过 `let` 关键字进行绑定。变量绑定与许多语言中的"变量赋值"有所不同——Rust 的变量绑定涉及所有权、可变性和作用域等核心概念。

---

## `let` 绑定

使用 `let` 关键字将值绑定到变量名。

```rust
fn main() {
    let x = 42;          // 绑定整数
    let name = "Rust";   // 绑定字符串切片
    let pi = 3.14159;    // 绑定浮点数

    println!("x = {}, name = {}, pi = {}", x, name, pi);
}
```

### 类型标注

可以在变量名后添加类型标注来显式指定类型。

```rust
fn main() {
    let x: i32 = 42;
    let name: &str = "Rust";
    let pi: f64 = 3.14159;

    println!("x = {}, name = {}, pi = {}", x, name, pi);
}
```

---

## 可变性 `let mut`

Rust 中的变量默认是不可变的（immutable）。使用 `mut` 关键字使变量可变。

```rust
fn main() {
    let x = 42;
    // x = 43;  // 编译错误：不能对不可变变量赋值两次

    let mut y = 42;
    println!("y = {}", y);

    y = 43;  // 可以修改
    println!("y = {}", y);

    y += 1;  // 复合赋值
    println!("y = {}", y);
}
```

---

## 未使用变量 `_`

使用下划线前缀来抑制编译器对未使用变量的警告。

```rust
fn main() {
    let _unused = 42;       // 以下划线开头，编译器不会警告
    let _ = 100;            // 完全忽略该值，甚至不绑定名称

    // let unused = 42;     // 编译警告：未使用的变量
}
```

---

## 作用域与遮蔽

### 作用域 (Scope)

变量绑定具有作用域，作用域由花括号 `{}` 界定。变量在其作用域结束时被销毁。

```rust
fn main() {
    let outer = "外部变量";

    {
        let inner = "内部变量";
        println!("内部: {}", inner);
        println!("外部: {}", outer);  // 可以访问外部变量
    }

    // println!("{}", inner);  // 编译错误：inner 已超出作用域

    println!("外部: {}", outer);
}
```

### 变量遮蔽 (Shadowing)

Rust 允许在同一作用域中声明同名变量，新变量会遮蔽（shadow）旧变量。遮蔽与 `mut` 不同——遮蔽会创建一个全新的变量绑定。

```rust
fn main() {
    let x = 5;
    println!("初始值: {}", x);

    let x = x + 1;  // 遮蔽，创建新的绑定
    println!("遮蔽后: {}", x);

    // 遮蔽可以改变类型
    let x = "现在是一个字符串";
    println!("类型改变: {}", x);

    let x = 3.14;
    println!("又变了: {}", x);
}
```

#### 遮蔽 vs `mut`

遮蔽和 `mut` 有本质区别：

```rust
fn main() {
    // 使用 mut - 只能改变值，不能改变类型
    let mut x = 42;
    x = 43;
    // x = "hello";  // 编译错误：类型不匹配

    // 使用遮蔽 - 可以改变类型
    let y = 42;
    let y = "hello";  // 合法：创建了新的 String 绑定
    println!("y = {}", y);
}
```

#### 内部作用域遮蔽

```rust
fn main() {
    let x = 42;

    {
        let x = "内部遮蔽";  // 仅在此作用域内有效
        println!("内部: {}", x);
    }

    println!("外部: {}", x);  // 仍然是 42

    let x = "外部遮蔽";
    println!("外部遮蔽后: {}", x);
}
```

---

## 先声明后初始化

Rust 允许先声明变量，稍后再初始化。但在使用之前必须完成初始化。

```rust
fn main() {
    let x: i32;

    // println!("{}", x);  // 编译错误：使用了未初始化的变量

    x = 42;  // 初始化
    println!("x = {}", x);

    // 条件初始化
    let y: i32;
    let condition = true;

    if condition {
        y = 10;
    } else {
        y = 20;
    }

    println!("y = {}", y);
}
```

---

## 解构绑定

`let` 绑定支持模式匹配，可以从复合类型中解构出值。

```rust
fn main() {
    // 元组解构
    let (a, b, c) = (1, 2.0, 'R');
    println!("a = {}, b = {}, c = {}", a, b, c);

    // 使用 _ 忽略某些值
    let (_, second, _) = (1, 2, 3);
    println!("second = {}", second);

    // 数组解构
    let [x, y, z] = [10, 20, 30];
    println!("x = {}, y = {}, z = {}", x, y, z);

    // 结构体解构
    struct Point { x: i32, y: i32 }
    let p = Point { x: 5, y: 10 };
    let Point { x: px, y: py } = p;
    println!("px = {}, py = {}", px, py);
}
```

---

## 常量与静态变量

虽然不属于变量绑定，但常量和静态变量也使用类似 `let` 的语法。

```rust
// 常量 - 编译时求值，必须标注类型
const MAX_POINTS: u32 = 100_000;
const PI: f64 = 3.1415926535;

// 静态变量 - 类似常量但有固定内存地址
static APP_NAME: &str = "Rust App";
static mut COUNTER: u32 = 0;  // 可变静态变量不安全

fn main() {
    println!("MAX_POINTS = {}", MAX_POINTS);
    println!("PI = {}", PI);
    println!("APP_NAME = {}", APP_NAME);
}
```

---

## 总结

| 概念 | 语法 | 说明 |
|------|------|------|
| 不可变绑定 | `let x = value` | 默认，值不可修改 |
| 可变绑定 | `let mut x = value` | 值可修改 |
| 类型标注 | `let x: Type = value` | 显式指定类型 |
| 未使用变量 | `let _x = value` | 抑制未使用警告 |
| 完全忽略 | `let _ = value` | 不绑定名称 |
| 变量遮蔽 | `let x = ...; let x = ...` | 同名变量重新绑定 |
| 先声明后初始化 | `let x; ... x = value;` | 声明与初始化分离 |
| 解构绑定 | `let (a, b) = (1, 2)` | 从复合类型中提取值 |
