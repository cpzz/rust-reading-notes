# Crate 与 Cargo

## Crate

Crate 是 Rust 的编译单元和包管理单元。一个 crate 可以编译为二进制文件或库文件。

### 创建库

```rust
// rary.rs
pub fn public_function() {
    println!("called rary's `public_function()`");
}

fn private_function() {
    println!("called rary's `private_function()`");
}

pub fn indirect_access() {
    print!("called rary's `indirect_access()`, that\n> ");
    private_function();
}
```

编译为库：

```bash
$ rustc --crate-type=lib rary.rs
$ ls lib*
library.rlib
```

### 使用库

```rust
// executable.rs
fn main() {
    rary::public_function();
    rary::indirect_access();
    // rary::private_function(); // 错误：私有函数
}

$ rustc executable.rs --extern rary=library.rlib && ./executable
```

## Cargo

Cargo 是 Rust 的官方包管理工具，提供依赖管理、构建、测试等功能。

### 创建项目

```bash
# 创建二进制项目
cargo new mybin

# 创建库项目
cargo new --lib mylib
```

项目结构：

```
mybin/
├── Cargo.toml
└── src/
    └── main.rs

mylib/
├── Cargo.toml
└── src/
    └── lib.rs
```

### Cargo.toml

```toml
[package]
name = "mybin"
version = "0.1.0"
authors = ["author"]
edition = "2021"

[dependencies]
clap = "2.27.1"                          # 来自 crates.io
rand = { git = "https://github.com/rust-lang-nursery/rand" }  # 来自 Git
bar = { path = "../mylib" }              # 来自本地路径
```

### 常用命令

```bash
cargo build      # 编译项目
cargo run        # 编译并运行
cargo test       # 运行测试
cargo doc        # 构建文档
cargo clean      # 清理构建文件
cargo check      # 检查代码（不生成可执行文件）
```

### 多二进制文件

一个项目可以包含多个二进制文件。

```
mybin/
├── Cargo.toml
└── src/
    ├── main.rs
    └── other.rs
```

```toml
[package]
name = "mybin"
version = "0.1.0"
default-run = "mybin"

[[bin]]
name = "mybin"
path = "src/main.rs"

[[bin]]
name = "otherbin"
path = "src/other.rs"
```

```bash
cargo run --bin mybin
cargo run --bin otherbin
```

### 测试

集成测试放在 `tests/` 目录下。

```
foo/
├── Cargo.toml
├── src/
│   ├── main.rs
│   └── lib.rs
└── tests/
    ├── my_test.rs
    └── my_other_test.rs
```

```bash
cargo test --bin mybin
```

### 构建脚本

`build.rs` 文件会在编译包之前被编译和调用。

```toml
[package]
build = "build.rs"
```

Cargo 默认会在项目目录中查找 `build.rs` 文件。
