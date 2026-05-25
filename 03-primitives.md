# 基础类型 (Primitives)

Rust 的类型系统分为标量类型（scalar types）和复合类型（compound types）。标量类型表示单个值，复合类型将多个值组合在一起。

---

## 标量类型

标量类型是单一值的类型，包括整数、浮点数、布尔值和字符。

### 整数类型

Rust 提供了丰富的整数类型，分为有符号（`i`）和无符号（`u`）两大类。

| 类型 | 大小 | 最小值 | 最大值 |
|------|------|--------|--------|
| `i8` | 8 位 | -128 | 127 |
| `i16` | 16 位 | -32,768 | 32,767 |
| `i32` | 32 位 | -2,147,483,648 | 2,147,483,647 |
| `i64` | 64 位 | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |
| `i128` | 128 位 | -170,141,183,460,469,231,731,687,303,715,884,105,728 | 170,141,183,460,469,231,731,687,303,715,884,105,727 |
| `isize` | 平台相关（32/64 位） | 取决于架构 | 取决于架构 |

| 类型 | 大小 | 最小值 | 最大值 |
|------|------|--------|--------|
| `u8` | 8 位 | 0 | 255 |
| `u16` | 16 位 | 0 | 65,535 |
| `u32` | 32 位 | 0 | 4,294,967,295 |
| `u64` | 64 位 | 0 | 18,446,744,073,709,551,615 |
| `u128` | 128 位 | 0 | 340,282,366,920,938,463,463,374,607,431,768,211,455 |
| `usize` | 平台相关（32/64 位） | 0 | 取决于架构 |

#### 整数字面量

整数可以使用不同的前缀表示进制，也可以使用下划线分隔数字以提高可读性。

```rust
fn main() {
    let decimal = 42;           // 十进制
    let hex = 0xFF;             // 十六进制，前缀 0x
    let octal = 0o77;           // 八进制，前缀 0o
    let binary = 0b1010_1010;   // 二进制，前缀 0b

    // 使用下划线分隔数字
    let big = 1_000_000;        // 等价于 1000000
    let with_bytes = 0b1000_0001; // 二进制字节表示

    println!("十进制: {}", decimal);
    println!("十六进制: 0x{:X}", hex);
    println!("八进制: 0o{:o}", octal);
    println!("二进制: 0b{:b}", binary);
    println!("大数字: {}", big);
}
```

#### 类型后缀

可以在字面量后添加类型后缀来指定类型。

```rust
fn main() {
    let x = 42u8;       // u8 类型
    let y = 100i64;     // i64 类型
    let z = 0xFF_usize; // usize 类型，十六进制

    println!("x = {}, y = {}, z = {}", x, y, z);
}
```

---

### 浮点类型

| 类型 | 大小 | 精度 | 范围 |
|------|------|------|------|
| `f32` | 32 位 | 约 7 位十进制数字 | 约 ±3.4 × 10³⁸ |
| `f64` | 64 位 | 约 15-16 位十进制数字 | 约 ±1.8 × 10³⁰⁸ |

`f64` 是默认的浮点类型，在现代 CPU 上其速度与 `f32` 相当，但精度更高。

```rust
fn main() {
    let x = 3.14;           // f64（默认）
    let y: f32 = 2.71828;   // f32
    let z = 1.0_f32;        // 类型后缀

    println!("f64: {}", x);
    println!("f32: {}", y);
    println!("f32 suffix: {}", z);

    // 科学计数法
    let big = 1.5e10;       // 1.5 × 10¹⁰
    let small = 2.5e-3;     // 2.5 × 10⁻³
    println!("big = {}, small = {}", big, small);
}
```

---

### 布尔类型

`bool` 类型只有两个值：`true` 和 `false`。

```rust
fn main() {
    let is_rust_cool = true;
    let is_false: bool = false;

    println!("Rust 很酷吗？{}", is_rust_cool);
    println!("这是假的：{}", is_false);

    // 布尔运算
    let and = true && false;    // false
    let or = true || false;     // true
    let not = !true;            // false

    println!("AND: {}, OR: {}, NOT: {}", and, or, not);
}
```

---

### 字符类型

`char` 类型表示一个 Unicode 标量值，占 4 个字节。

```rust
fn main() {
    let c = 'A';
    let emoji = '🦀';
    let chinese = '中';
    let letter = 'a';

    println!("字符: {}", c);
    println!("表情: {}", emoji);
    println!("中文: {}", chinese);
    println!("大小: {} 字节", std::mem::size_of::<char>()); // 4 字节
}
```

---

### 单元类型 `()`

单元类型 `()` 是只有一个值的类型，即 `()` 本身。它用于表示函数没有返回值，或作为占位符。

```rust
fn do_nothing() {
    // 隐式返回 ()
}

fn explicit_unit() -> () {
    ()
}

fn main() {
    let unit = ();
    println!("单元类型: {:?}", unit);

    // 单元类型的大小为 0
    println!("单元类型大小: {} 字节", std::mem::size_of::<()>());
}
```

---

## 复合类型

复合类型将多个值组合成一个类型。

### 元组 (Tuple)

元组将多个不同类型的值组合在一起，长度固定。

```rust
fn main() {
    // 创建元组
    let tup: (i32, f64, char) = (42, 3.14, 'R');

    // 模式匹配解构
    let (x, y, z) = tup;
    println!("解构: x = {}, y = {}, z = {}", x, y, z);

    // 索引访问
    println!("索引: tup.0 = {}, tup.1 = {}, tup.2 = {}", tup.0, tup.1, tup.2);

    // 单元素元组（注意逗号）
    let single = (42,);
    println!("单元素元组: {:?}", single);

    // 嵌套元组
    let nested = ((1, 2), (3, 4));
    println!("嵌套元组: {:?}", nested);
}
```

---

### 数组 (Array)

数组是相同类型元素的固定长度集合，长度在编译时已知。

```rust
fn main() {
    // 显式类型标注
    let arr: [i32; 5] = [1, 2, 3, 4, 5];

    // 初始化所有元素为相同值
    let zeros = [0; 3]; // [0, 0, 0]

    // 索引访问
    println!("arr[0] = {}", arr[0]);
    println!("arr[2] = {}", arr[2]);

    // 获取长度
    println!("数组长度: {}", arr.len());

    // 遍历数组
    for element in arr.iter() {
        println!("元素: {}", element);
    }

    // 数组大小在编译时确定
    println!("数组大小: {} 字节", std::mem::size_of_val(&arr));
}
```

---

### 切片 (Slice)

切片是对数组或其他连续内存区域的引用，长度在运行时可知。

```rust
fn main() {
    let arr = [1, 2, 3, 4, 5];

    // 创建切片
    let slice: &[i32] = &arr[1..4]; // [2, 3, 4]

    println!("切片: {:?}", slice);
    println!("切片长度: {}", slice.len());

    // 切片的各种范围语法
    let all = &arr[..];     // 全部
    let from = &arr[2..];   // 从索引 2 开始
    let to = &arr[..3];     // 到索引 3（不含）

    println!("全部: {:?}", all);
    println!("从 2 开始: {:?}", from);
    println!("到 3: {:?}", to);
}
```

---

## 字符串类型

| 类型 | 说明 | 可变性 | 堆分配 | 示例 |
|------|------|--------|--------|------|
| `&str` | 字符串切片（字符串字面量） | 不可变 | 否 | `"hello"` |
| `String` | 可增长的 UTF-8 字符串 | 可变 | 是 | `String::from("hello")` |

```rust
fn main() {
    // &str - 字符串切片（通常为字符串字面量）
    let greeting: &str = "你好，世界";
    println!("&str: {}", greeting);

    // String - 堆分配的字符串
    let mut s = String::from("Hello");
    s.push_str(", Rust!");  // 追加字符串
    println!("String: {}", s);

    // &str 转 String
    let s1 = "hello".to_string();
    let s2 = String::from("world");

    // String 转 &str
    let s3 = String::from("Rust");
    let slice: &str = &s3;

    // 字符串切片
    let original = String::from("Hello, Rust!");
    let hello = &original[0..5];
    println!("切片: {}", hello);
}
```

---

## 类型大小速查

```rust
fn main() {
    // 标量类型大小
    println!("i8:    {} 字节", std::mem::size_of::<i8>());
    println!("i16:   {} 字节", std::mem::size_of::<i16>());
    println!("i32:   {} 字节", std::mem::size_of::<i32>());
    println!("i64:   {} 字节", std::mem::size_of::<i64>());
    println!("i128:  {} 字节", std::mem::size_of::<i128>());
    println!("f32:   {} 字节", std::mem::size_of::<f32>());
    println!("f64:   {} 字节", std::mem::size_of::<f64>());
    println!("bool:  {} 字节", std::mem::size_of::<bool>());
    println!("char:  {} 字节", std::mem::size_of::<char>());
    println!("() :   {} 字节", std::mem::size_of::<()>());

    // 复合类型大小
    println!("[i32; 3]: {} 字节", std::mem::size_of::<[i32; 3]>());
    println!("(i32, f64): {} 字节", std::mem::size_of::<(i32, f64)>());
}
```

---

## 总结

| 类别 | 类型 | 说明 |
|------|------|------|
| 整数 | `i8`-`i128`, `u8`-`u128`, `isize`, `usize` | 有符号/无符号整数 |
| 浮点 | `f32`, `f64` | 单精度/双精度浮点数 |
| 布尔 | `bool` | `true` 或 `false` |
| 字符 | `char` | Unicode 标量值，4 字节 |
| 单元 | `()` | 空值，0 字节 |
| 元组 | `(T1, T2, ...)` | 异构、固定长度 |
| 数组 | `[T; N]` | 同构、固定长度 |
| 切片 | `&[T]` | 数组的引用视图 |
| 字符串 | `&str`, `String` | 不可变/可变 UTF-8 字符串 |
