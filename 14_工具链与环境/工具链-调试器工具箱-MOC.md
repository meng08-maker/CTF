---
title: 工具链-调试器工具箱-MOC
aliases:
  - "工具链 调试器工具箱 索引"
direction: toolchain
domains:
  - "toolchain"
topic: 调试器工具箱
difficulty: L1
type: moc
status: draft
verification: 未验证
origin: AI生成
summary: 工具链方向「调试器工具箱」主题的索引页，共 3 篇笔记，按难度递进排列。
compliance: safe
tags:
  - "方向/工具链"
  - "类型/索引"
  - "难度/L1"
keywords:
  - "调试器工具箱"
  - "工具链"
related:
  - "[[14_工具链与环境-MOC]]"
sources:
  - "原创"
created: 2026-12-06
updated: 2026-12-06
author: kb_tool
version: 1.0
---
# 工具链-调试器工具箱-MOC

> [!info] 本文适合谁
> 这是索引页，只做导航。工具链方向「调试器工具箱」主题共 3 篇笔记，建议按表格顺序（难度递进）阅读。

## 一句话结论

本页列出「调试器工具箱」主题的全部笔记；先读 L1、L2，再读 L3 及以上。

## 新手直觉理解

把本页当作该主题的书架：每一行是一本书，难度列是深浅，摘要列是内容简介。

## 笔记清单

| 笔记 | 类型 | 难度 | 一句话摘要 |
|---|---|---|---|
| [[调试插件清单与安装]] | 速查 | L1 | 调试插件的原则是一个调试器只装一个主插件：gdb 配 pwndbg 或 GEF，x64dbg 用内置 Scylla 与官方插件目录，WinDbg 靠符号与扩展命令；安装前核对版本兼容。 |
| [[调试器工具箱-gdb系概览]] | 工具 | L1 | gdb 是 Linux 下调试 ELF 程序的主力，装好 gdb 再加一个插件（pwndbg 或 GEF）；掌握断点、单步、寄存器、内存、调用栈五类命令即可覆盖 CTF 大部分调试需求。 |
| [[调试器工具箱-x64dbg与WinDbg]] | 工具 | L1 | Windows 用户态调试 PE 程序用 x64dbg（32 位程序开 x32dbg，64 位开 x64dbg）；内核、驱动与蓝屏分析用微软官方的 WinDbg，两者分工不同，不能互相替代。 |

## 关联

- 所属方向：[[14_工具链与环境-MOC]]

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：脚本依据实际文件生成
- 未实测部分：无
