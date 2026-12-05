---
title: C语言指针与内存模型
aliases: [C Pointers and Memory Model, Pointer, Memory Segments, C 语言指针, 内存模型, 存储区]
direction: cs-fundamentals
domains: [cs-fundamentals, pwn, reverse-engineering]
topic: 编程语言基础
difficulty: L2
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: 指针是带类型的内存地址；C 程序的栈、堆、全局区、代码区在地址空间各有其位，读懂「地址、类型、所在区域」才能看懂汇编里的每次访存。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/概念, 难度/L2, C语言, 指针, 内存模型, 栈与堆]
keywords: [指针, 解引用, 取地址, 栈, 堆, bss, rodata, malloc, free, 野指针, 悬垂指针, lea, rbp]
prerequisites: ["[[字节序与数据对齐]]", "[[虚拟内存与地址翻译]]"]
related: ["[[x86与x64汇编阅读基础]]", "[[栈帧结构与调用约定-x64-ABI]]", "[[glibc-malloc与free实现结构]]", "[[栈溢出漏洞原理]]", "[[UAF释放后重用漏洞原理]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-12-05
---

# C语言指针与内存模型

## 一句话结论

【事实】指针就是带类型的内存地址。C 程序的数据分布在代码区、只读数据区、全局数据区、堆和栈中，各有固定的生长方向与权限。理解一个变量要同时看三件事：指针的值（地址）、指向的类型（决定解引用时读写多少字节、步进多少）、所在的内存区域（决定它何时失效）。

## 新手直觉理解

内存像一排带门牌号的储物格，指针是写着门牌号的纸条。纸条上还标着「这格放的是什么类型的东西」：标着 `int *` 就一次取 4 字节，标着 `char *` 就一次取 1 字节，纸条加一时走的距离也不同。局部变量住在「栈」这栋楼里，函数一走楼就清空；`malloc` 的数据住在「堆」区，要自己申请、自己归还。

## 原理详解

### 四个存储区域

| 区域 | 放什么 | 生长方向 |
|---|---|---|
| 代码区与只读数据区 | 机器码、字符串字面量、常量 | 固定，只读 |
| data 与 bss | 全局变量与静态变量 | 固定 |
| 堆 | `malloc` 申请的内存 | 向高地址生长 |
| 栈 | 局部变量、形参、返回地址 | 向低地址生长，最高的一段地址 |

- 【事实】未初始化的全局变量在 bss 区，加载时由内核清零，局部变量则不会。
- 【事实】`malloc` 得到的内存要由 `free` 归还，见 [[glibc-malloc与free实现结构]]。

### 指针的三个要素

- 【事实】`&x` 取地址，`*p` 解引用。`T *p` 表示 `p` 指向一个 `T` 类型的对象。
- 【事实】指针运算按指向类型的大小缩放：`int *p` 执行 `p + 1`，地址前进 4 字节；`p[i]` 等价于 `*(p + i)`，数组作为函数参数时退化为指向首元素的指针。

### 源码与汇编的对应

| C 语句 | x86_64 汇编（关闭优化） | 含义 |
|---|---|---|
| `int a = 5;` | `mov DWORD PTR [rbp-0x4], 5` | 局部变量放在栈帧基址下方 |
| `int *p = &a;` | `lea rax, [rbp-0x4]` | 取栈地址，`lea` 只算地址不访存 |
| `*p = 7;` | `mov rax, [rbp-0x10]` 再 `mov DWORD PTR [rax], 7` | 先取指针值，再写入该地址 |

- 【事实】`lea` 是识别「取地址」的关键指令，见 [[x86与x64汇编阅读基础]]；形参与局部变量的位置由栈帧决定，见 [[栈帧结构与调用约定-x64-ABI]]。

### 危险用法

- 【事实】野指针（未初始化就被解引用）与悬垂指针（指向已 `free` 的内存，即释放后重用漏洞，见 [[UAF释放后重用漏洞原理]]）都是常见漏洞来源；向栈上定长数组写入超过容量会覆盖返回地址，即栈溢出漏洞，见 [[栈溢出漏洞原理]]。

## 方法与步骤

1. 用 `gcc -O0 -S -masm=intel` 生成汇编，与源码逐行对照。
2. 在 gdb 中用 `&变量名` 查看地址，用 `info proc mappings` 判断地址落在哪个区域。

## 示例（可复现）

运行环境：Ubuntu 22.04 x86_64，gcc 11.x。输出中的地址为示例值。

```c
#include <stdio.h>
#include <stdlib.h>
int g_init = 1;          /* data 区 */
int g_zero;              /* bss 区 */
int main(void) {
    int a = 5;                                   /* 栈 */
    int *p = malloc(4 * sizeof(int));            /* 堆 */
    printf("stack=%p heap=%p data=%p bss=%p code=%p\n",
           (void *)&a, (void *)p, (void *)&g_init, (void *)&g_zero, (void *)main);
    free(p);
    return 0;
}
```

```bash
gcc -o seg seg.c && ./seg
```

示例输出，未实测：

```text
stack=0x7ffc0a1b2c3c heap=0x55d4a2b3f2a0 data=0x55d4a2b3e010 bss=0x55d4a2b3e014 code=0x55d4a2b3c169
```

- 【事实】栈地址以 `0x7ff` 开头，堆、全局区与代码段都紧挨着程序基址，规律与 [[虚拟内存与地址翻译]] 的布局一致。

## 常见坑

- 返回指向局部变量的指针，函数返回后该地址已失效。
- `free` 之后没有把指针置空，后续误用造成释放后重用；对指针做 `sizeof` 得到的只是指针本身 8 字节。

## 关联

- 前置：[[字节序与数据对齐]]、[[虚拟内存与地址翻译]]
- 延伸：[[x86与x64汇编阅读基础]]、[[栈帧结构与调用约定-x64-ABI]]、[[glibc-malloc与free实现结构]]、[[栈溢出漏洞原理]]、[[UAF释放后重用漏洞原理]]

## 来源

- 原创。参考 ISO/IEC 9899:2018 第 6.5 节。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
