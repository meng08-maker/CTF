---
title: HTTP报文结构与缓存机制
aliases: [HTTP Message Structure, HTTP Headers, HTTP Caching, ETag, Cache-Control, HTTP 报文, HTTP 头部, HTTP 缓存]
direction: cs-fundamentals
domains: [cs-fundamentals, web, misc]
topic: 计算机网络
difficulty: L2
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: HTTP 报文由起始行、头部字段、空行与报文体组成；Cache-Control、ETag、Last-Modified 等字段决定谁能缓存、缓存多久，也是判断响应是否来自缓存的依据。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/概念, 难度/L2, HTTP, 报文结构, 缓存, 状态码]
keywords: [Cache-Control, ETag, Last-Modified, If-None-Match, 304, Set-Cookie, Content-Length, chunked, Host, 请求方法, 状态码, curl]
prerequisites: ["[[TCP三次握手与四次挥手及状态机]]"]
related: ["[[HTTP协议详解]]", "[[抓包与协议分析入门]]", "[[Cookie与Session与Token机制]]", "[[Web服务器与中间件基础]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-12-05
---

# HTTP报文结构与缓存机制

## 一句话结论

【事实】超文本传输协议（HyperText Transfer Protocol，HTTP）的报文由「起始行、头部字段、空行、报文体」四部分组成，用回车换行符分隔。缓存由 `Cache-Control`、`ETag`、`Last-Modified` 等头部控制：缓存是否新鲜由有效期决定，过期后用协商请求确认是否变化，未变化时服务器返回 304。读 Web 题的响应时，先看头部就能判断数据来自服务器还是缓存。

## 新手直觉理解

HTTP 报文像一封信：第一行是「收件人要做什么」（请求行或状态行），头部是信封上的各项标签，空一行之后才是正文。缓存像便利店的存货：标签上的保质期内直接卖（新鲜），过了保质期要先问供货商「还能不能卖」（协商），供货商说「没变」就继续卖（304），说「换新」才补货（200）。

## 原理详解

### 请求报文

- 【事实】请求行：方法、路径（含查询串）、版本，例如 `GET /index.html?id=1 HTTP/1.1`。
- 【事实】常用方法：GET 获取、POST 提交、PUT 替换、DELETE 删除、HEAD 只取头部、OPTIONS 查询支持的方法。版本差异：HTTP/1.1 默认长连接，HTTP/2 改为二进制分帧与多路复用，HTTP/3 基于 UDP 之上的 QUIC 协议。

### 响应报文

- 【事实】状态行：版本、状态码、原因短语，例如 `HTTP/1.1 200 OK`。
- 【事实】状态码分类：1xx 信息，2xx 成功，3xx 重定向（301 永久、302 临时、304 未修改），4xx 客户端错误（400、401、403、404），5xx 服务器错误（500、502）。
- 【事实】`Set-Cookie` 头部可带 `HttpOnly`、`Secure`、`SameSite` 属性；报文体长度由 `Content-Length` 给出，或用 `Transfer-Encoding: chunked` 分块传输，每块以十六进制长度行开始。

### 缓存机制

- 【事实】新鲜度：`Cache-Control: max-age=60` 表示 60 秒内可以直接使用缓存；`no-store` 禁止保存，`no-cache` 表示每次使用前必须重新验证。
- 【事实】协商验证：浏览器带上 `If-None-Match: "<ETag 值>"` 或 `If-Modified-Since`，资源未变化时服务器返回 304，报文体为空。
- 【事实】`Age` 头部表示响应在缓存中已存放的秒数，`Vary` 说明缓存键包含哪些请求头部。看到较大的 `Age` 值，说明响应来自中间缓存。

### 对 CTF 的意义

- 【经验】Web 题中用 `curl -i` 查看完整响应头，常能发现服务器类型、框架、调试信息等线索，见 [[HTTP协议详解]]。
- 【事实】Cookie 与会话凭证都在头部传递，其机制见 [[Cookie与Session与Token机制]]；用代理修改请求时头部长度与报文体要一致，否则请求会被截断，见 [[抓包与代理工具配置]]。

## 方法与步骤

1. 用 `curl -svo /dev/null http://example.com/` 查看完整请求与响应头。
2. 把应答中的 `ETag` 值填进 `If-None-Match` 再请求一次，观察是否返回 304。

## 示例（可复现）

运行环境：Ubuntu 22.04，curl 7.81。`example.com` 为互联网保留域名。

```bash
curl -svo /dev/null http://example.com/   # -v 显示请求与响应头
```

示例输出，未实测（节选）：

```text
> GET / HTTP/1.1
> Host: example.com
>
< HTTP/1.1 200 OK
< Content-Type: text/html
< Cache-Control: max-age=604800
< Content-Length: 1256
```

## 常见坑

- 把 `no-cache` 理解为「不缓存」，实际含义是「缓存前必须验证」，`no-store` 才是不保存。
- 忘记头部与报文体之间的空行，手工构造请求时服务端一直在等待。
- 用浏览器与 `curl` 得到的结果不同，多半是 `User-Agent` 或 Cookie 不同。

## 关联

- 前置：[[TCP三次握手与四次挥手及状态机]]
- 延伸：[[HTTP协议详解]]、[[抓包与协议分析入门]]、[[Cookie与Session与Token机制]]、[[Web服务器与中间件基础]]

## 来源

- 原创。参考 RFC 9110（HTTP Semantics）第 9 章（缓存）与 RFC 9112（HTTP/1.1）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
