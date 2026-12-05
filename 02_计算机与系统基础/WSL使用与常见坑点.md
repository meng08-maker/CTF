---
title: WSL使用与常见坑点
aliases: [WSL, Windows Subsystem for Linux, WSL2, 适用于 Linux 的 Windows 子系统]
direction: cs-fundamentals
domains: [cs-fundamentals, toolchain]
topic: 虚拟化与容器
difficulty: L2
type: env-setup
status: draft
verification: 未验证
origin: AI生成
summary: WSL 让 Windows 直接运行 Linux 环境，WSL2 是轻量虚拟机里的真内核；主要坑点是 /mnt/c 性能与权限、网络地址独立、时钟漂移。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/环境, 难度/L2, WSL, 环境搭建]
keywords: [wsl --install, WSL2, ext4.vhdx, wsl --export, /mnt/c, .wslconfig]
tools: [wsl]
tool_version: "latest@2026-12"
prerequisites: ["[[Linux常用命令与文本三剑客]]"]
related: ["[[Linux常用命令与文本三剑客]]", "[[Docker基础与镜像构建]]", "[[包管理与软件编译安装]]", "[[gdb调试入门与core-dump分析]]", "[[虚拟机原理与快照管理]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-03-05
---

# WSL使用与常见坑点

> [!info] 本文适合谁
> 难度 L2 ｜ 类型 环境 ｜ 前置：[[Linux常用命令与文本三剑客]] ｜ 验证版本：未验证 ｜ 适合以 Windows 为主机、想要一个顺手 Linux 命令行又不想装完整虚拟机的读者。

## 一句话结论

WSL（Windows Subsystem for Linux，适用于 Linux 的 Windows 子系统）让你在 Windows 上运行 Linux 用户环境；WSL2 在轻量虚拟机里跑真实 Linux 内核，系统调用兼容性好，但 `/mnt/c` 下的文件访问慢、权限受限，且它有独立的网络地址。需要强隔离的实验仍应使用完整虚拟机。

## 是什么与解决什么问题

| 项目 | WSL1 | WSL2 |
|---|---|---|
| 实现 | 系统调用翻译层 | 轻量虚拟机内的 Linux 内核 |
| 文件 | 直接访问 Windows 盘 | Linux 文件存在虚拟磁盘 `ext4.vhdx` |
| 兼容性 | 部分系统调用不支持 | 接近原生 Linux |
| 启动速度 | 快 | 稍慢（首次需启动虚拟机） |

## 安装与环境

运行环境：Windows 10 2004 及以上或 Windows 11，管理员权限的 PowerShell 或终端。

```powershell
wsl --install                      # 默认安装 Ubuntu 与 WSL2
wsl --install -d Ubuntu-22.04      # 指定发行版
wsl -l -v                          # 查看已装发行版与版本号
wsl --set-version Ubuntu-22.04 2   # 转换为 WSL2
wsl --update                       # 更新 WSL 内核
```

## 快速上手

```bash
# 进入 WSL 后
sudo apt update && sudo apt install -y gdb build-essential
uname -r
# 示例输出，未实测：
# 5.15.167.4-microsoft-standard-WSL2
```

## 核心用法速查

| 目标 | 命令 | 说明 |
|---|---|---|
| 关闭全部发行版 | `wsl --shutdown` | 改配置后必须执行 |
| 备份 | `wsl --export Ubuntu-22.04 ubuntu.tar` | 导出为 tar 归档 |
| 恢复 | `wsl --import Name D:\WSL\Name ubuntu.tar` | 可指定存放位置 |
| 启用 systemd | `/etc/wsl.conf` 中写 `[boot]` `systemd=true` | 需 WSL 0.67.6 及以上 |
| 资源上限 | 用户目录下 `.wslconfig` 的 `[wsl2]` 节 | `memory=4GB`、`processors=2` |
| 从 Windows 访问 | `\\wsl$\Ubuntu-22.04\home\user` | 反向为 `/mnt/c` |
| 在 Windows 终端调用 | `wsl gcc -v` | 不进入 shell 直接执行 |

```ini
; .wslconfig（放在 C:\Users\<用户名>\ 下，示例输出未实测）
[wsl2]
memory=4GB
processors=2
```

## 典型场景

【经验】WSL 作为逆向与 Pwn 的日常环境是够用的：`gcc`、`gdb`、Python 及 [[pwntools使用指南]] 所述的库都能正常工作，调试流程见 [[gdb调试入门与core-dump分析]]。但遇到依赖底层特性的程序（如需要特定设备、原始套接字或内核模块）时，应换到完整虚拟机，比较见 [[虚拟机原理与快照管理]]。

## 常见坑

- `/mnt/c` 下文件在 WSL 里显示权限全是 `777`，`chmod` 不生效，git 也把所有文件报成已修改；项目应放在 Linux 自己的文件系统（`~`）里。
- 在 `/mnt/c` 里编译或读取大量小文件明显慢，同上，把工作目录放到 `~`。
- 【事实】WSL2 的 Linux 有独立的网络地址，默认网络模式为 NAT；从局域网其他设备访问不到 WSL 里监听的端口，可用「镜像网络模式」（`.wslconfig` 中 `networkingMode=mirrored`，Windows 11 22H2 及以上）或手动端口转发。
- 【经验】笔记本睡眠唤醒后 WSL2 时钟漂移，HTTPS 报证书时间错误；在 WSL 里执行 `sudo hwclock -s` 或 `wsl --shutdown` 重启可恢复。
- Windows 的 CRLF 换行让 shell 脚本报「bad interpreter」；`git config --global core.autocrlf input` 或用 `dos2unix`。
- 在 WSL1 上跑 Docker 会失败；Docker 需要 WSL2，见 [[Docker基础与镜像构建]]。
- 虚拟磁盘 `ext4.vhdx` 只增不减，删文件后需手动压缩才能回收空间。
- 跑 32 位程序前要装 `libc6-i386`（或编译时安装 `gcc-multilib`）。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证 |
| 验证日期 | — |
| 已知版本差异 | systemd 支持需 WSL 0.67.6+；镜像网络模式需 Windows 11 22H2+；其余功能门槛以 `wsl --version` 与官方文档为准 |
| 下次复审 | 90 天后 |

## 关联

- 前置：[[Linux常用命令与文本三剑客]]
- 延伸：[[Docker基础与镜像构建]]、[[gdb调试入门与core-dump分析]]、[[包管理与软件编译安装]]
- 对比：[[虚拟机原理与快照管理]]、[[实验环境隔离原则]]、[[Windows注册表与系统工具]]

## 来源

- 原创；参考微软 Learn「Windows Subsystem for Linux 文档」中的安装指南、比较 WSL1 与 WSL2、高级设置配置页。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测；版本门槛未逐一核对
