---
title: 内网-AMSI与ETW检测原理
aliases: [AMSI, ETW, 反恶意软件扫描接口, Windows事件追踪, Antimalware Scan Interface, Event Tracing for Windows]
direction: internal-pentest
domains: [internal-pentest]
topic: 免杀与规避（蓝队视角）
difficulty: L4
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: AMSI 让脚本解释器在执行前把脚本内容交给安全产品扫描，ETW 让系统组件持续发出结构化事件；两者是检测的基础设施，被破坏时必然留下新的信号。
compliance: safe
mastery: 未学
priority: 低
tags: [方向/内网渗透, 类型/概念, 难度/L4, AMSI, ETW]
keywords: [AMSI, ETW, 脚本块日志, Script Block Logging, 提供程序, PowerShell日志, T1562]
prerequisites: ["[[Shell与PowerShell脚本基础]]"]
related: ["[[内网-AV与EDR检测原理]]", "[[内网-可疑行为分析与检测]]", "[[Sysmon配置与日志采集]]", "[[取证-内存注入与恶意代码检测]]"]
sources:
  - "Microsoft Learn Antimalware Scan Interface https://learn.microsoft.com/en-us/windows/win32/amsi/antimalware-scan-interface-portal"
  - "Microsoft Learn Event Tracing for Windows https://learn.microsoft.com/en-us/windows/win32/etw/event-tracing-portal"
  - "Microsoft Learn PowerShell about_Logging https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-internal-pentest
version: 0.1
review_due: 2027-12-06
---

# 内网-AMSI与ETW检测原理

> [!info] 本文适合谁
> 想弄清「脚本为什么会被查到」「终端事件从哪里来」的人。难度 L4 ｜ 类型 概念原理 ｜ 只讲原理与如何监测它们是否被破坏。

## 一句话结论

【事实】反恶意软件扫描接口（Antimalware Scan Interface，AMSI）让脚本解释器在执行前把脚本内容交给安全产品扫描，因此不落盘的脚本也能被检查；Windows 事件追踪（Event Tracing for Windows，ETW）让系统组件持续发出结构化事件，是终端检测的主要数据来源。两者都是「检测的基础设施」，攻击者若想让它们失效，必然留下新的信号。本篇只讲原理与如何监测它们是否被破坏。

## 新手直觉理解

AMSI 像机场安检机里的开包检查口：不管行李是寄来的还是随身带的，过安检时都要打开看一眼。ETW 像航站楼里成千上万个传感器接到同一个监控室。想蒙混过关的人要么让检查口失效，要么让监控室收不到信号，这两种行为本身都会被记录。

## 原理详解

### AMSI 的工作方式

- 【事实】脚本引擎在执行前调用 AMSI 提交内容，由已注册的安全产品判定，引擎根据结果决定是否继续执行。
- 【事实】接入 AMSI 的常见宿主包括 PowerShell、Windows 脚本宿主与 .NET 相关组件。
- 【事实】提交的可以是整段脚本，也可以是被动态拼接的片段，所以「内存中生成、不落盘」的内容同样能被扫描。
- 【经验】AMSI 提供的是「内容」，真正判断依赖安全产品；未安装产品时接口仍在，但不产生拦截。

### ETW 的工作方式

- 【事实】ETW 由提供程序、会话与消费者三部分组成：提供程序发事件，控制器建立会话并指定收集哪些提供程序，消费者读取。
- 【事实】内核、进程、线程、镜像加载、注册表、网络等都有系统自带的提供程序。
- 【事实】PowerShell 引擎自身提供日志提供程序，其中的脚本块日志记录被实际执行的脚本内容。

### 两者为什么常被一起提及

- 【事实】脚本类攻击既会被 AMSI 扫描内容，又会被 ETW 记录执行过程，二者互为补充。
- 【事实】扫描结果与脚本内容会被安全产品或日志记录，可作为事后证据。

## 检测与加固

### 检测信号

- 【经验】脚本解释器进程中，负责扫描的模块被外部进程写入或修改内存。
- 【经验】事件追踪会话被非授权账号停止，或已启用的提供程序被移除。
- 【经验】脚本执行成功，却既没有扫描记录也没有脚本块日志。
- 【经验】脚本执行策略、语言模式被异常放宽，或相关日志被关闭。
- 【事实】以上信号的出现意味着防御被削弱，应按高危处置。

### 加固措施

- 开启脚本块日志与模块日志，把扫描结果、脚本内容、策略变更统一采集。
- 用应用控制减少可用的脚本解释器，限制解释器以高权限运行。
- 对事件追踪相关的系统操作做审计，只允许特定管理账号变更会话与提供程序。
- 终端安全产品开启自保护，防止自身被停止，见 [[内网-AV与EDR检测原理]]。
- 【经验】对应等保 2.0 的「入侵防范」「安全审计」「访问控制」控制项。

## 进阶与边界

- 【经验】日志量很大时，可先按「解释器派生命令行」「高权限运行」「与网络访问同时出现」做筛选。
- 脚本行为的分析模式见 [[内网-可疑行为分析与检测]]，主机日志采集配置见 [[Sysmon配置与日志采集]]。

## 常见坑

- 【经验】以为开启执行策略就等于安全，忽略策略可以被管理权限修改。
- 【经验】脚本块日志没有集中采集，留在本机可被清除。

## 关联

- 前置：[[Shell与PowerShell脚本基础]]
- 延伸：[[内网-AV与EDR检测原理]]、[[内网-可疑行为分析与检测]]、[[Sysmon配置与日志采集]]、[[取证-内存注入与恶意代码检测]]

## 来源

- Microsoft Learn 文档库：反恶意软件扫描接口、Windows 事件追踪、PowerShell 日志说明。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：原理依据官方文档转述，检测信号未在实验环境核对
