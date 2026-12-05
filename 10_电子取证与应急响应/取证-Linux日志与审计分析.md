---
title: 取证-Linux日志与审计分析
aliases: [Linux日志与审计分析, Linux日志取证, auth.log分析, secure日志分析, journald取证, auditd审计分析]
direction: forensics-ir
domains: [forensics-ir]
topic: Linux痕迹分析
difficulty: L3
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: Linux 日志排查先确认日志位置、写入者与完整性，再按账号、提权、服务三条线用固定关键词检索，日志缺失时用审计记录与登录数据库补位。
compliance: safe
mastery: 未学
priority: 低
tags: [方向/取证与应急响应, 类型/技术, 难度/L3, Linux取证, 日志分析, auditd, journalctl]
keywords: [auth.log, secure, syslog, journalctl, auditd, ausearch, aureport, wtmp, btmp, lastlog, logrotate, HISTTIMEFORMAT]
prerequisites: ["[[Linux日志体系与审计]]", "[[Linux常用命令与文本三剑客]]"]
related: ["[[取证-Linux进程与proc痕迹]]", "[[取证-SSH与登录痕迹分析]]", "[[取证-日志关联分析方法]]", "[[取证-时间线分析方法]]"]
sources:
  - "原创；日志位置因发行版而异，命令参考 systemd 与 audit 官方手册页，未实测"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-forensics-ir
version: 0.1
review_due: 2027-06-04
---

# 取证-Linux日志与审计分析

> [!info] 本文适合谁
> 需要回答「Linux 服务器上谁登录过、谁执行了什么、哪个服务异常」的读者。难度 L3 ｜ 类型 技术方法。取证须由授权人员按规程进行；日志概述见 [[Linux日志体系与审计]]，本文讲分析流程。

## 一句话结论

Linux 日志排查分三步：①先确认每类日志的**位置、写入者与完整性**（是否被清理、是否外发）；②按**账号、提权、服务**三条线用固定关键词检索；③当日志缺失时，用 auditd 审计记录、登录数据库与文件时间戳互相补位。结论必须落到「时间、账号、来源地址、动作」四要素。

## 新手直觉理解

日志像大楼的访客登记本：系统进程（syslog、journald）负责随手记，审计子系统（auditd）负责按规则重点记，门禁（wtmp、btmp）只记进出。三本账互不隶属，攻击者改了其中一本，另外两本还能对上。

## 原理详解

### 日志位置与职责

| 日志 | 常见位置 | 记录内容 | 备注 |
|---|---|---|---|
| 认证日志 | `/var/log/auth.log` 或 `/var/log/secure` | 登录、提权、认证模块消息 | 名称因发行版而异 |
| 系统日志 | `/var/log/syslog` 或 `/var/log/messages` | 各类守护进程消息 | 传统 syslog 格式 |
| 二进制日志 | journal（journald 维护） | 启动以来的服务与内核消息 | 用 `journalctl` 查询 |
| 内核日志 | `dmesg` 缓冲、`kern.log` | 驱动、内核模块消息 | 重启后缓冲清空 |
| 登录数据库 | `wtmp`、`btmp`、`lastlog` | 登录成功、失败、最近登录 | 用 `last`、`lastb` 读 |
| 审计日志 | `/var/log/audit/audit.log` | 按规则记录的调用与文件访问 | 依赖 auditd 配置 |

### 分析三条线

- 账号线：新增账号、提权到 root、切换用户、修改密码。
- 提权线：是否使用管理员权限执行命令，来源是否异常。
- 服务线：服务启停、配置重载、异常崩溃的时间点。

### 可信度评估

- 【事实】文本日志由服务进程写入，具有相应权限的进程可以追加或清空。
- 【经验】日志文件远小于轮转周期应有的体积，或首行时间紧贴事件之后，提示日志被清理。
- 【经验】只在本机保存的日志可信度有限，集中到远端日志服务器的副本更可靠。

## 方法与步骤

1. 复制整个 `/var/log` 目录并记录哈希，不要在原机上直接翻看。
2. 确认时区、轮转策略与是否有外发配置。
3. 用认证日志检索固定关键词；以下命令为示例说明，未实测。

```bash
# 在认证日志中找登录成功、失败与提权记录
grep -Ei "accepted|failed password|invalid user|sudo" /var/log/auth.log
# 查看登录成功与失败的来源
last -a -F | head
lastb -a -F | head
```

4. 用 `journalctl` 按时间窗与单元过滤，例如限定某个时间段内的服务输出。
5. 用 `ausearch` 按时间、账号、键值查询审计记录，用 `aureport` 汇总；参数以官方手册页为准。
6. 把命中事件按 [[取证-时间线分析方法]] 排序，并与 [[取证-Linux进程与proc痕迹]] 的结果交叉验证。

## 进阶与边界

- 【经验】auditd 默认规则较少，没有配置监控的文件与命令不会被记录。
- 【推测】传统 syslog 格式不含年份，跨年日志需结合轮转文件推断。
- 【经验】日志中的来源地址可能是跳板或代理，不能直接当作操作者位置。

## 常见坑

- 【经验】用文本工具直接打开 journal 文件，应使用 `journalctl`。
- 【经验】只看认证日志，忽略包管理日志、计划任务日志与 Web 服务日志。
- 【经验】忽略日志中的时区标记，换算后相差数小时。

## 关联

- 前置：[[Linux日志体系与审计]]、[[Linux常用命令与文本三剑客]]
- 延伸：[[取证-Linux进程与proc痕迹]]、[[取证-SSH与登录痕迹分析]]、[[取证-日志关联分析方法]]、[[取证-时间线分析方法]]

## 来源

- 原创；命令参考 systemd 与 audit 的官方手册页，日志位置随发行版不同。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部命令、路径与关键词未在真实日志上核对
