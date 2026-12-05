---
title: 调试器工具箱-x64dbg与WinDbg
aliases: [x64dbg, WinDbg, x32dbg, Windows Debugger, Windows调试器]
direction: toolchain
domains: [toolchain, reverse-engineering]
topic: 调试器工具箱
difficulty: L1
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Windows 用户态调试 PE 程序用 x64dbg（32 位程序开 x32dbg，64 位开 x64dbg）；内核、驱动与蓝屏分析用微软官方的 WinDbg，两者分工不同，不能互相替代。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/工具链, 类型/工具, 难度/L1, x64dbg, WinDbg, 调试器]
keywords: [x64dbg, x32dbg, WinDbg, 内核调试, PE调试, 符号路径, F9]
tools: [x64dbg, WinDbg]
tool_version: "latest@2026-12"
prerequisites: []
related: ["[[x64dbg与OllyDbg调试基础]]", "[[WinDbg与内核调试入门]]", "[[调试器工具箱-gdb系概览]]", "[[调试插件清单与安装]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-toolchain
version: 0.1
review_due: 2027-03-05
---

# 调试器工具箱-x64dbg与WinDbg

> [!info] 本文适合谁
> 要在 Windows 下调 CTF 逆向题或分析内核问题的人。难度 L1 ｜ 类型 工具 ｜ 全部命令未实测。

## 一句话结论

【事实】x64dbg 是开源的 Windows 用户态调试器，WinDbg 是微软官方的 Windows 调试器（用户态与内核态都能调）。【经验】CTF 的 Windows 逆向题绝大多数情况用 x64dbg 就够，WinDbg 用于驱动、内核与蓝屏分析。

## 新手直觉理解

x64dbg 像 gdb 的 Windows 图形版：点按钮下断点、看寄存器与内存。WinDbg 像系统级的听诊器：能听到操作系统和驱动内部的声音。

## 是什么与解决什么问题

| 工具 | 定位 | 许可 | 脚本 | 适用 |
|---|---|---|---|---|
| x64dbg | 用户态图形调试器 | 【事实】开源免费 | 插件与脚本 | CTF 逆向题、用户态补丁 |
| WinDbg | 微软官方调试器 | 【事实】免费 | 扩展命令 | 内核、驱动、崩溃转储 |

【事实】x64dbg 安装包内含 x32dbg 与 x64dbg：调试 32 位进程开 x32dbg，调试 64 位进程开 x64dbg。

## 安装与环境

| 平台 | 方式 | 说明 |
|---|---|---|
| Windows | x64dbg 官方发布压缩包 | 【经验】解压即用，依赖 Visual C++ 运行库 |
| Windows | Windows SDK 的 Debugging Tools | 含 WinDbg |
| Windows | 应用商店安装 WinDbg | 【事实】微软提供的免费分发渠道 |

WinDbg 配符号服务器（微软公开的符号下载地址）：

```text
srv*C:\symbols*https://msdl.microsoft.com/download/symbols
# 写入 File → Symbol File Path 后执行 .reload，示例效果未实测
```

## 快速上手

x64dbg 调试一个 32 位示例程序：

1. 打开 x32dbg，`File → Open` 选择程序。
2. 【经验】程序默认停在系统断点，按 `F9` 运行到入口点。
3. 在反汇编窗口选中一行按 `F2` 下断点，再按 `F9` 运行。
4. `F7` 步入、`F8` 步过，`Ctrl+G` 跳转到地址。
5. 在命令栏输入 `bp MessageBoxW` 可对 API 下断点（示例，未实测）。

## 核心用法速查

| 目标 | x64dbg | WinDbg |
|---|---|---|
| 运行 / 继续 | `F9` | `g` |
| 步入 / 步过 | `F7` / `F8` | `t` / `p` |
| 下断点 | `F2` 或命令栏 `bp <地址>` | `bp <地址>` |
| 看调用栈 | 调用栈窗口 | `k` |
| 看模块 | 符号窗口 | `lm` |
| 看内存 | dump 窗口 `Ctrl+G` | `db <地址>` |
| 查看结构体 | 类型窗口 | `dt <类型名>` |
| 重载符号 | — | `.reload` |
| 列进程 | — | `!process 0 0` |

## 典型场景

- CTF 逆向题跟踪关键函数与修改跳转：[[x64dbg与OllyDbg调试基础]]。
- 内核驱动题、蓝屏转储分析：[[WinDbg与内核调试入门]]。
- 程序运行慢时用系统调用追踪工具定位卡点：[[strace与ltrace与Procmon追踪]]。

## 常见坑

- 【事实】用 x64dbg 打开 32 位程序会被提示改用 x32dbg，位数必须匹配。
- 【经验】WinDbg 没有符号时调用栈只有地址没有函数名，先配符号路径并 `.reload`。
- 【经验】WinDbg 调试内核需要第二台机器或虚拟机通过串口、命名管道或网络连接，调试器与被调试系统不能是同一个系统。
- 【经验】反调试题里程序检测到调试器会改变行为，按 [[逆向-断点类型与使用场景]] 换断点类型。
- 【事实】只调试自有程序、开源软件或 CTF 题目，不用于绕过商业软件授权。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | latest@2026-12，未实测 |
| 验证日期 | — |
| 已知版本差异 | 商店版 WinDbg 界面与经典版不同，命令相同 |
| 下次复审 | 2027-03-05（90 天） |

## 关联

- 延伸：[[x64dbg与OllyDbg调试基础]]、[[WinDbg与内核调试入门]]、[[调试器工具箱-gdb系概览]]、[[调试插件清单与安装]]

## 来源

- 原创；参考 x64dbg 官方文档与微软 Learn 中 WinDbg 入门文档。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测（快捷键、`bp`、符号路径配置）
