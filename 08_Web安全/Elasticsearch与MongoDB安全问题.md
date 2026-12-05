---
title: Elasticsearch与MongoDB安全问题
aliases: [ES安全, Elasticsearch未授权, MongoDB未授权, NoSQL数据库安全, 9200端口, 27017端口]
direction: web
domains: [web]
topic: 数据与中间件
difficulty: L3
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: Elasticsearch 与 MongoDB 早期版本默认不开认证且监听对外地址，直连即可读写全部数据；加固核心是启用认证与 TLS、限定监听与最小权限。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/概念, 难度/L3, Elasticsearch, MongoDB]
keywords: [Elasticsearch, MongoDB, 未授权访问, 9200, 27017, x-pack security, RBAC]
cve: ["CVE-2015-1427"]
prerequisites: ["[[Web服务器与中间件基础]]", "[[配置错误类漏洞原理]]"]
related: ["[[NoSQL注入原理与利用]]", "[[Redis未授权访问原理与检测]]", "[[云-IAM身份与访问管理概念]]"]
tools: [curl, mongosh]
sources:
  - "原创"
  - "Elasticsearch 官方文档（https://www.elastic.co/guide/）Set up minimal security 章节"
  - "MongoDB 官方文档（https://www.mongodb.com/docs/manual/administration/security-checklist/）Security Checklist"
  - "NVD CVE-2015-1427（https://nvd.nist.gov/vuln/detail/CVE-2015-1427）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-12-05
---

# Elasticsearch与MongoDB安全问题

## 一句话结论

【事实】Elasticsearch 与 MongoDB 都是「默认面向内网可信环境」设计的数据库，早期版本默认不启用认证。一旦实例监听在对外地址且无认证，任何人都能直连并读写全部数据。这类问题的本质是配置错误，加固手段是认证、加密、限定监听与最小权限。

## 新手直觉理解

关系型数据库像有前台登记的档案馆，进门先出示证件；而这两个数据库早期更像开放式阅览室，设计时假定「能走到门口的人都是自己人」。当阅览室的门被开到了大街上，问题就出现了。

## 原理详解

### 两者对比

| 维度 | Elasticsearch | MongoDB |
|---|---|---|
| 类型 | 分布式搜索与分析引擎 | 文档型数据库 |
| 默认端口 | 9200（HTTP） | 27017 |
| 早期默认 | 无认证 | 无认证且监听全部地址 |
| 现版本默认 | 安装时自动启用安全 | 只监听本机，需显式开启认证 |
| 认证模块 | 内置安全功能（原 X-Pack） | 内置 RBAC 与 Keyfile |

### Elasticsearch 要点

1. 【事实】REST 接口默认走 HTTP，未启用安全功能时无需任何凭据即可增删改查索引。
2. 【事实】通过 HTTP 接口可直接删除索引，影响业务可用性。
3. 【事实】早期版本支持在查询中执行动态脚本，存在沙箱绕过问题（CVE-2015-1427，以 NVD 记录为准）。

### MongoDB 要点

1. 【事实】3.0 之前的版本默认监听全部地址且无认证。
2. 【事实】副本集与分片集群的节点间认证依赖 Keyfile 或证书，未配置时节点间通信同样无保护。
3. 【事实】应用侧的注入问题属于另一类风险，见 [[NoSQL注入原理与利用]]。

## 方法与步骤

自查流程（仅限自有环境）：

1. 确认监听地址：`ss -lntp | grep -E '9200|27017'`。
2. 在本机发起无凭据请求，若返回版本或库列表信息即说明未启用认证。
3. 核对配置：Elasticsearch 的 `xpack.security.enabled`；MongoDB 的 `security.authorization` 与 `net.bindIp`。
4. 核对防火墙与安全组，确认端口没有对非预期网段开放。

## 示例（可复现）

运行环境：本地单节点 Elasticsearch 8.x 与 MongoDB 6.x（Docker 启动）。

```bash
curl -s http://127.0.0.1:9200                       # 启用认证时应返回 401
mongosh --host 127.0.0.1 --eval 'db.adminCommand({listDatabases:1})'  # 未认证应报错
```

示例输出，未实测：启用认证的两条命令分别返回包含 `401 Unauthorized` 与 `requires authentication` 的提示。

## 检测与加固

- 检测信号：来自非预期来源到 9200/27017 的连接；匿名请求返回 200；出现大量 `DELETE /索引` 或删除库操作；日志中 `authentication_failure` 数量异常升高。
- 加固措施：启用内置认证与基于角色的访问控制（RBAC，Role-Based Access Control）；节点间与客户端连接启用 TLS；监听地址限定为内网或本机；应用账号只授予所需库与操作；定期备份并离线保存。
- 等保 2.0 对应控制项：身份鉴别、访问控制、数据保密性、安全审计。

## 进阶与边界

- 托管云数据库服务把部分加固责任转移给了云厂商，但账号权限策略仍由使用者负责，见 [[云-IAM身份与访问管理概念]]。
- 本文只讨论未授权访问类问题；由应用拼接查询引发的注入风险在 [[NoSQL注入原理与利用]] 中讨论。

## 常见坑

- 【经验】只升级版本不改配置，旧实例仍然沿用它原有的无认证设置。
- 【经验】为了排障临时关闭认证后忘记恢复，是生产环境的常见回归点。
- 【经验】Kibana 等配套界面若未与后端一致启用认证，会成为绕开入口。

## 关联

- 前置：[[Web服务器与中间件基础]]、[[配置错误类漏洞原理]]
- 延伸：[[NoSQL注入原理与利用]]、[[云-IAM身份与访问管理概念]]
- 同类问题：[[Redis未授权访问原理与检测]]

## 来源

- 原创；参考 Elasticsearch 官方文档「Set up minimal security」章节（https://www.elastic.co/guide/）、MongoDB 官方 Security Checklist（https://www.mongodb.com/docs/manual/administration/security-checklist/）、NVD CVE-2015-1427。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测；默认配置随版本变化，以官方文档为准
