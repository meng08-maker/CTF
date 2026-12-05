---
title: PHP与JS与Java语法速览
aliases: [PHP JavaScript Java Syntax Overview, PHP 语法, JavaScript 语法, Java 语法, 三种语言速览]
direction: cs-fundamentals
domains: [cs-fundamentals, web]
topic: 编程语言基础
difficulty: L1
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: 三种语言各有一个审计时先要认出的特征：PHP 是弱类型数组与字符串拼接，JS 是原型链与一等函数，Java 是类与接口加 JVM 字节码。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/概念, 难度/L1, PHP, JavaScript, Java, 语法速览]
keywords: [$_GET, ==, ===, 字符串拼接, 原型链, 箭头函数, class, 注解, 字节码, javap, 反序列化, eval]
prerequisites: []
related: ["[[HTTP报文结构与缓存机制]]", "[[Java与PHP代码审计概览]]", "[[Java反序列化漏洞原理]]", "[[JavaScript原型链污染]]", "[[危险函数清单与审计要点]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-12-05
---

# PHP与JS与Java语法速览

## 一句话结论

【经验】读懂 Web 题与审计任务的源码，先要认出三种语言各自的标志性特征：PHP 是变量带 `$` 的弱类型语言，数组和字符串操作灵活；JavaScript（JS）是基于原型链的动态语言，函数是一等公民；Java 是静态类型的类与接口体系，编译成字节码运行在虚拟机上。本篇只提供「看得懂代码」所需的最小语法地图。

## 新手直觉理解

三种方言，表达的是同一类事情。看到 `$x` 和 `$_GET` 就是 PHP；看到 `function` 随处赋值、`=>` 箭头函数和 `===` 就是 JS；看到 `public class`、`@Override` 和 `import` 就是 Java。先认出语言，再按该语言的习惯去读。

## 原理详解

### 对照表

| 对比项 | PHP | JavaScript | Java |
|---|---|---|---|
| 类型系统 | 弱类型，8 版起较严格 | 动态弱类型 | 静态强类型 |
| 变量声明 | `$x = 1;` | `let x = 1;` / `const` | `int x = 1;` |
| 相等判断 | `==` 松散，`===` 严格 | `==` 松散，`===` 严格 | `==` 比较引用，`equals` 比较内容 |
| 运行方式 | 解释器（Zend 引擎） | JS 引擎即时编译 | JVM 执行字节码 |

### PHP 最小地图

- 【事实】超全局数组 `$_GET`、`$_POST`、`$_COOKIE`、`$_SERVER` 保存请求数据；`include` 与 `require` 引入其他文件。
- 【事实】`==` 会做类型转换后再比较，结果常出乎意料；`===` 同时比较类型与值。
- 【经验】接收用户输入后直接拼进 SQL、命令或 `eval`，就是常见的注入点，清单见 [[危险函数清单与审计要点]]，审计方法见 [[Java与PHP代码审计概览]]。

### JavaScript 最小地图

- 【事实】`let` 与 `const` 声明块级作用域变量，箭头函数 `x => x * 2` 是函数的简写，解构赋值提取对象属性。
- 【事实】对象通过原型链查找属性，`class` 语法只是构造函数与原型写法的包装；`async` 与 `await` 处理异步操作。
- 【经验】修改对象的原型会影响所有同类对象，这类问题称为原型链污染，见 [[JavaScript原型链污染]]。

### Java 最小地图

- 【事实】一个文件通常只有一个 `public class`；`package` 声明包路径，`interface` 定义接口，`extends` 继承，`implements` 实现。
- 【事实】访问修饰符 `public`、`protected`、`private` 控制可见性；注解（Annotation）以 `@` 开头；异常用 `try`、`catch` 处理。
- 【事实】编译产物是 `.class` 字节码，可用 `javap -c` 反汇编；对不可信对象流调用 `readObject` 是高风险操作，见 [[Java反序列化漏洞原理]]。
- 【事实】三种语言的 Web 程序都从 HTTP 请求中读取参数、头部与报文体，报文格式见 [[HTTP报文结构与缓存机制]]。

## 方法与步骤

1. 先看文件后缀与开头的声明，确认语言。
2. 找到接收用户输入的位置，顺着数据流读到数据库查询、命令执行、反序列化等危险操作。

## 示例（可复现）

运行环境：PHP 8.1、Node.js 18、OpenJDK 11。三段代码做同一件事：反转字符串并打印。

```php
<?php
$s = "flag{demo}";                       // 仅演示语法
echo strrev($s), "\n";
```

```js
const s = "flag{demo}";
console.log([...s].reverse().join(""));   // 展开为字符数组后反转
```

```java
public class Rev {
    public static void main(String[] args) {
        String s = "flag{demo}";
        System.out.println(new StringBuilder(s).reverse());
    }
}
```

示例输出，未实测（三段代码输出相同）：

```text
}omed{galf
```

## 常见坑

- 用其他语言的习惯读 PHP 的 `==`，忽略了类型转换后的比较结果；用 `==` 比较 Java 字符串，实际比较的是对象引用。

## 关联

- 前置：无
- 延伸：[[HTTP报文结构与缓存机制]]、[[Java与PHP代码审计概览]]、[[Java反序列化漏洞原理]]、[[JavaScript原型链污染]]、[[危险函数清单与审计要点]]

## 来源

- 原创。参考 PHP 语言手册 Language Reference；ECMAScript 语言规范（ECMA-262）；Java 语言规范（Java SE 11）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
