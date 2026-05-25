# Rust 编程语言教程

本教程从基础到进阶，系统地介绍 Rust 编程语言的各个核心概念。每个章节都配有丰富的代码示例，帮助你通过实践掌握 Rust。

## 章节逻辑关系图

```mermaid
flowchart TB
    subgraph P1[第一部分：基础入门]
        C01[01-注释]:::leaf
        C02[02-格式化输出]:::leaf
        C03[03-基础类型]:::core
        C04[04-变量绑定]:::core
        C05[05-类型系统]:::core
        C06[06-表达式]:::core
    end

    subgraph P2[第二部分：流程控制与自定义类型]
        C07[07-流程控制]:::core
        C08[08-自定义类型]:::core
        C09[09-函数与闭包]:::core
    end

    subgraph P3[第三部分：所有权与生命周期]
        C10[10-作用域与 RAII]:::key
    end

    subgraph P4[第四部分：泛型与特质]
        C11[11-特质]:::key
        C12[12-泛型]:::key
    end

    subgraph P5[第五部分：模块与项目管理]
        C13[13-属性与配置]:::leaf
        C14[14-模块系统]:::core
        C15[15-Crate 与 Cargo]:::core
    end

    subgraph P6[第六部分：错误处理与标准库]
        C16[16-错误处理]:::core
        C17[17-标准库类型]:::core
        C18[18-标准库杂项]:::core
    end

    subgraph P7[第七部分：进阶主题]
        C19[19-测试]:::leaf
        C20[20-宏]:::leaf
        C21[21-不安全操作]:::leaf
        C22[22-类型转换]:::leaf
        C23[23-兼容性与元数据]:::leaf
    end

    %% 第一部分内部依赖
    C03 --> C05
    C04 --> C06
    C03 --> C06
    C05 --> C06

    %% 第二部分依赖第一部分
    C04 --> C07
    C06 --> C07
    C03 --> C08
    C05 --> C08
    C06 --> C09
    C08 --> C09

    %% 第三部分依赖前两部分
    C04 --> C10
    C06 --> C10
    C08 --> C10
    C09 --> C10

    %% 第四部分依赖第三部分
    C08 --> C11
    C09 --> C11
    C10 --> C11
    C11 --> C12
    C09 --> C12

    %% 第五部分依赖基础
    C09 --> C14
    C08 --> C14
    C14 --> C15
    C13 --> C15

    %% 第六部分依赖前四部分
    C09 --> C16
    C10 --> C16
    C11 --> C17
    C12 --> C17
    C09 --> C18
    C17 --> C18

    %% 第七部分依赖多个部分
    C09 --> C19
    C14 --> C19
    C15 --> C19
    C06 --> C20
    C09 --> C20
    C10 --> C21
    C11 --> C22
    C05 --> C22
    C13 --> C23
    C15 --> C23

    %% 样式定义
    classDef leaf fill:#e8f5e9,stroke:#66bb6a,stroke-width:2px
    classDef core fill:#e3f2fd,stroke:#42a5f5,stroke-width:2px
    classDef key fill:#fff3e0,stroke:#ffa726,stroke-width:3px
```

## 目录

### 第一部分：基础入门

1. [注释](01-comments.md) — 行注释、块注释、文档注释
2. [格式化输出](02-formatted-print.md) — `print!`、`format!`、格式化控制
3. [基础类型](03-primitives.md) — 标量类型、复合类型、字符串
4. [变量绑定](04-variable-bindings.md) — 绑定、可变性、作用域、遮蔽
5. [类型系统](05-types.md) — 类型转换、字面量、类型推断、类型别名
6. [表达式](06-expressions.md) — 字面量表达式、运算符、块表达式、控制流表达式

### 第二部分：流程控制与自定义类型

7. [流程控制](07-flow-control.md) — `if/else`、`loop`、`while`、`for`、`match`
8. [自定义类型](08-custom-types.md) — 结构体、枚举、类型别名、常量
9. [函数与闭包](09-functions.md) — 函数定义、关联函数、方法、闭包、高阶函数

### 第三部分：所有权与生命周期

10. [作用域与 RAII](10-scoping-rules.md) — RAII、所有权、移动语义、借用、生命周期

### 第四部分：泛型与特质

11. [特质 (Traits)](11-traits.md) — 特质定义、派生、动态分发、运算符重载、迭代器
12. [泛型 (Generics)](12-generics.md) — 类型参数、泛型函数、泛型特质、约束、关联类型

### 第五部分：模块与项目管理

13. [属性与配置](13-attributes.md) — 属性语法、条件编译、Crate 配置
14. [模块系统](14-modules.md) — 模块定义、可见性、导入导出、路径引用
15. [Crate 与 Cargo](15-cargo.md) — Crate 创建、依赖管理、构建脚本、测试

### 第六部分：错误处理与标准库

16. [错误处理](16-error-handling.md) — `panic`、`Option`、`Result`、错误传播
17. [标准库类型](17-std-library-types.md) — `Box`、`Vec`、`String`、`HashMap`、`Rc`、`Arc`
18. [标准库杂项](18-std-misc.md) — 线程、通道、文件 I/O、路径、进程

### 第七部分：进阶主题

19. [测试](19-testing.md) — 单元测试、集成测试、文档测试、断言宏
20. [宏](20-macros.md) — `macro_rules!`、设计器、重载、重复模式
21. [不安全操作](21-unsafe.md) — 原始指针、不安全函数、可变静态变量、FFI
22. [类型转换](22-conversion.md) — `From`/`Into`、`TryFrom`/`TryInto`、`ToString`
23. [兼容性与元数据](23-compatibility.md) — 原始标识符、版本、文档生成
