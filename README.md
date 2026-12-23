# yunlang-interpreter

A scripting language for self-experimentation

面向自实验的脚本语言解释器，手写实现词法分析、语法分析与解释执行，包含 Go 与 Java 两种实现，用于学习和实验编译原理的基础技术。

## 当前支持的语法

- 整型变量声明：`int a = 3;`
- 变量赋值：`a = 20;`
- 加、减、乘、除与括号：`age + 10 * 2`
- 解释执行表达式并输出求值结果

词法分析已预留比较运算符与 if、else 关键字，语法分析与解释执行尚未实现。

## 目录结构

```
yunlang-interpreter
├── go/       Go 实现：SimpleLexer 词法分析、Calculator 递归下降解析与 AST 求值，含单元测试
├── java/     Java 实现：SimpleLexer、SimpleParser、SimpleCalculator
└── .editorconfig  编辑器共享配置
```

## 构建与运行

### Go

```bash
cd go
go test ./...
```

### Java

```bash
cd java
javac *.java
java SimpleParser
java SimpleCalculator
```

`SimpleParser` 演示语法分析并打印 AST，`SimpleCalculator` 演示分词、解析与求值的完整流程。
