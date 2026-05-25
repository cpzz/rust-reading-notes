# 特质 (Traits)

## 基本定义与实现

特质定义了一组方法签名，类型可以实现特质来提供这些方法的具体行为。

```rust
trait Speak {
    fn speak(&self) -> String;
}

struct Dog {
    name: String,
}

struct Cat {
    name: String,
}

impl Speak for Dog {
    fn speak(&self) -> String {
        format!("{} 说: 汪汪！", self.name)
    }
}

impl Speak for Cat {
    fn speak(&self) -> String {
        format!("{} 说: 喵喵！", self.name)
    }
}

fn main() {
    let dog = Dog { name: String::from("旺财") };
    let cat = Cat { name: String::from("咪咪") };

    println!("{}", dog.speak());
    println!("{}", cat.speak());
}
```

## 默认方法实现

特质可以提供默认的方法实现，类型可以选择覆盖。

```rust
trait Greet {
    fn greet(&self) -> String {
        String::from("你好！")
    }

    fn greet_formal(&self) -> String {
        format!("尊敬的先生/女士，{}", self.greet())
    }
}

struct Person {
    name: String,
}

impl Greet for Person {
    fn greet(&self) -> String {
        format!("你好，我是{}！", self.name)
    }
}

struct Robot;

impl Greet for Robot {} // 使用默认实现

fn main() {
    let person = Person { name: String::from("Alice") };
    let robot = Robot;

    println!("{}", person.greet());
    println!("{}", person.greet_formal());
    println!("{}", robot.greet());
}
```

## Derive 派生

Rust 可以通过 `#[derive]` 属性自动实现一些常用特质。

```rust
// Debug: 使用 {:?} 格式化输出
// Clone: 创建类型的副本
// Copy: 按位复制（隐式复制而非移动）
// PartialEq: 相等比较 ==
// Eq: 完全相等（需要 PartialEq 作为前提）
// PartialOrd: 部分排序 < <= > >=
// Ord: 完全排序
// Hash: 哈希计算
// Default: 默认值

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash, Default)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 10, y: 20 };
    let p2 = p1; // Copy，不是移动
    println!("p1: {:?}, p2: {:?}", p1, p2);

    let p3 = Point::default();
    println!("默认点: {:?}", p3);

    println!("p1 == p2: {}", p1 == p2);
    println!("p1 < Point { x: 5, y: 5 }: {}", p1 < Point { x: 5, y: 5 });
}
```

## 返回特质与动态分发 (dyn)

当函数需要返回实现了某个特质的类型时，可以使用 `dyn` 关键字进行动态分发。

```rust
trait Animal {
    fn make_sound(&self) -> String;
}

struct Dog;
struct Cat;

impl Animal for Dog {
    fn make_sound(&self) -> String {
        String::from("汪汪")
    }
}

impl Animal for Cat {
    fn make_sound(&self) -> String {
        String::from("喵喵")
    }
}

// 返回 Box<dyn Trait> 实现动态分发
fn get_animal(choice: u8) -> Box<dyn Animal> {
    match choice {
        1 => Box::new(Dog),
        2 => Box::new(Cat),
        _ => panic!("未知选择"),
    }
}

fn main() {
    let animals: Vec<Box<dyn Animal>> = vec![get_animal(1), get_animal(2)];

    for animal in animals {
        println!("{}", animal.make_sound());
    }
}
```

## 运算符重载

通过实现 `std::ops` 中的特质，可以为自定义类型重载运算符。

```rust
use std::ops::Add;

#[derive(Debug, Clone, Copy, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

impl Add for Point {
    type Output = Point;

    fn add(self, other: Point) -> Point {
        Point {
            x: self.x + other.x,
            y: self.y + other.y,
        }
    }
}

// 为不同泛型参数实现 Add
impl Add<i32> for Point {
    type Output = Point;

    fn add(self, other: i32) -> Point {
        Point {
            x: self.x + other,
            y: self.y + other,
        }
    }
}

fn main() {
    let p1 = Point { x: 1, y: 2 };
    let p2 = Point { x: 3, y: 4 };

    let p3 = p1 + p2;
    println!("{:?}", p3); // Point { x: 4, y: 6 }

    let p4 = p3 + 10;
    println!("{:?}", p4); // Point { x: 14, y: 16 }
}
```

其他可重载的运算符：

```rust
use std::ops::{Sub, Mul, Div, Neg, Index};

#[derive(Debug, Clone, Copy)]
struct Vector2D {
    x: f64,
    y: f64,
}

impl Sub for Vector2D {
    type Output = Vector2D;

    fn sub(self, other: Vector2D) -> Vector2D {
        Vector2D { x: self.x - other.x, y: self.y - other.y }
    }
}

impl Neg for Vector2D {
    type Output = Vector2D;

    fn neg(self) -> Vector2D {
        Vector2D { x: -self.x, y: -self.y }
    }
}
```

## Drop 特质

`Drop` 特质定义了值离开作用域时的清理逻辑。

```rust
struct DatabaseConnection {
    url: String,
}

impl Drop for DatabaseConnection {
    fn drop(&mut self) {
        println!("关闭数据库连接: {}", self.url);
    }
}

fn main() {
    let _conn = DatabaseConnection {
        url: String::from("postgres://localhost/mydb"),
    };
    println!("使用数据库连接...");
    // _conn 离开作用域时自动调用 drop
}
```

## Iterator 特质

实现 `Iterator` 特质可以创建自定义迭代器。

```rust
struct Fibonacci {
    curr: u64,
    next: u64,
}

impl Fibonacci {
    fn new() -> Fibonacci {
        Fibonacci { curr: 0, next: 1 }
    }
}

impl Iterator for Fibonacci {
    type Item = u64;

    fn next(&mut self) -> Option<Self::Item> {
        let current = self.curr;

        self.curr = self.next;
        self.next = current + self.next;

        Some(current)
    }
}

fn main() {
    let fib = Fibonacci::new();

    // 使用迭代器方法
    let first_ten: Vec<u64> = fib.take(10).collect();
    println!("前 10 个斐波那契数: {:?}", first_ten);

    // 过滤和映射
    let even_fib: Vec<u64> = Fibonacci::new()
        .filter(|x| x % 2 == 0)
        .take(5)
        .collect();
    println!("前 5 个偶数斐波那契数: {:?}", even_fib);
}
```

## impl Trait 语法

`impl Trait` 可以在参数和返回值位置使用，简化泛型代码。

```rust
use std::fmt::Display;

// 参数位置的 impl Trait
fn greet(name: impl Display) {
    println!("你好，{}！", name);
}

// 返回值位置的 impl Trait
fn create_displayable() -> impl Display {
    String::from("Hello, World!")
}

// 结合使用
fn format_pair(a: impl Display, b: impl Display) -> impl Display {
    format!("({}, {})", a, b)
}

fn main() {
    greet("Alice");
    greet(42);

    let s = create_displayable();
    println!("{}", s);

    let pair = format_pair("x", 100);
    println!("{}", pair);
}
```

## Clone 特质

`Clone` 特质允许显式创建类型的副本。

```rust
#[derive(Clone, Debug)]
struct Person {
    name: String,
    age: u8,
}

fn main() {
    let alice = Person {
        name: String::from("Alice"),
        age: 30,
    };

    // 显式克隆
    let bob = alice.clone();
    println!("alice: {:?}", alice);
    println!("bob: {:?}", bob);

    // 自定义 Clone 实现
    struct UniqueId {
        id: u32,
    }

    impl Clone for UniqueId {
        fn clone(&self) -> Self {
            println!("克隆 UniqueId: {}", self.id);
            UniqueId { id: self.id }
        }
    }

    let uid = UniqueId { id: 1 };
    let uid2 = uid.clone();
}
```

## Supertrait (特质继承)

一个特质可以继承另一个特质的约束。

```rust
trait Printable {
    fn print(&self);
}

trait DebugPrintable: Printable {
    fn debug_print(&self);
}

struct Point {
    x: i32,
    y: i32,
}

impl Printable for Point {
    fn print(&self) {
        println!("({}, {})", self.x, self.y);
    }
}

impl DebugPrintable for Point {
    fn debug_print(&self) {
        println!("Point {{ x: {}, y: {} }}", self.x, self.y);
    }
}

fn show_item(item: &impl DebugPrintable) {
    item.print();
    item.debug_print();
}

fn main() {
    let p = Point { x: 10, y: 20 };
    show_item(&p);
}
```

## 同名方法的消歧

当一个类型实现了多个有同名方法的特质时，需要使用完全限定语法来消歧。

```rust
trait Foo {
    fn method(&self) -> String;
}

trait Bar {
    fn method(&self) -> String;
}

struct MyType;

impl Foo for MyType {
    fn method(&self) -> String {
        String::from("Foo::method")
    }
}

impl Bar for MyType {
    fn method(&self) -> String {
        String::from("Bar::method")
    }
}

// 直接实现的方法
impl MyType {
    fn method(&self) -> String {
        String::from("MyType::method")
    }
}

fn main() {
    let value = MyType;

    // 默认调用直接实现的方法
    println!("{}", value.method()); // MyType::method

    // 使用完全限定语法调用特质方法
    println!("{}", <MyType as Foo>::method(&value)); // Foo::method
    println!("{}", <MyType as Bar>::method(&value)); // Bar::method

    // 也可以使用变量类型注解
    let foo_ref: &dyn Foo = &value;
    println!("{}", foo_ref.method()); // Foo::method

    let bar_ref: &dyn Bar = &value;
    println!("{}", bar_ref.method()); // Bar::method
}
```
