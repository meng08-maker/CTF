---
title: 工具链-分析器工具箱-MOC
aliases:
  - "工具链 分析器工具箱 索引"
direction: toolchain
domains:
  - "toolchain"
topic: 分析器工具箱
difficulty: L1
type: moc
status: draft
verification: 未验证
origin: AI生成
summary: 工具链方向「分析器工具箱」主题的索引页，共 3 篇笔记，按难度递进排列。
compliance: safe
tags:
  - "方向/工具链"
  - "类型/索引"
  - "难度/L1"
keywords:
  - "分析器工具箱"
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
# 工具链-分析器工具箱-MOC

> [!info] 本文适合谁
> 这是索引页，只做导航。工具链方向「分析器工具箱」主题共 3 篇笔记，建议按表格顺序（难度递进）阅读。

## 一句话结论

本页列出「分析器工具箱」主题的全部笔记；先读 L1、L2，再读 L3 及以上。

## 新手直觉理解

把本页当作该主题的书架：每一行是一本书，难度列是深浅，摘要列是内容简介。

## 笔记清单

| 笔记 | 类型 | 难度 | 一句话摘要 |
|---|---|---|---|
| [[静态分析器-IDA与Ghidra与BN选型]] | 资源 | L1 | 静态分析器选型结论是预算为零选 Ghidra，追求成熟反编译与插件生态选 IDA，重视脚本与中间语言选 Binary Ninja；新手先用免费方案，不必三个都装。 |
| [[反编译辅助工具与插件]] | 速查 | L2 | 反编译辅助分四类：识别编译器与壳用 Detect It Easy，恢复类型与结构体用 HexRaysPyTools，识别加密常量用 FindCrypt，做补丁差异用 Diaphora 或 BinDiff；插件装到用户目录。 |
| [[脚本化分析环境搭建]] | 环境 | L3 | 脚本化分析环境是 Linux 或 WSL2 加独立 Python 虚拟环境，加固定版本的 Ghidra headless、IDAPython、angr、capstone、unicorn、z3；用 requirements.txt 锁定依赖，保证批量分析可复现。 |

## 关联

- 所属方向：[[14_工具链与环境-MOC]]

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：脚本依据实际文件生成
- 未实测部分：无
