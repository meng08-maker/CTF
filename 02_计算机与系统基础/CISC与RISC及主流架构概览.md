---
title: CISC与RISC及主流架构概览
aliases: [CISC vs RISC, CISC, RISC, Complex Instruction Set Computer, Reduced Instruction Set Computer, 指令集架构, ISA]
direction: cs-fundamentals
domains: [cs-fundamentals, reverse-engineering]
topic: 计算机组成与体系结构
difficulty: L1
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: CISC（x86）指令多、长度可变，RISC（ARM、RISC-V）指令少、等长；CTF 常见 x86-64、ARM64、MIPS，用 file 与 readelf 识别架构是逆向第一步。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/概念, 难度/L1, 指令集, x86, ARM, MIPS, RISC-V]
keywords: [x86-64, AArch64, ARM64, Thumb, MIPS, RISC-V, e_machine, Machine, readelf, file, 指令集架构]
prerequisites: ["[[CPU指令执行模型与流水线]]"]
related: ["[[x86与x64汇编阅读基础]]", "[[ARM64与Thumb指令集概览]]", "[[MIPS与RISC-V指令集概览]]", "[[文件格式识别-magic与file与binwalk]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-12-05
---

# CISC与RISC及主流架构概览

## 一句话结论

【事实】复杂指令集计算机（Complex Instruction Set Computer，CISC）以 x86 为代表，指令数量多、长度可变；精简指令集计算机（Reduced Instruction Set Computer，RISC）以 ARM、RISC-V 为代表，指令少、等长、只有加载与存储指令访问内存。CTF 中最常见的是 x86-64、ARM64 与 MIPS，识别架构是逆向的第一步。

## 新手直觉理解

CISC 像带「一键煲汤」功能的料理机，按一个键完成一整套动作；RISC 像基础款料理机，只有切、搅、加热几个基本键，复杂菜谱要自己组合步骤。两种思路做出来的菜一样，区别在于每条指令承载多少工作。

## 原理详解

### 两种设计思路

| 对比项 | CISC（x86） | RISC（ARM64、RISC-V） |
|---|---|---|
| 指令长度 | 可变，1 到 15 字节 | 等长，4 字节 |
| 访存方式 | 运算指令可直接操作内存 | 只有加载与存储指令访问内存 |
| 通用寄存器 | x86-64 有 16 个 | ARM64 有 31 个，RISC-V 有 32 个 |
| 代码密度 | 较高 | 较低，压缩指令可弥补 |

- 【经验】指令长度可变让反汇编器可能从错误位置开始解码；现代 x86 处理器在内部把复杂指令拆成类似 RISC 的微操作执行，两种设计在实践中互相融合。

### 主流架构速览

| 架构 | 位宽 | 字节序 | 常见场景 |
|---|---|---|---|
| x86 | 32 位 | 小端 | 老 CTF 题、Windows 程序 |
| x86-64（AMD64） | 64 位 | 小端 | Linux 与 Windows 桌面、Pwn 题 |
| ARM（AArch32） | 32 位 | 可配置，默认小端 | 安卓、嵌入式、IoT 固件 |
| ARM64（AArch64） | 64 位 | 小端为主 | 手机、ARM 服务器 |
| MIPS | 32 或 64 位 | 大端或小端 | 路由器与摄像头固件 |
| RISC-V | 32 或 64 位 | 小端为主 | 新型嵌入式设备与教学 |

- 【事实】ARM 的 Thumb 指令集混用 2 字节与 4 字节指令以提升代码密度，见 [[ARM64与Thumb指令集概览]]。
- 【事实】各架构调用约定不同：x86-64 用寄存器传前六个整型参数，ARM64 用 `x0` 到 `x7`，返回地址存放在 `x30`。

### 识别架构的方法

- 【事实】`file` 命令读取可执行文件头并输出架构信息。
- 【事实】ELF 文件头偏移 `0x12` 处的 2 字节是机器类型：`0x03` 为 x86，`0x3E` 为 x86-64，`0x28` 为 ARM，`0xB7` 为 ARM64，`0x08` 为 MIPS，`0xF3` 为 RISC-V。

## 方法与步骤

1. 执行 `file <文件>`，读出「64-bit」「x86-64」等字段。
2. 对 ELF 执行 `readelf -h <文件>`，读取 Class、Data、Machine 三行，并在反汇编器中选择对应的处理器类型。

## 示例（可复现）

运行环境：Ubuntu 22.04 x86_64，file 5.41，binutils 2.38。

```bash
file /bin/ls                                  # 读文件头判断格式与架构
readelf -h /bin/ls | grep -E "Class|Data|Machine"
```

示例输出，未实测：

```text
/bin/ls: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0
  Class:                             ELF64
  Data:                              2's complement, little endian
  Machine:                           Advanced Micro Devices X86-64
```

## 进阶与边界

- 确认架构之后还要判断编译器与 libc 版本，见 [[由文件格式推断编译器与架构]]；x86-64 指令细节见 [[x86与x64汇编阅读基础]]。

## 常见坑

- 把 32 位程序当成 64 位分析，指针宽度与调用约定全部对不上。
- 用 x86 反汇编器打开 ARM 固件，得到大量无意义指令。
- 以为 MIPS 一定是大端，实际大小端都有，以文件头的 Data 字段为准。

## 关联

- 前置：[[CPU指令执行模型与流水线]]
- 延伸：[[x86与x64汇编阅读基础]]、[[ARM64与Thumb指令集概览]]、[[MIPS与RISC-V指令集概览]]、[[文件格式识别-magic与file与binwalk]]

## 来源

- 原创。参考 System V AMD64 ABI；ARM Architecture Reference Manual for A-profile；Hennessy & Patterson《Computer Organization and Design》。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
