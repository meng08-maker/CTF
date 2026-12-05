---
title: CTF-网络与代理配置
aliases: [CTF Network Setup, Proxy Configuration, 代理配置, 仅主机网络, proxychains]
direction: toolchain
domains: [toolchain, cs-fundamentals]
topic: 环境搭建
difficulty: L2
type: env-setup
status: draft
verification: 未验证
origin: AI生成
summary: 靶机默认放在仅主机隔离网段，需要下载时让流量经宿主机本地代理出去；关键是分清宿主机与靶机地址、配好代理环境变量和不走代理的地址。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/工具链, 类型/环境, 难度/L2, 代理, 网络配置]
keywords: [host-only, NAT, 桥接, http_proxy, https_proxy, no_proxy, proxychains, 代理]
tools: [proxychains-ng, curl, git, pip, Docker]
prerequisites: ["[[虚拟机网络配置方法]]"]
related: ["[[CTF-虚拟机模板与基础环境]]", "[[抓包与代理工具配置]]", "[[实验环境隔离原则]]", "[[工具安装与常见报错排查]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-toolchain
version: 0.1
review_due: 2027-03-05
---

# CTF-网络与代理配置

> [!info] 本文适合谁
> 虚拟机里装不上工具、拉不到镜像、想搞清 host-only 与代理关系的选手。难度 L2 ｜ 类型 环境搭建 ｜ 全部命令未实测，示例地址均为虚构。

## 一句话结论

【经验】CTF 环境的网络原则是「靶机默认隔离、下载统一走代理」：靶机放在仅主机网段，下载工具与依赖时让流量经宿主机的本地代理（示例 `192.0.2.1:7890`）出去。

## 新手直觉理解

代理像大楼的收发室：所有对外包裹先交给收发室。环境变量是告诉每个程序收发室在哪；`no_proxy` 是「本楼内部的信不经过收发室」。

## 是什么与解决什么问题

解决三个问题：靶机不出现在局域网、下载慢或失败、抓包工具与系统代理互相干扰。

| 网络模式 | 特点 | 适用 |
|---|---|---|
| 仅主机（Host-only） | 只与宿主机通信，默认不上网 | 【经验】做题默认 |
| 网络地址转换（NAT） | 靶机可上网，宿主机访问需端口转发 | 临时更新系统 |
| 桥接 | 靶机与宿主机同网段 | 【经验】不推荐，靶机暴露在局域网 |

原理细节见 [[虚拟机网络配置方法]]。

## 安装与环境

宿主机需运行一个本地代理客户端，并开启「允许来自局域网的连接」，监听宿主机在仅主机网卡上的地址。示例环境：Ubuntu 22.04 客户机，宿主机地址 `192.0.2.1`，代理端口 `7890`（均为示例值）。

## 快速上手

```bash
# 靶机内执行；地址与端口替换为你的宿主机地址与代理端口
export http_proxy=http://192.0.2.1:7890
export https_proxy=$http_proxy
export no_proxy="127.0.0.1,localhost,192.0.2.0/24"   # 本地靶机不走代理
curl -I https://example.com
# 示例输出，未实测：HTTP/2 200
```

【经验】大小写各设一份（`HTTP_PROXY`、`HTTPS_PROXY`），部分程序只认大写。

## 核心用法速查

| 目标 | 做法 | 说明 |
|---|---|---|
| apt | `/etc/apt/apt.conf.d/proxy.conf` 写 `Acquire::http::Proxy "http://192.0.2.1:7890";` | apt 不读环境变量 |
| pip | `pip install --proxy http://192.0.2.1:7890 <包名>` | 或读环境变量 |
| git | `git config --global http.proxy http://192.0.2.1:7890` | 取消用 `--unset` |
| Docker 守护进程 | systemd drop-in 配 `Environment="HTTPS_PROXY=..."` 后重启 | 见下 |
| 不认代理的程序 | `proxychains4 <命令>` | 改 `/etc/proxychains4.conf` 末行为 `http 192.0.2.1 7890` |

Docker 的 systemd 配置文件 `/etc/systemd/system/docker.service.d/http-proxy.conf`：

```ini
[Service]
Environment="HTTP_PROXY=http://192.0.2.1:7890"
Environment="HTTPS_PROXY=http://192.0.2.1:7890"
Environment="NO_PROXY=127.0.0.1,localhost"
# 保存后：sudo systemctl daemon-reload && sudo systemctl restart docker
```

## 典型场景

- 新模板装工具：临时切 NAT 或走代理，装完切回仅主机，见 [[CTF-虚拟机模板与基础环境]]。
- 拉靶场镜像超时：按上表配 Docker 守护进程代理，见 [[靶场快速拉起方法]]。

## 常见坑

- 【经验】靶机里填 `127.0.0.1`，结果指向靶机自己；代理地址必须是宿主机地址。
- 【事实】代理客户端默认只监听 `127.0.0.1`，靶机连不上，需改为监听仅主机网卡地址或开启局域网连接。
- 【经验】忘记设 `no_proxy`，访问本地靶机的请求也被送进代理。
- 【经验】系统代理、环境变量、Burp 链式代理叠加导致请求转圈，见 [[抓包与代理工具配置]]。
- 【事实】proxychains 只对动态链接的程序生效，静态链接程序不走代理。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证（参考 Ubuntu 22.04、proxychains-ng 4.x） |
| 验证日期 | — |
| 已知版本差异 | 代理客户端界面与「允许局域网」开关名称各不相同 |
| 下次复审 | 2027-03-05（90 天） |

## 关联

- 前置：[[虚拟机网络配置方法]]
- 延伸：[[CTF-虚拟机模板与基础环境]]、[[抓包与代理工具配置]]、[[实验环境隔离原则]]

## 来源

- 原创；参考 curl、git、apt、Docker 官方文档中的代理配置章节与 proxychains-ng 项目 README。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
