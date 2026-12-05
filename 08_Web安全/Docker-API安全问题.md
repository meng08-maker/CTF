---
title: Docker-API安全问题
aliases: [Docker API, Docker Remote API, Docker未授权访问, docker.sock, 2375端口]
direction: web
domains: [web, emerging]
topic: 数据与中间件
difficulty: L3
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: Docker 守护进程的远程 API 等价于宿主机 root 权限；以 2375 端口无认证暴露、或把 docker.sock 挂进容器，都会形成未授权控制宿主机的风险。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/概念, 难度/L3, Docker, 未授权访问]
keywords: [Docker, Remote API, 2375, 2376, docker.sock, Binds, privileged, rootless]
prerequisites: ["[[Docker基础与镜像构建]]", "[[Web服务器与中间件基础]]"]
related: ["[[容器逃逸原理与检测]]", "[[K8s攻击面与安全配置]]", "[[云-IAM身份与访问管理概念]]", "[[Redis未授权访问原理与检测]]"]
tools: [docker]
sources:
  - "原创"
  - "Docker 官方文档（https://docs.docker.com/）Engine API、Protect the Docker daemon socket、Rootless mode 章节"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-12-05
---

# Docker-API安全问题

## 一句话结论

【事实】`docker` 命令行只是客户端，真正执行操作的是守护进程（daemon），两者之间走一套 REST 风格的 Engine API。能调用这套 API 就能创建容器并把宿主机任意目录挂载进去，效果等于拿到宿主机 root。默认只监听本地 Unix 套接字是安全的，风险来自人为的 TCP 暴露与套接字挂载。

## 新手直觉理解

把 daemon 想成机房里的一台总控台，命令行是你手里的遥控器。正常情况下遥控器用一根只插在本机的线连着总控台；有人为了远程方便，把总控台的接口接到了网线上，还没有设密码。谁能连上接口，谁就能让总控台为自己开一间「通向整栋楼」的房间。

## 原理详解

### 四种常见暴露途径

| 途径 | 成因 | 典型特征 |
|---|---|---|
| TCP 无认证 | 启动参数含 `tcp://0.0.0.0:2375` | 明文 HTTP，默认端口 2375 |
| TLS 校验缺失 | 配了 2376 但不校验客户端证书 | 有加密无身份认证 |
| 套接字挂入容器 | 容器挂载了 `/var/run/docker.sock` | 容器内可直连 daemon |
| 管理面板未授权 | 面板或转发服务代理了 daemon API | 继承 daemon 全部能力 |

### 风险本质

1. 【事实】API 创建容器时可以指定「绑定挂载」（Binds），把宿主机路径映射进容器文件系统。
2. 【事实】容器还可以申请特权模式（`Privileged`），获得接近宿主机的 capabilities。
3. 两者叠加后，容器内对挂载目录的读写等价于对宿主机同名目录的读写。

### 为什么算「配置错误类」问题

【事实】Docker 把 daemon 套接字的权限模型设计为「能访问套接字即等同 root」，官方文档明确提示应只允许可信用户访问。问题不在软件缺陷，而在部署时把本应受控的接口放开。

## 方法与步骤

自查流程（仅限自有环境）：

1. 查看是否存在 TCP 监听：`docker -H tcp://127.0.0.1:2375 version` 能返回版本即存在。
2. 查看监听地址：`ss -lntp | grep -E '2375|2376'`。
3. 检查服务定义：`systemctl cat docker` 看 `ExecStart` 是否含 `tcp://`。
4. 检查容器挂载：`docker inspect <容器名> --format '{{json .Mounts}}'`。
5. 核对镜像与 Compose 文件中是否出现 `docker.sock`。

## 示例（可复现）

运行环境：本地 Linux，Docker Engine 24 以上。

```bash
# 在自建容器中确认是否存在被挂入的套接字（预期：文件不存在）
docker run --rm alpine ls -l /var/run/docker.sock
```

示例输出，未实测：输出 `No such file or directory`，表示该容器未挂载套接字。

## 检测与加固

- 检测信号：主机 2375/2376 端口对外监听；daemon 日志中出现来源不明的 `containers/create` 请求且带 `Binds` 或 `Privileged`；容器挂载列表里出现 `docker.sock`；出现来历不明的特权容器。
- 加固措施：不开放 TCP 监听，必须远程时启用双向 TLS 并用防火墙限定来源；禁止把套接字挂入不受信容器，确有需要时前置只放行只读接口的代理；启用 rootless 模式运行 daemon；定期用基线工具核查 Docker 配置。
- 等保 2.0 对应控制项：身份鉴别、访问控制、入侵防范。

## 进阶与边界

- 容器内拿到挂载的套接字后如何进一步影响宿主机，属于容器逃逸范畴，见 [[容器逃逸原理与检测]]。
- Kubernetes 环境中类似的「管理接口暴露」问题见 [[K8s攻击面与安全配置]]。
- 云上临时凭据与管理接口的关系见 [[云-IAM身份与访问管理概念]]。

## 常见坑

- 【经验】「只在内网开放 2375」不等于安全，内网中任意主机同样具备调用能力。
- 【经验】只读挂载套接字仍然可以查询与监听事件，信息泄露风险依旧存在。
- 【经验】安装某些 CI/CD 或监控类容器时默认挂载套接字，容易在编排文件里被忽略。

## 关联

- 前置：[[Docker基础与镜像构建]]、[[Web服务器与中间件基础]]
- 延伸：[[容器逃逸原理与检测]]、[[K8s攻击面与安全配置]]、[[云-IAM身份与访问管理概念]]
- 同类问题：[[Redis未授权访问原理与检测]]

## 来源

- 原创；参考 Docker 官方文档 Engine API 参考、「Protect the Docker daemon socket」与 Rootless mode 章节（https://docs.docker.com/）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
