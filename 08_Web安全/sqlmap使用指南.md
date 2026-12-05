---
title: sqlmap使用指南
aliases: [sqlmap, SQL注入自动化工具, sqlmap用法]
direction: web
domains: [web]
topic: 工具使用
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: sqlmap 自动检测并利用 SQL 注入；入门先掌握 -u、--dbs、-D -T --dump、--data、--batch 五类参数，目标只限本地靶场。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/工具, 难度/L2, sqlmap, SQL注入]
keywords: [sqlmap, --batch, --dbs, --dump, --data, --level, --risk, --os-shell, --forms]
tool_version: latest@2026-12
prerequisites: ["[[SQL注入原理与分类]]", "[[HTTP协议详解]]", "[[Python脚本能力基础]]"]
related: ["[[SQL注入利用与绕过技巧]]", "[[MySQL数据库利用技巧]]", "[[Burp-Suite使用指南]]", "[[CTF-Web过滤绕过套路]]"]
tools: [sqlmap]
sources:
  - "原创"
  - "sqlmap 官方使用说明（https://github.com/sqlmapproject/sqlmap/wiki/Usage）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-03-05
---

# sqlmap使用指南

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】sqlmap 是开源的 SQL 注入（SQL Injection）自动检测与利用工具。它用大量探测请求判断参数是否可注入、属于哪种类型，再按指令枚举库表、导出数据。入门阶段记住一条主线即可：`-u` 给地址 → `--dbs` 列库 → `-D` 选库 → `--tables` 列表 → `-T` 选表 → `--dump` 导出。

## 是什么与解决什么问题

- 解决的问题：手工判断注入类型耗时且容易漏，sqlmap 把「类型判定 + 数据提取」流程化。
- 使用边界：只对本地靶场或书面授权目标运行，不要用它跑批量地址。

## 安装与环境

1. 官方仓库提供源码与安装包，Kali Linux 通常已预装，运行依赖 Python。
2. 靶场可用 SQLi-labs、pikachu 或 DVWA 的 SQL 注入模块，获取方式见 [[Web-靶场索引资源]]。

## 快速上手

运行环境：本地靶场 `http://127.0.0.1:8081/sqli.php?id=1`，sqlmap 最新版。

```bash
# 1. 判断参数是否可注入，--batch 表示全程使用默认回答
python sqlmap.py -u "http://127.0.0.1:8081/sqli.php?id=1" --batch
# 2. 列出全部数据库
python sqlmap.py -u "http://127.0.0.1:8081/sqli.php?id=1" --dbs --batch
# 3. 导出指定库中指定表的数据
python sqlmap.py -u "http://127.0.0.1:8081/sqli.php?id=1" -D ctf -T users --dump --batch
```

示例输出，未实测：第一步末尾给出注入类型与后端数据库版本；第三步在本地输出目录生成导出文件。

## 核心用法速查

| 参数 | 作用 |
|---|---|
| `-u` | 指定目标地址 |
| `--data` | 以 POST 体提交 |
| `-r 文件` | 从保存的请求文件读取 |
| `--cookie` | 带上会话 Cookie |
| `--dbs` / `--tables` / `--columns` | 逐级枚举 |
| `-D` / `-T` / `-C` | 指定库、表、列 |
| `--dump` | 导出数据 |
| `--batch` | 不交互，全部用默认值 |
| `--level` / `--risk` | 提高检测范围与风险 |
| `--technique` | 限定注入技术类型 |
| `--threads` | 并发数，靶场可适当调高 |

【经验】默认级别检测不到时，先把 `--level` 调到 3、`--risk` 调到 2 再试；更高档位会发送更多可能改变数据的请求，只在靶场使用。

## 典型场景

1. **GET 参数**：直接用 `-u` 带完整地址。
2. **POST 登录框**：用 `--data` 给出请求体，或先在 Burp 中保存请求再用 `-r`。
3. **需要登录的页面**：把会话 Cookie 填进 `--cookie`，或用 `--forms` 自动分析表单。

## 常见坑

- 【经验】目标地址里有 `&` 时必须加引号，否则会被 shell 截断。
- 【经验】`--batch` 会自动接受默认行为，包括可能写入数据的选项，生产环境不可用。
- 【经验】cookie 过期后继续枚举只会得到空结果，先确认会话有效。

## 版本与验证

- 工具版本：`latest@2026-12`，参数列表以 `python sqlmap.py -hh` 与官方 wiki 为准。
- 本文全部命令均未实测。

## 检测与加固

- 检测信号：同一会话连续出现结构相近的 `UNION SELECT`、`SLEEP()`、`information_schema` 查询；User-Agent 含 sqlmap 标识；短时间内大量 500 或数据库报错响应。
- 加固措施：全部查询参数化；关闭详细报错回显；限制接口访问频率；部署 WAF 规则覆盖 sqlmap 默认探测特征；数据库账号最小权限。
- 等保 2.0 对应控制项：入侵防范、访问控制、安全审计。

## 关联

- 前置：[[SQL注入原理与分类]]、[[HTTP协议详解]]、[[Python脚本能力基础]]
- 延伸：[[SQL注入利用与绕过技巧]]、[[MySQL数据库利用技巧]]、[[CTF-Web过滤绕过套路]]
- 配套工具：[[Burp-Suite使用指南]]

## 来源

- 原创；参考 sqlmap 官方 wiki 的 Usage 页（https://github.com/sqlmapproject/sqlmap/wiki/Usage）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部命令与示例输出均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
