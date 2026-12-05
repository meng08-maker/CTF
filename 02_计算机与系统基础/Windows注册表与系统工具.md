---
title: Windows注册表与系统工具
aliases: [Windows Registry, regedit, 注册表, Windows 系统工具, hive]
direction: cs-fundamentals
domains: [cs-fundamentals, forensics-ir, toolchain]
topic: 系统使用
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: 注册表是 Windows 的层次化配置库，分五个根键、值有固定数据类型；reg 与 PowerShell 可查询，系统自带工具覆盖进程、服务、事件与磁盘检查。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/工具, 难度/L2, 注册表, 系统工具]
keywords: [HKLM, HKCU, reg query, regedit, msconfig, services.msc, eventvwr, Procmon, sfc]
tools: [reg, regedit, msconfig, Procmon]
tool_version: "latest@2026-12"
prerequisites: []
related: ["[[取证-Windows注册表关键位置]]", "[[Windows事件日志分析]]", "[[strace与ltrace与Procmon追踪]]", "[[Shell与PowerShell脚本基础]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-03-05
---

# Windows注册表与系统工具

> [!info] 本文适合谁
> 难度 L2 ｜ 类型 工具 ｜ 前置：无 ｜ 验证版本：未验证 ｜ 适合主要用 Linux、需要补 Windows 侧配置与排查能力的读者。

## 一句话结论

注册表（Windows Registry）是 Windows 存放系统与应用配置的层次数据库，由根键、子键、值三级组成；命令行用 `reg` 查询改写，图形界面用 `regedit`，系统自带工具覆盖启动项、服务、进程、事件日志与系统文件检查。

## 是什么与解决什么问题

【事实】注册表替代了早期 INI 文件，把配置集中到若干「配置单元（hive）」文件里。程序的行为常由某个键值决定，找不到设置界面时可直接查注册表。

## 安装与环境

【事实】`reg`、`regedit`、`msconfig`、`eventvwr`、`services.msc` 等均为 Windows 自带组件；`Procmon`（Process Monitor）与 `Process Explorer` 属于 Sysinternals 套件，需单独获取，追踪用法见 [[strace与ltrace与Procmon追踪]]。

## 快速上手

运行环境：Windows 10/11。

```bat
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion" /v ProgramFilesDir
:: 示例输出，未实测：
:: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion
::     ProgramFilesDir    REG_EXPAND_SZ    %ProgramFiles%
```

## 核心用法速查

【事实】五个根键：

| 根键 | 缩写 | 内容 |
|---|---|---|
| HKEY_LOCAL_MACHINE | HKLM | 全局系统配置 |
| HKEY_CURRENT_USER | HKCU | 当前用户配置 |
| HKEY_USERS | HKU | 各用户配置单元 |
| HKEY_CLASSES_ROOT | HKCR | 文件关联、COM |
| HKEY_CURRENT_CONFIG | HKCC | 当前硬件配置 |

【事实】常见数据类型：`REG_SZ` 字符串、`REG_DWORD` 32 位整数、`REG_QWORD` 64 位整数、`REG_BINARY` 二进制、`REG_MULTI_SZ` 多字符串、`REG_EXPAND_SZ` 含环境变量的字符串。

| 目标 | 命令 | 说明 |
|---|---|---|
| 查子键 | `reg query HKCU\Software\Demo` | `/s` 递归，`/v` 指定值名 |
| 导出备份 | `reg export HKCU\Software\Demo backup.reg` | 文本格式，可对比差异 |
| 改值 | `reg add HKCU\Software\Demo /v Ver /t REG_DWORD /d 2 /f` | HKLM 下写入需管理员 |
| 启动项 | `reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | HKLM 下有同名键 |
| 系统配置 | `msconfig` | 启动项、服务、引导 |
| 服务 | `services.msc` 或 `sc query` | 启动类型与状态 |
| 进程资源 | `resmon`、`taskmgr` | 网络、磁盘、CPU 占用 |
| 事件 | `eventvwr` | 日志分析见 [[Windows事件日志分析]] |
| 系统文件 | `sfc /scannow` | 修复被改动的系统文件 |
| 磁盘 | `chkdsk`、`dism /Online /Cleanup-Image /RestoreHealth` | 文件系统与映像修复 |
| 信息汇总 | `msinfo32`、`systeminfo` | 硬件与系统版本 |

【事实】64 位系统上，32 位程序访问 `HKLM\SOFTWARE` 时被重定向到 `WOW6432Node` 子键，查不到值时先检查是否被重定向。

## 典型场景

【事实】用户登录后会自动启动程序的位置包括 `Run` 与 `RunOnce` 键、启动文件夹、计划任务、服务。排查陌生自启项时按这几个位置逐一查看，属于防御性的配置核查；取证视角的键值位置见 [[取证-Windows注册表关键位置]]。

## 常见坑

- 直接在 `regedit` 里改 HKLM：没有还原点，先 `reg export` 备份。
- 忽略 `WOW6432Node` 重定向，以为值不存在。
- `.reg` 文件双击导入：内容没看清就合并，先在编辑器里读一遍。
- `WMIC` 已被微软弃用，新系统用 PowerShell 的 CIM 命令替代，脚本写法见 [[Shell与PowerShell脚本基础]]。
- 命令行里路径含空格不加引号，`reg` 把空格后内容当参数。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证 |
| 验证日期 | — |
| 已知版本差异 | Windows 11 逐步移除 WMIC；新版「设置」应用逐步替代控制面板小程序 |
| 下次复审 | 90 天后 |

## 关联

- 延伸：[[取证-Windows注册表关键位置]]、[[Windows事件日志分析]]
- 相邻工具：[[strace与ltrace与Procmon追踪]]、[[Shell与PowerShell脚本基础]]
- 虚拟化相关：[[WSL使用与常见坑点]]

## 来源

- 原创；参考微软文档「Windows Registry」、「Command-line syntax key reference for reg」。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
