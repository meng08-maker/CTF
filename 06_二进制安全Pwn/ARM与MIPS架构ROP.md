---
title: ARM与MIPS架构ROP
aliases: [ARM ROP, MIPS ROP, ARM32 ROP, AArch64 ROP, 跨架构 ROP]
direction: pwn
domains: [pwn, cs-fundamentals]
topic: ROP进阶
difficulty: L4
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: ROP 的思想与架构无关，差异只在参数寄存器、返回指令、指令编码与跳转细节：ARM32 可直接向 pc 弹栈并区分 Thumb，MIPS 需处理延迟槽与指令缓存。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Pwn, 类型/技术, 难度/L4, ARM, MIPS, ROP, 跨架构]
keywords: [ARM ROP, Thumb, pop pc, MIPS, delay slot, jr ra, cacheflush, qemu-user, gdb-multiarch]
prerequisites: ["[[ARM架构pwn基础]]", "[[MIPS架构pwn基础]]", "[[ROP基础与gadget搜索]]"]
related: ["[[ARM64与Thumb指令集概览]]", "[[MIPS与RISC-V指令集概览]]", "[[qemu-user搭建与调试环境]]", "[[gadget不足时的构造方法]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-pwn
version: 0.1
review_due: 2027-06-03
---

# ARM与MIPS架构ROP (ROP on ARM and MIPS)

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】ROP（Return-Oriented Programming，面向返回的编程）在 ARM 与 MIPS 上与 x86-64 同理，差别集中在四处：参数寄存器、返回指令、指令长度与跳转细节、调试环境。把差异列成表，x86-64 的思路可以逐项翻译过去。

## 新手直觉理解

ROP 是「用程序里已有的小片段拼出想做的事」。不同架构像不同的语言：语序和标点不同，句子结构一样。先查清楚「参数怎么递」「怎么回到下一句」，其余步骤不变。

## 原理详解

### 架构差异对照

| 项目 | x86-64 | ARM32（AAPCS） | AArch64 | MIPS（o32） |
|---|---|---|---|---|
| 参数寄存器 | rdi、rsi、rdx | r0–r3 | x0–x7 | a0–a3 |
| 返回方式 | `ret` | `pop {..., pc}` 或 `bx lr` | `ret` | `jr ra` |
| 系统调用号 | rax | r7 | x8 | v0 |
| 系统调用指令 | `syscall` | `svc #0` | `svc #0` | `syscall` |
| 指令长度 | 变长 | 4 字节，Thumb 为 2 或 4 | 4 | 4 |
| 额外注意 | 栈对齐 | Thumb 状态位 | 指针认证 | 延迟槽、指令缓存 |

### ARM32 的要点

- 【事实】pc（程序计数器）可以直接作为 `pop`、`mov`、`ldr` 的目标，所以「把返回地址弹进 pc」的片段非常常见，常与 `r0` 一起弹出。
- 【事实】地址最低位为 1 表示以 Thumb 状态跳转，为 0 表示 ARM 状态。目标函数的地址最低位要与它的指令编码一致，否则执行错乱。

### MIPS 的要点

- 【事实】许多跳转指令后带一个延迟槽（Delay Slot）：跳转生效前先执行紧随其后的一条指令。这影响栈布局，也可用来顺带设置参数。
- 【事实】函数把返回地址保存在 `ra` 寄存器并压入栈帧，返回时执行 `jr ra`。覆盖时要找准这个槽位，不能照搬 x86-64 的偏移经验。
- 【经验】真实 MIPS 硬件存在指令缓存一致性问题，写入的代码需刷新缓存后才生效；用户态模拟器不复现，导致「模拟器通过、真机失败」。
- 【事实】MIPS 有大端与小端两种字节序，拼接数据时须与目标一致。

## 方法与步骤

1. 用 `file` 确认架构、字节序与是否静态链接，基础见 [[ARM架构pwn基础]] 与 [[MIPS架构pwn基础]]。
2. 用 ROPgadget 或 ropper 搜索 gadget，工具按文件头识别架构，也可显式指定。
3. 按上表翻译参数与返回方式，先写只含一个调用的最小链。
4. 按 [[qemu-user搭建与调试环境]] 启动模拟器，配合 gdb-multiarch 在调用前核对寄存器。
5. 需要系统调用时，按对应架构的调用号与寄存器约定编写。

```bash
# 教学命令，示例输出未实测
ROPgadget --binary ./challenge_arm --only "pop"
ropper --file ./mips_bin --search "jr ra"
```

## 进阶与边界

- AArch64 支持指针认证与分支保护时，伪造的返回地址需通过验证，见 [[ARM64与Thumb指令集概览]]。

## 常见坑

- 【经验】ARM32 下忽略 Thumb 位，跳转后指令解码错误。
- 【经验】MIPS 下漏算延迟槽，多执行一条指令破坏寄存器。
- 【经验】大端目标按小端拼接数据。

## 检测与加固

- 检测信号：控制流停在非函数入口的地址；寄存器中出现栈地址。
- 加固措施：开启 PIE、NX 与栈保护；AArch64 启用指针认证与分支保护；及时更新交叉编译工具链。
- 等保 2.0 对应控制项：入侵防范、软件开发安全要求。

## 关联

- 前置：[[ARM架构pwn基础]]、[[MIPS架构pwn基础]]、[[ROP基础与gadget搜索]]
- 延伸：[[ARM64与Thumb指令集概览]]、[[MIPS与RISC-V指令集概览]]、[[qemu-user搭建与调试环境]]
- 相关技巧：[[gadget不足时的构造方法]]、[[ORW与seccomp逃逸]]

## 来源

- 原创，综合 ARM 过程调用标准（AAPCS）、MIPS o32 调用约定与 ROPgadget、ropper 的公开用法整理。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：示例命令与各架构细节均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
