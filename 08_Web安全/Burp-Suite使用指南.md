---
title: Burp-Suite使用指南
aliases: [Burp Suite, Burp, burpsuite, Burp代理抓包]
direction: web
domains: [web]
topic: 工具使用
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Burp Suite 是以拦截代理为核心的 Web 测试平台；掌握 Proxy、Repeater、Intruder、Decoder 四个模块就能覆盖抓包、改包重放、批量比对与解码的日常需求。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/工具, 难度/L2, Burp Suite, 抓包]
keywords: [Burp Suite, Proxy, Repeater, Intruder, Decoder, 证书, Intercept]
uses: ["[[抓包与协议分析入门]]", "[[HTTP协议详解]]"]
tool_version: latest@2026-12
prerequisites: ["[[HTTP协议详解]]", "[[HTTPS与证书校验]]"]
related: ["[[sqlmap使用指南]]", "[[dirsearch与ffuf目录扫描]]", "[[nmap扫描使用指南]]", "[[网络工具箱-Burp与nmap速查]]"]
sources:
  - "原创"
  - "PortSwigger 官方文档（https://portswigger.net/burp/documentation）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-03-05
---

# Burp-Suite使用指南

## 一句话结论

【事实】Burp Suite 是 PortSwigger 出品的 Web 安全测试平台，核心是一个可拦截、可修改的 HTTP 代理。新手只需掌握四个模块：Proxy（抓包改包）、Repeater（改包重放）、Intruder（按位置批量重放）、Decoder（编解码），就能完成绝大多数 CTF Web 题的请求调试。

## 是什么与解决什么问题

- 解决的问题：看清浏览器与服务器之间到底发了什么，并在中间任意修改后重放。
- 定位：交互式手工测试工具。它不替你判断漏洞，只把请求和响应完整摊开。
- 版本：社区版免费，专业版多出扫描器与部分自动化功能；社区版的 Intruder 有速率限制。

## 安装与环境

1. 从官网下载对应操作系统的安装包，Kali Linux 通常已预装。
2. 启动后选择临时项目即可使用，无需持久化配置。
3. 浏览器需配置代理指向 Burp 监听地址（默认 `127.0.0.1:8080`），或使用浏览器扩展切换。
4. 测试 HTTPS 站点前，在浏览器访问代理地址的证书页面并信任其 CA 证书，否则握手失败。
5. 实验结束后把浏览器代理恢复为直连，避免无法上网。

## 快速上手

1. 打开 Proxy 的 Intercept 开关。
2. 浏览器访问本地靶场页面。
3. 在 Intercept 页看到请求后，可修改任意内容，再点 Forward 放行。
4. 把请求发送到 Repeater，修改参数并 Send，对比每次响应。

## 核心用法速查

| 模块 | 用途 | 常见操作 |
|---|---|---|
| Proxy | 拦截与记录流量 | 开关 Intercept、查看 HTTP history |
| Repeater | 手工改包重放 | 调整参数、观察状态码与长度 |
| Intruder | 按标记位置批量重放 | 选择 Attack type、设置字典 |
| Decoder | 编码与解码 | URL、Base64、HTML 实体互转 |
| Comparer | 比较两段内容 | 定位响应之间的差异 |
| Extensions | 扩展功能 | 从 BApp Store 安装 |

【经验】Intercept 长期开着会卡住浏览器，日常更推荐「关闭拦截、事后看 HTTP history」，需要时再对单条请求右键操作。

## 典型场景

1. **判断参数是否被校验**：同一请求发到 Repeater，只改一个参数，观察响应差异。
2. **观察服务端解析差异**：对比不同编码、大小写、参数重复时的响应。
3. **调试本地脚本**：把 Burp 作为上游代理，让自写脚本经它发出，便于核对实际报文。

## 示例（可复现）

运行环境：Burp Suite 社区版，浏览器代理指向 `127.0.0.1:8080`，本地靶场地址 `http://127.0.0.1:8081/`。

```text
操作步骤（仅针对本地靶场）
1. Proxy → Intercept 打开，访问 http://127.0.0.1:8081/
2. 拦到请求后右键 → Send to Repeater
3. 在 Repeater 中把 GET 参数 id 改为 id=2，点击 Send
4. 对比两次响应的长度与内容
```

示例输出，未实测：两次响应长度不同，或仅有一处数值变化。

## 常见坑

- 【经验】忘记安装 CA 证书导致 HTTPS 页面全部报错，容易被误判为网络问题。
- 【经验】浏览器或系统同时开着其他代理软件时，流量不会经过 Burp。
- 【经验】Intruder 的 payload 位置用「§」符号标记，选错位置会得到毫无意义的结果。
- 【经验】Repeater 默认跟随重定向的设置随版本不同，比对响应时先确认该选项状态。

## 版本与验证

- 工具版本：`latest@2026-12`，界面与菜单项以官方文档为准。
- 本文全部操作均未实测。

## 关联

- 前置：[[HTTP协议详解]]、[[HTTPS与证书校验]]
- 延伸：[[sqlmap使用指南]]、[[dirsearch与ffuf目录扫描]]、[[抓包与协议分析入门]]
- 速查：[[网络工具箱-Burp与nmap速查]]

## 来源

- 原创；参考 PortSwigger 官方文档（https://portswigger.net/burp/documentation）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部操作步骤与示例输出均未实测
