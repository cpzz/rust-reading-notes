# 标准库类型 (Standard Library Types)

标准库提供了许多扩展基本类型的自定义类型。

## Box

`Box<T>` 允许将数据存储在堆上而非栈上。

```rust
fn main() {
    let a = Box::new(3);
    println!("a = {}", a);
}
```

## Vec

`Vec<T>` 是可增长的堆分配数组（向量）。

```rust
fn main() {
    let mut vec: Vec<i32> = Vec::new();
    let mut vec = vec![1, 2, 3];

    vec.push(4);

    let third = &vec[2];
    println!("The third element is {}", third);

    for i in &vec {
        println!("{}", i);
    }
}
```

## String

`String` 是堆分配的、可增长的 UTF-8 字符串。

```rust
fn main() {
    let mut s = String::new();
    let s = String::from("hello");
    let s = "hello".to_string();

    let mut s = String::from("hello");
    s.push_str(", world!");

    let s1 = String::from("tic");
    let s2 = String::from("tac");
    let s3 = String::from("toe");
    let s = format!("{}-{}-{}", s1, s2, s3);

    let hello = "Здравствуйте";
    let s = &hello[0..4];
}
```

## Option

`Option<T>` 表示可能存在也可能不存在的值。

```rust
fn main() {
    let some_number = Some(5);
    let some_string = Some("a string");
    let absent_number: Option<i32> = None;

    match some_number {
        Some(x) => println!("Got: {}", x),
        None => println!("Got nothing"),
    }

    let value = absent_number.unwrap_or(0);
}
```

## Result

`Result<T, E>` 表示成功（`Ok`）或失败（`Err`）。

```rust
use std::num::ParseIntError;

fn main() {
    let number_str = "10";
    let number: Result<i32, ParseIntError> = number_str.parse();

    match number {
        Ok(n) => println!("Parsed: {}", n),
        Err(e) => println!("Error: {}", e),
    }

    fn parse_number(s: &str) -> Result<i32, ParseIntError> {
        let n: i32 = s.parse()?;
        Ok(n * 2)
    }
}
```

## HashMap

`HashMap<K, V>` 存储键值对。

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();

    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Yellow"), 50);

    let team_name = String::from("Blue");
    let score = scores.get(&team_name);

    for (key, value) in &scores {
        println!("{}: {}", key, value);
    }

    scores.entry(String::from("Yellow")).or_insert(50);
}
```

## Rc

`Rc<T>`（引用计数）允许多重所有权。

```rust
use std::rc::Rc;

fn main() {
    let a = Rc::new(5);
    let b = Rc::clone(&a);
    let c = Rc::clone(&a);

    println!("Count after creating b: {}", Rc::strong_count(&a));
    println!("Count after creating c: {}", Rc::strong_count(&a));
}
```

## Arc

`Arc<T>`（原子引用计数）类似于 `Rc<T>`，但线程安全。

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3, 4]);

    let handle = thread::spawn(move || {
        let data = Arc::clone(&data);
        println!("Thread: {:?}", data);
    });

    println!("Main: {:?}", data);
    handle.join().unwrap();
}
```
