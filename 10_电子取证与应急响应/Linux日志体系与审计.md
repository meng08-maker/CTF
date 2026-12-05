---
title: Linux日志体系与审计
aliases: [Linux日志, Linux日志体系, syslog, journald, auditd审计, Linux日志分析]
direction: forensics-ir
domains: [forensics-ir]
topic: 日志与监控
difficulty: L2
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: Linux 日志分四块：系统日志、认证日志、登录记录与内核审计日志。排查时按「谁登录了、执行了什么、哪些服务异常」分别去对应的文件找，并先确认日志是否持久化。
compliance: safe
mastery: 未学
priority: 低
tags: [方向/取证与应急响应, 类型/技术, 难度/L2, Linux日志, 审计]
keywords: [syslog, journald, journalctl, auditd, ausearch, auth.log, secure, wtmp, btmp, last, lastb, rsyslog]
prerequisites: ["[[Linux常用命令与文本三剑客]]", "[[服务与计划任务与环境变量]]"]
related: ["[[取证-Linux日志与审计分析]]", "[[取证-SSH与登录痕迹分析]]", "[[Windows事件日志分析]]", "[[SIEM与ELK入门]]"]
sources:
  - "原创"
  - "systemd 官方手册页 journalctl（字段以官方手册为准）"
  - "Linux Audit 项目文档 https://github.com/linux-audit（规则语法以官方文档为准）"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-forensics-ir
version: 0.1
review_due: 2027-06-04
---

# Linux日志体系与审计

> [!info] 本文适合谁
> 会用基础命令，但不知道 Linux 日志都放在哪、各自记什么的读者。难度 L2 ｜ 类型 技术方法 ｜ 只分析自有、靶场或已授权的日志。

## 一句话结论

【事实】Linux 日志分四块：系统日志、认证日志、登录记录和审计日志。排查时按三个问题分别去找：谁登录了、执行了什么、哪些服务异常。动手前先确认日志是否持久化，否则重启后部分记录已经丢失。Windows 侧的对应内容见 [[Windows事件日志分析]]。

## 新手直觉理解

Linux 的日志不是一个文件，而是一排柜子：一个放日常流水（系统日志），一个放门禁记录（认证日志），一个放签到簿（登录记录），一个放带慢放的监控（审计日志）。查事先想清楚要哪个柜子，不要在一个柜子里翻到底。

## 原理详解

### 四块日志

| 类别 | 常见位置 | 记什么 | 常用工具 |
|---|---|---|---|
| 系统日志 | `/var/log/syslog` 或 `/var/log/messages` | 内核与服务的常规消息 | `grep`、`journalctl` |
| 认证日志 | `/var/log/auth.log` 或 `/var/log/secure` | 登录成败、提权操作 | `grep`、`journalctl` |
| 登录记录 | `/var/log/wtmp`、`/var/log/btmp`、`/var/log/lastlog` | 登录成功与失败的汇总 | `last`、`lastb`、`lastlog` |
| 审计日志 | `/var/log/audit/audit.log` | 系统调用级记录 | `ausearch`、`aureport` |

- 【经验】文件名随发行版不同：`auth.log` 与 `syslog` 多见于 Debian 系，`secure` 与 `messages` 多见于 RHEL 系。
- 【事实】登录记录文件是二进制格式，必须用对应工具读。

### 三套记录机制

- 传统系统日志：消息按设施（Facility）与严重级别（Severity）分发，由日志服务按规则写入文件或转发到远端。
- 日志守护进程：系统与服务管理器自带的二进制日志，按单元、时间、字段查询，可以按需持久化。
- 审计框架：由内核记录，规则指定「监视哪个文件、哪类系统调用」，记录里包含登录用户号、进程号、可执行文件与参数。

### 认证日志里的常见消息

- 登录成功、登录失败、无效用户、提权操作。
- 【经验】短时间内针对同一服务的「登录失败」大量出现，通常表示口令猜测，排查延伸见 [[取证-SSH与登录痕迹分析]]。

## 方法与步骤

1. 确认时间范围与主机时区，记录时钟偏差。
2. 确认各日志的保留情况：是否持久化、是否已轮转压缩。
3. 查登录：谁、从哪个地址、什么时间登录成功或失败。
4. 查提权：哪个账号用管理员身份执行了什么。
5. 查服务异常：在系统日志里找该时段的错误与重启。
6. 有审计规则时，按登录用户号或可执行文件查系统调用记录。
7. 把结果与其他证据关联，见 [[取证-日志关联分析方法]]。

## 示例（可复现）

```bash
# 环境：Linux，作者自有实验机
# 1. 查看某服务自指定日期起的日志
journalctl -u ssh --since "2026-12-01" --no-pager
# 2. 统计认证失败来源地址（含已压缩的轮转文件）
zgrep "Failed password" /var/log/secure* | grep -oE "from [0-9.]+" | sort | uniq -c | sort -rn | head
# 3. 最近的登录记录与登录失败记录
last -a -n 20; lastb -a -n 20
# 4. 审计日志：按消息类型查最近的程序执行记录
ausearch -m EXECVE -ts recent -i
```

示例命令，未实测；日志路径与选项以所用发行版和工具手册为准。

## 进阶与边界

- 【经验】日志守护进程的持久化需要配置，未配置时只放在内存里，重启即丢。
- 【经验】容器环境通常没有系统级日志守护进程，日志由容器运行时收集，以运行时文档为准。
- 【经验】生产环境应把日志实时转发到独立主机并设为只追加，避免本机被攻破后日志一起丢失。
- 更深的排查流程见 [[取证-Linux日志与审计分析]]。

## 常见坑

- 【经验】只查系统日志，漏掉认证日志里的提权记录。
- 【经验】重启后才发现日志守护进程没开持久化，关键时段已丢失。
- 【经验】传统系统日志的时间戳不带年份，跨年时段容易对错。

## 关联

- 前置：[[Linux常用命令与文本三剑客]]
- 延伸：[[取证-Linux日志与审计分析]]、[[取证-SSH与登录痕迹分析]]、[[Windows事件日志分析]]、[[SIEM与ELK入门]]

## 来源

- 原创；机制描述依据系统日志服务、日志守护进程与审计项目的官方文档。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部命令与日志路径未在真实主机上运行核对
