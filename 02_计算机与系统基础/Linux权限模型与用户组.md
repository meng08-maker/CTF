---
title: Linux权限模型与用户组
aliases: [Linux Permissions, File Mode Bits, setuid, 用户组, 权限位]
direction: cs-fundamentals
domains: [cs-fundamentals, pwn, internal-pentest]
topic: 系统使用
difficulty: L1
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: Linux 每个文件带 9 个读写执行位和属主属组，进程凭 uid、gid 判权；setuid 让程序以文件属主身份运行，是本地提权类题目关注点。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/概念, 难度/L1, 权限, setuid]
keywords: [chmod, chown, rwx, setuid, setgid, sticky bit, /etc/passwd]
prerequisites: ["[[Linux常用命令与文本三剑客]]"]
related: ["[[服务与计划任务与环境变量]]", "[[沙箱与seccomp防护原理]]", "[[用户态与内核态及特权级]]", "[[静态链接与动态链接]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-12-05
---

# Linux权限模型与用户组

> [!info] 本文适合谁
> 难度 L1 ｜ 类型 概念 ｜ 前置：[[Linux常用命令与文本三剑客]] ｜ 适合要跑 CTF 二进制、看懂「Permission denied」、理解 setuid 程序意义的读者。

## 一句话结论

Linux 用「属主 / 属组 / 其他」三类身份各三个读写执行位控制文件访问，内核按进程的 uid、gid 判定；`setuid` 位让程序运行时以文件属主的身份生效，root 的 uid 是 0。

## 新手直觉理解

把每个文件想成一间房：房主、房主的家庭成员、路人，各自有「能不能进、能不能改东西、能不能把它当入口执行」三种权限。`sudo` 是「临时借房主钥匙」，`setuid` 是「这间房自带一把房主钥匙，谁进来谁就能用」。

## 原理详解

【事实】`ls -l` 的第一列共 10 个字符：文件类型 + `rwx`（属主）+ `rwx`（属组）+ `rwx`（其他）。`r`=4、`w`=2、`x`=1，`755` 即 `rwxr-xr-x`，`644` 即 `rw-r--r--`。

【事实】每个进程有真实（real）与有效（effective）两组 uid、gid，判权用有效身份。`id` 命令输出当前身份与所属组。

【事实】三个特殊位：

| 位 | 显示位置 | 作用 |
|---|---|---|
| setuid（4000） | 属主 `x` 位显示 `s` | 进程有效 uid 取文件属主 |
| setgid（2000） | 属组 `x` 位显示 `s` | 有效 gid 取文件属组；目录下新建文件继承该组 |
| sticky bit（1000） | 其他 `x` 位显示 `t` | 目录下文件只有属主能删，如 `/tmp` |

【事实】用户与组定义在 `/etc/passwd` 与 `/etc/group`，口令哈希在 `/etc/shadow`（仅 root 可读），`sudo` 授权规则在 `/etc/sudoers`。目录的 `x` 位表示能否进入并访问其中文件名，`r` 位表示能否列目录。

【事实】`sudo` 让授权用户以另一身份执行命令，需要密码；`su` 切换身份。两者的区别是 `sudo` 按命令粒度授权并留下审计记录，审计位置见 [[Linux日志体系与审计]]。

## 方法与步骤

判「为什么没权限」的顺序：

1. `ls -l 文件` 看属主、属组与权限位。
2. `id` 看自己属于哪些组，是否命中属主或属组一类。
3. 用 `chmod`（改权限）、`chown`（改属主）调整；批量改目录加 `-R`。
4. 需要时 `sudo`，不要把 `chmod 777` 当万能药。

【经验】Pwn 与提权类题目关注两点：一是 `find / -perm -4000 -type f 2>/dev/null` 能列出系统上的 setuid 程序，这类程序以属主（常是 root）身份运行，是本地提权面的来源；二是 CTF 题目容器常用 `su`、`sudo` 降到低权限用户后再启动题目进程，题目进程的有效身份由启动方式决定；对题目进程施加系统调用限制的机制见 [[沙箱与seccomp防护原理]]。

## 示例（可复现）

运行环境：Ubuntu 22.04。

```bash
ls -l /etc/passwd
# 示例输出，未实测：
# -rw-r--r-- 1 root root 1234 ... /etc/passwd

id
# 示例输出，未实测：
# uid=1000(user) gid=1000(user) groups=1000(user),27(sudo)

cp /bin/id demo && chmod 4755 demo && ls -l demo
# 示例输出，未实测（属主若非 root，演示不出提权效果，仅观察 s 位）：
# -rwsr-xr-x 1 user user 47688 ... demo
```

【经验】下载的题目二进制执行报「Permission denied」，先 `chmod +x`；若报「No such file or directory」而文件明明存在，多半是其依赖的动态装载器不存在，原因见 [[静态链接与动态链接]]。

## 进阶与边界

- 【事实】`umask` 决定新建文件的默认权限，常见值 `022` 对应 `644` 与 `755`。
- 【事实】文件能力（capabilities，如 `cap_net_bind_service`）可以替代部分 setuid 用途，按单个能力授权。
- 内核为什么能挡住越权访问，根因是特权级隔离，见 [[用户态与内核态及特权级]]。

## 常见坑

- 认为 `sudo` 能绕过文件权限：root 可以，但 `sudo` 只对 `sudoers` 允许的命令生效。
- 把脚本设 setuid：Linux 会忽略脚本文件上的 setuid 位，只对二进制生效。
- `chmod 777` 一个目录后忘掉恢复，留下人人可写的入口。
- 目录没 `x` 位时，即使知道文件名也读不了内容。

## 关联

- 前置：[[Linux常用命令与文本三剑客]]
- 延伸：[[服务与计划任务与环境变量]]、[[Linux日志体系与审计]]
- 逆向与 Pwn 用途：[[沙箱与seccomp防护原理]]、[[静态链接与动态链接]]、[[用户态与内核态及特权级]]

## 来源

- 原创；参考 `chmod(1)`、`credentials(7)`、`path_resolution(7)` 手册页。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
