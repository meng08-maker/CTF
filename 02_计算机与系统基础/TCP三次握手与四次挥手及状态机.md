---
title: TCP三次握手与四次挥手及状态机
aliases: [TCP Handshake, Three-way Handshake, TCP Connection Termination, TCP State Machine, TIME_WAIT, 三次握手, 四次挥手, TCP 状态机]
direction: cs-fundamentals
domains: [cs-fundamentals, misc, web]
topic: 计算机网络
difficulty: L2
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: TCP 用三次握手同步双方序号建立连接，用四次挥手双向各自关闭；十一个连接状态决定抓包时每个包的含义，也是端口扫描与流量分析的依据。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/概念, 难度/L2, TCP, 三次握手, 四次挥手, 状态机]
keywords: [SYN, ACK, FIN, RST, TIME_WAIT, CLOSE_WAIT, SYN_RECV, seq, 序号, 确认号, 半开扫描, syncookies, ss]
prerequisites: ["[[OSI与TCPIP分层模型]]"]
related: ["[[抓包与协议分析入门]]", "[[pcap基础与Wireshark使用]]", "[[nmap扫描使用指南]]", "[[HTTP报文结构与缓存机制]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-12-05
---

# TCP三次握手与四次挥手及状态机

## 一句话结论

【事实】传输控制协议（Transmission Control Protocol，TCP）用三次握手（Three-way Handshake）同步双方的初始序号并建立连接，用四次挥手让两个方向各自关闭。连接共有十一种状态，抓包时每个报文的含义都由状态机决定，端口扫描类型与流量分析也建立在这套规则之上。

## 新手直觉理解

握手像打电话：你拨号说「能听到吗」（SYN），对方说「能，你能听到我吗」（SYN 加 ACK），你答「能」（ACK），之后才开始正式通话。挥手时双方各自说「我说完了」（FIN），对方回「知道了」（ACK），两个方向分别结束。

## 原理详解

### 首部与标志位

- 【事实】TCP 首部最小 20 字节，包含源端口、目的端口、序号（seq）、确认号（ack）、标志位与窗口大小。常用标志位：SYN 同步序号，ACK 确认，FIN 结束，RST 重置连接，PSH 立即上交数据。

### 三次握手

| 次序 | 发送方到接收方 | 报文内容 | 发送后状态 |
|---|---|---|---|
| 1 | 客户端到服务端 | SYN，seq = x | 客户端 SYN_SENT |
| 2 | 服务端到客户端 | SYN 加 ACK，seq = y，ack = x + 1 | 服务端 SYN_RECV |
| 3 | 客户端到服务端 | ACK，ack = y + 1 | 双方 ESTABLISHED |

- 【事实】需要三次而不是两次，是因为双方都要确认对方的初始序号已被接收；历史重复的 SYN 连接请求也会因此被拒绝。

### 四次挥手

| 次序 | 方向 | 报文 | 含义 |
|---|---|---|---|
| 1 | 主动方到被动方 | FIN，seq = u | 主动方不再发送数据 |
| 2 | 被动方到主动方 | ACK，ack = u + 1 | 被动方确认，可能继续发送数据 |
| 3 | 被动方到主动方 | FIN，seq = w | 被动方也不再发送数据 |
| 4 | 主动方到被动方 | ACK，ack = w + 1 | 主动方进入 TIME_WAIT |

- 【事实】状态变化：主动方 ESTABLISHED → FIN_WAIT1 → FIN_WAIT2 → TIME_WAIT → CLOSED；被动方 ESTABLISHED → CLOSE_WAIT → LAST_ACK → CLOSED。
- 【事实】TIME_WAIT 持续两倍最大报文生存时间（2MSL），Linux 固定为 60 秒，用来保证最后的 ACK 被对方收到并让旧报文在网络中消散。
- 【事实】RST 报文不经过挥手直接断开，收到 RST 的一方立即进入 CLOSED。

### 十一种状态

【事实】LISTEN、SYN_SENT、SYN_RECV、ESTABLISHED、FIN_WAIT1、FIN_WAIT2、TIME_WAIT、CLOSING、CLOSE_WAIT、LAST_ACK、CLOSED。Linux 的 `ss -tan` 把前缀略写成 `LISTEN`、`ESTAB`、`TIME-WAIT` 等。

### 对安全分析与 CTF 的意义

- 【事实】半开扫描只发 SYN：收到 SYN 加 ACK 判定端口开放，收到 RST 判定关闭，然后不发第三次握手，服务端不会留下完整的连接记录，见 [[nmap扫描使用指南]]。
- 【经验】抓包时用「Follow TCP Stream」按序号重组一条连接，再分析应用层内容，见 [[pcap基础与Wireshark使用]]。
- 【事实】应用层数据在 ESTABLISHED 之后才出现，例如 HTTP 请求与响应，见 [[HTTP报文结构与缓存机制]]。

## 方法与步骤

1. 用 `ss -tan` 查看本机全部 TCP 连接及其状态。
2. 用 tcpdump 只抓带 SYN、FIN 标志的报文，观察握手与挥手。

## 示例（可复现）

运行环境：Ubuntu 22.04，openbsd-netcat 与 iproute2 5.15。

```bash
nc -l 127.0.0.1 9000 &          # 终端 A：在本机 9000 端口监听
nc 127.0.0.1 9000 &             # 终端 B：连接本机 9000 端口
ss -tan 'sport = :9000 or dport = :9000'
```

示例输出，未实测（节选）：

```text
LISTEN  0  1  127.0.0.1:9000  0.0.0.0:*
ESTAB   0  0  127.0.0.1:9000  127.0.0.1:53000
```

## 常见坑

- 以为挥手是三个报文：被动方的 ACK 与 FIN 通常分开发送，所以是四次；大量 TIME_WAIT 也是主动关闭方的正常现象，滑动窗口与拥塞控制属于性能机制，本文不展开。

## 关联

- 前置：[[OSI与TCPIP分层模型]]
- 延伸：[[抓包与协议分析入门]]、[[pcap基础与Wireshark使用]]、[[nmap扫描使用指南]]、[[HTTP报文结构与缓存机制]]

## 来源

- 原创。参考 RFC 9293（TCP 的最新修订版）第 3 章。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
