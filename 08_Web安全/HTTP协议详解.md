---
title: HTTP协议详解
aliases: [HTTP, HyperText Transfer Protocol, 超文本传输协议, HTTP报文]
direction: web
domains: [web, cs-fundamentals]
topic: Web基础
difficulty: L1
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: HTTP 是浏览器与 Web 服务器之间一问一答的应用层文本协议，报文由起始行、头部、空行、正文组成，协议本身无状态。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/概念, 难度/L1, HTTP报文, 状态码]
keywords: [GET, POST, Host, Content-Length, Transfer-Encoding, 状态码, curl, RFC 9110]
prerequisites: ["[[OSI与TCPIP分层模型]]"]
related: ["[[HTTP报文结构与缓存机制]]", "[[HTTPS与证书校验]]", "[[Cookie与Session与Token机制]]", "[[Burp-Suite使用指南]]"]
sources:
  - "原创"
  - "IETF RFC 9110、RFC 9112、RFC 9113、RFC 9114"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-12-05
---

# HTTP协议详解

## 一句话结论

【事实】HTTP（HyperText Transfer Protocol，超文本传输协议）是浏览器与 Web 服务器之间「一问一答」的应用层文本协议：请求报文与响应报文都由起始行、头部、空行、正文四段组成，协议本身不保存状态。

## 新手直觉理解

把 HTTP 想成到柜台办事：你递一张申请单（请求报文），写明要办什么（方法）、办哪一项（路径）和附带材料（正文）；工作人员回一张回执（响应报文），第一行是办理结果（状态码），后面是说明（头部）和内容（正文）。每办一件事都要重新递单，柜台不记得你上次来过，这就是「无状态」。

## 原理详解

### 请求报文

【事实】请求报文第一行叫请求行，格式是「方法 路径 版本」，随后是若干「头名: 值」形式的头部，空行之后是可选正文。

```http
POST /login.php HTTP/1.1          # 请求行：方法、路径、版本
Host: example.com                 # HTTP/1.1 中必须携带
Content-Type: application/x-www-form-urlencoded
Content-Length: <正文字节数>

username=admin&password=<REDACTED>  # 正文，与头部之间隔一个空行
```

| 常见请求头 | 作用 |
|---|---|
| Host | 目标主机与端口 |
| User-Agent | 客户端标识 |
| Cookie | 携带会话标识 |
| Authorization | 携带认证凭据 |

### 响应报文

【事实】响应报文第一行是「版本 状态码 原因短语」。

```http
HTTP/1.1 302 Found                       # 状态码 302 表示跳转
Server: nginx                            # 服务器软件标识
Set-Cookie: SID=<REDACTED>; HttpOnly      # 向浏览器下发 Cookie
Location: /index.php                     # 302 跳转的目标
Content-Length: 0
```

### 状态码分类

| 类别 | 含义 | 常见例子 |
|---|---|---|
| 1xx | 信息提示 | 101 协议切换 |
| 2xx | 成功 | 200、201 |
| 3xx | 重定向 | 301、302、304 |
| 4xx | 客户端错误 | 400、401、403、404 |
| 5xx | 服务器错误 | 500、502、504 |

【事实】401 表示未通过身份认证，403 表示服务器拒绝提供资源，500 表示服务端处理时出错；CTF 中注入类题目常通过 500 的报错页面泄露数据库信息。

### 方法与版本

【事实】常用方法有 GET、POST、PUT、DELETE、HEAD、OPTIONS、PATCH。【事实】HTTP/1.1 的语义定义在 RFC 9110，报文语法在 RFC 9112，HTTP/2 在 RFC 9113，三者均于 2022 年发布并取代 RFC 7230 至 7235；HTTP/3（RFC 9114）运行在 QUIC 之上。明文 HTTP 默认端口是 80，HTTPS 默认端口是 443。

## 方法与步骤

1. 【经验】读请求时先看方法与路径，再看 Content-Type 判断正文格式，最后看 Cookie 与自定义头。
2. 【经验】读响应时先看状态码，再看 Set-Cookie 与 Location，最后才看正文。
3. 【经验】CTF 中观察与修改报文，优先用浏览器开发者工具的 Network 面板和 [[Burp-Suite使用指南]]介绍的代理模块。

## 示例（可复现）

```bash
curl -v http://example.com/        # -v 同时打印请求头与响应头
```

示例输出，未实测：

```http
> GET / HTTP/1.1
> Host: example.com
>
< HTTP/1.1 200 OK
< Content-Type: text/html
```

## 进阶与边界

- 【经验】Content-Length 与 Transfer-Encoding: chunked 同时出现时，前后端设备可能对报文边界理解不一致，这是 HTTP 请求走私的根源，属于进阶主题。
- 【经验】URL 中的空格写作 `%20`；查询串里的加号在服务端按表单规则也可能被解码为空格。

## 常见坑

- 【经验】只看页面不看响应：302 跳转的 Location、Set-Cookie 中的权限标记常是题目的关键。
- 【经验】Content-Type 声明是 JSON 却发送表单格式，服务端会收不到参数。
- 【经验】头部与正文之间必须有且只有一个空行，手写报文漏掉时服务器会一直等待。

## 关联

- 前置：[[OSI与TCPIP分层模型]]
- 延伸：[[HTTP报文结构与缓存机制]]、[[HTTPS与证书校验]]、[[Cookie与Session与Token机制]]、[[抓包与协议分析入门]]

## 来源

- 原创；协议定义依据 IETF RFC 9110、RFC 9112、RFC 9113、RFC 9114。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例报文与 curl 输出均未实测
