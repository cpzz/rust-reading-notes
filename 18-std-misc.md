# 标准库杂项 (Standard Library Misc)

标准库提供了线程、通道、文件 I/O 等多种类型。

## 线程

Rust 支持通过 `thread::spawn` 创建线程来并发执行代码。

```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..=10 {
            println!("hi number {} from the spawned thread!", i);
            thread::sleep(Duration::from_millis(1));
        }
    });

    for i in 1..=5 {
        println!("hi number {} from the main thread!", i);
        thread::sleep(Duration::from_millis(1));
    }

    handle.join().unwrap();
}
```

### 使用 move 闭包

使用 `move` 将值的所有权转移到线程中。

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(move || {
        println!("Here's a vector: {:?}", v);
    });

    handle.join().unwrap();
}
```

### 作用域线程

使用作用域线程可以从环境中借用数据。

```rust
use std::thread;

fn main() {
    let mut data = vec![1, 2, 3, 4, 5];

    thread::scope(|s| {
        s.spawn(|| {
            println!("Here's a reference to the first item: {}", data[0]);
        });
        s.spawn(|| {
            data.push(6);
            println!("Pushed a new item");
        });
    });

    println!("Vector is now: {:?}", data);
}
```

## 通道

通道允许在线程之间传递消息。

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let val = String::from("hi");
        tx.send(val).unwrap();
    });

    let received = rx.recv().unwrap();
    println!("Got: {}", received);
}
```

### 多生产者

使用 `mpsc::channel()` 创建多生产者通道。

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    let tx1 = tx.clone();
    thread::spawn(move || {
        let vals = vec!["hi", "from", "the", "thread"];
        for val in vals {
            tx1.send(val).unwrap();
        }
    });

    thread::spawn(move || {
        let vals = vec!["more", "messages", "for", "you"];
        for val in vals {
            tx.send(val).unwrap();
        }
    });

    for received in rx {
        println!("Got: {}", received);
    }
}
```

## Path

`std::path` 模块提供跨平台的路径操作。

```rust
use std::path::Path;

fn main() {
    let path = Path::new(".");

    let display = path.display();

    match path.file_name() {
        Some(name) => println!("File name: {:?}", name),
        None => println!("File name not found"),
    }

    match path.parent() {
        Some(p) => println!("Parent: {:?}", p),
        None => println!("No parent"),
    }

    match path.extension() {
        Some(ext) => println!("Extension: {:?}", ext),
        None => println!("No extension"),
    }
}
```

## 文件 I/O

### 读取文件

```rust
use std::fs;
use std::io;

fn main() -> io::Result<()> {
    let contents = fs::read_to_string("hello.txt")?;
    println!("With text:\n{}", contents);
    Ok(())
}
```

### 写入文件

```rust
use std::fs;

fn main() -> std::io::Result<()> {
    fs::write("hello.txt", "Hello, world!")?;
    Ok(())
}
```

### 追加文件

```rust
use std::fs::OpenOptions;
use std::io::Write;

fn main() -> std::io::Result<()> {
    let mut file = OpenOptions::new()
        .append(true)
        .open("hello.txt")?;

    file.write_all(b"\nAppended text")?;
    Ok(())
}
```

## 命令行参数

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();

    println!("My path is {}", args[0]);
    println!("I got {} arguments", args.len() - 1);

    for arg in args.iter().skip(1) {
        println!("  {}", arg);
    }
}
```

## 进程

```rust
use std::process::Command;

fn main() {
    let output = Command::new("ls")
        .arg("-l")
        .output()
        .expect("failed to execute process");

    println!("stdout: {}", String::from_utf8_lossy(&output.stdout));
    println!("stderr: {}", String::from_utf8_lossy(&output.stderr));

    if output.status.success() {
        println!("Command succeeded!");
    } else {
        println!("Command failed!");
    }
}
```
