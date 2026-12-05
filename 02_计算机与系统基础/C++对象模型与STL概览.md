---
title: C++对象模型与STL概览
aliases: [C++ Object Model, Vtable, Virtual Table, STL Overview, C++ 对象模型, 虚函数表, 虚表, 标准模板库]
direction: cs-fundamentals
domains: [cs-fundamentals, reverse-engineering]
topic: 编程语言基础
difficulty: L2
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: C++ 对象在内存中是成员变量按声明顺序排列，有虚函数时多一个指向虚表的指针；成员函数不占对象空间；STL 容器由固定布局的指针与计数组成。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/概念, 难度/L2, C++, 对象模型, 虚表, STL]
keywords: [vtable, vptr, 虚函数, 虚表, RTTI, typeinfo, name mangling, 名称修饰, std::string, SSO, std::vector, thiscall]
prerequisites: ["[[C语言指针与内存模型]]"]
related: ["[[C++-虚函数与继承与多态的汇编表现]]", "[[C++-STL容器内存布局]]", "[[C++-异常处理与RTTI]]", "[[逆向-C++类与虚表与RTTI识别]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-12-05
---

# C++对象模型与STL概览

## 一句话结论

【事实】没有虚函数的 C++ 对象就是按声明顺序排列的成员变量，与 C 的结构体相同；类里有虚函数时，对象开头多一个指向虚函数表（vtable）的指针。成员函数不占对象空间。标准模板库（STL）的容器由若干指针与计数组成，布局固定，可以直接从内存中认出。

## 新手直觉理解

对象像一台带插座的设备：面板上是各个旋钮（成员变量），插座连着一本目录（虚表），需要某项功能时顺着目录找到对应的那一页（函数地址）。成员函数像厂家的公共客服电话，写一本公共电话簿即可，不需要每台设备各印一份。

## 原理详解

### 没有虚函数的类

- 【事实】对象大小等于各成员按对齐规则排列后的大小，空类的大小为 1 字节；静态成员变量放在全局数据区，不属于任何对象。

### 虚函数与虚表

- 【事实】类中声明虚函数后，对象偏移 0 处多一个虚表指针（vptr），指向该类的虚表。
- 【事实】通用 ABI（Itanium C++ ABI，Linux 与 macOS 使用）的虚表在函数指针数组之前还有两项：到对象首地址的偏移与类型信息（typeinfo）指针，类型信息中带有类名。
- 【事实】虚调用编译为间接调用：先从对象取出 vptr，再取虚表中对应下标的函数地址，最后调用。
- 【事实】单继承时基类子对象排在前面，派生类重写虚函数后虚表对应项换成派生类的实现；多重继承下对象内会有多个 vptr，见 [[C++-虚函数与继承与多态的汇编表现]]。

### STL 容器的内存布局

| 容器 | 成员 | 大小（x86_64，libstdc++） |
|---|---|---|
| `std::string` | 指针、长度、容量或 16 字节内嵌缓冲区 | 32 字节 |
| `std::vector` | 起始、末尾、容量末尾三个指针 | 24 字节 |

- 【经验】`std::string` 采用短字符串优化（SSO）：不超过 15 个字符时直接存在对象内部，更长时才在堆上分配。容器布局随标准库实现而变，见 [[C++-STL容器内存布局]]。

### 名称修饰与逆向线索

- 【事实】编译器把函数签名编码进符号名，称为名称修饰（Name Mangling）。GCC 把 `Demo::add(int, int)` 编码为 `_ZN4Demo3addEii`，MSVC 编码为 `?add@Demo@@QEAAHHH@Z`。
- 【事实】识别虚调用（间接 `call`，目标来自对象首 8 字节）是划分类层次的起点，方法见 [[逆向-C++类与虚表与RTTI识别]]；异常处理与运行时类型信息是另一组线索，见 [[C++-异常处理与RTTI]]。

## 方法与步骤

1. 用 `sizeof` 打印类与容器的大小，对照上表确认标准库实现。
2. 用 `nm -C ./程序` 把修饰后的符号还原成可读形式。

## 示例（可复现）

运行环境：Ubuntu 22.04 x86_64，g++ 11.x。

```cpp
#include <cstdio>
struct Plain   { int a; long b; };                     /* 无虚函数 */
struct Base    { virtual int f() { return 1; } int x; };
struct Derived : Base { int f() override { return 2; } int y; };
int main() {
    Derived d; Base *p = &d;
    printf("Plain=%zu Base=%zu Derived=%zu call=%d\n",
           sizeof(Plain), sizeof(Base), sizeof(Derived), p->f());
    return 0;
}
```

```bash
g++ -o obj obj.cpp && ./obj      # 运行
```

示例输出，未实测：

```text
Plain=16 Base=16 Derived=16 call=2
```

- 【事实】`Derived` 没有变大，是因为新增的 `int y` 填进了 `Base` 尾部的对齐空隙；`call=2` 说明通过基类指针调用到了派生类的实现。

## 常见坑

- 以为成员函数在对象里：对象里只有数据与 vptr。
- 直接按一种标准库的布局读另一套标准库编译的程序：libc++ 与 libstdc++ 的 `std::string` 大小不同。

## 关联

- 前置：[[C语言指针与内存模型]]
- 延伸：[[C++-虚函数与继承与多态的汇编表现]]、[[C++-STL容器内存布局]]、[[C++-异常处理与RTTI]]、[[逆向-C++类与虚表与RTTI识别]]

## 来源

- 原创。参考 Itanium C++ ABI；Stanley Lippman《Inside the C++ Object Model》第 1、2 章。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测；容器大小随标准库实现变化，表中数值对应 libstdc++ x86_64
