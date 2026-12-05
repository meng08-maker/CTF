---
title: Docker-CTF环境与镜像使用
aliases: [Docker for CTF, docker, Docker镜像, Docker容器, 容器环境]
direction: toolchain
domains: [toolchain, web, cs-fundamentals]
topic: 环境搭建
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: 用 Docker 跑 CTF 题目与靶场只需掌握拉镜像、起容器（带端口映射）、进容器、compose 编排和用完销毁；漏洞镜像只绑定本机回环地址。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/工具链, 类型/工具, 难度/L2, Docker, 靶场环境]
keywords: [docker, docker compose, docker run, docker exec, Vulhub, 镜像, 容器, 数据卷]
tools: [Docker Engine, Docker Desktop, docker compose]
tool_version: "latest@2026-12"
prerequisites: ["[[Docker基础与镜像构建]]"]
related: ["[[靶场快速拉起方法]]", "[[CTF-虚拟机模板与基础环境]]", "[[工具安装与常见报错排查]]", "[[工具版本与兼容性说明]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-toolchain
version: 0.1
review_due: 2027-03-05
---

# Docker-CTF环境与镜像使用

> [!info] 本文适合谁
> 想用容器跑题目附件、靶场或旧版 libc 调试环境的选手。难度 L2 ｜ 类型 工具 ｜ 全部命令未实测。

## 一句话结论

【经验】CTF 里 Docker 的核心只有五件事：拉镜像、起容器（带端口映射）、进容器、用 compose 一键起靶场、用完销毁。带漏洞的靶场镜像只绑定 `127.0.0.1`。

## 新手直觉理解

镜像像「安装盘」，只读；容器像「装好的系统」，在镜像上加一层可写层。删掉容器，可写层一起消失，安装盘不变。

## 是什么与解决什么问题

Docker（容器引擎）解决的是环境复现：把系统和依赖打包成镜像，任何机器上一条命令得到同样环境。CTF 中的用途：

- 跑靶场：Vulhub 等项目用 compose 文件描述多台靶机。
- 跑旧环境：在 Ubuntu 20.04 容器里调试依赖旧库的题目。
- 隔离题目附件：不可信附件只在容器内运行。

不适用的情况：【经验】Windows PE 调试、需要图形界面或内核交互的环境，用虚拟机更合适，见 [[CTF-虚拟机模板与基础环境]]。

## 安装与环境

| 平台 | 方式 | 命令 | 备注 |
|---|---|---|---|
| Windows | Docker Desktop | 官网安装包 | 【事实】依赖 WSL2，见 [[WSL使用与常见坑点]] |
| Ubuntu | apt | `sudo apt install -y docker.io docker-compose-v2` | 【经验】也可用官方 apt 源 |
| 验证 | — | `docker version` | 输出客户端与服务端版本 |

```bash
# Linux：让当前用户免 sudo 使用 docker，重新登录后生效
sudo usermod -aG docker $USER
# 示例输出，未实测：无输出；docker version 显示 Server 段即正常
```

【事实】docker 组权限等价于本机 root 权限，只在个人实验机上这样配置。

## 快速上手

```bash
# 起一个 Web 容器，只把端口绑到本机回环地址
docker run --rm -d -p 127.0.0.1:8080:80 --name web-test nginx:alpine
docker ps                                   # 查看运行中的容器
curl -I http://127.0.0.1:8080               # 示例输出，未实测：HTTP/1.1 200 OK
docker exec -it web-test sh                 # 进入容器
docker stop web-test                        # 停止，--rm 会自动删除
```

## 核心用法速查

| 目标 | 命令 | 说明 |
|---|---|---|
| 拉镜像 | `docker pull ubuntu:20.04` | 标签不写则取 latest |
| 列镜像 | `docker images` | — |
| 列容器 | `docker ps -a` | 含已停止 |
| 起容器并进入 | `docker run -it --rm -v "$PWD":/work -w /work ubuntu:20.04 bash` | 把当前目录挂进容器 |
| 查日志 | `docker logs <容器>` | 起不来先看它 |
| 复制文件 | `docker cp chal.bin <容器>:/work/` | 双向可用 |
| 删容器 / 镜像 | `docker rm <容器>` / `docker rmi <镜像>` | — |
| 清理 | `docker system prune` | 删除停止容器与悬空镜像 |
| 编排起停 | `docker compose up -d` / `docker compose down` | 在含 compose 文件的目录执行 |
| 离线搬运 | `docker save -o a.tar <镜像>` / `docker load -i a.tar` | 无外网环境用 |

## 典型场景

- 跑靶场：见 [[靶场快速拉起方法]]。
- 旧 libc 调试：在对应版本的 Ubuntu 容器里装 gdb，或按 [[patchelf与glibc-all-in-one环境]] 处理。
- 远程调试：容器内跑题目，宿主机 gdb 连接，见 [[pwn-环境配置与远程调试]]。

## 常见坑

- 【事实】容器里的 `127.0.0.1` 指容器自己；访问宿主机用 `host.docker.internal`（Docker Desktop 自带，Linux 需加 `--add-host=host.docker.internal:host-gateway`）。
- 【经验】删容器后可写层数据全丢，需要保留的数据用 `-v` 挂卷。
- 【经验】`docker compose`（v2 插件）与旧命令 `docker-compose`（v1）参数略有差异，【事实】v1 已停止维护。
- 【事实】Docker 守护进程不读 shell 的代理变量，拉镜像超时见 [[CTF-网络与代理配置]]。
- 【经验】端口被占用时改 compose 文件里的映射，不要直接杀掉占用进程。
- 【经验】来路不明的第三方镜像不要跑，优先官方镜像或知名开源项目的构建文件。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | latest@2026-12，未实测 |
| 验证日期 | — |
| 已知版本差异 | Ubuntu 仓库的 docker-compose 包名随版本变化，以 `apt search docker-compose` 为准 |
| 下次复审 | 2027-03-05（90 天） |

## 关联

- 前置：[[Docker基础与镜像构建]]
- 延伸：[[靶场快速拉起方法]]、[[CTF-虚拟机模板与基础环境]]、[[工具安装与常见报错排查]]

## 来源

- 原创；参考 Docker 官方文档（Get started、Compose 章节）与 Vulhub 项目 README。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
