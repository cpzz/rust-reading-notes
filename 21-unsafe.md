# 不安全操作 (Unsafe Operations)

不安全代码绕过了 Rust 的正常安全保障。请谨慎使用！

## 何时使用 Unsafe

Unsafe 用于以下场景：

1. 解引用原始指针
2. 调用不安全函数或方法
3. 访问或修改可变静态变量
4. 实现不安全特质

## 原始指针

原始指针 `*const T` 和 `*mut T` 与引用类似，但原始指针可以为空或悬垂。

```rust
fn main() {
    let raw_p: *const u32 = &10;

    unsafe {
        assert!(*raw_p == 10);
    }
}
```

### 创建原始指针

```rust
fn main() {
    let mut num = 5;

    let r1 = &num as *const i32;
    let r2 = &mut num as *mut i32;

    unsafe {
        println!("r1 is: {}", *r1);
        println!("r2 is: {}", *r2);
    }
}
```

## 调用不安全函数

某些函数标记为 `unsafe`，必须在 unsafe 块中调用。

```rust
use std::slice;

fn main() {
    let some_vector = vec![1, 2, 3, 4];

    let pointer = some_vector.as_ptr();
    let length = some_vector.len();

    unsafe {
        let my_slice: &[u32] = slice::from_raw_parts(pointer, length);
        assert_eq!(some_vector.as_slice(), my_slice);
    }
}
```

## 可变静态变量

访问或修改可变静态变量需要 unsafe。

```rust
static mut COUNTER: u32 = 0;

fn add_to_count(inc: u32) {
    unsafe {
        COUNTER += inc;
    }
}

fn main() {
    add_to_count(45);

    unsafe {
        println!("COUNTER: {}", COUNTER);
    }
}
```

## 实现不安全特质

某些特质标记为 `unsafe`，需要 unsafe 实现。

```rust
unsafe trait Foo {
    // methods go here
}

unsafe impl Foo for i32 {
    // method implementations go here
}

fn main() {
    // usage
}
```

## 访问联合体字段

Rust 中的联合体始终是不安全的。

```rust
#[repr(C)]
union MyUnion {
    f: f32,
    i: i32,
}

fn main() {
    let u = MyUnion { f: 1.0 };

    unsafe {
        let i = u.i;
        println!("Union as int: {}", i);
    }
}
```

## 调用外部函数 (FFI)

通过 FFI 调用外部函数需要 unsafe。

```rust
extern "C" {
    fn abs(input: i32) -> i32;
}

fn main() {
    unsafe {
        println!("Absolute value of -3 according to C: {}", abs(-3));
    }
}
```

## 指南

- 尽可能减少不安全代码
- 将不安全代码包装在安全抽象中
- 记录为什么需要不安全代码
- 确保在使用不安全代码时维护不变量
