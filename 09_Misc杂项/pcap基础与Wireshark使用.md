---
title: pcap基础与Wireshark使用
aliases: [pcap, pcapng, Wireshark, tshark, 抓包文件, 数据包捕获]
direction: misc
domains: [misc, cs-fundamentals, forensics-ir]
topic: 流量分析
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: pcap 是网络数据包的离线记录，用 Wireshark 的显示过滤器与 tshark 命令行按协议、地址、字符串快速定位题目关心的会话。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Misc, 类型/工具, 难度/L2, pcap, Wireshark, tshark]
keywords: [pcap, pcapng, Wireshark, tshark, Follow Stream, 显示过滤器, capinfos, editcap, mergecap]
prerequisites: ["[[OSI与TCPIP分层模型]]"]
related: ["[[流量协议还原与文件提取]]", "[[HTTP与DNS隐蔽信道识别]]", "[[USB流量还原方法]]", "[[取证-pcap与NetFlow分析]]"]
tools: [Wireshark, tshark, capinfos]
tool_version: latest@2026-12
review_due: 2027-03-05
sources:
  - "Wireshark 官方文档 https://www.wireshark.org/docs/"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-misc
version: 0.1
---

# pcap基础与Wireshark使用

> [!info] 本文适合谁
> 难度 L2 ｜ 前置：[[OSI与TCPIP分层模型]] ｜ 预计阅读：8 分钟。

## 一句话结论

pcap（以及后继格式 pcapng）是把网卡上抓到的数据包按时间顺序存成的文件；分析它只需三步——先看「协议分层统计」判断有什么，再用「显示过滤器」缩小范围，最后用「追踪流（Follow Stream）」把一条会话拼成完整内容。命令行版的 tshark 能把同样操作写成脚本。

## 是什么与解决什么问题

【事实】pcap 由全局头、若干「包记录头 + 包数据」组成，每条记录带有时间戳与原始长度。pcapng 支持一个文件内多个接口、注释与附加信息块，Wireshark 默认保存为该格式。两者都能被 libpcap 系工具读取。

CTF 流量题的典型需求：从几百到几十万条数据包里找出一条藏有信息的会话。手工逐包点开不可行，必须依赖过滤与统计。

## 安装与环境

| 平台 | 方式 | 说明 |
|---|---|---|
| Windows | 官网安装包 | 自带 tshark，可选命令行组件 |
| Linux | 包管理器安装 wireshark / tshark | 无 GUI 的服务器用 tshark |
| macOS | 官网安装包或 Homebrew | — |

具体包名与版本以各发行版和官方文档为准。

## 快速上手

1. 打开文件后先看「Statistics → Protocol Hierarchy」，得到各协议字节占比。
2. 看「Statistics → Conversations」，找出流量最大或端口异常的会话。
3. 对可疑包右键「Follow → TCP Stream / UDP Stream」，切到整体内容视图。
4. 需要保存结果时，在流视图下方选择保存方向与格式。

## 核心用法速查

| 目标 | 显示过滤器 | 说明 |
|---|---|---|
| 只看某地址 | `ip.addr == 192.0.2.10` | 示例为文档保留地址 |
| 只看某端口 | `tcp.port == 8021` | 源或目的均可 |
| HTTP 请求 | `http.request` | 可再接 `http.request.method == "POST"` |
| DNS 查询 | `dns.qr == 0` | 只看查询报文 |
| 内容含字符串 | `frame contains "flag"` | 按字节匹配 |
| 只看 TCP 重传 | `tcp.analysis.retransmission` | 排查抓包质量 |

命令行等价操作：

```bash
# 环境：Linux，tshark（版本以 tshark -v 为准）
tshark -r capture.pcapng -q -z io,phs            # 协议分层统计
tshark -r capture.pcapng -Y "http.request" -T fields -e http.host   # 列出 HTTP 主机名
capinfos capture.pcapng                          # 看包数、时长、速率
```

输出为示例说明，未实测。

## 典型场景

- 题目给出一个 pcap 与一句「找出传输的文件」：先用 `http` 或 `ftp` 过滤，再导出对象，详见 [[流量协议还原与文件提取]]。
- 题目给出异常 DNS 查询：用 `dns` 过滤后观察查询名长度与熵，详见 [[HTTP与DNS隐蔽信道识别]]。
- 题目给出 USB 抓包：它并非网络协议，需切换到 USB 专属字段，详见 [[USB流量还原方法]]。

## 常见坑

- 【经验】把「捕获过滤器」与「显示过滤器」语法混用：两者语法不同，输入框位置也不同。
- 【经验】Wireshark 解析不出的自定义协议被显示为「Data」，此时应改用 Follow Stream 看原始字节，而不是继续找过滤器。
- 【经验】文件时间戳时区显示与预期不一致，可在「View → Time Display Format」调整。
- 【经验】pcap 文件头损坏导致无法打开，需要先做文件头修复，参见 [[文件头修复方法]]。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 工具版本 | 未实测，以官方文档为准 |
| 过滤器语法 | 依据 Wireshark 长期稳定的显示过滤器语法书写 |

## 关联

- 前置：[[OSI与TCPIP分层模型]]
- 延伸：[[流量协议还原与文件提取]]、[[HTTP与DNS隐蔽信道识别]]、[[USB流量还原方法]]、[[无线流量分析概览]]、[[取证-pcap与NetFlow分析]]

## 来源

- Wireshark 官方文档与 tshark 手册页（https://www.wireshark.org/docs/）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部命令与过滤器均未在本地实际运行核对
