---
title: Docker基础与镜像构建
aliases: [Docker, Container, Dockerfile, 容器]
direction: cs-fundamentals
domains: [cs-fundamentals, toolchain]
topic: 虚拟化与容器
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Docker 用命名空间与 cgroups 隔离进程，镜像由只读层叠加而成，容器只是镜像上的一个可写层；Dockerfile 写步骤，docker build 出镜像。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/工具, 难度/L2, Docker, 容器, Dockerfile]
keywords: [docker run, docker build, dockerfile, overlay2, namespace, cgroups, 多阶段构建]
tools: [docker]
tool_version: "latest@2026-12"
prerequisites: ["[[Linux权限模型与用户组]]"]
related: ["[[Docker-CTF环境与镜像使用]]", "[[容器逃逸原理与检测]]", "[[沙箱与seccomp防护原理]]", "[[静态编译与远程环境适配]]", "[[包管理与软件编译安装]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-03-05
---

# Docker基础与镜像构建

> [!info] 本文适合谁
> 难度 L2 ｜ 类型 工具 ｜ 前置：[[Linux权限模型与用户组]] ｜ 验证版本：未验证 ｜ 适合要为每道 Pwn 题复现指定 libc 版本、或想把工具环境打包的读者。

## 一句话结论

容器是共享宿主内核、被隔离了视图的进程：命名空间（namespaces）让它看不见别的进程与网络，控制组（cgroups）限制它用的资源；镜像是由多层只读文件系统叠加的模板，容器只是镜像顶上加一个可写层。

## 是什么与解决什么问题

【事实】Docker 解决「在我机器上能跑」的问题：把程序与依赖一起打成镜像，在任何装了 Docker 的 Linux 主机上得到相同的运行环境。与虚拟机的区别是不再装一整个客户操作系统。

## 安装与环境

| 平台 | 方式 | 命令/入口 | 备注 |
|---|---|---|---|
| Linux | 包管理器 | 按官方文档添加仓库后 `sudo apt-get install docker-ce docker-ce-cli containerd.io` | 装完把自己加入 `docker` 组 |
| Windows | Docker Desktop | 图形安装包 | 后端用 WSL2 |
| macOS | Docker Desktop | 图形安装包 | 后端为轻量虚拟机 |

【事实】Windows 上的 Docker Desktop 依赖 WSL2，安装与常见问题见 [[WSL使用与常见坑点]]。

## 快速上手

运行环境：Ubuntu 22.04，Docker Engine 24。

```bash
docker run --rm -it ubuntu:22.04 bash      # 拉镜像并进入交互 shell
cat /etc/os-release | head -1
# 示例输出，未实测：
# PRETTY_NAME="Ubuntu 22.04.4 LTS"
exit                                      # --rm：退出即删除容器
```

## 核心用法速查

| 目标 | 命令 | 说明 |
|---|---|---|
| 后台运行 | `docker run -d --name web nginx` | 返回容器 ID |
| 映射端口 | `-p 127.0.0.1:8080:80` | 只绑定本机回环更安全 |
| 挂载目录 | `-v "$PWD:/data"` | 宿主目录挂进容器 |
| 挂进已运行容器 | `docker exec -it web sh` | 调试最常用 |
| 复制文件 | `docker cp web:/var/log/a.log .` | 双向 |
| 看日志 | `docker logs web` | 标准输出与标准错误 |
| 列出 | `docker ps -a`、`docker images` | `-a` 含已停止 |
| 清理 | `docker rm`、`docker rmi`、`docker system prune` | prune 清理所有无用对象 |
| 查元数据 | `docker inspect web` | IP、挂载、环境变量 |

【事实】Dockerfile 常用指令：

| 指令 | 作用 | 说明 |
|---|---|---|
| `FROM` | 基础镜像 | 第一条指令 |
| `RUN` | 构建时执行命令 | 一条 `RUN` 一层，合并命令减层 |
| `COPY` / `ADD` | 复制文件 | `ADD` 会自动解压，一般用 `COPY` |
| `WORKDIR` | 工作目录 | 之后的相对路径基准 |
| `ENV` | 环境变量 | 构建与运行时都生效 |
| `EXPOSE` | 声明端口 | 仅文档作用 |
| `CMD` / `ENTRYPOINT` | 默认命令 | `CMD` 可被命令行覆盖 |

## 典型场景

运行环境：Ubuntu 22.04。为 CTF 题目构建一个带调试工具的环境：

```dockerfile
# Dockerfile —— 目录下执行：docker build -t ctf-env .
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y --no-install-recommends \
        gdb python3-pip python3-venv \
    && rm -rf /var/lib/apt/lists/*          # 清缓存减小镜像
WORKDIR /ctf
CMD ["/bin/bash"]
```

```bash
docker build -t ctf-env .
# 示例输出，未实测：
# [+] Building 12.3s (5/5) FINISHED

docker run --rm -it -v "$PWD/chal:/ctf" ctf-env      # 带着题目进容器
```

【经验】题目指定旧 libc 时，基础镜像直接选对应旧版发行版，比在容器里手动替换库文件可靠；细节见 [[Docker-CTF环境与镜像使用]] 与 [[静态编译与远程环境适配]]。

## 常见坑

- 用 `latest` 标签且不写版本，隔几个月构建出的镜像行为不同；基础镜像应写明确标签。
- 容器里写的数据在删除容器后消失，要保留的放挂载目录。
- 容器默认以 root 运行，且 `--privileged`、挂载宿主根目录会实质上拿到宿主机权限，属于不该在共享主机上用的选项，风险分析见 [[容器逃逸原理与检测]]。
- 每个 `RUN` 生成一层，缓存清理写在另一条 `RUN` 里不会减小镜像。
- `pip install` 装在全局环境：升级时残留旧文件，宜用虚拟环境并加 `--no-cache-dir`。
- 端口写 `-p 8080:80` 时默认绑定所有网卡，本机自用应写成 `-p 127.0.0.1:8080:80`。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证 |
| 验证日期 | — |
| 已知版本差异 | 23.0 起用 BuildKit 构建，输出格式与旧版不同；Compose 由独立插件提供（`docker compose`） |
| 下次复审 | 90 天后 |

## 关联

- 延伸：[[Docker-CTF环境与镜像使用]]、[[静态编译与远程环境适配]]、[[WSL使用与常见坑点]]
- 安全边界：[[容器逃逸原理与检测]]、[[沙箱与seccomp防护原理]]、[[实验环境隔离原则]]

## 来源

- 原创；参考 Docker 官方文档「Get started」与「Dockerfile reference」。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
