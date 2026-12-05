---
title: Git-版本管理基础
aliases: [Git, git, 版本管理, 版本控制, VCS]
direction: toolchain
domains: [toolchain, security-basics]
topic: 效率与知识管理
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: 知识库用 Git 只需 init、add、commit、status、log、diff、restore、分支与 .gitignore；小步提交、提交前看差异、忽略界面状态文件，提交前检查是否带真实靶机信息。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/工具链, 类型/工具, 难度/L2, Git, 版本管理]
keywords: [git init, git commit, git status, git diff, git restore, .gitignore, git log, git stash]
tools: [Git]
tool_version: "latest@2026-12"
prerequisites: []
related: ["[[Obsidian-插件与知识库配置]]", "[[笔记模板与自动化脚本]]", "[[环境快照与复用技巧]]", "[[赛后复盘方法与Writeup写作规范]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-toolchain
version: 0.1
review_due: 2027-03-05
---

# Git-版本管理基础

> [!info] 本文适合谁
> 想给知识库做版本管理、又不想学分支合并细节的人。难度 L2 ｜ 类型 工具 ｜ 全部命令未实测。

## 一句话结论

【事实】Git 是分布式版本控制系统；【经验】知识库场景只需「小步提交 + 提交前看差异 + 该忽略的忽略」，分支与合并基本用不到。

## 新手直觉理解

Git 像只记录文字变化的存档系统：每次提交记一个存档点并附一句说明。与虚拟机快照不同，它只存文本的差异，几千次提交也占不了多少空间。

## 是什么与解决什么问题

解决五个问题：误删误改能找回、随时知道改了什么、多人或多设备同步、把某个笔记回退到上周的版本、为自动化脚本提供提交前检查的时机。与快照的分工见 [[环境快照与复用技巧]]。

## 安装与环境

| 平台 | 方式 | 命令 | 备注 |
|---|---|---|---|
| Windows | 官网安装包或 winget | `winget install Git.Git` | 装后用 Git Bash |
| Ubuntu | apt | `sudo apt install -y git` | — |
| macOS | 命令行工具或 Homebrew | `brew install git` | — |

```bash
# 首次配置：<YOUR_NAME> 与 <YOUR_EMAIL> 替换为自己的提交身份
git config --global user.name "<YOUR_NAME>"
git config --global user.email "<YOUR_EMAIL>"
git config --global core.quotepath false     # 让中文文件名正常显示
git config --global core.autocrlf input      # Linux/macOS；Windows 用 true
```

## 快速上手

```bash
cd "<知识库目录>"
git init
git add .
git commit -m "init: 知识库初始提交"
git log --oneline
# 示例输出，未实测：
# a1b2c3d (HEAD -> main) init: 知识库初始提交
```

## 核心用法速查

| 目标 | 命令 | 说明 |
|---|---|---|
| 看状态 | `git status` | 改了什么、有没有暂存 |
| 看差异 | `git diff` / `git diff --staged` | 提交前必看 |
| 暂存与提交 | `git add <文件>` / `git commit -m "<说明>"` | 只提交相关文件 |
| 撤销工作区修改 | `git restore <文件>` | 丢弃未暂存改动，不可恢复 |
| 取消暂存 | `git restore --staged <文件>` | 保留修改 |
| 看历史 | `git log --oneline --graph -10` | 最近 10 次 |
| 临时搁置 | `git stash` / `git stash pop` | 改到一半先切走 |
| 开分支 | `git switch -c exp` | 试验性修改 |
| 切回 | `git switch main` | — |

`.gitignore` 推荐内容：

```gitignore
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.trash/
*.tmp
```

## 典型场景

- 写题解：每写完一节提交一次，说明写「完成了哪一步」。
- 大改笔记前：`git switch -c rewrite-xxx`，改坏直接切回去。
- 误删找回：`git restore <文件>`。
- 多设备同步：配合 Obsidian 的 Git 插件，见 [[Obsidian-插件与知识库配置]]。

## 常见坑

- 【经验】一次提交混入多个主题，以后想回退其中一项很难；一次只做一件事。
- 【经验】`.gitignore` 对已跟踪的文件无效，需先 `git rm --cached <文件>`。
- 【经验】写进笔记的真实靶机地址一旦提交就进入历史，提交前按 [[赛后复盘方法与Writeup写作规范]] 清理；【经验】已提交的需用历史改写工具处理。
- 【经验】中文文件名显示成转义序列，是 `core.quotepath` 未关闭。
- 【事实】含攻击性笔记的知识库不要推送到公开仓库。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | latest@2026-12，未实测（参考 Git 2.4x） |
| 验证日期 | — |
| 已知版本差异 | Git 2.23 之前没有 `switch` 与 `restore`，用 `checkout` |
| 下次复审 | 2027-03-05（90 天） |

## 关联

- 延伸：[[Obsidian-插件与知识库配置]]、[[笔记模板与自动化脚本]]、[[环境快照与复用技巧]]、[[赛后复盘方法与Writeup写作规范]]

## 来源

- 原创；参考 Git 官方文档（Pro Git 第 1、2 章）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测（config、init、commit、log、restore、stash）
