# 模块系统 (Modules)

Rust 的模块系统用于将代码按层次结构组织成逻辑单元，并管理项之间的可见性（公开/私有）。

## 可见性 (Visibility)

默认情况下，模块中的项具有私有可见性。使用 `pub` 修饰符可以将其变为公开。

```rust
mod module1 {
    pub fn func1() {
        println!("func1() called!");
    }

    fn func2() {
        println!("func2() called!");
    }

    pub fn call_func2() {
        func2();
    }
}

fn main() {
    module1::func1();
    module1::call_func2();
    // module1::func2(); // 错误：func2() 是私有的
}
```

### 嵌套模块

```rust
mod outer {
    pub fn public_func() {
        println!("outer::public_func()");
    }

    fn private_func() {
        println!("outer::private_func()");
    }

    pub mod inner {
        pub fn inner_func() {
            println!("outer::inner::inner_func()");
        }
    }

    pub fn call_inner() {
        inner::inner_func();
    }
}

fn main() {
    outer::public_func();
    outer::call_inner();
    outer::inner::inner_func();
}
```

### 结构体的可见性

结构体的字段可以单独控制可见性。

```rust
mod my_module {
    pub struct PublicStruct {
        pub a: i32,
        b: i32,
    }

    impl PublicStruct {
        pub fn new(a: i32, b: i32) -> PublicStruct {
            PublicStruct { a, b }
        }

        pub fn get_b(&self) -> i32 {
            self.b
        }
    }
}

fn main() {
    let s = my_module::PublicStruct::new(10, 20);
    println!("a = {}", s.a);
    // println!("b = {}", s.b); // 错误：b 是私有的
    println!("b = {}", s.get_b());
}
```

## 模块声明

### `mod module_name;`

声明一个模块，编译器会在以下路径查找模块文件：

```
src/
├── main.rs (或 lib.rs)
└── xxx.rs

// 或
src/
├── main.rs (或 lib.rs)
└── xxx/
    └── mod.rs
```

对于子模块：

```
src/
├── main.rs (或 lib.rs)
└── module/
    ├── mod.rs
    └── xxx.rs

// 或
src/
├── main.rs (或 lib.rs)
└── module/
    ├── mod.rs
    └── xxx/
        └── mod.rs
```

### `pub mod module_name;`

与 `mod` 类似，但使模块对外部 crate 可见。

```rust
// module1/mod.rs
pub mod module2;

// main.rs
mod module1;

fn main() {
    module1::module2::func1();
}
```

## 导入与导出

### `use` — 导入

`use` 创建路径的本地别名，不影响可见性。

```rust
use std::collections::HashMap;

// 导入多个项
use std::{cmp::Ordering, io};

// 导入自身和子项
use std::io::{self, Write};

fn main() {
    let mut map = HashMap::new();
    map.insert(1, "one");
    map.insert(2, "two");
}
```

### `pub use` — 重导出

`pub use` 将项通过当前模块的公共 API 重新导出。

```rust
// module/mod.rs
mod module_a;
mod module_b;

pub use module_a::func as func_a;
pub use module_b::func as func_b;

// main.rs
mod module;

fn main() {
    module::func_a();
    module::func_b();
}
```

## 路径引用

- `::` — 路径分隔符
- `super` — 引用父模块
- `self` — 引用当前模块
- `crate::` — 引用 crate 根

```rust
mod parent {
    pub fn func() {
        println!("parent::func()");
    }

    pub mod child {
        pub fn func() {
            println!("child::func()");
        }

        pub fn call_parent() {
            super::func();
        }

        pub fn call_self() {
            self::func();
        }

        pub fn call_func() {
            func();
        }
    }
}

fn main() {
    parent::func();
    crate::parent::func();
    parent::child::call_parent();
    parent::child::call_self();
    parent::child::call_func();
}
```
