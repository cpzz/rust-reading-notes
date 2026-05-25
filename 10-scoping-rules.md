# 作用域与所有权 (Scoping and Ownership)

## RAII (Resource Acquisition Is Initialization)

Rust 的变量不仅持有数据，还拥有资源。当变量离开作用域时，资源会被自动释放。这种模式称为 RAII。

```rust
struct Person {
    name: String,
}

impl Person {
    fn new(name: &str) -> Person {
        Person { name: String::from(name) }
    }
}

fn main() {
    let alice = Person::new("Alice");
    // alice 在这里被使用
    println!("{}", alice.name);
    // alice 在作用域结束时自动释放
} // alice 的析构函数在这里被调用
```

## Drop 特质

`Drop` 特质定义了当值离开作用域时执行的清理逻辑。Rust 会自动为大多数类型实现 `Drop`，但也可以手动实现。

```rust
struct Droppable {
    name: &'static str,
}

impl Drop for Droppable {
    fn drop(&mut self) {
        println!("释放资源: {}", self.name);
    }
}

fn main() {
    let _a = Droppable { name: "A" };
    {
        let _b = Droppable { name: "B" };
        println("在内部作用域中");
    } // B 在这里被释放
    println("在外部作用域中");
    // 使用 drop 函数提前释放
    drop(_a);
    println("A 已被提前释放");
} // _a 已经被释放，不会再次调用 drop
```

## 所有权与移动

在 Rust 中，每个值有且只有一个所有者。当赋值或传参时，所有权会发生转移（移动）。

### 堆与栈

```rust
fn main() {
    // 栈上的数据：实现了 Copy 特质的类型
    let x = 5;
    let y = x; // 复制，不是移动
    println!("x = {}, y = {}", x, y); // 两者都可用

    // 堆上的数据：没有实现 Copy 特质的类型
    let s1 = String::from("hello");
    let s2 = s1; // 移动，s1 的所有权转移到 s2
    // println!("{}", s1); // 编译错误：s1 所有权已转移
    println!("{}", s2); // s2 是新的所有者
}
```

### Copy 类型

实现了 `Copy` 特质的类型在赋值时会被复制而非移动。基本类型和只包含基本类型的元组是 `Copy` 的。

```rust
fn main() {
    // 标量类型都是 Copy 的
    let a: i32 = 42;
    let b = a; // 复制
    println!("a = {}, b = {}", a, b); // 两者都可用

    // 元组包含 Copy 元素时也是 Copy 的
    let t1 = (1, 2, 3);
    let t2 = t1; // 复制
    println!("t1: {:?}, t2: {:?}", t1, t2);

    // 包含 String 的元组不是 Copy 的
    let t3 = (1, String::from("hello"));
    let t4 = t3; // 移动
    // println!("{:?}", t3); // 编译错误
}
```

### 移动后的可变性变化

所有权转移后，新绑定可以改变可变性。

```rust
fn main() {
    let immutable = String::from("hello");
    // immutable.push_str(" world"); // 编译错误：不可变

    let mut mutable = immutable; // 所有权转移，可变性改变
    mutable.push_str(" world");
    println!("{}", mutable);
}
```

### 部分移动

解构时可以部分移动结构体或枚举的字段。

```rust
struct Person {
    name: String,
    age: u8,
}

fn main() {
    let person = Person {
        name: String::from("Alice"),
        age: 30,
    };

    // 部分移动：name 被移出，age 被复制
    let Person { name, age } = person;
    // println!("{}", person.name); // 编译错误：name 已被移动
    println!("age = {}", person.age); // age 是 Copy 类型，仍然可用
    println!("name = {}", name);
}
```

使用 `ref` 关键字可以借用而非移动：

```rust
fn main() {
    let person = Person {
        name: String::from("Bob"),
        age: 25,
    };

    // 使用 ref 借用，而非移动
    let Person { ref name, age } = person;
    println!("name = {}, age = {}", name, age);
    println!("person.name = {}", person.name); // 仍然可用
}
```

## 借用 (&T)

借用允许在不获取所有权的情况下访问数据。借用通过引用实现。

```rust
fn calculate_length(s: &String) -> usize {
    s.len()
} // s 离开作用域，但因为是借用，不释放资源

fn main() {
    let s = String::from("hello");
    let len = calculate_length(&s); // 借用 s
    println!("'{}' 的长度是 {}", s, len); // s 仍然可用
}
```

## 可变借用 (&mut T)

可变借用允许修改借用的数据。

```rust
fn main() {
    let mut s = String::from("hello");

    // 可变借用
    change(&mut s);
    println!("{}", s); // "hello world"
}

fn change(s: &mut String) {
    s.push_str(" world");
}
```

## 借用规则

Rust 的借用检查器强制执行以下规则：

1. 同一时间只能有一个可变引用，或者多个不可变引用。
2. 引用必须始终有效。

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;     // 不可变借用
    let r2 = &s;     // 多个不可变借用是允许的
    println!("{} 和 {}", r1, r2);
    // r1 和 r2 在这里之后不再使用

    let r3 = &mut s; // 可变借用，因为之前的不可变引用已不再使用
    r3.push_str(" world");
    println!("{}", r3);
}
```

## Freeze

当数据被不可变借用时，数据会被"冻结"，不能通过所有者修改。

```rust
fn main() {
    let mut data = 10;

    let _ref1 = &data;   // 不可变借用，data 被冻结
    // data += 5;        // 编译错误：data 被不可变借用
    println!("{}", _ref1);

    // 不可变引用不再使用后，冻结解除
    data += 5;
    println!("{}", data);
}
```

## 别名 (Aliasing)

多个不可变引用可以同时存在，这称为别名。

```rust
fn main() {
    let data = vec![1, 2, 3, 4, 5];

    let a = &data;
    let b = &data;
    let c = &data;

    // 多个不可变引用同时存在
    println!("a: {:?}, b: {:?}, c: {:?}", a, b, c);
}
```

## ref 关键字

在模式匹配中，`ref` 关键字用于创建引用而非移动值。

```rust
fn main() {
    let value = String::from("hello");

    match value {
        ref r => println!("借用了: {}", r),
    }

    println!("value 仍然可用: {}", value);

    // 可变借用使用 ref mut
    let mut s = String::from("world");
    match s {
        ref mut r => r.push_str("!"),
    }
    println!("s = {}", s);
}
```

## 生命周期 (Lifetimes)

生命周期确保引用在使用时始终有效。生命周期注解以 `'` 开头。

### 生命周期注解语法

```rust
// 函数生命周期注解
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let s1 = String::from("long");
    let s2 = String::from("longer");
    let result = longest(&s1, &s2);
    println!("较长的字符串: {}", result);
}
```

### 结构体中的生命周期

结构体可以包含引用，需要标注生命周期。

```rust
struct Excerpt<'a> {
    part: &'a str,
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().expect("找不到句子");
    let excerpt = Excerpt { part: first_sentence };
    println!("{}", excerpt.part);
}
```

### 方法中的生命周期

```rust
struct Book<'a> {
    title: &'a str,
    author: &'a str,
}

impl<'a> Book<'a> {
    fn get_title(&self) -> &str {
        self.title
    }

    fn longest_field(&self, other: &Self) -> &str {
        if self.title.len() > other.title.len() {
            self.title
        } else {
            other.title
        }
    }
}
```

### 特质中的生命周期

```rust
trait Summarizable<'a> {
    fn summary(&self) -> &'a str;
}

struct Article<'a> {
    content: &'a str,
}

impl<'a> Summarizable<'a> for Article<'a> {
    fn summary(&self) -> &'a str {
        &self.content[..10.min(self.content.len())]
    }
}
```

### 'static 生命周期

`'static` 生命周期表示引用在整个程序运行期间有效。字符串字面量就是 `'static` 的。

```rust
fn main() {
    let s: &'static str = "这是一个静态字符串";
    println!("{}", s);

    // 将 String 转换为 &'static str（需要泄漏内存）
    let boxed = String::from("hello").into_boxed_str();
    let static_str: &'static str = Box::leak(boxed);
    println!("{}", static_str);
}
```

## 生命周期约束

### 生命周期边界

```rust
// T: 'a 表示 T 的生命周期不能短于 'a
fn print_ref<'a, T>(t: &'a T) where T: std::fmt::Debug + 'a {
    println!("{:?}", t);
}

// 内联语法
fn print_ref_inline<'a, T: std::fmt::Debug + 'a>(t: &'a T) {
    println!("{:?}", t);
}
```

### where 语法

```rust
use std::fmt::Debug;

struct Pair<'a, T: 'a> {
    first: &'a T,
    second: &'a T,
}

impl<'a, T> Pair<'a, T>
where
    T: Debug + PartialEq,
{
    fn are_equal(&self) -> bool {
        self.first == self.second
    }

    fn print(&self)
    where
        T: Debug,
    {
        println!("first: {:?}, second: {:?}", self.first, self.second);
    }
}
```

## 生命周期协变 (Lifetime Coercion / Subtyping)

生命周期之间存在子类型关系：较长的生命周期是较短生命周期的子类型。

### 协变 (Covariant)

对于 `&'a T`，如果 `'a: 'b`（`'a` 比 `'b` 长），则 `&'a T` 是 `&'b T` 的子类型。这是协变。

```rust
fn main() {
    let long_lived = String::from("long");
    let reference: &str;

    {
        let short_lived = String::from("short");
        // 长生命周期可以缩短以匹配短生命周期
        reference = longest(&long_lived, &short_lived);
        println!("{}", reference);
    }
}

fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
```

### 逆变 (Contravariant)

函数参数是逆变的。对于 `fn(T)`，如果 `T` 是 `U` 的子类型，则 `fn(U)` 是 `fn(T)` 的子类型。

### 不变 (Invariant)

`&mut T` 是不变的。因为可变引用同时涉及读写，不能进行生命周期缩短。

```rust
fn main() {
    let mut x = 5;
    let mut y = 10;

    let r = &mut x; // &mut i32
    // let r: &mut i32 = &mut y; // 可以重新赋值，但不能改变生命周期
    *r += 1;
    println!("{}", r);
}
```

## 生命周期省略规则

Rust 在某些常见情况下允许省略生命周期注解。省略规则如下：

1. 每个引用参数都有自己的生命周期参数。
2. 如果只有一个输入生命周期参数，它被赋给所有输出生命周期参数。
3. 如果有多个输入生命周期参数，但其中一个是 `&self` 或 `&mut self`，则 `self` 的生命周期被赋给所有输出生命周期参数。

```rust
// 省略前
fn first_word_elided<'a>(s: &'a str) -> &'a str {
    s.split_whitespace().next().unwrap_or("")
}

// 省略后（规则 1 和 2）
fn first_word(s: &str) -> &str {
    s.split_whitespace().next().unwrap_or("")
}

// 方法中的省略（规则 3）
impl<'a> Book<'a> {
    // 省略前：fn get_title<'b>(&'b self) -> &'b str
    fn get_title(&self) -> &str {
        self.title
    }
}
```
