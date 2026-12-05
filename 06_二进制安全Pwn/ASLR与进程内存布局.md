---
title: ASLR与进程内存布局
aliases: [ASLR, 地址空间布局随机化, Address Space Layout Randomization, 进程内存布局, 内存映射]
direction: pwn
domains: [pwn, cs-fundamentals]
topic: 基础与保护机制
difficulty: L2
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: ASLR 随机化栈、堆与共享库的基址但保留页内低 12 位，泄露一个地址就能推出整块基址，这是绝大多数利用的第一步。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Pwn, 类型/概念, 难度/L2, ASLR, 内存布局]
keywords: [ASLR, randomize_va_space, vmmap, maps, 基址泄露, libc 偏移]
prerequisites: ["[[虚拟内存与地址翻译]]", "[[二进制程序编译与加载过程]]"]
related: ["[[程序保护机制-NX与PIE与RELRO与Canary]]", "[[调试符号与PIE与ASLR处理]]", "[[ASLR与DEP与CFI与CET缓解机制]]", "[[libc版本识别与one-gadget]]"]
sources:
  - "原创"
  - "Linux 内核文档 sysctl/kernel.rst 中 randomize_va_space 说明"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-pwn
version: 0.1
review_due: 2027-12-05
---

# ASLR与进程内存布局

## 一句话结论

【事实】ASLR（Address Space Layout Randomization，地址空间布局随机化）在每次进程启动时随机化栈、堆、共享库与 PIE 代码段的基址，但随机粒度是内存页，低 12 位恒定。因此只要泄露任意一个地址，减去它在文件中的已知偏移，就能得到整块区域的基址——泄露地址是几乎所有利用的第一步。

## 新手直觉理解

把进程地址空间想成一栋大楼：代码、数据、堆、库、栈各占若干层。ASLR 是每次开业都把楼层重新编号，但每层内部的房间号（页内偏移）不变。只要知道某个房间的新门牌号，再对照旧楼层图，就能推算出整层楼搬到了哪里。

## 原理详解

### 开关档位

| `randomize_va_space` | 含义 |
|---|---|
| 0 | 关闭，地址固定 |
| 1 | 随机化栈、堆、共享库 |
| 2 | 在 1 的基础上随机化 brk 堆与 mmap 基址等 |

【经验】CTF 远程环境通常为 2；本地调试想复现固定地址可临时设为 0，调试完务必改回。

### 典型布局（x86-64 Linux）

| 区域 | 来源 | 【经验】大致位置 |
|---|---|---|
| 代码段与数据段 | ELF `PT_LOAD` 段 | 非 PIE 约 `0x400000`；PIE 约 `0x55…`/`0x56…` |
| 堆 | `brk` 扩展 | 紧跟程序映像之后 |
| 共享库与 mmap 区 | ld.so 装载 | `0x7f…` |
| 栈 | 主线程栈，向低地址增长 | `0x7ff…` |

以上数值随内核与发行版变化，只用于建立方向感，真实地址一律以调试器为准。

### 泄露后的推算

1. 用 `vmmap`（pwndbg）或 `cat /proc/<pid>/maps` 读出各段起止。
2. 从泄露的库函数地址减去该函数在 libc 中的偏移，得到 libc 基址。
3. 用基址加 `system`、`/bin/sh` 等符号偏移构造后续 payload，见 [[ret2libc利用]] 与 [[libc版本识别与one-gadget]]。
4. PIE 程序同理：泄露某个代码地址，减去其文件偏移得到 PIE 基址。

## 方法与步骤

1. 本地：在 gdb 中 `starti` 后执行 `vmmap`，记录各段基址；多次重启观察哪些段变化。
2. 远程：先找输出型漏洞（`puts`、`printf`、格式化字符串）拿一个地址。
3. 核对 libc 版本，再查符号偏移；版本不对则偏移全错。

## 示例（可复现）

```bash
cat /proc/sys/kernel/randomize_va_space   # 查看档位
cat /proc/self/maps                        # 查看本进程布局
```

示例输出，未实测：`2`；多行形如 `7f… r-xp … libc.so.6` 的映射记录。

## 进阶与边界

- 页内低 12 位固定，让「部分覆盖」成为 PIE 下的备选，见 [[PIE绕过方法]]。
- 泄露的地址来自哪一段决定能推出什么：栈地址推不出 libc，需要分别泄露。
- 调试器默认会关闭 ASLR，attach 调试时观察到的地址不能直接用于远程。

## 常见坑

- 【经验】gdb 下能跑通的固定地址，在远程因 ASLR 全部失效。
- 【经验】libc 基址算对，但 `system` 偏移查自另一个版本的 libc，导致跳转失败。
- 【经验】把 `vmmap` 中带 `rwx` 的 ld.so 相关段误认为可写的攻击目标。

## 关联

- 前置：[[虚拟内存与地址翻译]]、[[二进制程序编译与加载过程]]
- 延伸：[[程序保护机制-NX与PIE与RELRO与Canary]]、[[调试符号与PIE与ASLR处理]]、[[ASLR与DEP与CFI与CET缓解机制]]
- 应用：[[ret2libc利用]]、[[libc版本识别与one-gadget]]

## 来源

- 原创；参考 Linux 内核文档 `Documentation/sysctl/kernel.rst` 中 `randomize_va_space` 条目。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测；布局数值为经验值
