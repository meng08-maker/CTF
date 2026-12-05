---
title: Metasploit使用指南
aliases: [Metasploit, MSF, msfconsole, Metasploit Framework, 渗透测试框架]
direction: internal-pentest
domains: [internal-pentest]
topic: 工具链
difficulty: L3
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Metasploit 是开源渗透测试框架，把利用、辅助、后渗透模块与载荷组织成「模块加会话」模型；本文讲模块类型、常用命令与防守方看到的信号。
compliance: ctf
mastery: 未学
priority: 低
tags: [方向/内网渗透, 类型/工具, 难度/L3, Metasploit, 渗透框架]
keywords: [Metasploit, msfconsole, auxiliary, exploit, payload, sessions, workspace]
tools: [Metasploit Framework]
tool_version: latest@2026-12
prerequisites: ["[[nmap扫描使用指南]]", "[[实验环境隔离原则]]"]
related: ["[[Impacket工具套件使用]]", "[[CVE漏洞复现思路与方法]]", "[[靶场快速拉起方法]]", "[[内网-授权与Scope管理]]", "[[内网-AV与EDR检测原理]]"]
sources:
  - "Metasploit 官方仓库 https://github.com/rapid7/metasploit-framework（开源工具，仅限授权环境使用）"
  - "Metasploit 官方文档 https://docs.metasploit.com/"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-internal-pentest
version: 0.1
review_due: 2027-03-06
---

# Metasploit使用指南

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】Metasploit Framework 是开源的渗透测试框架，把利用模块、辅助模块、后渗透模块、载荷与编码器组织成统一的「模块加会话」模型，通过控制台统一调用。它的价值是把零散的验证步骤标准化；风险是「一键化」让人容易越过授权范围。本文讲合法用法与防守方看到的信号，靶场限定为本地靶场。

## 是什么与解决什么问题

- 【事实】框架把「验证一个已知问题」拆成固定步骤：选模块、设参数、执行、取得会话、后续操作。
- 【经验】CTF 与靶场里最常用的是辅助模块做探测，利用模块只在确认目标存在对应问题时才用。

- 【事实】模块分六类：利用模块、辅助模块（扫描、嗅探、指纹）、后渗透模块、载荷、编码器与变形模块；名称随版本变化，以 `info` 的说明为准。

## 安装与环境

- 【事实】常见渗透测试发行版自带；也可按官方文档手工安装，依赖 Ruby 运行环境与数据库。
- 【经验】首次使用先初始化数据库并建立工作区（workspace），把每次测试的记录分开。
- 环境隔离原则见 [[实验环境隔离原则]]，靶场搭建见 [[靶场快速拉起方法]]。

## 快速上手

环境：本地靶场，目标 192.0.2.20 为文档保留地址。

```text
msfconsole -q                      # 启动控制台，-q 不显示横幅
workspace -a lab                   # 新建名为 lab 的工作区
search type:auxiliary portscan     # 按类型与关键字搜索模块
use auxiliary/scanner/portscan/tcp # 进入某个辅助模块
show options                       # 查看需要设置的参数
set RHOSTS 192.0.2.20              # 目标
set PORTS 22,80,443                # 端口
run                                # 执行
back                               # 退出当前模块
```

- 【事实】示例只做端口探测，属于辅助模块中最基础的一类；示例输出未实测。

## 核心用法速查

| 命令 | 作用 |
| search | 按关键字、类型、名称搜索模块 |
| use、back | 进入与退出模块 |
| info | 查看模块说明与参考链接 |
| set、setg、unset | 设置当前参数、全局参数、取消 |
| show options、payloads | 查看参数与可用载荷 |
| check | 只判断是否存在问题 |
| run、exploit | 执行辅助模块、执行利用 |
| exploit -j | 后台运行，不进入会话 |
| sessions -l、-i | 列出会话、进入某个会话 |
| background | 把当前会话放到后台 |
| resource | 批量执行资源文件里的命令 |

## 典型场景

- 【经验】靶场中先用辅助模块确认端口与服务版本，再查是否有对应模块，`check` 可先做存在性判断。

## 检测与加固

### 检测信号

- 【经验】利用模块执行时，目标服务出现异常崩溃、异常子进程或异常内存操作，终端检测可据此告警。
- 【经验】辅助模块的扫描与登录尝试会在目标日志中留下大量失败记录。
- 【经验】默认载荷在建立会话时有固定的握手与传输特征，可被网络检测识别。

### 加固措施

- 补丁与最小暴露面：关闭不必要的服务与端口。
- 账号锁定与强口令策略，限制失败尝试。
- 终端侧开启进程注入与异常子进程监控，见 [[内网-AV与EDR检测原理]]。
- 【经验】对应等保 2.0 的「入侵防范」「访问控制」「安全审计」控制项。

## 版本与验证

- 【事实】模块更新频繁，使用前先更新框架。
- 本文命令未实测，复现流程的通用方法见 [[CVE漏洞复现思路与方法]]。

## 常见坑

- 【经验】目标地址设错——靶场内务必逐项确认参数。
- 【经验】利用成功后没有保存记录，无法写报告；用工作区与日志功能留痕。
- 【经验】把 `check` 的「不存在」当作绝对安全，它只覆盖模块自带的判断逻辑。

## 关联

- 前置：[[nmap扫描使用指南]]、[[实验环境隔离原则]]
- 延伸：[[Impacket工具套件使用]]、[[CVE漏洞复现思路与方法]]、[[靶场快速拉起方法]]、[[内网-授权与Scope管理]]、[[内网-AV与EDR检测原理]]

## 来源

- Metasploit 官方仓库（开源工具，仅限授权环境使用）。
- Metasploit 官方文档。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部命令与输出未实测，模块名称以当前版本为准

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
