# 宏 (Macros)

Rust 提供了强大的宏系统，支持元编程。宏看起来像函数（名称以 `!` 结尾），但它们会展开为源代码，与程序的其余部分一起编译。

## 基本宏

```rust
macro_rules! say_hello {
    () => {
        println!("Hello!")
    };
}

fn main() {
    say_hello!()
}
```

## 为什么使用宏

1. **避免重复** — 避免为相似功能的不同类型重复代码
2. **领域特定语言** — 为特定目的定义特殊语法
3. **可变参数接口** — 接受可变数量的参数（如 `println!`）

## 语法

### 设计器 (Designators)

设计器指定宏参数应匹配的标记类型。

| 设计器 | 描述 |
|--------|------|
| `ident` | 标识符（如变量名） |
| `expr` | 表达式 |
| `ty` | 类型 |
| `literal` | 字面量（如 `"hello"`、`1`、`true`） |
| `path` | 类型路径（如 `std::collections::HashMap`） |
| `stmt` | 语句 |
| `block` | 语句块 |
| `pat` | 模式 |
| `tt` | 标记树（单个标记或匹配定界符内的标记） |

```rust
macro_rules! make_function {
    ($func_name:ident) => {
        fn $func_name() {
            println!("You called {}()", stringify!($func_name));
        }
    }
}

make_function!(foo);
make_function!(bar);

fn main() {
    foo();
    bar();
}
```

### 重载

宏可以有多个匹配分支来接受不同的参数模式。

```rust
macro_rules! calculate {
    (sum $e:expr, $f:expr) => {
        $e + $f
    };
    (product $e:expr, $f:expr) => {
        $e * $f
    };
}

fn main() {
    println!("Sum: {}", calculate!(sum 10, 20));
    println!("Product: {}", calculate!(product 10, 20));
}
```

### 重复

宏可以使用 `*`（零次或多次）或 `+`（一次或多次）的重复模式。

```rust
macro_rules! vec_str {
    ($($x:expr),*) => {
        {
            let mut temp_vec = Vec::new();
            $(temp_vec.push(format!("{}", $x));)*
            temp_vec
        }
    };
}

fn main() {
    let v = vec_str!(1, "hello", 3.14, true);
    println!("{:?}", v);
}
```

## DRY（避免重复）

宏帮助避免代码重复。

```rust
macro_rules! test_functions {
    ($($name:ident),*) => {
        $(
            #[test]
            fn $name() {
                assert!(true);
            }
        )*
    };
}

test_functions!(test_a, test_b, test_c);
```

## DSL（领域特定语言）

宏可以为特定领域创建自定义语法。

```rust
macro_rules! calculate {
    (eval $e:expr) => {
        {
            let val: i32 = $e;
            println!("{} = {}", stringify!($e), val);
        }
    };
}

fn main() {
    calculate!(eval 1 + 2 * 3);
    calculate!(eval (1 + 2) * 3);
}
```

## 可变参数

宏可以使用重复模式接受可变数量的参数。

```rust
macro_rules! print_all {
    ($($arg:expr),*) => {
        $(
            println!("{}", $arg);
        )*
    };
}

fn main() {
    print_all!(1, 2, 3, 4, 5);
}
```
