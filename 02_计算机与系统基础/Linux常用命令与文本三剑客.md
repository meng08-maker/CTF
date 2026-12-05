---
title: Linux常用命令与文本三剑客
aliases: [Linux Commands, grep sed awk, Text Processing Trio, 文本三剑客, Linux 命令行]
direction: cs-fundamentals
domains: [cs-fundamentals, misc, toolchain]
topic: 系统使用
difficulty: L1
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Linux 命令行靠管道把小工具串起来；文本三剑客 grep 负责筛选行、sed 负责改写、awk 负责按列处理，是日志与题目文本分析的常用组合。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/工具, 难度/L1, 命令行, 文本处理]
keywords: [ls, grep, sed, awk, sort, uniq, xargs, find, chmod, 管道]
tools: [grep, sed, awk, coreutils]
tool_version: "latest@2026-12"
prerequisites: []
related: ["[[Shell与PowerShell脚本基础]]", "[[Linux权限模型与用户组]]", "[[逆向-命令行工具箱-readelf与objdump与nm]]", "[[文件格式识别-magic与file与binwalk]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-03-05
---

# Linux常用命令与文本三剑客

> [!info] 本文适合谁
> 难度 L1 ｜ 类型 工具 ｜ 前置：无 ｜ 验证版本：未验证 ｜ 适合第一次进 Linux 虚拟机、要在命令行里找文件和筛文本的读者。

## 一句话结论

Linux 命令行的核心是「小工具 + 管道」：每个程序读标准输入、写标准输出，用 `|` 串联。文本三剑客指 `grep`（按模式筛行）、`sed`（流式改写）、`awk`（按列处理）。

## 是什么与解决什么问题

【事实】命令行工具解决问题的方式与图形界面不同：不点选，而是把「找文件、筛内容、统计」写成一条管道。文件信息查看与二进制识别交给 [[文件格式识别-magic与file与binwalk]]，脚本化写法见 [[Shell与PowerShell脚本基础]]。

## 安装与环境

【事实】主流 Linux 发行版与 macOS 自带这些工具；Windows 可通过 [[WSL使用与常见坑点]] 获得同样的命令行。

## 快速上手

运行环境：Ubuntu 22.04。

```bash
pwd                     # 当前目录
ls -lah                 # 列目录，含隐藏文件与大小
cd /etc && ls | head    # 进入目录并只看前 10 行
```

## 核心用法速查

| 目标 | 命令 | 说明 |
|---|---|---|
| 筛含关键词的行 | `grep -n "flag" file.txt` | `-n` 带行号，`-i` 忽略大小写 |
| 只输出匹配部分 | `grep -Eo 'flag\{[^}]+\}' file` | `-E` 扩展正则，`-o` 只输出匹配 |
| 替换文本 | `sed -i 's/old/new/g' file.txt` | `-i` 原地修改，先备份 |
| 按列打印 | `awk '{print $1}' access.log` | 默认空白分列 |
| 统计行数 | `wc -l file.txt` | `-c` 字节，`w` 单词数 |
| 找文件 | `find . -name "*.txt" -size +1M` | `-type f` 只找文件 |
| 排序去重计数 | `sort \| uniq -c \| sort -rn` | `uniq` 前必须先 `sort` |
| 批量传参 | `... \| xargs -I{} cmd {}` | `{}` 是占位符 |
| 改权限 | `chmod +x run.sh` | 权限位含义见 [[Linux权限模型与用户组]] |

【事实】重定向：`>` 覆盖写、`>>` 追加写、`2>&1` 把标准错误并入标准输出。`&&` 前一条成功才执行后一条，`;` 无条件顺序执行。

## 典型场景

运行环境：Ubuntu 22.04。从访问日志中统计每个来源 IP 的出现次数：

```bash
# access.log 每行格式：来源IP - - [时间] "请求" 状态码
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5
# 示例输出，未实测：
#     120 192.0.2.10
#      57 192.0.2.25
```

【经验】Misc 题里对压缩包或图片做字符串搜索时，`strings` 配合 `grep -i "flag"` 是第一反应；二进制内的函数与符号检索用 [[逆向-命令行工具箱-readelf与objdump与nm]]。

## 常见坑

- `sed -i` 在 macOS 上必须跟备份后缀（如 `sed -i.bak`），GNU 版可省略。
- `grep` 默认只认基本正则，`+`、`|`、`()` 需要 `-E`。
- `uniq` 不先 `sort` 得到的不是全局去重。
- `xargs` 遇到含空格的文件名会拆词，应加 `-d '\n'` 或用 `find -print0 | xargs -0`。
- `>` 会直接清空目标文件，重要输出先预览再落盘。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证 |
| 验证日期 | — |
| 已知版本差异 | GNU 与 BSD（macOS）版本的 `sed`、`grep`、`xargs` 选项略有不同 |
| 下次复审 | 90 天后 |

## 关联

- 延伸：[[Linux权限模型与用户组]]、[[Shell与PowerShell脚本基础]]、[[服务与计划任务与环境变量]]
- 相邻工具：[[文件格式识别-magic与file与binwalk]]、[[逆向-命令行工具箱-readelf与objdump与nm]]
- 平台补充：[[WSL使用与常见坑点]]

## 来源

- 原创；参考 GNU Coreutils、GNU grep、GNU sed、gawk 官方手册。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
