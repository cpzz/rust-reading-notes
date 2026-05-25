# 流程控制 (Flow of Control)

## if/else

Rust 的 `if/else` 条件表达式不需要括号包裹条件，但条件**必须**是 `bool` 类型，不会自动将非布尔类型转换为布尔值。

```rust
fn main() {
    let n = 5;

    if n % 2 == 0 {
        println!("n 是偶数");
    } else if n % 3 == 0 {
        println!("n 能被 3 整除");
    } else {
        println!("n 既不是偶数也不能被 3 整除");
    }

    // if 是表达式，可以用于赋值
    let condition = true;
    let value = if condition { 42 } else { 0 };
    println!("value = {}", value);
}
```

## loop

`loop` 用于创建无限循环，可以通过 `break` 跳出，`continue` 跳过当前迭代。

```rust
fn main() {
    let mut count = 0u32;

    loop {
        count += 1;
        if count == 3 {
            println!("跳过 3");
            continue;
        }
        println!("count = {}", count);
        if count == 5 {
            println("达到 5，退出循环");
            break;
        }
    }
}
```

`loop` 是表达式，`break` 可以返回值：

```rust
fn main() {
    let mut counter = 0;
    let result = loop {
        counter += 1;
        if counter == 10 {
            break counter * 2;
        }
    };
    println!("result = {}", result); // 20
}
```

### 循环标签

嵌套循环时，可以使用标签指定 `break` 或 `continue` 作用于哪个循环。标签以单引号开头（如 `'outer`、`'inner`）。

```rust
fn main() {
    let mut count = 0;
    'outer: loop {
        println!("进入外层循环");
        'inner: loop {
            println!("进入内层循环");
            count += 1;
            if count == 3 {
                println!("break 内层循环");
                break 'inner;
            }
            if count == 5 {
                println!("break 外层循环");
                break 'outer;
            }
        }
    }
    println!("最终 count = {}", count);
}
```

## while 循环

`while` 循环在条件为 `true` 时重复执行。

```rust
fn main() {
    let mut n = 3;
    while n > 0 {
        println!("{}!", n);
        n -= 1;
    }
    println("发射！");
}
```

## for 循环与区间

`for` 循环配合区间（range）使用是最常见的迭代方式。

```rust
fn main() {
    // a..b 是左闭右开区间 [a, b)
    for i in 0..5 {
        print!("{} ", i); // 0 1 2 3 4
    }
    println!();

    // a..=b 是闭区间 [a, b]
    for i in 0..=5 {
        print!("{} ", i); // 0 1 2 3 4 5
    }
    println!();
}
```

## for 循环与迭代器

Rust 的 `for` 循环本质上是迭代器语法糖。集合类型提供三种迭代方式：

### into_iter() — 消费迭代器

获取所有权，集合在迭代后不能再使用。

```rust
fn main() {
    let vec = vec![1, 2, 3, 4, 5];

    for val in vec.into_iter() {
        print!("{} ", val); // 1 2 3 4 5
    }
    // println!("{:?}", vec); // 编译错误：vec 所有权已转移
}
```

### iter() — 不可变引用迭代器

借用集合元素，集合在迭代后仍可使用。

```rust
fn main() {
    let vec = vec![1, 2, 3, 4, 5];

    for val in vec.iter() {
        print!("{} ", val); // 1 2 3 4 5
    }
    println!();
    println!("vec 仍然可用: {:?}", vec);
}
```

### iter_mut() — 可变引用迭代器

可变借用，可以修改集合中的元素。

```rust
fn main() {
    let mut vec = vec![1, 2, 3, 4, 5];

    for val in vec.iter_mut() {
        *val *= 2;
    }
    println!("{:?}", vec); // [2, 4, 6, 8, 10]
}
```

## match

`match` 是 Rust 中强大的模式匹配工具，类似 C 语言的 `switch`，但功能远强于它。

### 基础用法

```rust
fn main() {
    let number = 3;

    match number {
        1 => println!("一"),
        2 => println!("二"),
        3 => println!("三"),
        _ => println!("其他"), // _ 通配符匹配所有剩余情况
    }
}
```

### 解构

`match` 可以解构元组、结构体和枚举。

```rust
fn main() {
    // 解构元组
    let pair = (0, -2);
    match pair {
        (0, y) => println!("x = 0, y = {}", y),
        (x, 0) => println!("x = {}, y = 0", x),
        (x, y) => println!("x = {}, y = {}", x, y),
    }

    // 解构结构体
    struct Point {
        x: i32,
        y: i32,
    }
    let p = Point { x: 10, y: 20 };
    match p {
        Point { x, y: 0 } => println!("y 为 0, x = {}", x),
        Point { x: 0, y } => println!("x 为 0, y = {}", y),
        Point { x, y } => println!("x = {}, y = {}", x, y),
    }
}
```

### 守卫 (Guards)

守卫是 `match` 分支上的额外条件。

```rust
fn main() {
    let pair = (2, -2);

    match pair {
        (x, y) if x == y => println!("相等"),
        (x, y) if x + y == 0 => println!("互为相反数"),
        (x, _) if x % 2 == 0 => println!("x 是偶数"),
        _ => println!("没有匹配条件"),
    }
}
```

### 绑定 (@ 语法)

使用 `@` 可以将匹配到的值绑定到变量，同时进行模式匹配。

```rust
fn main() {
    match 42 {
        n @ 1..=50 => println!("在 1 到 50 之间: {}", n),
        n @ 51..=100 => println!("在 51 到 100 之间: {}", n),
        _ => println!("超出范围"),
    }

    // 结合解构使用
    struct Person {
        name: &'static str,
        age: u8,
    }
    let person = Person { name: "Alice", age: 30 };
    match person {
        p @ Person { age: 20..=35, .. } => {
            println!("年轻人 {} 年龄 {}", p.name, p.age);
        }
        Person { name, age } => {
            println!("{} 年龄 {}", name, age);
        }
    }
}
```

## if let

`if let` 是 `match` 的语法糖，用于只匹配一种模式的情况。

```rust
fn main() {
    let optional = Some(7);

    // 使用 match
    match optional {
        Some(i) => println!("匹配到值: {}", i),
        _ => (),
    }

    // 使用 if let 更简洁
    if let Some(i) = optional {
        println!("匹配到值: {}", i);
    }

    // 可以搭配 else
    let none: Option<i32> = None;
    if let Some(i) = none {
        println!("值: {}", i);
    } else {
        println!("没有值");
    }
}
```

## let-else

`let-else` 是模式匹配与提前返回/退出的结合。当模式不匹配时，执行 `else` 分支（必须发散，即 `!` 类型）。

```rust
fn main() {
    fn process_number(x: Option<i32>) -> i32 {
        // 如果匹配 Some(n)，则 n 绑定成功
        // 如果不匹配，执行 else 分支（必须返回或发散）
        let Some(n) = x else {
            panic!("没有值");
        };
        n * 2
    }

    println!("{}", process_number(Some(5)));  // 10
    // process_number(None);  // 会 panic
}
```

## while let

`while let` 是 `loop` + `match` 的语法糖，在模式匹配成功时持续循环。

```rust
fn main() {
    let mut stack = vec![1, 2, 3, 4, 5];

    // 当 stack.pop() 返回 Some 时持续循环
    while let Some(top) = stack.pop() {
        print!("{} ", top); // 5 4 3 2 1
    }
    println!();

    // 另一个例子：遍历迭代器
    let mut iter = 0..3;
    while let Some(n) = iter.next() {
        print!("{} ", n); // 0 1 2
    }
    println!();
}
```
