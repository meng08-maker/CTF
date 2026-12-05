---
title: MySQL数据库利用技巧
aliases: [MySQL利用, MySQL文件读写, MySQL提权, load_file, into outfile, UDF]
direction: web
domains: [web]
topic: 数据与中间件
difficulty: L3
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: SQL 注入落到 MySQL 后能走多远由库内权限、FILE 权限和 secure_file_priv 决定；常规路线是查库表取数据、load_file 读文件，写文件与 UDF 需额外前提。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/技术, 难度/L3, MySQL, 文件读写]
keywords: [load_file, into outfile, secure_file_priv, information_schema, 堆叠查询, UDF]
prerequisites: ["[[SQL注入原理与分类]]", "[[SQL注入利用与绕过技巧]]"]
related: ["[[sqlmap使用指南]]", "[[Redis未授权访问原理与检测]]", "[[Webshell管理工具原理与检测]]"]
tools: [mysql, sqlmap]
sources:
  - "原创"
  - "MySQL 参考手册（https://dev.mysql.com/doc/refman/）Server Option / Variable Reference 中 secure_file_priv、load_file、INTO OUTFILE 条目"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-06-03
---

# MySQL数据库利用技巧

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】SQL 注入点落到 MySQL 后，利用深度由三个条件决定：当前数据库用户的库内权限、`FILE` 权限、`secure_file_priv` 指向的目录。CTF 的常规路线是「`information_schema` 查库表 → 读 flag 表 → `load_file` 读文件 → 满足前提时才考虑写文件」，UDF（User Defined Function，用户自定义函数）提权在题目中较少作为主路线。

## 新手直觉理解

把数据库想成一栋楼：`information_schema` 是楼层平面图，告诉你有哪些库、表、列；`load_file` 是从窗口伸手拿楼外的文件，需要 `FILE` 这把钥匙；`INTO OUTFILE` 是往外递东西，且只能递到物业划定的区域。

## 原理详解

### 权限决定上限

| 条件 | 能做什么 | 对应手段 |
|---|---|---|
| 仅有库内读权限 | 查库、表、列、数据 | 查 `information_schema` |
| `FILE` 权限 | 读服务器可读文件 | `load_file()` |
| `FILE` 权限 + 目录可写 | 向允许目录写文件 | `INTO OUTFILE` |
| Windows + 插件目录可写 | 注册执行命令的函数 | UDF（仅原理） |

【事实】`secure_file_priv` 为 `NULL` 时文件读写整体禁用；为某一路径时只能在该路径下读写。`load_file()` 还要求文件对 `mysqld` 进程可读。

### 注入中的落点

1. 有回显用 `UNION SELECT`；无回显用报错、布尔盲注、时间盲注或外带。
2. 支持堆叠查询（Stacked Query，一次执行多条语句）时才能执行 `SET`、`CREATE` 等非查询语句。

### UDF 提权原理

【事实】MySQL 支持用 `CREATE FUNCTION ... SONAME` 加载动态库中的函数。能写系统库 `mysql` 的 `func` 表且插件目录可写时，可注册执行系统命令的函数。【经验】现代版本默认插件目录不可写，CTF 中较少见。

## 方法与步骤

靶场锚定：本地 MySQL 靶场（可配合 SQLi-labs），获取方式见 [[Web-靶场索引资源]]。

1. 判定注入类型与是否支持堆叠查询。
2. 查 `information_schema` 定位目标库表并读取。
3. 先查 `@@secure_file_priv`，允许时再读文件；前提不满足就换漏洞点。

## 示例（可复现）

运行环境：本地 MySQL 8.0 靶场，自建库 `ctf`，语句在 `mysql` 客户端执行，对应注入时拼接出的查询。

```sql
SELECT @@secure_file_priv;                                   -- NULL 表示禁用文件读写
SELECT table_name FROM information_schema.tables WHERE table_schema='ctf';
SELECT load_file('/etc/hostname');                           -- 读文件，需 FILE 权限
SELECT 'demo' INTO OUTFILE '/var/lib/mysql-files/demo.txt';  -- 仅能写到允许目录
```

示例输出，未实测：第三条返回 `ctf` 库的表名。

## 检测与加固

- 检测信号：日志中出现 `information_schema`、`load_file`、`INTO OUTFILE`、`@@datadir` 等关键字；同一会话大量结构相似的 `UNION` 查询。
- 加固措施：应用账号只授予业务库的增删改查；`secure_file_priv` 设为 `NULL` 或限定目录；应用层关闭堆叠查询能力；全部查询参数化。
- 等保 2.0 对应控制项：访问控制、入侵防范、安全审计。

## 常见坑

- 【经验】`load_file()` 返回 `NULL` 的常见原因：无 `FILE` 权限、`secure_file_priv` 限制、目标文件对运行用户不可读。`secure_file_priv` 为 `NULL` 时直接换路线。

## 关联

- 前置：[[SQL注入原理与分类]]、[[SQL注入利用与绕过技巧]]
- 延伸：[[sqlmap使用指南]]、[[Redis未授权访问原理与检测]]、[[Webshell管理工具原理与检测]]

## 来源

- 原创；参考 MySQL 官方参考手册中 `secure_file_priv`、`load_file()`、`INTO OUTFILE` 条目（https://dev.mysql.com/doc/refman/）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例 SQL 与输出均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
