# 类型系统 (Types)

Rust 的类型系统是静态且强类型的，所有类型在编译时确定。本章涵盖类型转换、字面量类型、类型推断和类型别名。

---

## 类型转换 (Casting)

Rust 使用 `as` 关键字进行显式类型转换。Rust 不会进行隐式类型转换，即使是安全的转换也需要显式写出。

### 整数类型转换

```rust
fn main() {
    let a: i32 = 42;
    let b: i64 = a as i64;       // i32 -> i64（安全扩展）
    let c: u8 = a as u8;         // i32 -> u8（截断）
    let d: i16 = 300;
    let e: u8 = d as u8;         // 300 -> 44（截断：300 % 256 = 44）

    println!("i32: {}, i64: {}, u8: {}", a, b, c);
    println!("i16: {}, u8(截断): {}", d, e);
}
```

### 浮点类型转换

```rust
fn main() {
    let f = 3.14159_f64;
    let g = f as f32;            // f64 -> f32（精度降低）
    let h = f as i32;            // f64 -> i32（截断小数部分）

    println!("f64: {}, f32: {}, i32: {}", f, g, h);

    // 浮点数转换会向零舍入
    let x = -3.9_f64;
    let y = x as i32;            // -3（向零舍入）
    println!("f64: {}, i32: {}", x, y);
}
```

### 布尔与整数转换

```rust
fn main() {
    // bool -> 整数
    let t = true as u8;          // 1
    let f = false as u8;         // 0
    println!("true -> {}, false -> {}", t, f);

    // 整数 -> bool（不允许直接转换）
    // let b = 1 as bool;        // 编译错误：只允许数字类型之间的转换
}
```

### 指针与地址转换

```rust
fn main() {
    let x = 42;
    let ptr = &x as *const i32;
    let addr = ptr as usize;     // 指针 -> 整数地址
    println!("指针地址: 0x{:x}", addr);

    // 整数 -> 指针（不安全）
    let _ptr = addr as *const i32;
}
```

### 类型转换规则总结

| 源类型 | 目标类型 | 行为 |
|--------|----------|------|
| 整数 | 整数 | 扩展或截断 |
| 浮点 | 浮点 | 精度转换 |
| 浮点 | 整数 | 向零舍入，截断小数 |
| 整数 | 浮点 | 精度可能损失 |
| `bool` | 整数 | `true` → 1, `false` → 0 |
| 整数 | `bool` | 不允许 |
| 指针 | `usize` | 转换为内存地址 |

---

## 字面量类型后缀

在字面量后添加类型后缀可以明确指定其类型。

```rust
fn main() {
    // 整数后缀
    let x = 42u8;           // u8
    let y = 100i64;         // i64
    let z = 0xFF_usize;     // usize（十六进制）
    let bin = 0b1010_u32;   // u32（二进制）
    let oct = 0o77_i16;     // i16（八进制）

    // 浮点后缀
    let a = 3.14_f32;       // f32
    let b = 2.71828_f64;    // f64

    // 科学计数法
    let c = 1.5e10_f64;     // f64
    let d = 2.5e-3_f32;     // f32

    println!("u8: {}, i64: {}, usize: {}", x, y, z);
    println!("f32: {}, f64: {}", a, b);
    println!("科学计数法: {}, {}", c, d);
}
```

---

## 类型推断

Rust 编译器能够根据变量的使用方式推断其类型，无需在所有地方显式标注。

```rust
fn main() {
    // 编译器从字面量推断
    let x = 42;              // i32（默认整数类型）
    let y = 3.14;            // f64（默认浮点类型）
    let z = true;            // bool

    // 编译器从使用方式推断
    let mut v = Vec::new();  // 编译器还不知道具体类型
    v.push(42);              // 现在推断出 Vec<i32>
    println!("v = {:?}", v);

    // 从方法返回值推断
    let s = "hello".to_string();  // String
    let len = s.len();            // usize

    // 从函数参数推断
    let nums = vec![1, 2, 3];
    let sum: i32 = nums.iter().sum();  // sum() 的返回类型由 sum 变量类型决定

    println!("s = {}, len = {}, sum = {}", s, len, sum);
}
```

### 需要显式标注的情况

当编译器无法唯一确定类型时，需要显式标注。

```rust
fn main() {
    // 情况 1：没有足够的使用信息
    // let v = Vec::new();  // 编译错误：无法推断类型
    let v: Vec<i32> = Vec::new();  // 显式标注

    // 情况 2：从字符串解析
    // let x = "42".parse();  // 编译错误：无法推断类型
    let x: i32 = "42".parse().unwrap();  // 显式标注
    let y = "42".parse::<i32>().unwrap();  // 使用 turbofish 语法

    // 情况 3：整数默认类型不满足需求
    let a = 42;              // i32
    let b: u64 = 42;         // 显式标注为 u64
    let c = 42u64;           // 使用后缀

    println!("x = {}, y = {}, a = {}, b = {}, c = {}", x, y, a, b, c);
}
```

### Turbofish 语法

在泛型函数调用中使用 `::<>` 语法（turbofish）来指定类型参数。

```rust
fn main() {
    // 标准库中的泛型函数
    let x = "42".parse::<i32>().unwrap();
    let y = "3.14".parse::<f64>().unwrap();

    // 集合类型
    let v = Vec::<i32>::new();
    let m = std::collections::HashMap::<String, i32>::new();

    // 自定义泛型函数
    let result = identity::<i32>(42);
    println!("result = {}", result);
}

fn identity<T>(value: T) -> T {
    value
}
```

---

## 类型别名 (Type Aliases)

使用 `type` 关键字为现有类型创建别名，提高代码可读性。

```rust
// 基本类型别名
type Age = u8;
type Name = String;

// 复杂类型别名
type Point = (i32, i32);
type Coordinate = (f64, f64);
type Result<T> = std::result::Result<T, String>;

fn main() {
    // 使用类型别名
    let age: Age = 25;
    let name: Name = String::from("Alice");
    println!("{} is {} years old", name, age);

    // 元组别名
    let p: Point = (10, 20);
    println!("Point: ({}, {})", p.0, p.1);

    // 函数签名中使用别名
    let distance = calculate_distance((0.0, 0.0), (3.0, 4.0));
    println!("Distance: {}", distance);
}

fn calculate_distance(p1: Coordinate, p2: Coordinate) -> f64 {
    let dx = p2.0 - p1.0;
    let dy = p2.1 - p1.1;
    (dx * dx + dy * dy).sqrt()
}
```

### 类型别名的常见用途

```rust
// 1. 简化复杂泛型类型
type StringMap<V> = std::collections::HashMap<String, V>;
type IntList = Vec<i32>;
type Callback<T> = Box<dyn Fn(T) -> T>;

// 2. 为特定用途创建语义化名称
type UserId = u64;
type OrderId = u64;
type Timestamp = u64;

// 3. 简化 Result 类型
type IoResult<T> = std::io::Result<T>;
type ParseResult<T> = Result<T, std::num::ParseIntError>;

fn main() {
    let mut map: StringMap<i32> = StringMap::new();
    map.insert("key".to_string(), 42);

    let list: IntList = vec![1, 2, 3];

    let user_id: UserId = 1001;
    let order_id: OrderId = 5001;

    println!("map: {:?}, list: {:?}", map, list);
    println!("user_id: {}, order_id: {}", user_id, order_id);
}
```

---

## 类型系统总结

| 概念 | 语法 | 说明 |
|------|------|------|
| 类型转换 | `value as Type` | 使用 `as` 关键字显式转换 |
| 字面量后缀 | `42u8`, `3.14_f32` | 在字面量后指定类型 |
| 类型推断 | `let x = 42` | 编译器自动推断类型 |
| Turbofish | `func::<Type>()` | 在泛型函数中指定类型参数 |
| 类型别名 | `type Alias = ExistingType` | 为现有类型创建别名 |
