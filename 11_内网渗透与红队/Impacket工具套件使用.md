---
title: Impacket工具套件使用
aliases: [Impacket, Impacket套件, Windows协议Python库, psexec.py, smbclient.py]
direction: internal-pentest
domains: [internal-pentest]
topic: 工具链
difficulty: L3
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Impacket 是 Python 实现的 Windows 协议库，覆盖 SMB、远程过程调用、Kerberos、LDAP 等协议并附带示例脚本；本文讲脚本分类与防守方看到的信号。
compliance: ctf
mastery: 未学
priority: 低
tags: [方向/内网渗透, 类型/工具, 难度/L3, Impacket, 协议库]
keywords: [Impacket, psexec.py, wmiexec.py, smbclient.py, GetUserSPNs.py, secretsdump.py, ntlmrelayx.py, SMB, MSRPC]
tools: [Impacket]
tool_version: latest@2026-12
prerequisites: ["[[OSI与TCPIP分层模型]]"]
related: ["[[Metasploit使用指南]]", "[[内网-BloodHound与AD工具链]]", "[[内网-PSExec与SMB横向原理与检测]]", "[[内网-WMI与WinRM横向原理与检测]]", "[[Windows事件日志分析]]"]
sources:
  - "Impacket 官方仓库 https://github.com/fortra/impacket（开源工具，仅限授权环境使用）"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-internal-pentest
version: 0.1
review_due: 2027-03-06
---

# Impacket工具套件使用

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】Impacket 是用 Python 实现的 Windows 网络协议库，覆盖 SMB、远程过程调用（Remote Procedure Call，RPC）、Kerberos、LDAP、WMI 等协议，并附带一组示例脚本。它的价值是「把协议拆开给你看」：每个脚本对应一种协议操作，既是在靶场里做远程操作的工具，也是理解协议原理的教材。本文讲分类与防守方看到的信号；凭据导出与认证中继类脚本只做归类，不给用法。

## 是什么与解决什么问题

- 【事实】库提供协议的底层实现，脚本是在库之上的最小示例。
- 【经验】CTF 与靶场里最常见的用途是：以给定账号验证某个远程协议是否可达、观察协议交互、辅助编写自己的脚本。

## 脚本分类

| 类别 | 代表脚本 | 原理与检测 |
| 远程执行 | psexec.py、wmiexec.py、atexec.py | [[内网-PSExec与SMB横向原理与检测]] |
| 文件与共享 | smbclient.py、smbserver.py | 目标主机的 SMB 登录记录 |
| 目录与配置查询 | GetADUsers.py、findDelegation.py | [[内网-AD域信息收集方法]] |
| 票据相关 | GetUserSPNs.py、GetNPUsers.py | [[内网-Kerberoasting原理与检测]] |
| 凭据与中继 | secretsdump.py、ntlmrelayx.py | 只归类，不讲用法 |
| 数据库与其他 | mssqlclient.py、rdp_check.py | 对应服务的登录日志 |

- 【经验】只读查询与会在目标主机落地服务的脚本，日志痕迹差别很大，使用前先读说明。

## 安装与环境

- 【事实】Python 3 环境下可通过包管理器安装，部分发行版自带；脚本位于示例目录，部分发行版把它们包装成可直接调用的命令。
- 【经验】只从官方仓库获取，避免来历不明的打包版本，供应链风险见 [[恶意包与投毒风险]]。

## 快速上手

环境：本地靶场两台虚拟机，192.0.2.20 开启 SMB 共享，口令为占位符。

```bash
# 列出目标主机上的共享；口令为占位符 <REDACTED>
impacket-smbclient 'labuser:<REDACTED>@192.0.2.20'
# 进入交互后
shares      # 列出共享
exit        # 退出
```

- 【事实】这是只读的共享枚举，属于文件与共享类中最基础的操作；示例输出未实测。

## 核心用法速查

| 脚本类别 | 认证凭据 | 防守方看到什么 |
| 远程执行类 | 账号凭据 | 服务或任务创建记录 |
| 共享访问类 | 账号凭据 | 登录类型为 3 的 SMB 登录 |
| 目录查询类 | 域账号 | 成批的目录查询 |
| 票据类 | 域账号 | 特定形态的票据请求 |
| 数据库类 | 数据库账号 | 数据库登录日志 |

## 检测与加固

### 检测信号

- 【经验】同一账号短时间内通过多种协议登录，来源为同一台非管理主机。
- 【事实】远程执行类脚本会在目标主机留下服务或计划任务的创建记录（7045、4698）。
- 【经验】目录查询类脚本产生成批的目录查询与特定属性的读取。
- 【事实】各脚本的登录都会在目标日志中留下登录类型为 3 的记录，含义见 [[Windows事件日志分析]]。

### 加固措施

- 账号最小权限，本地管理员口令按设备分别管理。
- 限制远程服务与管理协议的可达范围，只对管理网段开放。
- 域内保护服务账号，启用更强的加密算法。
- 【经验】对应等保 2.0 的「访问控制」「入侵防范」「安全审计」控制项。

## 版本与验证

- 【事实】脚本随版本增删，以官方仓库的示例目录为准。
- 本文示例未实测。

## 常见坑

- 【经验】混淆「域账号」与「本地账号」的写法，认证失败后反复重试触发锁定。
- 【经验】把中继类脚本当成「查询工具」，没意识到它会主动发起认证。

## 关联

- 前置：[[OSI与TCPIP分层模型]]
- 延伸：[[Metasploit使用指南]]、[[内网-BloodHound与AD工具链]]、[[内网-PSExec与SMB横向原理与检测]]、[[内网-WMI与WinRM横向原理与检测]]、[[Windows事件日志分析]]

## 来源

- Impacket 官方仓库（开源工具，仅限授权环境使用）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：示例命令与检测信号均未实测，脚本名以当前版本为准

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
