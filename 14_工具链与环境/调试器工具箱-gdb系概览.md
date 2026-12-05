---
title: 调试器工具箱-gdb系概览
aliases: [GDB, GNU Debugger, gdb, GDB调试器, gdb系]
direction: toolchain
domains: [toolchain, reverse-engineering, pwn]
topic: 调试器工具箱
difficulty: L1
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: gdb 是 Linux 下调试 ELF 程序的主力，装好 gdb 再加一个插件（pwndbg 或 GEF）；掌握断点、单步、寄存器、内存、调用栈五类命令即可覆盖 CTF 大部分调试需求。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/工具链, 类型/工具, 难度/L1, gdb, 调试器]
keywords: [gdb, pwndbg, GEF, peda, .gdbinit, break, vmmap, checksec]
tools: [gdb, pwndbg, GEF, peda]
tool_version: "latest@2026-12"
prerequisites: ["[[gdb调试入门与core-dump分析]]"]
related: ["[[调试插件清单与安装]]", "[[gdb-基础与调试流程]]", "[[pwndbg与GEF与peda插件用法]]", "[[调试器工具箱-x64dbg与WinDbg]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-toolchain
version: 0.1
review_due: 2027-03-05
---

# 调试器工具箱-gdb系概览

> [!info] 本文适合谁
> 第一次在 Linux 下调二进制、不知道 gdb 该装哪个插件的人。难度 L1 ｜ 类型 工具 ｜ 全部命令未实测。

## 一句话结论

【事实】gdb（GNU Debugger，GNU 调试器）是 Linux 下调试 ELF 可执行文件的标准工具；【经验】装 pwndbg 或 GEF 其中一个插件后，`checksec`、`vmmap` 等命令能让逆向与 Pwn 调试效率成倍提升。

## 新手直觉理解

调试器像一台可以随时按暂停键的电影播放器：断点是书签，单步是一帧一帧地放，寄存器窗口是演员当前的状态，插件只是把字幕做得更清楚。

## 是什么与解决什么问题

gdb 解决「程序为什么不按我想的方式运行」：看运行到哪、寄存器里是什么、内存里是什么、调用栈从哪来。常见组成：

| 组件 | 作用 | 备注 |
|---|---|---|
| gdb 本体 | 断点、单步、寄存器、内存、core 文件 | 命令行界面 |
| pwndbg | 增强显示，自带 checksec、vmmap、heap | 【经验】逆向与 Pwn 常用 |
| GEF | 多架构支持，pattern、补丁命令 | 更新活跃 |
| peda | 早期增强脚本 | 【事实】更新缓慢 |

三者只能装一个，对比与安装见 [[调试插件清单与安装]]。

## 安装与环境

| 平台 | 方式 | 命令 | 备注 |
|---|---|---|---|
| Ubuntu | apt | `sudo apt install -y gdb` | 版本较旧但够用 |
| 其他 Linux | 包管理器 | `sudo dnf install gdb` 等 | 以发行版为准 |
| Windows | WSL2 | 在 WSL 内按 Ubuntu 方式安装 | 见 [[WSL使用与常见坑点]] |
| macOS | Homebrew | `brew install gdb` | 需额外签名，未实测 |

```bash
gdb --version
# 示例输出，未实测：GNU gdb (Ubuntu 12.1-0ubuntu1~22.04) 12.1
```

## 快速上手

```gdb
gdb -q ./chal             # -q 不打印版权信息
(gdb) b main              # 在 main 下断点
(gdb) r                   # 运行，停在断点
(gdb) ni                  # 单步，遇到函数调用不进入
(gdb) si                  # 单步，进入函数
(gdb) info registers      # 查看寄存器
(gdb) x/10i $pc           # 反汇编当前 pc 处 10 条指令
(gdb) bt                  # 调用栈
(gdb) q                   # 退出
# 示例输出，未实测：Breakpoint 1, 0x0000555555555149 in main ()
```

## 核心用法速查

| 目标 | 命令 | 说明 |
|---|---|---|
| 地址断点 | `b *0x555555555149` | 【经验】PIE 程序需运行后用实际地址 |
| 删除断点 | `d 1` / `d` | 按编号或全部 |
| 继续 | `c` | 到下一个断点 |
| 跳出函数 | `finish` | 返回调用者 |
| 打印变量 | `p var` / `p $rsp` | — |
| 看字符串 | `x/s 0x555555556000` | — |
| 看内存 | `x/20x $rsp` | 20 个四字节十六进制 |
| 反汇编 | `disas main` | — |
| 内存布局 | `vmmap` | pwndbg 与 GEF 提供 |
| 保护检查 | `checksec` | pwndbg 与 GEF 提供 |
| 栈偏移 | `pattern create 100` / `pattern search` | GEF，pwndbg 用 `cyclic` |

## 典型场景

- 逆向题定位校验函数：`b strcmp` 后 `bt` 看调用处。
- Pwn 题测溢出偏移：pattern 与 `x/40x $rsp`，见 [[pwntools使用指南]]。
- 程序崩溃分析 core 文件：`gdb ./chal core`，见 [[gdb调试入门与core-dump分析]]。

## 常见坑

- 【事实】gdb 启动被调试程序时默认关闭地址随机化，gdb 里的地址与直接运行时不同。
- 【经验】PIE 程序在入口前用固定地址下断会失败，先 `starti` 或 `b main`，见 [[调试符号与PIE与ASLR处理]]。
- 【事实】`.gdbinit` 里同时加载多个插件会命令冲突。
- 【经验】调试 32 位程序需要 32 位运行库，Ubuntu 上安装 `gcc-multilib`。
- 【经验】插件输出很多，写自动化脚本时关闭上下文显示。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | latest@2026-12，未实测（参考 gdb 12.x） |
| 验证日期 | — |
| 已知版本差异 | gdb 14 起默认文本界面与老版本略有不同，命令不变 |
| 下次复审 | 2027-03-05（90 天） |

## 关联

- 前置：[[gdb调试入门与core-dump分析]]
- 延伸：[[调试插件清单与安装]]、[[gdb-基础与调试流程]]、[[pwndbg与GEF与peda插件用法]]、[[调试器工具箱-x64dbg与WinDbg]]

## 来源

- 原创；参考 gdb 官方手册（Running、Stopping、Data 章节）与 pwndbg、GEF 项目 README。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
