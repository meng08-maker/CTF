---
title: 取证-cron与自启动排查
aliases: [cron与自启动排查, Linux自启动排查, cron排查, systemd自启动排查, Linux持久化位置]
direction: forensics-ir
domains: [forensics-ir, internal-pentest]
topic: Linux痕迹分析
difficulty: L3
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: Linux 自启动分散在 cron、at、systemd 单元与定时器、shell 配置等多处，排查时按位置清单逐项导出，重点看近期修改、无归属脚本与编码命令。
compliance: safe
mastery: 未学
priority: 低
tags: [方向/取证与应急响应, 类型/技术, 难度/L3, Linux取证, cron, systemd, 自启动, 持久化]
keywords: [crontab, cron.d, anacron, at, systemd, timer, override.conf, profile.d, bashrc, ld.so.preload, udev, autostart]
prerequisites: ["[[服务与计划任务与环境变量]]", "[[Linux常用命令与文本三剑客]]"]
related: ["[[取证-Windows持久化位置清单]]", "[[取证-持久化排查清单]]", "[[取证-Linux日志与审计分析]]", "[[取证-常见后门识别方法]]", "[[内网-Linux持久化原理与检测]]"]
sources:
  - "原创；位置依据 cron、systemd 官方手册页整理，命令未实测"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-forensics-ir
version: 0.1
review_due: 2027-06-04
---

# 取证-cron与自启动排查

> [!info] 本文适合谁
> 需要确认 Linux 主机上「有没有被种下定时或开机自动执行的内容」的读者。难度 L3 ｜ 类型 技术方法。取证须由授权人员按规程进行；本文只讲位置清单与判定方法。

## 一句话结论

Linux 没有单一的「启动项」入口，自启动分散在 **cron、at、systemd 单元与定时器、shell 配置文件、桌面自启动、动态库预加载**等多处。排查方法是：按固定清单逐项导出 → 对每条记录核对**文件归属、修改时间、脚本内容**三项 → 把可疑项并入时间线。计划任务基础见 [[服务与计划任务与环境变量]]。

## 新手直觉理解

Windows 的自启动像集中存放的钥匙柜，Linux 的自启动像散在各个房间的便签：有的按闹钟执行（cron、timer），有的在开机时执行（systemd 单元、初始化脚本），有的在有人登录时执行（shell 配置文件）。逐个房间找，才不会漏。

## 原理详解

### 自启动位置清单

| 机制 | 位置 | 触发时机 | 排查要点 |
|---|---|---|---|
| 系统与用户 cron | `/etc/crontab`、`/etc/cron.d/`、`/var/spool/cron/` | 按时间表 | 脚本内容、用户归属、文件权限 |
| 周期任务 | `/etc/cron.hourly` 等目录、`/etc/anacrontab` | 按周期 | 目录内新增的可执行文件 |
| 一次性任务 | `/var/spool/cron/atjobs/`，`atq` 查看 | 指定时刻 | 是否有待执行任务 |
| 系统服务 | `/etc/systemd/system`、`/usr/lib/systemd/system` | 开机或按条件 | 单元文件与 `wants` 目录链接 |
| 定时器 | `*.timer` 单元 | 按日历或间隔 | `list-timers` 输出 |
| 单元覆盖 | 单元同名 `.d/override.conf` | 修改已有单元 | 新增的覆盖文件 |
| 登录脚本 | `/etc/profile`、`/etc/profile.d/`、用户目录的点文件 | 用户登录 | 末尾追加的内容 |
| 动态库预加载 | `/etc/ld.so.preload` | 所有动态程序启动 | 默认通常不存在 |
| 设备规则 | `/etc/udev/rules.d/` | 设备事件 | 含执行命令的规则 |
| 桌面自启动 | `/etc/xdg/autostart`、用户 `autostart` 目录 | 桌面登录 | 服务器上出现即异常 |

### 判定三项

- 归属：用包管理器查询文件属于哪个软件包，无归属文件优先排查。
- 时间：修改时间落在事件窗口内的条目优先排查。
- 内容：脚本中出现解释器执行字符串、编码解码、从网络下载并执行，均属强信号。

## 方法与步骤

1. 对目标只读操作，输出重定向到取证工作站。
2. 导出 cron 与定时器现状；以下命令为示例说明，未实测。

```bash
# 列出所有用户的计划任务与定时器
for u in $(cut -f1 /etc/passwd); do crontab -l -u "$u"; done
systemctl list-timers --all
systemctl list-unit-files --state=enabled
```

3. 查看可疑单元的完整定义：`systemctl cat <单元名>`，会一并显示覆盖文件。
4. 核对归属：Debian 系用 `dpkg -S`，红帽系用 `rpm -qf`。
5. 检查 `/etc/ld.so.preload` 与 shell 配置文件的末尾内容。
6. 把命中项按 [[取证-Linux日志与审计分析]] 中的执行记录验证「是否真的运行过」。

## 进阶与边界

- 【经验】cron 记录的执行情况通常不单独落日志，需依赖日志服务器的任务消息或审计规则。
- 【推测】容器内的定时任务由容器自身的进程负责，需进入容器或检查其配置文件。
- 【经验】普通用户的 cron 文件若权限或归属异常，系统可能拒绝执行，这点可用于判断条目是否生效。

## 常见坑

- 【经验】只跑 `crontab -l`，漏掉系统级与用户级的其他位置。
- 【经验】看到 `ld.so.preload` 存在就直接定性，应先确认是否属于合法软件。
- 【经验】忽略 `override.conf`，以为单元文件没改就安全。

## 关联

- 前置：[[服务与计划任务与环境变量]]、[[Linux常用命令与文本三剑客]]
- 延伸：[[取证-Windows持久化位置清单]]、[[取证-持久化排查清单]]、[[取证-Linux日志与审计分析]]、[[取证-常见后门识别方法]]、[[内网-Linux持久化原理与检测]]

## 来源

- 原创；位置依据 cron、systemd 官方手册页整理。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部路径与命令未在真实主机上核对
