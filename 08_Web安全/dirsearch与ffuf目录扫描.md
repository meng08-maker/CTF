---
title: dirsearch与ffuf目录扫描
aliases: [dirsearch, ffuf, 目录扫描工具, 目录爆破工具, Web Fuzzing工具]
direction: web
domains: [web]
topic: 工具使用
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: dirsearch 开箱即用适合快速找目录，ffuf 以占位符加字典的方式做通用模糊测试；两者都要先过滤误报并限制速率，目标只限自有靶场。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/工具, 难度/L2, dirsearch, ffuf, 目录扫描]
keywords: [dirsearch, ffuf, FUZZ, 字典, 目录扫描, 递归, 误报过滤, 速率限制]
uses: ["[[Linux常用命令与文本三剑客]]"]
tool_version: latest@2026-12
prerequisites: ["[[目录与文件扫描方法]]", "[[HTTP协议详解]]"]
related: ["[[nmap扫描使用指南]]", "[[Web技术栈指纹识别]]", "[[Burp-Suite使用指南]]", "[[扫描与爆破工具速查]]"]
tools: [dirsearch, ffuf]
sources:
  - "原创"
  - "dirsearch 与 ffuf 官方仓库 README（https://github.com/maurosoria/dirsearch、https://github.com/ffuf/ffuf）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-03-05
---

# dirsearch与ffuf目录扫描

## 一句话结论

【事实】目录扫描工具用字典逐个请求路径，根据状态码和响应长度判断哪些路径真实存在。dirsearch 自带字典、默认递归，适合快速摸底；ffuf（Fuzz Faster U Fool）用 `FUZZ` 占位符替换任意位置，适合目录、参数、接口等多类模糊测试。两者的可靠性都取决于误报过滤与请求节奏。

## 是什么与解决什么问题

- 解决的问题：网站有哪些后台、接口、备份文件不能从首页直接看到，需要逐个试探。
- 工作方式：读字典 → 替换占位符 → 发请求 → 按状态码、字节数、关键词过滤结果。
- 使用边界：只对自有靶场或书面授权目标运行，限制速率，不要把公网站点当练习对象。

## 安装与环境

1. dirsearch：克隆官方仓库后用 Python 运行，Kali Linux 已预装。
2. ffuf：官方仓库提供各平台二进制，Go 环境可自行编译。
3. 字典：SecLists 等公开字典集合，先选小字典再逐步扩大。
4. 靶场：本地搭建含隐藏路径的测试站点，或使用 DVWA、pikachu，获取方式见 [[Web-靶场索引资源]]。

## 快速上手

运行环境：Linux，dirsearch 与 ffuf 最新版，本地靶场 `http://127.0.0.1:8081/`。

```bash
# dirsearch：指定后缀、线程与被排除的状态码
dirsearch -u http://127.0.0.1:8081 -e php,html -t 20 -x 404,500
# ffuf：FUZZ 会被字典逐行替换，按状态码与字节数过滤
ffuf -u http://127.0.0.1:8081/FUZZ -w wordlist.txt -mc 200,301 -fs 0 -rate 100
```

示例输出，未实测：两个工具各列出若干命中的路径与状态码。

## 核心用法速查

| 目的 | dirsearch | ffuf |
|---|---|---|
| 指定目标 | `-u 地址` | `-u 地址/FUZZ` |
| 指定字典 | `-w 文件` | `-w 文件` |
| 限制线程或速率 | `-t 数量` | `-rate 数量` |
| 过滤状态码 | `-x 404` | `-fc 404` |
| 过滤响应大小 | 按排除条件组合 | `-fs 字节数` |
| 排除含指定文本的响应 | `--exclude-texts 文本` | `-fr 正则` |
| 指定后缀 | `-e php,txt` | 把 `FUZZ.php` 写进地址 |
| 递归扫描 | 默认开启 | `-recursion` |
| 输出结果 | `-o 文件` | `-of json -o 文件` |
| 携带请求头 | `-H "键: 值"` | `-H "键: 值"` |

【经验】参数名随版本调整，以两个工具的 `-h` 输出与官方 README 为准。

## 典型场景

1. **找后台与备份**：小字典加常见后缀（`php`、`txt`、`zip`、`bak`）。
2. **自定义 404 的站点**：先访问一个必然不存在的路径，看返回的状态码与字节数，再把它们排除。
3. **模糊测试参数名**：ffuf 在参数位置放 `FUZZ`，配合 `-mc` 过滤。
4. **需要登录的路径**：用 `-H` 携带会话 Cookie 后再扫。

## 示例（可复现）

```bash
# 第一步：确认一个不存在路径的响应特征（本地靶场）
curl -s -o /dev/null -w "%{http_code} %{size_download}\n" http://127.0.0.1:8081/not-exist-xyz
# 第二步：把该状态码与字节数排除后再扫
ffuf -u http://127.0.0.1:8081/FUZZ -w wordlist.txt -fc 404 -fs 0 -rate 50
```

示例输出，未实测：第一步返回 `404 0`；第二步结果里不再出现不存在的路径。

## 常见坑

- 【经验】站点对任意路径都返回 200 时，直接扫会得到整本字典，必须先过滤。
- 【经验】速率太高会被本地限流模块封禁，结果看起来像「全部 403」。
- 【经验】字典越大耗时越长，先用常见 Top 字典，再针对技术栈补充。
- 【经验】输出只看状态码会漏掉内容，关键路径要人工打开核对。

## 版本与验证

- 工具版本：`latest@2026-12`，参数以官方 README 为准。
- 本文全部命令均未实测。

## 关联

- 前置：[[目录与文件扫描方法]]、[[HTTP协议详解]]
- 延伸：[[nmap扫描使用指南]]、[[Web技术栈指纹识别]]、[[Burp-Suite使用指南]]
- 速查：[[扫描与爆破工具速查]]

## 来源

- 原创；参考 dirsearch 与 ffuf 官方仓库 README（https://github.com/maurosoria/dirsearch、https://github.com/ffuf/ffuf）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部命令与示例输出均未实测
