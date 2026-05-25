# 类型转换 (Conversion)

Rust 通过特质来处理自定义类型之间的转换。

## From 和 Into

`From` 特质允许一个类型定义如何从另一个类型创建自身。`Into` 特质是 `From` 的逆特质。如果为类型实现了 `From`，则 `Into` 会自动生效。

```rust
use std::convert::From;

struct Number {
    value: i32,
}

impl From<i32> for Number {
    fn from(value: i32) -> Self {
        Number { value }
    }
}

fn main() {
    let number = Number::from(30);
    println!("My number is: {}", number.value);

    let int = 5;
    let number: Number = int.into();
    println!("My number is: {}", number.value);
}
```

## TryFrom 和 TryInto

`TryFrom` 和 `TryInto` 特质用于可能失败的转换，返回 `Result<T, E>`。

```rust
use std::convert::TryFrom;
use std::convert::TryInto;

#[derive(Debug, PartialEq)]
struct EvenNumber(i32);

impl TryFrom<i32> for EvenNumber {
    type Error = String;

    fn try_from(value: i32) -> Result<Self, Self::Error> {
        if value % 2 == 0 {
            Ok(EvenNumber(value))
        } else {
            Err(format!("{} is not an even number!", value))
        }
    }
}

fn main() {
    assert_eq!(EvenNumber::try_from(8), Ok(EvenNumber(8)));
    assert!(EvenNumber::try_from(5).is_err());

    let result: Result<EvenNumber, String> = 8i32.try_into();
    assert_eq!(result, Ok(EvenNumber(8)));
}
```

## 转换为 String

实现 `ToString` 特质可以将任何类型转换为 `String`。更推荐实现 `fmt::Display` 特质，它会自动提供 `ToString`。

```rust
use std::fmt;

struct Person {
    name: String,
    age: u8,
}

impl fmt::Display for Person {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "Name: {}, Age: {}", self.name, self.age)
    }
}

fn main() {
    let person = Person {
        name: String::from("John"),
        age: 30,
    };
    println!("{}", person.to_string());
}
```

## 字符串转换为数字

只要目标类型实现了 `FromStr` 特质，就可以将字符串转换为该类型。

```rust
use std::str::FromStr;

struct Circle {
    radius: i32,
}

impl FromStr for Circle {
    type Err = String;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let radius = s.parse::<i32>().map_err(|e| e.to_string())?;
        Ok(Circle { radius })
    }
}

fn main() {
    let circle = "5".parse::<Circle>();
    match circle {
        Ok(c) => println!("Parsed circle: {}", c.radius),
        Err(e) => println!("Failed to parse: {}", e),
    }
}
```
