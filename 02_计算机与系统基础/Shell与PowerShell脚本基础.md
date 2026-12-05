---
title: Shell与PowerShell脚本基础
aliases: [Shell and PowerShell Scripting, Bash Scripting, PowerShell Scripting, Shell 脚本, Bash 脚本, 批处理脚本]
direction: cs-fundamentals
domains: [cs-fundamentals, toolchain, misc]
topic: 编程语言基础
difficulty: L2
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: Bash 以文本流与管道为核心，PowerShell 以对象管道为核心；CTF 中两者主要用于批量处理文件、调用工具与搭建靶场环境。
compliance: safe
mastery: 了解
priority: 中
tools: [bash, powershell]
tags: [方向/计算机基础, 类型/技术, 难度/L2, Shell, Bash, PowerShell, 脚本, 自动化]
keywords: [bash, powershell, 管道, 退出码, set -euo pipefail, cmdlet, Get-ChildItem, Get-FileHash, ExecutionPolicy, xargs, shebang]
prerequisites: ["[[Linux常用命令与文本三剑客]]"]
related: ["[[Python脚本能力基础]]", "[[Windows注册表与系统工具]]", "[[服务与计划任务与环境变量]]", "[[Windows事件日志分析]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-06-03
---

# Shell与PowerShell脚本基础

## 一句话结论

【事实】Bash 与 PowerShell 都是「把命令串起来自动化」的脚本语言。Bash 以文本流与管道为核心，适合 Linux 上快速拼命令；PowerShell 以对象管道为核心，命令之间传递的是结构化对象。CTF 中二者主要用于批量处理文件、调用工具与搭建靶场环境。

## 新手直觉理解

Bash 的管道像水管：前一个命令输出的文本原样流给下一个命令，需要用文本工具切割字段。PowerShell 的管道像传送带上的托盘：前一个命令输出的每个对象（文件、进程）都带着属性，后一个命令可以直接按属性筛选，不用再解析文本。

## 原理详解

### Bash 要点

- 【事实】首行 `#!/usr/bin/env bash` 指定解释器，文件需有可执行权限后用 `./脚本名` 运行。
- 【事实】变量用 `$VAR` 或 `${VAR}` 取值；双引号内会展开变量与命令替换 `$(...)`，单引号内一律原样保留。
- 【事实】`$?` 是上一条命令的退出码，`$1` 到 `$9` 是脚本参数，`$@` 是全部参数，`$#` 是参数个数。
- 【事实】条件写法 `if [ -f "$f" ]; then ... fi`，`-f` 判断文件存在，`-z` 判断字符串为空。
- 【事实】`set -euo pipefail` 让脚本在命令失败、使用未定义变量或管道中任一命令失败时立即退出。
- 【事实】文件通配、`for` 循环、`xargs` 与 `find -exec` 是批量处理的主要手段，文本处理三件套的用法见 [[Linux常用命令与文本三剑客]]。

### PowerShell 要点

- 【事实】命令采用「动词-名词」命名，如 `Get-ChildItem`、`Get-Process`、`Set-Content`，常见别名 `ls`、`ps`、`cat` 指向对应的命令。
- 【事实】管道传递对象，用 `Where-Object` 筛选、`Select-Object` 选列、`Sort-Object` 排序、`ForEach-Object` 逐个处理。
- 【事实】`param()` 块声明脚本参数；脚本以 `-File` 方式运行时策略受限，以 `-Command` 方式运行时在当前会话执行。
- 【事实】执行策略控制脚本文件能否运行，用 `Get-ExecutionPolicy -List` 查看；它是防误跑的门槛，不是安全边界。

### 对 CTF 与分析工作的意义

- 【经验】题目给了成百上千个文件时，用一行脚本批量重命名、哈希或抽取字段，比手工操作可靠。
- 【经验】编码转换常在两种 Shell 之间踩坑：Windows PowerShell 5.1 的 `Out-File` 默认写 UTF-16 编码，其他工具读到的是带零字节的文本。
- 【事实】PowerShell 的脚本块日志（事件号 4104）会记录执行的脚本内容，是日志分析时的检查点，见 [[Windows事件日志分析]]；计划任务与脚本常一起出现，见 [[服务与计划任务与环境变量]]。

## 方法与步骤

1. 先在交互式命令行里逐条验证命令与输出。
2. 把验证过的命令写进脚本，加上参数与错误处理。

## 示例（可复现）

运行环境：Ubuntu 22.04（bash 5.1）与 Windows PowerShell 5.1。

```bash
#!/usr/bin/env bash
# 统计当前目录下每种扩展名的文件数
set -euo pipefail
for f in *; do
  [ -f "$f" ] || continue          # 只处理普通文件
  printf '%s\n' "${f##*.}"          # 去掉最长前缀，得到扩展名
done | sort | uniq -c | sort -rn
```

```powershell
# 列出当前目录最大的 3 个文件，并计算其中一个文件的哈希
Get-ChildItem -File | Sort-Object Length -Descending | Select-Object -First 3 Name, Length
Get-FileHash .\a.txt -Algorithm SHA256
```

示例输出，未实测（Bash 脚本部分）：

```text
   3 md
   1 txt
```

## 常见坑

- Bash 中变量不加引号，文件名含空格时被拆成多个参数；用 `eval` 处理不可信输入还存在命令注入风险。
- 在 PowerShell 中把字符串当作数字比较，得到的是字典序结果。

## 关联

- 前置：[[Linux常用命令与文本三剑客]]
- 延伸：[[Python脚本能力基础]]、[[Windows注册表与系统工具]]、[[服务与计划任务与环境变量]]、[[Windows事件日志分析]]

## 来源

- 原创。参考 GNU Bash Reference Manual；Microsoft 文档 about_Pipelines 与 about_Execution_Policies。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
