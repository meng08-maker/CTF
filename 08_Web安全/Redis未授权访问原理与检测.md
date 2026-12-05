---
title: Redis未授权访问原理与检测
aliases: [Redis未授权, Redis unauthorized, Redis未授权访问漏洞, Redis写文件]
direction: web
domains: [web]
topic: 数据与中间件
difficulty: L2
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: Redis 未设密码且对外监听时任何人可直连；利用 CONFIG 改工作目录再 SAVE 可向服务器写文件，CTF 常由此配合定时任务或公钥认证扩大成果。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/概念, 难度/L2, Redis, 未授权访问]
keywords: [Redis, 6379, protected-mode, requirepass, CONFIG SET, SAVE, 主从复制]
prerequisites: ["[[Web服务器与中间件基础]]", "[[配置错误类漏洞原理]]"]
related: ["[[MySQL数据库利用技巧]]", "[[Docker-API安全问题]]", "[[内网-痕迹清理原理与审计检测]]", "[[内网-Linux计划任务与服务提权原理]]"]
tools: [redis-cli, redis-server]
sources:
  - "原创"
  - "Redis 官方文档（https://redis.io/docs/）中 protected mode、requirepass、Redis ACL 章节"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-12-05
---

# Redis未授权访问原理与检测

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】Redis 默认以无密码方式启动，若绑定在对外地址且未开启保护模式，任何人都能直连 6379 端口执行命令。Redis 本身提供修改持久化目录和文件名的配置项，配合触发持久化即可在服务器上写出文件，这是「未授权访问」升级为「写文件」的根源。

## 新手直觉理解

Redis 像一个没有门锁的储物间，里面有个「定时把货架拍照存档」的功能，而存档的位置可以由进门的任何人指定。于是攻击者把货物摆成想要的内容，再把存档位置指到系统会自动读取的地方。

## 原理详解

### 成因

| 成因 | 说明 |
|---|---|
| 未设置 `requirepass` | 无需认证即可执行命令 |
| 绑定 `0.0.0.0` | 非本机也能连接 |
| 保护模式被关闭 | 未设密码时的默认拒绝失效 |
| 以高权限用户运行 | 写出的文件归属为高权限用户 |

【事实】Redis 3.2 起引入保护模式（protected-mode）：未配置 `bind` 且未设密码时，只接受来自回环地址的连接。很多环境为了「方便」显式关闭了它。

### 写文件的能力从哪来

1. `CONFIG SET dir` 与 `CONFIG SET dbfilename` 可指定持久化文件的位置和名字。
2. `SAVE` 或自动保存会把当前数据写入该文件。
3. 写出的文件是 RDB 格式，内容前后带有格式字节，不是纯文本。

### 常见扩大路径（仅原理）

| 路径 | 依赖前提 |
|---|---|
| 写入定时任务目录 | Redis 以高权限运行 |
| 写入 SSH 公钥文件 | 已知用户目录，且允许公钥登录 |
| 写入网站目录 | 已知绝对路径，且文件杂质不影响解析 |
| 主从复制加载模块 | 特定旧版本，见官方公告 |

【推测】最后一条在版本上差异较大，具体受影响版本以 Redis 官方安全公告与 NVD 为准。

## 方法与步骤

靶场锚定：自建 Redis 实例或 Vulhub 中 Redis 相关条目，获取方式见 [[Web-靶场索引资源]]。

1. 在本地实例上确认连接是否需要认证。
2. 查看 `dir`、`dbfilename`、`requirepass` 等配置。
3. 在本地验证写文件的最小流程，理解 RDB 文件的杂质。
4. 切换到防御视角，对照下方检测信号核查。

## 示例（可复现）

运行环境：本地 Redis 6.x 以上，`redis-cli` 客户端。

```bash
redis-cli -h 127.0.0.1 -p 6379 ping            # 返回 PONG 表示无需认证
redis-cli -h 127.0.0.1 config get dir          # 当前持久化目录
redis-cli -h 127.0.0.1 config set dir /tmp     # 改到本地临时目录
redis-cli -h 127.0.0.1 config set dbfilename demo.rdb
redis-cli -h 127.0.0.1 set k demo
redis-cli -h 127.0.0.1 save                    # 在 /tmp 生成 demo.rdb
```

示例输出，未实测：`/tmp/demo.rdb` 存在，开头为 RDB 格式标识而非 `k` 的内容。

## 检测与加固

- 检测信号：来自非预期来源到 6379 端口的连接；`INFO` 与 `MONITOR` 中出现 `CONFIG SET dir`；定时任务目录、公钥文件出现含 RDB 头的异常内容；`CLIENT LIST` 中未知来源地址。
- 加固措施：绑定 `127.0.0.1` 或内网地址；设置强密码或启用 ACL；保留保护模式；重命名或禁用 `CONFIG`、`MODULE` 等命令；以低权限独立用户运行，禁止对外暴露。
- 等保 2.0 对应控制项：身份鉴别、访问控制、入侵防范。

## 常见坑

- 【经验】写出的文件带 RDB 头部与尾部字节，纯文本场景需要容忍杂质行，不是任何路径都能生效。
- 【经验】`CONFIG GET dir` 看到的目录不一定可写，写文件前无法保证成功。
- 【经验】高版本默认配置已相对安全，题目里出现该漏洞多因人为修改配置。

## 关联

- 前置：[[Web服务器与中间件基础]]、[[配置错误类漏洞原理]]
- 延伸：[[MySQL数据库利用技巧]]、[[Docker-API安全问题]]
- 审计视角：[[Linux日志体系与审计]]、[[内网-痕迹清理原理与审计检测]]

## 来源

- 原创；参考 Redis 官方文档中 protected mode、`requirepass`、ACL 与持久化配置章节（https://redis.io/docs/）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测；受影响版本范围未核对官方公告

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
