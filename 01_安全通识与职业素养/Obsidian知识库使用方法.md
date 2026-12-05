---
title: Obsidian知识库使用方法
aliases: [Obsidian Usage, Obsidian笔记, 双向链接, PKM]
direction: security-basics
domains: [security-basics, toolchain]
topic: 学习方法与知识管理
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Obsidian 以本地 Markdown 文件存储笔记，靠 frontmatter 属性、双链、标签和搜索组织内容；掌握快速切换、反链、搜索语法、属性表四项即可满足日常需求。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/安全通识, 类型/工具, 难度/L2, Obsidian, 知识库, 双链]
keywords: [Obsidian, wikilink, Dataview, backlinks, vault]
tools: [Obsidian]
tool_version: "latest@2026-12"
prerequisites: ["[[统一编写规范]]"]
related: ["[[Obsidian-插件与知识库配置]]", "[[AI-Agent检索与切块规范]]", "[[统一编写规范]]", "[[刻意练习与错题本机制]]", "[[Git-版本管理基础]]"]
sources:
  - "Obsidian 官方帮助文档 https://help.obsidian.md"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-security-basics
version: 0.1
review_due: 2027-03-05
---

# Obsidian知识库使用方法

> [!info] 本文适合谁
> 第一次用 Obsidian 管理安全笔记的人。难度 L2 ｜ 类型 工具 ｜ 界面与快捷键以所装版本为准。

## 一句话结论

Obsidian 是把本地 Markdown 文件夹当作"仓库（Vault）"的笔记工具，靠属性、双链、标签和搜索来组织内容。掌握快速切换、反链、搜索语法、属性视图四项就能满足日常 90% 的需求。

## 是什么与解决什么问题

- 【事实】Obsidian 的笔记就是普通的 `.md` 文件，数据保存在本地，可以直接用文本编辑器或脚本读写。
- 【事实】文件之间用 `[[文件名]]` 形式的维基链接连接，软件会自动计算反向链接并绘制关系图。
- 【事实】笔记开头的 YAML frontmatter 会显示为"属性"，可用于筛选和查询。

解决的问题是：几篇笔记可以靠记忆，几百篇笔记必须靠链接和属性来找。本知识库的字段规则见 [[统一编写规范]]。

## 安装与环境

| 平台 | 方式 | 备注 |
|---|---|---|
| Windows | 官网下载安装包 | 本库所在环境 |
| Linux | AppImage 或发行版包 | 以官网为准 |
| macOS | 官网下载安装包 | 以官网为准 |

【事实】Obsidian 个人使用免费；多设备同步可用官方付费同步服务或第三方同步工具。本库位于 `D:/develop/Obsidian local repository`，用"打开文件夹作为仓库"的方式打开。

## 快速上手

1. 打开仓库文件夹。
2. 按快速切换快捷键，输入文件名的片段即可跳转。
3. 打开任意一篇笔记，在右侧边栏查看反向链接。
4. 按 `Ctrl+Shift+F` 做全库搜索。

【事实】默认快捷键：新建笔记 `Ctrl+N`、快速切换 `Ctrl+O`、命令面板 `Ctrl+P`、编辑与阅读模式切换 `Ctrl+E`。快捷键可在设置中修改，以所装版本为准。

## 核心用法速查

| 目标 | 写法或操作 | 说明 |
|---|---|---|
| 链接笔记 | `[[文件名]]` | 只写文件名，不写路径 |
| 自定义显示文字 | `[[文件名|显示文字]]` | 竖线后为显示内容 |
| 链接到小节 | `[[文件名#小节标题]]` | 跳转到指定标题 |
| 嵌入笔记 | `![[文件名]]` | 在当前位置显示内容 |
| 按路径搜索 | `path:"03_逆向工程"` | 限定目录 |
| 按标签搜索 | `tag:#方向/安全通识` | 标签不带空格 |
| 精确短语 | `"缓冲区溢出"` | 引号内整体匹配 |
| 排除关键词 | `栈溢出 -堆` | 减号排除 |
| 同行匹配 | `line:(逆向 汇编)` | 两词在同一行 |

## 典型场景

### 用属性做筛选

【事实】安装社区插件 Dataview 后，可用类 SQL 的查询语句按属性列出笔记。示例查询未实测：

```dataview
TABLE type, difficulty, compliance
FROM "03_逆向工程"
WHERE type = "pattern"
SORT difficulty ASC
```

### 用反链找"这道题用到哪些知识"

打开一篇概念笔记，右侧"反向链接"列出所有链接到它的笔记，可以据此找到哪些题型或 Writeup 依赖它。

## 常见坑

- 文件名含空格或特殊字符，导致双链难以书写；本库要求文件名不含空格。
- 在文件管理器里直接改名，导致全库链接断裂；应在 Obsidian 内重命名。
- 属性值里含冒号加空格却没加引号，使整篇属性解析失败。
- 把图片或附件散落在笔记旁边；本库规定附件统一放 `_附件/` 目录。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证 |
| 验证日期 | — |
| 已知版本差异 | 快捷键与属性界面随版本变化 |
| 下次复审 | 按工具类周期 |

## 关联

- 前置：[[统一编写规范]]
- 延伸：[[Obsidian-插件与知识库配置]]、[[AI-Agent检索与切块规范]]、[[刻意练习与错题本机制]]、[[Git-版本管理基础]]

## 来源

- Obsidian 官方帮助文档（help.obsidian.md），编写时未重新核对页面内容。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：快捷键、搜索语法、Dataview 查询均未在真实环境中实测
