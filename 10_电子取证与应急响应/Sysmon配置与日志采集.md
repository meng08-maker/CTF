---
title: Sysmon配置与日志采集
aliases: [Sysmon, Sysmon配置, 系统监视器, System Monitor, Sysmon日志]
direction: forensics-ir
domains: [forensics-ir]
topic: 日志与监控
difficulty: L3
type: env-setup
status: draft
verification: 未验证
origin: AI生成
summary: Sysmon 把进程创建、网络连接、文件与注册表变更、域名查询写成带哈希与命令行的事件；用 XML 配置决定记什么、不记什么，再把日志集中采集到统一平台。
compliance: safe
mastery: 未学
priority: 低
tags: [方向/取证与应急响应, 类型/环境, 难度/L3, Sysmon, 日志采集]
keywords: [Sysmon, Sysmon64, 事件ID 1, 进程创建, 进程访问, 配置文件, schemaversion, EventFiltering, Winlogbeat]
prerequisites: ["[[Windows事件日志分析]]"]
related: ["[[SIEM与ELK入门]]", "[[蓝队-告警分诊方法]]", "[[取证-内存凭据提取与防范]]", "[[Webshell查杀方法与工具]]"]
sources:
  - "原创"
  - "Sysmon 官方下载页 https://download.sysinternals.com/files/Sysmon.zip（版本与参数以官方页面为准）"
  - "Microsoft Learn 文档库中的 Sysinternals Sysmon 说明（事件含义以官方文档为准）"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-forensics-ir
version: 0.1
review_due: 2027-03-06
tool_version: latest@2026-12
tools: [Sysmon]
---

# Sysmon配置与日志采集

> [!info] 本文适合谁
> 想在自己的实验机上记录更细的主机行为、为后续排查留数据的读者。难度 L3 ｜ 类型 环境搭建 ｜ 只在自有或已授权的主机上部署。

## 一句话结论

【事实】Sysmon 是 Windows 系统监视工具，把进程创建、网络连接、文件与注册表变更、域名查询等行为写成带哈希和命令行的事件。装好之后的关键是配置文件：它决定「记什么、不记什么」。装完必须把日志采集到统一平台，否则主机被攻破时日志可能一起丢失。默认日志的读法见 [[Windows事件日志分析]]。

## 是什么与解决什么问题

- 【事实】系统默认日志不含命令行参数、进程访问与域名查询，排查时信息不足。
- 【事实】Sysmon 由服务与驱动组成，安装后持续记录到独立通道。
- 【事实】它只负责记录，不负责告警；检测要靠查询规则或平台，见 [[SIEM与ELK入门]]。

## 安装与环境

- 环境：Windows，管理员权限；安装包从微软官方 Sysinternals 页面获取。
- 配置文件：XML 格式，结构版本必须与所装 Sysmon 版本匹配。

```powershell
# 环境：Windows，管理员 PowerShell，已从官方页面下载并解压
.\Sysmon64.exe -accepteula -i sysmon-config.xml   # 安装并应用配置
.\Sysmon64.exe -c sysmon-config.xml                # 之后更新配置
.\Sysmon64.exe -u                                  # 卸载
```

示例命令，未实测；参数以官方说明为准。

## 快速上手

1. 在测试机上安装，确认通道里开始出现事件。
2. 启动一个带明显参数的进程，在事件里找到对应的命令行。
3. 把日志通道容量调大，并配置采集器外发，再批量部署到实验环境。

## 核心用法速查

### 常用事件

| 事件 ID | 内容 | 取证价值 |
|---|---|---|
| 1 | 进程创建 | 命令行、父进程、文件哈希 |
| 3 | 网络连接 | 进程与目标地址、端口的对应 |
| 8 | 远程线程创建 | 跨进程代码执行信号 |
| 10 | 进程访问 | 访问了哪个进程、申请了什么权限 |
| 11 | 文件创建 | 落地文件的路径与哈希 |
| 12、13、14 | 注册表事件 | 键值的新增、修改、删除 |
| 15、22 | 域名查询 | 查询名与查询结果 |

事件 ID 的完整列表以官方文档为准。

### 配置文件的结构

```xml
<!-- 仅为结构示例：schemaversion 须改为所装版本对应的值，完整配置以官方示例为准 -->
<Sysmon schemaversion="4.90">
  <EventFiltering>
    <RuleGroup name="network" groupRelation="or">
      <NetworkConnect onmatch="exclude">
        <DestinationIp>127.0.0.1</DestinationIp>
      </NetworkConnect>
    </RuleGroup>
  </EventFiltering>
</Sysmon>
```

- 【事实】按事件类型分成多个节点，每个节点下的规则指定匹配方式；`exclude` 表示命中规则的事件不记录，`include` 表示只记录命中规则的事件。
- 【事实】常用匹配字段包括映像路径、命令行、父进程映像、目标地址、目标文件名。
- 【经验】先使用公开的成熟配置做基线，再按自己环境删减，比从零编写更可靠。

### 日志采集

- 【经验】把 Sysmon 通道容量调大，并加入采集器的收集列表随事件日志一起外发，采集器选择见 [[SIEM与ELK入门]]。

## 典型场景

- 进程树追踪：用事件 1 的父子进程关系还原执行链。
- 凭据访问检测：用事件 10 发现对凭据管理进程的内存读取，见 [[取证-内存凭据提取与防范]]。
- 落地文件排查：用事件 11 找新建的可执行或脚本文件，思路见 [[Webshell查杀方法与工具]]。

## 常见坑

- 【经验】配置文件的结构版本与安装版本不一致，安装或更新直接失败。
- 【经验】没有排除规则，日志量巨大，很快被覆盖。
- 【经验】排除规则写得太宽，把关键事件也排除了。
- 【经验】只装不采，主机被攻破后日志一起没了。

## 版本与验证

- 工具版本：`latest@2026-12`；配置结构版本随版本变化，以官方发布为准。
- 全部命令与配置结构未在真实主机上验证。

## 关联

- 前置：[[Windows事件日志分析]]
- 延伸：[[SIEM与ELK入门]]、[[蓝队-告警分诊方法]]、[[取证-内存凭据提取与防范]]、[[Webshell查杀方法与工具]]

## 来源

- Sysmon 官方下载页与 Microsoft Learn 中的 Sysinternals 说明；事件与配置细节以官方文档为准。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：安装命令、配置结构与事件 ID 均未在真实主机上核对
