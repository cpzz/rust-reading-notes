# 泛型 (Generics)

## 类型参数 \<T\>

泛型允许在定义函数、结构体、枚举和特质时使用类型参数，使代码可以适用于多种类型。

```rust
// 泛型结构体
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let integer_point = Point { x: 5, y: 10 };
    let float_point = Point { x: 1.0, y: 4.0 };
    let string_point = Point { x: "hello", y: "world" };

    println!("integer: ({}, {})", integer_point.x, integer_point.y);
    println!("float: ({}, {})", float_point.x, float_point.y);
    println!("string: ({}, {})", string_point.x, string_point.y);
}
```

多个类型参数：

```rust
struct Pair<T, U> {
    first: T,
    second: U,
}

fn main() {
    let pair = Pair {
        first: 42,
        second: String::from("answer"),
    };
    println!("({}, {})", pair.first, pair.second);
}
```

## 泛型函数

函数也可以使用泛型参数。

```rust
// 泛型函数：返回两个值中较大的
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}

fn main() {
    let numbers = vec![34, 50, 25, 100, 65];
    println!("最大数字: {}", largest(&numbers));

    let chars = vec!['y', 'm', 'a', 'q'];
    println!("最大字符: {}", largest(&chars));

    let strings = vec![String::from("apple"), String::from("banana"), String::from("cherry")];
    println!("最大字符串: {}", largest(&strings));
}
```

## 泛型特质

特质也可以使用泛型参数。

```rust
trait Container<T> {
    fn get(&self) -> &T;
    fn set(&mut self, value: T);
}

struct Box<T> {
    value: T,
}

impl<T> Container<T> for Box<T> {
    fn get(&self) -> &T {
        &self.value
    }

    fn set(&mut self, value: T) {
        self.value = value;
    }
}

fn main() {
    let mut my_box = Box { value: 42 };
    println!("值: {}", my_box.get());
    my_box.set(100);
    println!("新值: {}", my_box.get());
}
```

## 泛型实现 (impl\<T\>)

为泛型类型实现方法时，需要在 `impl` 后声明类型参数。

```rust
struct Point<T> {
    x: T,
    y: T,
}

// 为所有 Point<T> 实现的方法
impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }

    fn y(&self) -> &T {
        &self.y
    }
}

// 仅为 Point<f64> 实现的方法
impl Point<f64> {
    fn distance_from_origin(&self) -> f64 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}

fn main() {
    let p = Point { x: 5, y: 10 };
    println!("p.x = {}", p.x());

    let f = Point { x: 3.0, y: 4.0 };
    println!("距离原点: {}", f.distance_from_origin());
}
```

## 约束 (T: Trait)

使用约束可以限制泛型类型必须实现某些特质。

```rust
use std::fmt::Display;

// 约束 T 必须实现 Display
fn print_value<T: Display>(value: T) {
    println!("值: {}", value);
}

// 约束 T 必须实现 Display 和 Clone
fn print_and_clone<T: Display + Clone>(value: T) -> (T, String) {
    let display_str = format!("{}", value);
    (value.clone(), display_str)
}

fn main() {
    print_value(42);
    print_value("hello");
    print_value(3.14);

    let (cloned, display) = print_and_clone(String::from("Rust"));
    println!("克隆: {}, 显示: {}", cloned, display);
}
```

## 多重约束

使用 `+` 语法指定多个特质约束。

```rust
use std::fmt::{Debug, Display};

struct Pair<T> {
    first: T,
    second: T,
}

// 多重约束：T 必须同时实现 Debug 和 Display
impl<T: Debug + Display> Pair<T> {
    fn print(&self) {
        println!("first: {}, second: {}", self.first, self.second);
    }

    fn debug(&self) {
        println!("first: {:?}, second: {:?}", self.first, self.second);
    }
}

fn main() {
    let pair = Pair { first: 10, second: 20 };
    pair.print();
    pair.debug();
}
```

## where 子句

当约束较多时，使用 `where` 子句可以让代码更清晰。

```rust
use std::fmt::Debug;

// 使用 where 子句
fn compare_and_print<T, U>(a: T, b: U)
where
    T: Debug + PartialEq,
    U: Debug + PartialEq,
{
    if a == b {
        println!("{:?} 等于 {:?}", a, b);
    } else {
        println!("{:?} 不等于 {:?}", a, b);
    }
}

struct ComplexType<T, U>
where
    T: Debug + Clone,
    U: Debug + Clone,
{
    data: T,
    extra: U,
}

impl<T, U> ComplexType<T, U>
where
    T: Debug + Clone,
    U: Debug + Clone,
{
    fn new(data: T, extra: U) -> Self {
        ComplexType { data, extra }
    }

    fn print(&self)
    where
        T: Debug,
        U: Debug,
    {
        println!("data: {:?}, extra: {:?}", self.data, self.extra);
    }
}

fn main() {
    compare_and_print(5, 5);
    compare_and_print("hello", "world");

    let ct = ComplexType::new(42, String::from("test"));
    ct.print();
}
```

## New Type 惯用法

New Type 模式通过包装已有类型来创建新类型，从而利用类型系统提供更强的类型安全。

```rust
// New Type 惯用法：包装一个类型
struct Meters(f64);
struct Kilometers(f64);

impl Meters {
    fn to_kilometers(&self) -> Kilometers {
        Kilometers(self.0 / 1000.0)
    }
}

impl Kilometers {
    fn to_meters(&self) -> Meters {
        Meters(self.0 * 1000.0)
    }
}

fn calculate_distance(m: Meters) -> Meters {
    Meters(m.0 * 2.0)
}

fn main() {
    let distance = Meters(5000.0);
    let result = calculate_distance(distance);
    println!("距离: {} 米", result.0);
    println!("距离: {} 公里", result.to_kilometers().0);

    // 类型安全：不能混用 Meters 和 Kilometers
    // calculate_distance(Kilometers(5.0)); // 编译错误
}
```

New Type 模式也常用于实现外部特质：

```rust
use std::fmt;

// 为外部类型实现外部特质
struct Wrapper(Vec<String>);

impl fmt::Display for Wrapper {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "[{}]", self.0.join(", "))
    }
}

fn main() {
    let w = Wrapper(vec![String::from("hello"), String::from("world")]);
    println!("w = {}", w);
}
```

## 关联类型

关联类型是特质定义中的占位类型，实现特质时需要指定具体类型。

```rust
trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;
}

struct Counter {
    count: u32,
}

impl Counter {
    fn new() -> Counter {
        Counter { count: 0 }
    }
}

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        self.count += 1;
        if self.count <= 5 {
            Some(self.count)
        } else {
            None
        }
    }
}

fn main() {
    let mut counter = Counter::new();
    while let Some(value) = counter.next() {
        println!("{}", value);
    }
}
```

关联类型 vs 泛型特质：

```rust
// 使用关联类型（每个类型只能实现一次）
trait Contains {
    type A;
    type B;

    fn contains(&self, _: &Self::A, _: &Self::B) -> bool;
    fn first(&self) -> &Self::A;
    fn last(&self) -> &Self::B;
}

struct Container(i32, i32);

impl Contains for Container {
    type A = i32;
    type B = i32;

    fn contains(&self, a: &i32, b: &i32) -> bool {
        &self.0 == a && &self.1 == b
    }

    fn first(&self) -> &i32 {
        &self.0
    }

    fn last(&self) -> &i32 {
        &self.1
    }
}

// 使用关联类型的函数签名更简洁
fn difference<C: Contains>(container: &C) -> i32 {
    container.last() - container.first()
}

fn main() {
    let container = Container(10, 20);
    println!("差值: {}", difference(&container));
}
```

## Phantom Type Parameters (PhantomData)

`PhantomData` 是一个零大小的标记类型，用于在泛型中模拟类型参数，即使该类型并未实际使用。

```rust
use std::marker::PhantomData;

// 幻影类型参数：用于在类型层面区分不同状态
struct PhantomTuple<A, B> {
    first: A,
    phantom: PhantomData<B>,
}

// 使用 PhantomData 模拟所有权
struct OwnedPtr<T> {
    ptr: *const T,
    _marker: PhantomData<T>,
}

// 类型状态模式
struct Door<State> {
    _state: PhantomData<State>,
}

struct Open;
struct Closed;

impl Door<Closed> {
    fn open(self) -> Door<Open> {
        Door { _state: PhantomData }
    }
}

impl Door<Open> {
    fn close(self) -> Door<Closed> {
        Door { _state: PhantomData }
    }
}

fn main() {
    // PhantomData 示例
    let _tuple: PhantomTuple<u32, f64> = PhantomTuple {
        first: 42,
        phantom: PhantomData,
    };

    // 类型状态模式：编译时确保状态转换的正确性
    let door = Door::<Closed> { _state: PhantomData };
    // door.close(); // 编译错误：Closed 门不能再次关闭
    let door = door.open();
    // door.open(); // 编译错误：Open 门不能再次打开
    let door = door.close();
    println!("门的状态转换成功");
}
```

`PhantomData` 的常见用途：

```rust
use std::marker::PhantomData;

// 1. 标记协变/逆变/不变关系
struct Covariant<'a, T: ?Sized> {
    reference: &'a T, // &'a T 对 T 是协变的
}

struct Invariant<'a, T: ?Sized> {
    reference: &'a mut T, // &'a mut T 对 T 是不变的
}

// 2. 在原始指针中模拟所有权
struct RawVec<T> {
    ptr: *mut T,
    len: usize,
    cap: usize,
    _marker: PhantomData<T>, // 告诉编译器我们拥有 T
}

impl<T> RawVec<T> {
    fn new() -> Self {
        RawVec {
            ptr: std::ptr::null_mut(),
            len: 0,
            cap: 0,
            _marker: PhantomData,
        }
    }
}

// 3. 在外部类型中标记内部类型关系
struct ForeignWrapper<T> {
    inner: usize,
    _marker: PhantomData<T>,
}

fn main() {
    let _cov: Covariant<str> = Covariant { reference: "hello" };
    let _vec: RawVec<u32> = RawVec::new();
    let _wrap: ForeignWrapper<String> = ForeignWrapper {
        inner: 42,
        _marker: PhantomData,
    };
}
```
