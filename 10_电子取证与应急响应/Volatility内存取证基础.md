---
title: Volatility内存取证基础
aliases: [Volatility, Volatility3, Volatility 3, Vol工具, 内存取证框架, volatility3]
direction: forensics-ir
domains: [forensics-ir]
topic: 内存取证
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Volatility 是内存取证框架：先识别操作系统并准备符号表，再用插件按「进程、网络、文件、注入痕迹」四条线提取结构化结果。
compliance: safe
mastery: 未学
priority: 低
tags: [方向/取证与应急响应, 类型/工具, 难度/L2, Volatility, 内存取证]
keywords: [Volatility, vol, windows.info, pslist, netscan, filescan, dumpfiles, malfind, 符号表, Symbol Table]
prerequisites: ["[[取证-内存镜像获取方法]]"]
related: ["[[取证-进程与网络连接提取]]", "[[取证-内存注入与恶意代码检测]]", "[[Volatility进阶与插件使用]]", "[[Misc-内存镜像快速处理]]"]
sources:
  - "原创"
  - "Volatility 3 官方文档 https://volatility3.readthedocs.io/（插件名与参数以官方文档为准）"
  - "Volatility 官方仓库 https://github.com/volatilityfoundation/volatility3"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-forensics-ir
version: 0.1
review_due: 2027-03-06
tool_version: latest@2026-12
tools: [Volatility]
---

# Volatility内存取证基础

> [!info] 本文适合谁
> 第一次拿到内存镜像文件、想知道怎么开始分析的读者。难度 L2 ｜ 类型 工具使用 ｜ 本文以 Volatility 3 为主，命令均未实测。

## 一句话结论

【事实】Volatility 是开源的内存取证框架。使用流程固定为三步：识别镜像的操作系统、准备对应的符号表（Symbol Table）、再按进程、网络、文件、注入痕迹四条线逐个运行插件。直接对镜像搜字符串，效率远低于先让框架把结构整理出来。

## 是什么与解决什么问题

- 【事实】内存镜像是物理内存的原始字节，没有文件系统那样的目录结构，需要按操作系统的内部数据结构去解析。
- 【事实】Volatility 自带各操作系统的解析逻辑，以插件形式提供「进程列表」「网络连接」「文件对象」「注册表」等视图。
- 【事实】Volatility 2 是旧的 Python 2 版本，用配置文件名指定系统版本；Volatility 3 是当前主线，用符号表替代配置文件。两者命令行参数不通用。

## 安装与环境

- 环境：支持 Python 3 的 Windows、Linux 或 macOS。
- 安装：用 Python 包管理器安装主程序。

```bash
# 环境：Linux 或 Windows，已安装 Python 3 与 pip
pip install volatility3
vol --help
```

示例命令，未实测；包名与依赖以官方仓库说明为准。

- 【事实】分析 Windows 镜像需要符号表；首次运行时框架会尝试联网下载，离线环境需提前准备并指定符号目录，相关开关以官方文档为准。
- 【经验】Linux 镜像需要与目标内核匹配的符号文件，制作方法见 [[Volatility进阶与插件使用]]。

## 快速上手

```bash
# 环境：已安装 Volatility 3；mem.raw 为内存镜像的副本
vol -f mem.raw windows.info      # 识别操作系统版本、内核构建与镜像信息
vol -f mem.raw windows.pslist    # 列出进程
```

示例命令，未实测。示例输出（未实测）：`windows.info` 会给出操作系统名称、版本号、内核构建号与镜像的页大小。

## 核心用法速查

| 目的 | 插件示例 | 结果说明 |
|---|---|---|
| 识别系统 | `windows.info` | 决定后续用哪套插件 |
| 进程列表 | `windows.pslist`、`windows.pstree` | 含父子关系与创建时间 |
| 命令行 | `windows.cmdline` | 需要进程仍在运行 |
| 网络连接 | `windows.netscan` | 本地与远端地址、端口、归属 |
| 文件对象 | `windows.filescan` | 给出文件对象的偏移 |
| 提取文件 | `windows.dumpfiles` | 需要文件对象的偏移 |
| 注入痕迹 | `windows.malfind` | 见 [[取证-内存注入与恶意代码检测]] |
| 注册表 | `windows.hivelist` | 列出内存中的 hive 位置 |

插件名随版本变化，以 Volatility 3 官方文档为准；Linux 镜像的插件名以官方文档为准。

## 典型场景

- CTF 内存题的快速分诊流程见 [[Misc-内存镜像快速处理]]。
- 应急响应时找可疑进程与外联，流程见 [[取证-进程与网络连接提取]]。
- 把提取出的文件再与磁盘镜像比对，磁盘侧的方法见 [[取证-文件系统原理与恢复基础]]。

## 常见坑

- 【经验】符号表不匹配时插件报错或输出为空，容易误判为「镜像里什么都没有」。
- 【经验】镜像的扩展名（`.raw`、`.mem`、`.vmem`、`.dmp`）不可信，先用系统信息插件确认能否解析。
- 【经验】把 Volatility 2 的参数套到 Volatility 3 上，命令直接报错。
- 【经验】提取文件直接输出到当前目录，和证据文件混在一起。

## 版本与验证

- 本文按 Volatility 3 的命令行形式书写，工具版本为 `latest@2026-12`，实际接口以官方文档为准。
- 全部命令未在真实镜像上运行。

## 关联

- 前置：[[取证-内存镜像获取方法]]
- 延伸：[[取证-进程与网络连接提取]]、[[取证-内存注入与恶意代码检测]]、[[Volatility进阶与插件使用]]、[[Misc-内存镜像快速处理]]

## 来源

- Volatility 3 官方文档与官方仓库；命令行接口以官方文档为准。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部命令、插件名与输出格式均未在真实镜像上运行核对
