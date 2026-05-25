# 自定义类型 (Custom Types)

## struct 结构体

Rust 有三种结构体类型：C 风格结构体、元组结构体和单元结构体。

### C 风格结构体

最常用的结构体形式，字段有命名。

```rust
struct Person {
    name: String,
    age: u8,
    height_cm: f64,
}

fn main() {
    let alice = Person {
        name: String::from("Alice"),
        age: 30,
        height_cm: 165.0,
    };

    println!("{} 今年 {} 岁", alice.name, alice.age);

    // 结构体更新语法 .. 可以复用另一个实例的字段
    let bob = Person {
        name: String::from("Bob"),
        ..alice // 从 alice 继承 age 和 height_cm
    };
    println!("{} 今年 {} 岁", bob.name, bob.age);
}
```

### 元组结构体 (Tuple Struct)

字段没有名称，通过索引访问。

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);

    println!("black = ({}, {}, {})", black.0, black.1, black.2);
    println!("origin = ({}, {}, {})", origin.0, origin.1, origin.2);
}
```

### 单元结构体 (Unit Struct)

不包含任何字段，常用于标记类型。

```rust
struct Unit;

fn main() {
    let unit = Unit;
    // 单元结构体不占用内存空间
}
```

## enum 枚举

### C 风格枚举

```rust
enum Direction {
    North,
    South,
    East,
    West,
}

fn main() {
    let dir = Direction::East;

    match dir {
        Direction::North => println!("向北"),
        Direction::South => println!("向南"),
        Direction::East => println!("向东"),
        Direction::West => println!("向西"),
    }
}
```

### 带判别值的枚举

可以为枚举变体指定整型判别值。

```rust
enum Number {
    Zero = 0,
    One = 1,
    Two = 2,
}

fn main() {
    println!("Zero 的判别值: {}", Number::Zero as i32);
    println!("One 的判别值: {}", Number::One as i32);

    // 从整数转换为枚举
    let n = Number::One as i32;
    println!("n = {}", n);
}
```

### 复合枚举 (带数据)

枚举变体可以携带不同类型的数据。

```rust
enum Message {
    Quit,                       // 无数据
    Move { x: i32, y: i32 },   // 匿名结构体
    Write(String),              // 元组结构体
    ChangeColor(i32, i32, i32), // 元组结构体
}

fn main() {
    let msgs = vec![
        Message::Quit,
        Message::Move { x: 10, y: 20 },
        Message::Write(String::from("Hello")),
        Message::ChangeColor(255, 0, 0),
    ];

    for msg in msgs {
        process_message(msg);
    }
}

fn process_message(msg: Message) {
    match msg {
        Message::Quit => println!("退出"),
        Message::Move { x, y } => println!("移动到 ({}, {})", x, y),
        Message::Write(text) => println!("写入: {}", text),
        Message::ChangeColor(r, g, b) => println!("颜色: ({}, {}, {})", r, g, b),
    }
}
```

## 枚举的模式匹配

枚举与 `match` 结合是 Rust 中最强大的模式之一。

```rust
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter,
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}

// Option 枚举是标准库中最常用的枚举
fn main() {
    let some_number = Some(5);
    let no_number: Option<i32> = None;

    match some_number {
        Some(n) => println!("有值: {}", n),
        None => println!("没有值"),
    }

    // if let 简化单模式匹配
    if let Some(n) = some_number {
        println!("值: {}", n);
    }
}
```

## type 别名

使用 `type` 关键字为已有类型创建别名。

```rust
// 为复杂类型创建别名
type Kilometers = i32;
type Thunk = Box<dyn Fn() + Send + 'static>;

fn main() {
    let distance: Kilometers = 100;
    println!("距离: {} 公里", distance);

    // 别名常用于 Result 类型
    type Result<T> = std::result::Result<T, std::io::Error>;
}
```

## const 和 static

### const

`const` 声明编译时常量，必须标注类型，值在编译时确定。

```rust
const MAX_POINTS: u32 = 100_000;
const PI: f64 = 3.1415926535;

fn main() {
    println!("最大值: {}", MAX_POINTS);
    println!("圆周率: {}", PI);

    // const 可以用于数组长度等编译期上下文
    let arr: [i32; MAX_POINTS as usize] = [0; 100_000];
    println!("数组长度: {}", arr.len());
}
```

### static

`static` 声明全局变量，具有固定的内存地址。

```rust
static APP_NAME: &str = "My Application";
static VERSION: &str = "1.0.0";

fn main() {
    println!("{} v{}", APP_NAME, VERSION);
}
```

### 可变静态变量 (mutable static)

可变静态变量是不安全的，访问和修改需要使用 `unsafe` 块。

```rust
static mut COUNTER: u32 = 0;

fn add_to_counter(val: u32) {
    unsafe {
        COUNTER += val;
    }
}

fn main() {
    add_to_counter(5);
    add_to_counter(10);

    unsafe {
        println!("COUNTER = {}", COUNTER);
    }
}
```

> **注意**：在多线程环境下访问可变静态变量会导致数据竞争，应优先使用 `std::sync::Mutex` 等线程安全机制。
