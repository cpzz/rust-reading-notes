# 函数与闭包 (Functions and Closures)

## 函数语法

Rust 函数使用 `fn` 关键字声明，参数需要标注类型，返回值类型在箭头 `->` 后指定。

```rust
// 无返回值
fn greet(name: &str) {
    println!("你好，{}！", name);
}

// 有返回值
fn add(x: i32, y: i32) -> i32 {
    x + y // 最后一个表达式作为返回值（不加分号）
}

// 提前返回使用 return
fn factorial(n: u32) -> u32 {
    if n == 0 {
        return 1;
    }
    n * factorial(n - 1)
}

fn main() {
    greet("Alice");
    println!("3 + 5 = {}", add(3, 5));
    println!("5! = {}", factorial(5));
}
```

## 关联函数 (Associated Functions)

关联函数是定义在类型上的函数，使用 `::` 语法调用。它们不接收 `self` 参数，通常用作构造函数。

```rust
struct Rectangle {
    width: f64,
    height: f64,
}

impl Rectangle {
    // 关联函数，不是方法
    fn new(width: f64, height: f64) -> Rectangle {
        Rectangle { width, height }
    }

    // 另一个关联函数
    fn square(size: f64) -> Rectangle {
        Rectangle { width: size, height: size }
    }
}

fn main() {
    let rect = Rectangle::new(10.0, 20.0);
    let square = Rectangle::square(15.0);
}
```

## 方法 (Methods)

方法是定义在类型上的函数，第一个参数是 `self`（或其变体），使用 `.` 语法调用。

```rust
struct Rectangle {
    width: f64,
    height: f64,
}

impl Rectangle {
    // 不可变借用：&self
    fn area(&self) -> f64 {
        self.width * self.height
    }

    // 可变借用：&mut self
    fn scale(&mut self, factor: f64) {
        self.width *= factor;
        self.height *= factor;
    }

    // 获取所有权：self（较少使用）
    fn into_tuple(self) -> (f64, f64) {
        (self.width, self.height)
    }
}

fn main() {
    let mut rect = Rectangle { width: 10.0, height: 20.0 };
    println!("面积: {}", rect.area());

    rect.scale(2.0);
    println!("缩放后面积: {}", rect.area());

    let tuple = rect.into_tuple();
    println!("转为元组: {:?}", tuple);
    // println!("{}", rect.area()); // 编译错误：rect 所有权已转移
}
```

## 闭包 (Closures)

闭包是可以捕获环境的匿名函数。使用 `|参数| 表达式` 语法。

```rust
fn main() {
    // 闭包定义
    let add_one = |x: i32| -> i32 { x + 1 };
    println!("{}", add_one(5)); // 6

    // 类型可以省略
    let add_two = |x| x + 2;
    println!("{}", add_two(5)); // 7

    // 多参数闭包
    let multiply = |x, y| x * y;
    println!("{}", multiply(3, 4)); // 12
}
```

### 捕获环境

闭包可以捕获其定义作用域中的变量。

```rust
fn main() {
    let x = 10;
    let add_x = |y| x + y; // 捕获 x
    println!("{}", add_x(5)); // 15
}
```

### Fn、FnMut、FnOnce 特质

闭包根据捕获方式实现以下三个特质之一：

| 特质 | 捕获方式 | 可调用次数 |
|------|---------|-----------|
| `FnOnce` | 获取所有权（move） | 一次 |
| `FnMut` | 可变借用 | 多次 |
| `Fn` | 不可变借用 | 多次 |

```rust
fn main() {
    // Fn：不可变借用
    let x = 5;
    let print_x = || println!("x = {}", x);
    print_x();
    print_x(); // 可以多次调用
    println!("x 仍然可用: {}", x);

    // FnMut：可变借用
    let mut count = 0;
    let mut increment = || {
        count += 1;
        println!("count = {}", count);
    };
    increment();
    increment();
    // println!("count = {}", count); // 编译错误：count 被可变借用

    // FnOnce：获取所有权
    let s = String::from("hello");
    let consume = || {
        drop(s);
    };
    consume();
    // consume(); // 编译错误：s 已被释放
    // println!("{}", s); // 编译错误：s 已被释放
}
```

### move 关键字

使用 `move` 关键字强制闭包获取捕获变量的所有权。

```rust
fn main() {
    let v = vec![1, 2, 3];

    // move 闭包获取 v 的所有权
    let closure = move || {
        println!("v: {:?}", v);
    };

    closure();
    // println!("{:?}", v); // 编译错误：v 所有权已转移给闭包
}
```

`move` 闭包常用于需要将闭包传递给新线程的场景：

```rust
use std::thread;

fn main() {
    let data = vec![1, 2, 3];

    thread::spawn(move || {
        println!("线程中: {:?}", data);
    }).join().unwrap();
}
```

## 高阶函数 (Higher Order Functions)

高阶函数是以函数作为参数或返回值的函数。Rust 的迭代器提供了丰富的高阶函数。

```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

    // 链式调用高阶函数
    let result: Vec<i32> = numbers
        .iter()
        .filter(|&&x| x % 2 == 0)    // 过滤偶数
        .map(|x| x * x)              // 平方
        .collect();

    println!("{:?}", result); // [4, 16, 36, 64, 100]

    // fold（归约）
    let sum = numbers.iter().fold(0, |acc, x| acc + x);
    println!("总和: {}", sum); // 55

    // 函数作为参数
    fn apply_twice<F>(f: F, x: i32) -> i32
    where
        F: Fn(i32) -> i32,
    {
        f(f(x))
    }

    let double = |x| x * 2;
    println!("{}", apply_twice(double, 5)); // 20

    // 函数作为返回值
    fn make_adder(x: i32) -> impl Fn(i32) -> i32 {
        move |y| x + y
    }

    let add_five = make_adder(5);
    println!("{}", add_five(10)); // 15
}
```

## 发散函数 (Diverging Functions)

发散函数使用 `!` 作为返回类型，表示该函数永远不会返回。它们用于导致程序崩溃或无限循环的场景。

```rust
// panic 是发散函数
fn diverging() -> ! {
    panic!("这个函数永远不会返回");
}

// 无限循环也是发散函数
fn forever() -> ! {
    loop {
        // 无限循环
    }
}

fn main() {
    // 发散函数可以用于任何需要返回值的上下文
    let x = if true { 42 } else { diverging() };
    println!("x = {}", x);

    // 常见的发散函数
    // panic!("出错了");
    // unimplemented!();
    // unreachable!();
    // todo!();

    fn example(n: i32) -> i32 {
        if n > 0 {
            n * 2
        } else {
            // 发散函数可以满足类型检查
            panic!("n 必须为正数");
        }
    }

    println!("{}", example(5));
}
```
