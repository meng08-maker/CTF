---
title: DNS原理与解析链路
aliases: [Domain Name System, DNS Resolution, Authoritative DNS, Recursive Resolver, 域名解析, 递归查询, 迭代查询]
direction: cs-fundamentals
domains: [cs-fundamentals, misc, web]
topic: 计算机网络
difficulty: L2
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: 域名解析沿「根、顶级域、权威服务器」的迭代查询链完成，通常由递归解析器代劳；记录类型把域名映射到 IP、别名或文本，TTL 决定缓存多久。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/概念, 难度/L2, DNS, 域名解析, 缓存, 递归查询]
keywords: [A记录, AAAA, CNAME, MX, TXT, NS, SOA, PTR, TTL, dig, resolv.conf, NXDOMAIN, 递归解析器, 权威服务器, DoT, DoH, DNSSEC]
prerequisites: ["[[OSI与TCPIP分层模型]]"]
related: ["[[IP路由与NAT与子网划分]]", "[[抓包与协议分析入门]]", "[[HTTP与DNS隐蔽信道识别]]", "[[子域名枚举方法与工具]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-12-05
---

# DNS原理与解析链路

## 一句话结论

【事实】域名系统（Domain Name System，DNS）把域名翻译成 IP 地址，解析沿「根服务器 → 顶级域服务器 → 权威服务器」的迭代查询链完成，这段过程通常由递归解析器代劳。不同记录类型把域名映射到地址、别名或文本，记录的生存时间（Time To Live，TTL）决定缓存多久生效。

## 新手直觉理解

DNS 像查电话总机：你问公司的总机（递归解析器）「销售部的电话是多少」，它先问总公司的总机（根）「销售部归谁管」，再问分部总机（顶级域）「销售部的直线是多少」，最后拿到号码回复你，并记在便签上（缓存）以便下次直接回答。

## 原理详解

### 域名空间与记录类型

- 【事实】域名自右向左分级：根（写作 `.`）、顶级域（如 `.com`、`.cn`）、二级域（如 `example.com`）及其下的子域。
- 【事实】常用记录类型：A（IPv4 地址）、AAAA（IPv6 地址）、CNAME（别名）、MX（邮件服务器）、NS（该域的权威服务器）、TXT（文本，常用于验证）、SOA（区域权威信息）、PTR（IP 反查域名）。

### 查询的两种方式

| 方式 | 谁问谁 | 典型场景 |
|---|---|---|
| 递归查询 | 主机问递归解析器，要求最终答案 | 操作系统的解析器 |
| 迭代查询 | 解析器逐级问根、顶级域、权威服务器，得到「去问谁」的答复 | 递归解析器内部 |

- 【事实】递归解析器由本机配置决定：`/etc/resolv.conf` 列出其地址，本机也可能先有 `systemd-resolved` 或 `dnsmasq` 这样的缓存层。
- 【事实】`/etc/hosts` 中的静态条目优先于 DNS 查询，常用于本地测试与劫持演示。
- 【事实】查询与应答默认使用用户数据报协议（User Datagram Protocol，UDP）的 53 端口，应答过长时改用传输控制协议（TCP）的 53 端口。
- 【事实】应答头部 12 字节，包含标识、标志与问题数，应答码为 3 表示域名不存在（NXDOMAIN）。

### 缓存

- 【事实】每条记录带 TTL，解析器在 TTL 之内直接用缓存回答，不再查询权威服务器。
- 【事实】不存在的域名也会被负缓存一段时间，时长由 SOA 记录的最小 TTL 字段决定。所以刚改完解析却没生效，多半是缓存未过期。

### 对安全分析与 CTF 的意义

- 【经验】`dig +trace` 能看到完整的迭代链，判断问题出在本地缓存、递归解析器还是权威记录，抓包分析见 [[抓包与协议分析入门]]。
- 【事实】域名可以用来承载隐蔽数据，例如把信息编码进子域名或 TXT 记录，特征是大量高熵子域名，识别方法见 [[HTTP与DNS隐蔽信道识别]]。
- 【事实】收集某个域名的全部子域是信息收集的常用步骤，见 [[子域名枚举方法与工具]]。
- 【事实】DNSSEC 用数字签名保证应答未被篡改，DoT 与 DoH 把查询加密传输，二者解决的问题不同。

## 方法与步骤

1. 用 `dig +short example.com A` 查看域名的地址记录。
2. 用 `dig +trace example.com` 逐级观察根、顶级域、权威服务器的应答。
3. 用 `dig example.com NS` 找到权威服务器，再用 `@<权威服务器地址>` 直接查询它。

## 示例（可复现）

运行环境：Ubuntu 22.04，bind9-dnsutils 9.18。`example.com` 为互联网保留域名。

```bash
dig +short example.com NS          # 该域的权威服务器
dig example.com A +noall +answer   # 只显示应答部分
```

示例输出，未实测：

```text
a.iana-servers.net.
b.iana-servers.net.
example.com.  3600  IN  A  <应答地址，随解析时间变化>
```

## 进阶与边界

- 区域传送（AXFR）用于主从服务器同步整个区域的记录，正常只对从服务器开放。

## 常见坑

- 改了记录后立即测试发现没变，是递归解析器的缓存还没过期。
- 只查 A 记录而忽略 AAAA 记录，对方可能同时有 IPv6 地址。
- 把 CNAME 当成 A 记录：别名指向的才是最终的地址记录，需要再解析一次。

## 关联

- 前置：[[OSI与TCPIP分层模型]]
- 延伸：[[IP路由与NAT与子网划分]]、[[抓包与协议分析入门]]、[[HTTP与DNS隐蔽信道识别]]、[[子域名枚举方法与工具]]

## 来源

- 原创。参考 RFC 1034 与 RFC 1035（Domain Names）；RFC 8482（DNS over UDP 的报文大小）；dig(1) 手册。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
