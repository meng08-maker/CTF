---
title: Obsidian-插件与知识库配置
aliases: [Obsidian Setup, Obsidian plugins, Obsidian配置, Dataview, Templater, obsidian-git]
direction: toolchain
domains: [toolchain, security-basics]
topic: 效率与知识管理
difficulty: L2
type: env-setup
status: draft
verification: 未验证
origin: AI生成
summary: Obsidian 配置先设附件目录、链接格式与模板，再装 Dataview、Templater、Git 等少量插件，最后才调外观；第三方插件能执行代码，宁少勿多且只装可信来源。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/工具链, 类型/环境, 难度/L2, Obsidian, 知识库, 插件]
keywords: [Obsidian, Dataview, Templater, obsidian-git, QuickAdd, Templates, 附件目录, 最短路径链接]
tools: [Obsidian, Dataview, Templater, obsidian-git]
prerequisites: ["[[Obsidian知识库使用方法]]"]
related: ["[[笔记模板与自动化脚本]]", "[[Markdown写作规范与模板]]", "[[Git-版本管理基础]]", "[[AI-Agent检索与切块规范]]", "[[统一编写规范]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-toolchain
version: 0.1
review_due: 2027-03-05
---

# Obsidian-插件与知识库配置

> [!info] 本文适合谁
> 刚建好知识库、想知道先设什么再装什么的人。难度 L2 ｜ 类型 环境搭建 ｜ 全部操作未实测。

## 一句话结论

【经验】Obsidian 配置只需保证四件事：附件统一进 `_附件/`、链接用最短路径、新建笔记套模板、提交前能校验；插件装五个以内就够，第三方插件能执行代码，只装可信来源。

## 新手直觉理解

Obsidian 是「文件夹上的可点击地图」：笔记是普通文本文件，软件只负责把链接画成地图。插件像贴在地图上的透明胶片，胶片越多地图越重，加载越慢。

## 是什么与解决什么问题

解决四个问题：附件乱放、链接断裂、重复劳动、多设备同步冲突。基本操作见 [[Obsidian知识库使用方法]]，本文只讲配置。

## 安装与环境

| 平台 | 方式 | 说明 |
|---|---|---|
| Windows / macOS / Linux | 官网安装包 | 【事实】个人使用免费 |
| 移动端 | 应用商店 | 【事实】官方同步服务付费 |
| 版本管理 | Git | 见 [[Git-版本管理基础]] |

## 快速上手

按顺序设置（路径为设置界面中的名称，新版本有中文界面）：

1. `文件与链接` → 新附件默认位置 → 选 `_附件`。
2. `文件与链接` → 新链接格式 → 「最短路径」。
3. `核心插件` → 打开 `模板`，模板文件夹设为 `_Templates`。
4. `核心插件` → 打开 `日记`，日记目录设为 `_Inbox`。
5. `编辑器` → 显示内嵌标题。
6. 常用快捷键：`Ctrl+P` 命令面板，`Ctrl+N` 新建，`Ctrl+Shift+F` 全库搜索，`Ctrl+E` 切换编辑与阅读。

## 核心用法速查

| 类型 | 插件 | 用途 | 注意 |
|---|---|---|---|
| 核心 | 模板（Templates） | 新建笔记套骨架 | 需设模板目录 |
| 核心 | 反向链接 | 看谁引用了本篇 | 自动 |
| 社区 | Dataview | 按 frontmatter 查询 | 查询语法未实测 |
| 社区 | Templater | 带变量的动态模板 | 可执行脚本，只装可信模板 |
| 社区 | Git | 定时提交与同步 | 大附件慎用 |
| 社区 | QuickAdd | 快速捕获到收件箱 | — |
| 社区 | Omnisearch | 更好的全文搜索 | 索引在本地生成 |

Dataview 查询示例：列出本方向的速查笔记。

```dataview
TABLE difficulty, type
FROM "14_工具链与环境"
WHERE type = "cheatsheet"
SORT difficulty ASC
```

## 典型场景

- 写笔记：`Ctrl+N` → 插入模板 → 填 frontmatter，见 [[笔记模板与自动化脚本]]。
- 找题解：用 Omnisearch 或全库搜索，按难度与类型筛选。
- 同步：社区 Git 插件定时提交，冲突处理见 [[Git-版本管理基础]]。

## 常见坑

- 【经验】插件装太多启动变慢、冲突变多，一个功能只留一个插件。
- 【事实】`.obsidian/workspace.json` 记录界面布局，每次打开都会变，要写进 `.gitignore`。
- 【经验】社区插件可以运行任意代码，只装开源且维护活跃的。
- 【经验】改文件名要在 Obsidian 内重命名，外部改名会让全库链接失效。
- 【经验】附件路径含空格与中文时外链工具易出错，附件名用英文。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证（参考 Obsidian 1.x 2026-12 版本） |
| 验证日期 | — |
| 已知版本差异 | 设置项名称随语言包与版本略有不同 |
| 下次复审 | 2027-03-05（90 天） |

## 关联

- 前置：[[Obsidian知识库使用方法]]
- 延伸：[[笔记模板与自动化脚本]]、[[Markdown写作规范与模板]]、[[Git-版本管理基础]]、[[AI-Agent检索与切块规范]]

## 来源

- 原创；参考 Obsidian 官方帮助文档（Options、Plugins 章节）与各插件的项目说明页。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部设置路径、快捷键与 Dataview 查询均未实测
