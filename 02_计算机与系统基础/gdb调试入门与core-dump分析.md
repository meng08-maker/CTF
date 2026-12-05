---
title: gdb调试入门与core-dump分析
aliases: [gdb, GNU Debugger, Core Dump Analysis, 调试器, 核心转储]
direction: cs-fundamentals
domains: [cs-fundamentals, reverse-engineering, pwn]
topic: 编译链接与调试基础
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: gdb 靠断点、单步、查看内存与寄存器观察程序真实行为；程序崩溃后用 core 文件配合 bt 与 x/i 定位出错指令，是逆向与 Pwn 的基本功。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/工具, 难度/L2, gdb, core dump, 调试]
keywords: [gdb, break, x/i, bt, core dump, ulimit -c, core_pattern, gdb-multiarch]
tools: [gdb, gdb-multiarch]
tool_version: "latest@2026-12"
prerequisites: ["[[从预处理到链接的编译流程]]", "[[x86与x64汇编阅读基础]]"]
related: ["[[gdb-基础与调试流程]]", "[[pwndbg与GEF与peda插件用法]]", "[[调试符号与PIE与ASLR处理]]", "[[strace与ltrace与Procmon追踪]]", "[[pwntools使用指南]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-03-05
---

# gdb调试入门与core-dump分析

> [!info] 本文适合谁
> 难度 L2 ｜ 类型 工具 ｜ 前置：[[从预处理到链接的编译流程]]、[[x86与x64汇编阅读基础]] ｜ 验证版本：未验证 ｜ 适合第一次在命令行里调试 C 程序或 CTF 二进制的读者。

## 一句话结论

gdb（GNU Debugger）让程序在断点处暂停，查看与修改寄存器、内存、调用栈，再逐条指令执行；程序崩溃后，用 `bt` 看调用栈、`x/i $pc` 看出错指令、`info registers` 看现场，即可定位原因。

## 是什么与解决什么问题

【事实】静态分析只能推测程序会做什么，gdb 给出程序实际做了什么：真实参数、真实地址、真实分支。逆向中验证猜想、Pwn 中测量偏移都靠它；更系统的调试流程见 [[gdb-基础与调试流程]]。

## 安装与环境

| 平台 | 方式 | 命令/入口 | 备注 |
|---|---|---|---|
| Linux | 包管理器 | `sudo apt install gdb gdb-multiarch` | multiarch 用于跨架构 |
| Windows | WSL | 同上 | 见 [[WSL使用与常见坑点]] |
| macOS | 系统自带 `lldb` | `lldb` 命令名不同 | 也可用 Homebrew 安装 gdb |

## 快速上手

运行环境：Ubuntu 22.04，gdb 12。用 `gcc -g -O0` 编译后调试。

```bash
gdb -q ./hello
(gdb) break main              # 在 main 下断点
(gdb) run                    # 运行到断点，示例输出，未实测：Breakpoint 1, main () at hello.c:3
(gdb) next                   # 执行一行（不进函数）
(gdb) step                   # 执行一行（进入函数）
(gdb) print argc             # 打印变量
(gdb) continue               # 运行到下一个断点或结束
(gdb) quit
```

## 核心用法速查

| 目标 | 命令 | 说明 |
|---|---|---|
| 下断点 | `b main`、`b *0x401136`、`tbreak *地址` | `tbreak` 只停一次 |
| 数据断点 | `watch var` | 变量被改时停下 |
| 条件断点 | `b foo if x==3` | 满足条件才停 |
| 看栈 | `bt`、`info frame` | 调用栈与当前栈帧 |
| 寄存器 | `info registers`、`p $rsp` | 通用寄存器 |
| 看内存 | `x/4xw $rsp`、`x/s $rdi` | 数量、格式、尺寸 |
| 反汇编 | `disassemble main`、`x/6i $pc` | 从当前位置看 6 条指令 |
| 指令级单步 | `ni`、`si` | 不进入 / 进入 call |
| 改值 | `set var x=0`、`set $rax=1` | 直接修改现场 |
| 追进子进程 | `set follow-fork-mode child` | 默认跟父进程 |
| Intel 语法 | `set disassembly-flavor intel` | 默认是 AT&T 语法 |

【事实】默认情况下 gdb 启动被调试进程时会关闭其地址随机化，便于得到稳定地址；这与真实运行环境不同，处理方法见 [[调试符号与PIE与ASLR处理]]。调试时显示源码需要 `-g` 编译的调试信息；没有调试信息时用 [[pwndbg与GEF与peda插件用法]] 所述插件看汇编更省力。

## 典型场景

运行环境：Ubuntu 22.04。程序收到段错误（SIGSEGV）后分析转储。

```bash
ulimit -c unlimited                # 允许当前 shell 产生 core 文件
cat /proc/sys/kernel/core_pattern   # 看转储去向（示例输出，未实测）：
# core                               ← 落在当前工作目录
./crash; echo $?
# 示例输出，未实测：Segmentation fault (core dumped)  139

gdb -q ./crash core
(gdb) bt                            # 崩溃时的调用栈
(gdb) x/i $pc                       # 出错指令
(gdb) info registers rip rsp        # 指令地址与栈指针
(gdb) x/4xg $rsp                   # 栈顶附近的内容
```

【事实】退出码 139 即 128 加信号编号 11（SIGSEGV），信号概念见 [[信号与进程间通信]]。【事实】若 `core_pattern` 以管道符开头，系统把转储交给对应程序处理（如 `systemd-coredump` 或 Ubuntu 的 apport），此时用 `coredumpctl gdb` 或到 `/var/crash` 取转储。

【经验】看不到调用了什么系统调用时，交给 [[strace与ltrace与Procmon追踪]]；要与被测程序自动交互时用 [[pwntools使用指南]] 的调试接口。

## 常见坑

- 用 `-O2` 编译后调试，断点跳行、变量显示「optimized out」。
- 在关闭地址随机化的 gdb 里测好的偏移，到真实环境地址全变。
- `x/s` 指向未映射的地址，报「Cannot access memory」，先确认地址有效。
- 忘了 `set follow-fork-mode`，程序 fork 后 gdb 跟的是父进程。
- 栈帧被破坏后 `bt` 输出无意义，改用 `x/32xg $rsp` 手工扫描返回地址。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证 |
| 验证日期 | — |
| 已知版本差异 | 插件与 Python 脚本接口对 gdb、Python 版本有要求，以插件文档为准；跨架构调试需 gdb-multiarch |
| 下次复审 | 90 天后 |

## 关联

- 前置：[[从预处理到链接的编译流程]]、[[x86与x64汇编阅读基础]]
- 延伸：[[gdb-基础与调试流程]]、[[pwndbg与GEF与peda插件用法]]、[[调试符号与PIE与ASLR处理]]
- 相邻工具：[[strace与ltrace与Procmon追踪]]、[[pwntools使用指南]]
- 相关基础：[[信号与进程间通信]]、[[栈帧结构与调用约定]]

## 来源

- 原创；参考 GNU gdb 文档第 8 章（Stopping and Continuing）、第 10 章（Coredump）与 `core(5)` 手册页。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
