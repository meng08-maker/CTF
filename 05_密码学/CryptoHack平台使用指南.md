---
title: CryptoHack平台使用指南
aliases: [CryptoHack, cryptohack, 密码学练习平台]
direction: cryptography
domains: [cryptography]
topic: 工具与库
difficulty: L2
type: lab
status: draft
verification: 未验证
origin: AI生成
summary: CryptoHack 是免费的在线密码学闯关平台，题目按入门、经典、数学、分组密码、RSA、椭圆曲线等分区递进，通过本地 Python 脚本连接题目服务并提交 crypto 大括号格式的 flag。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/密码学, 类型/靶场, 难度/L2, CryptoHack, 靶场]
keywords: [CryptoHack, crypto, 在线靶场, 密码学练习]
prerequisites: ["[[Python脚本能力基础]]"]
uses: ["[[pycryptodome库使用指南]]", "[[Python脚本能力基础]]"]
related: ["[[密码学-CryptoHack通关记录]]", "[[密码学-学习路线]]", "[[CTF密码学-RSA题型套路清单]]", "[[CTF密码学-椭圆曲线题型套路]]", "[[pwntools使用指南]]"]
sources:
  - "CryptoHack 官方站点 cryptohack.org 的题目页面与平台说明"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cryptography
version: 0.1
review_due: 2027-12-05
---

# CryptoHack平台使用指南

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

CryptoHack 是免费的在线密码学闯关平台；【事实】题目按入门、经典密码、数学、分组密码、Diffie-Hellman、椭圆曲线、RSA、哈希、对称密码、Web 密码学等分区递进，作答方式是在本地用 Python 脚本连接题目服务、算出结果并提交 `crypto{...}` 格式的 flag。

## 适合谁

- 刚学完编码与基础数论、想通过动手把 RSA 与 AES 用熟的新手。
- 想系统补齐椭圆曲线、格与交互题的中级选手。
- 需要一个可量化进度来安排训练计划的人，见 [[密码学-学习路线]]。

## 内容概览

| 分区 | 主要内容 | 对应知识笔记 |
|---|---|---|
| Introduction | ASCII、编码、XOR、位运算 | [[Base家族编码全解]] |
| Modern Crypto | 对称与认证加密的基本概念 | [[GCM与认证加密]] |
| Classical Crypto | 凯撒、维吉尼亚、仿射等 | [[古典密码-代换密码与频率分析]] |
| Mathematics | 模运算、中国剩余定理、有限域 | [[密码学-同余与模运算]] |
| Block Ciphers | AES 模式与误用 | [[CTF密码学-AES题型套路]] |
| Diffie-Hellman | 离散对数与密钥交换 | [[Diffie-Hellman与离散对数问题]] |
| Elliptic Curves | 曲线运算与攻击 | [[CTF密码学-椭圆曲线题型套路]] |
| RSA | 从基础到进阶攻击 | [[CTF密码学-RSA题型套路清单]] |
| Hashing | 哈希性质与长度扩展 | [[哈希长度扩展攻击]] |
| Symmetric | 流密码与分组密码进阶 | [[流密码与RC4原理]] |

【经验】分区名称与题目数量会随平台更新调整，以站点实际目录为准。

## 使用方式

1. 注册后进入任一题目页，阅读描述与附件。
2. 交互题点击启动按钮获得连接地址与端口，以及一段 Python 起手模板。
3. 推荐在本地虚拟环境安装依赖：

```bash
python -m venv venv && source venv/bin/activate   # Windows 用 venv\Scripts\activate
pip install pycryptodome gmpy2 pwntools
```

4. 按题目要求写脚本，连接后把计算结果发给服务，拿回 flag，在网页提交。
5. 在 [[密码学-CryptoHack通关记录]] 登记每题的要点与卡点，形成个人进度表。

## 注意事项

- 只连接题目页给出的题目服务，不要对平台其他端口做扫描或探测。
- 不公开传播 flag 与可直接拿分的完整脚本，分享时讲思路。
- 看不懂的题先回到对应分区的前置题，不要直接套别人的题解代码。
- 依赖装进虚拟环境，避免与系统 Python 冲突，见 [[pycryptodome库使用指南]]。
- 交互题的收发节奏用 [[pwntools使用指南]] 的 `recvuntil`、`sendline` 控制。

## 检测与加固

- 检测信号：平台侧的异常连接频率与对非题目端口的探测是其风控重点；本地侧则表现为脚本运行时间异常、虚拟环境之外被误装了未知包。
- 加固措施：
  1. 训练用环境独立虚拟环境与独立账号，不复用主力口令。
  2. 只运行自己读懂的脚本，第三方题解代码先审后跑。
  3. 训练时间做记录与限额，防止无目标刷题。
- 等保 2.0 对应控制项：身份鉴别、访问控制。

## 关联

- 延伸：[[密码学-CryptoHack通关记录]]、[[密码学-学习路线]]、[[安全学习资源体系总览]]
- 题型：[[CTF密码学-RSA题型套路清单]]、[[CTF密码学-椭圆曲线题型套路]]、[[CTF密码学-交互式题目套路]]
- 工具：[[pycryptodome库使用指南]]、[[gmpy2高精度计算库]]、[[pwntools使用指南]]

## 来源

- CryptoHack 官方站点的题目页面与平台说明

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：分区目录、安装命令与交互流程均未实测
