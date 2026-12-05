---
title: ARM架构pwn基础
aliases: [ARM Exploitation, ARM32 pwn, AArch32 pwn, ARM 栈溢出, Thumb ROP]
direction: pwn
domains: [pwn, reverse-engineering, cs-fundamentals]
topic: 架构与跨平台
difficulty: L4
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: ARM32 的利用思路与 x86 相同，差异在寄存器分工、返回地址位置、ARM 与 Thumb 两种状态以及固定长度指令对 gadget 的影响。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Pwn, 类型/技术, 难度/L4, ARM, Thumb, ROP, 嵌入式]
keywords: [ARM, AArch32, Thumb, r0, lr, sp, pc, bx lr, blx, pop pc, qemu-arm, gdb-multiarch]
prerequisites: ["[[ARM64与Thumb指令集概览]]"]
related: ["[[ARM与MIPS架构ROP]]", "[[ROPgadget与ropper使用]]", "[[qemu-user搭建与调试环境]]", "[[MIPS架构pwn基础]]", "[[栈帧结构与调用约定]]"]
sources:
  - "原创"
  - "https://developer.arm.com/documentation/"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-pwn
version: 0.1
review_due: 2027-06-03
---

# ARM架构pwn基础

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

ARM32（AArch32）的利用思路与 x86 相同，差异集中在四处：参数与返回地址放在寄存器里、ARM 与 Thumb 两种执行状态、4 字节定长指令、以及「读到的 PC 领先于当前指令」。

## 原理详解

### 与 x86 的差异

| 项目 | ARM32（AAPCS） | x86-64 |
|---|---|---|
| 参数 | `r0`–`r3`，其余入栈 | `rdi`、`rsi`、`rdx`、`rcx`、`r8`、`r9` |
| 返回值 | `r0` | `rax` |
| 返回地址 | `lr`（`r14`），非叶函数才存栈 | 直接压栈 |
| 栈指针 | `sp`（`r13`） | `rsp` |
| 返回指令 | `bx lr` | `ret` |
| 指令长度 | ARM 态 4 字节；Thumb 2 或 4 字节 | 变长 |

【事实】ARM 态读取 `pc` 得到当前指令地址加 8，Thumb 态加 4，这是流水线遗留的可见效应。
【事实】函数地址最低位为 1 表示以 Thumb 态跳转；`bx`、`blx` 按该位切换状态。

### 对利用的影响

- 【事实】栈溢出覆盖的是「函数序言保存到栈上的 `lr`」，叶函数不保存 `lr`，溢出无法直接改返回地址。
- 【事实】ARMv7 中 `pop {…, pc}` 不切换执行状态，跨状态调用要靠 `bx`、`blx`。
- 【事实】ARM 态立即数不是任意 32 位都能编码，构造常量要用 `MOVW`、`MOVT` 或从内存加载。
- 【经验】定长指令意味着 gadget 只能从指令边界取得，不能像 x86 那样从未对齐位置截出新指令。

## 方法与步骤

1. `file` 确认架构与字节序；Thumb 代码需按 Thumb 模式反汇编。
2. 在 qemu-user 或真机上跑起来，环境见 [[qemu-user搭建与调试环境]]。
3. 求溢出偏移：`context.arch='arm'` 后用 `cyclic`。
4. 找 gadget：参数寄存器 gadget、函数地址寄存器 gadget、带 `blx` 的间接调用 gadget，工具见 [[ROPgadget与ropper使用]]。
5. 按「设置参数 → 设置函数地址寄存器 → 间接调用」的结构串联；有地址随机化时先安排泄露。

## 示例（可复现）

【经验】自编译 ARM crackme 上常见的 gadget 形态如下（示意，未实测）。

```asm
; ARM 态：取第一个参数并同时控制 pc
pop {r0, r4, pc}

; Thumb 态：把函数地址放入 r3
pop {r3, pc}

; 间接调用：按 r3 最低位切换到对应状态后跳转
blx r3
```

```bash
arm-linux-gnueabihf-gcc -no-pie -fno-stack-protector -g -o chall_arm chall.c
qemu-arm -L /usr/arm-linux-gnueabihf ./chall_arm      # 示例命令，未实测
```

## 进阶与边界

- 【经验】ARM64（AArch64）返回地址在 `x30`，用 `ret` 返回，栈 16 字节对齐，gadget 多为 `ldp x29, x30, [sp], #N; ret`，寄存器与指令概览见 [[ARM64与Thumb指令集概览]]。
- 【经验】真实设备上的指令缓存与数据缓存不一致，改写代码后需刷新缓存；qemu-user 中通常无此问题。本文不给出 shellcode。

## 常见坑

- 【经验】把 Thumb 函数地址当成 ARM 态调用，直接崩溃。
- 【经验】在 ARMv7 上指望 `pop {pc}` 切换到 Thumb。
- 【经验】gadget 列表里混入未对齐的假 gadget，没有在调试器里核对。
- 【经验】忘记 qemu-user 与真机的地址布局差异，本地偏移照搬到远程。

## 检测与加固

- 检测信号：崩溃地址落在非预期位置；设备异常复位日志；调试器显示返回地址被输入数据覆盖。
- 加固措施：`-fstack-protector-strong`、PIE、NX（ARM 页表的 XN 位）、RELRO；ARMv8.3 及以后可用指针认证（PAC）与分支目标识别（BTI）。
- 等保 2.0 对应控制项：安全计算环境—入侵防范；安全建设管理—自行软件开发。

## 关联

- 前置：[[ARM64与Thumb指令集概览]]
- 延伸：[[ARM与MIPS架构ROP]]、[[ROPgadget与ropper使用]]、[[qemu-user搭建与调试环境]]、[[MIPS架构pwn基础]]、[[栈帧结构与调用约定]]

## 来源

- Arm 架构文档（AAPCS 调用约定与 ARMv7-A 手册）：https://developer.arm.com/documentation/

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例代码、命令与输出均未实测
