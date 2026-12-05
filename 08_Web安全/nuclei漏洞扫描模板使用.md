---
title: nuclei漏洞扫描模板使用
aliases: [nuclei, Nuclei模板, ProjectDiscovery nuclei, YAML模板扫描]
direction: web
domains: [web]
topic: 工具使用
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: nuclei 用 YAML 模板描述「发什么请求、怎样算命中」；入门先会读模板的 info、http、matchers 三段，再按标签与等级筛选运行，结果必须人工复核。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/工具, 难度/L2, nuclei, 模板, 漏洞扫描]
keywords: [nuclei, nuclei-templates, 模板, matchers, extractors, severity, tags, 误报]
uses: ["[[nmap扫描使用指南]]"]
tool_version: latest@2026-12
prerequisites: ["[[HTTP协议详解]]", "[[CWE与CVE与CVSS体系详解]]"]
related: ["[[CVE漏洞复现思路与方法]]", "[[漏洞数据库检索与使用]]", "[[dirsearch与ffuf目录扫描]]", "[[Web指纹识别工具与实践]]"]
tools: [nuclei]
sources:
  - "原创"
  - "Nuclei 官方文档（https://docs.projectdiscovery.io/tools/nuclei）模板语法章节"
  - "nuclei-templates 仓库（https://github.com/projectdiscovery/nuclei-templates）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-03-05
---

# nuclei漏洞扫描模板使用

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】nuclei 是基于模板的快速漏洞检测工具。每份模板是一段 YAML，写明「发什么请求」与「怎样算命中」。入门的核心是会读模板的 `id`、`info`（元数据）、`http`（请求）与 `matchers`（判定条件）四段，并按等级筛选运行。

## 是什么与解决什么问题

- 解决的问题：已知 CVE 或已知特征（默认页面、配置错误、默认登录）很多，手工逐个验证不现实。
- 能力边界：它只验证「模板写了什么」，不擅长逻辑漏洞；命中结果存在误报，必须人工复核。
- 使用边界：只对自有靶场或书面授权目标运行，限制速率，不用于公网批量探测。

## 安装与环境

1. 从官方仓库获取二进制，或用包管理器安装。
2. 首次运行会自动下载官方模板仓库，模板按目录分类（如 `cves`、`misconfiguration`、`exposures`）。
3. 靶场可用 Vulhub 中与模板对应的条目，获取方式见 [[Web-靶场索引资源]]。

## 快速上手

运行环境：Linux，nuclei 最新版，本地靶场 `http://127.0.0.1:8081`。

```bash
# 对本地靶场运行全部模板，限制每秒请求数
nuclei -u http://127.0.0.1:8081 -rl 50
# 只运行 CVE 类中高危与严重等级的模板，并保存结果
nuclei -u http://127.0.0.1:8081 -t cves/ -severity high,critical -o result.txt
```

示例输出，未实测：第一条逐行输出 `[模板id] [类型] [地址]` 形式的命中项。

## 核心用法速查

| 参数 | 作用 |
|---|---|
| `-u 地址` | 指定单个目标 |
| `-t 目录或文件` | 指定模板 |
| `-severity 等级` | 按严重等级筛选 |
| `-rl 数量` | 每秒请求上限 |
| `-o 文件` | 保存结果 |

- 【经验】参数含义以 `nuclei -h` 与官方文档为准。

## 模板结构

```yaml
id: lab-marker-check          # 唯一标识
info:
  name: Lab marker check
  author: kb-writer-web
  severity: info              # 风险等级
  description: 检测靶场中是否存在教学用标记文件
http:
  - method: GET
    path:
      - "{{BaseURL}}/__lab_marker__.txt"   # 目标地址占位符
    matchers:                              # 命中条件
      - type: word
        words:
          - "LAB-MARKER-ONLY"
```

读模板的顺序：先看 `info` 判断它检测什么、等级多高；再看 `http` 确认发了什么请求；最后看 `matchers` 判断命中条件是否足够严格。`{{BaseURL}}` 会被替换为目标地址。

## 典型场景

1. **靶场已知组件版本**：用 `-t cves/` 加 `-severity` 缩小范围，减少无效请求。
2. **学习判定方式**：阅读模板的 `matchers`，理解特征是怎么选的，再对命中项手工复核。

## 常见坑

- 【经验】只凭版本号判断的模板容易误报，补丁已打的组件仍会命中。
- 【经验】全量模板请求数巨大，带宽小时会超时，先按等级筛选；模板与二进制版本不匹配会报语法错误，需同步更新。

## 版本与验证

- 工具版本：`latest@2026-12`，模板字段要求以官方模板语法文档为准。
- 本文全部命令、模板与示例输出均未实测。

## 检测与加固

- 检测信号：短时间内对大量不存在的路径发出 GET 请求；User-Agent 含扫描工具标识；大量请求返回相同的 404 页面。
- 加固措施：对目录访问设置速率限制；关闭未使用的组件或管理入口；及时升级组件；命中项纳入漏洞管理流程闭环。
- 等保 2.0 对应控制项：入侵防范、安全审计、漏洞管理。

## 关联

- 前置：[[HTTP协议详解]]、[[CWE与CVE与CVSS体系详解]]
- 延伸：[[CVE漏洞复现思路与方法]]、[[漏洞数据库检索与使用]]、[[dirsearch与ffuf目录扫描]]
- 识别组件：[[Web指纹识别工具与实践]]

## 来源

- 原创；参考 Nuclei 官方文档模板语法章节（https://docs.projectdiscovery.io/tools/nuclei）与官方模板仓库（https://github.com/projectdiscovery/nuclei-templates）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部命令、模板与示例输出均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
