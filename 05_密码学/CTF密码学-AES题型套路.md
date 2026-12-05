---
title: CTF密码学-AES题型套路
aliases: [AES题型, AES套路, 分组模式攻击清单, AES CTF]
direction: cryptography
domains: [cryptography]
topic: CTF密码学题型套路
difficulty: L3
type: pattern
status: draft
verification: 未验证
origin: AI生成
summary: AES 题几乎不攻 AES 本身而是攻模式与用法：ECB 看模式泄露、CBC 看翻转与填充预言、CTR 与 OFB 看密钥流复用，识别口令是模式名、IV 是否可控与是否有预言机。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/密码学, 类型/套路, 难度/L3, AES, 工作模式]
keywords: [AES, ECB, CBC, CTR, 填充预言, 比特翻转, 密钥流复用]
prerequisites: ["[[AES算法结构与轮函数]]", "[[分组密码工作模式-ECB与CBC与CTR]]"]
related: ["[[填充与Padding-Oracle攻击]]", "[[GCM与认证加密]]", "[[流密码与RC4原理]]", "[[逆向-对称算法识别特征-AES与TEA与RC4]]", "[[密码学-经典题型复盘方法]]"]
sources:
  - "NIST SP 800-38A Recommendation for Block Cipher Modes of Operation"
  - "《编写登记表》中分组模式与填充预言专题笔记"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cryptography
version: 0.1
review_due: 2027-06-03
---

# CTF密码学-AES题型套路

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

AES 题几乎从不攻击算法本身，而是攻击工作模式与用法：ECB 泄露模式、CBC 可被比特翻转与填充预言利用、CTR 与 OFB 怕密钥流复用；【事实】识别口令是模式名、IV 是否可控、是否有预言机、同一密钥下 nonce 是否重复。

## 识别信号

- 题目给出模式名（ECB、CBC、CTR、GCM 等）与 Key、IV，密文长度是 16 的整数倍。
- 存在一个可反复调用的加密或解密服务，见 [[CTF密码学-交互式题目套路]]。
- 二进制题中出现 AES 的 S 盒常量，见 [[逆向-对称算法识别特征-AES与TEA与RC4]]。

## 新手直觉理解

AES 是一台把 16 字节块变成另一 16 字节块的机器，模式决定「块与块之间怎么串联」。ECB 像每块独立盖同一个章，图案会重复；CBC 像传话游戏，改上一块密文就能精确改下一块明文；CTR 像用密钥流做一次一密，密钥流重复用就变成了可解的异或题。

## 解题流程

1. 确认模式、Key 长度、IV 来源（固定、随机、用户可控、等于 Key）。
2. 按下表定位攻击。
3. 构造最小请求验证假设（例如输入两个相同块观察密文是否重复）。
4. 写脚本恢复目标，验证明文可读。

| 信号 | 攻击 | 对应笔记 |
|---|---|---|
| ECB 且密文有重复块 | 模式泄露、逐块爆破未知后缀 | [[分组密码工作模式-ECB与CBC与CTR]] |
| CBC 且 IV 或前一块密文可改 | 比特翻转改写明文 | [[分组密码工作模式-ECB与CBC与CTR]] |
| CBC 且解密接口区分填充错误 | 填充预言 | [[填充与Padding-Oracle攻击]] |
| CTR / OFB / CFB 同密钥同 IV 两次加密 | 密钥流复用，已知明文恢复 | [[流密码与RC4原理]] |
| IV 等于 Key | 借助预言机求出 IV 即得 Key | [[分组密码工作模式-ECB与CBC与CTR]] |
| GCM 同 nonce 两次 | 认证密钥恢复（禁止攻击，只讲原理） | [[GCM与认证加密]] |

## 示例（可复现）：CBC 比特翻转的最小形态

运行环境：Python 3.10+ 与 pycryptodome。

```python
from Crypto.Cipher import AES
key, iv = bytes(range(16)), bytes(16)
pt = b"role=guest;aaaaa"[:16]           # 教学明文，恰好一块
ct = AES.new(key, AES.MODE_CBC, iv).encrypt(pt)
# 解密时 m[0] = D(c[0]) ^ iv，改 iv 的一个字节即可精确改 m[0] 的对应字节
t = pt.index(b"g")
flip = bytes(b ^ (ord("g") ^ ord("a")) if i == t else b for i, b in enumerate(iv))
print(AES.new(key, AES.MODE_CBC, flip).decrypt(ct))   # role=aest;aaaaa
```

示例输出，未实测：`b'role=aest;aaaaa'`。

## 变体与演进

- 与 RSA 组合：AES 密钥由 RSA 加密传输，先解 RSA 再解 AES，见 [[CTF密码学-RSA题型套路清单]]。
- 白盒 AES：重点在差分计算分析与差分故障分析的原理，不在成品脚本。
- 国密变体：SM4 的模式题思路完全一致，见 [[国密算法族-SM2与SM3与SM4]]。

## 例题索引

- 模式原理与选择明文攻击见 [[密码分析-已知明文与选择明文攻击]]。

## 常见坑

- 明文块没对齐就做 ECB 逐块爆破：先算前缀长度把未知字节顶到块尾。
- 翻转时改了当前块密文而不是上一块，导致当前块解密成乱码。

## 检测与加固

- 检测信号：应用日志中大量针对同一密文的解密请求与失败重试；密文或 IV 被客户端篡改后到达服务端。
- 加固措施：不用 ECB，优先 AEAD（GCM 或 ChaCha20-Poly1305）；IV 与 nonce 用密码学安全随机源，GCM 下同一密钥绝不复用 nonce；解密错误对外统一返回，完整性先验证再使用明文。
- 等保 2.0 对应控制项：数据保密性、数据完整性、密码管理。

## 关联

- 前置：[[AES算法结构与轮函数]]、[[分组密码工作模式-ECB与CBC与CTR]]
- 延伸：[[填充与Padding-Oracle攻击]]、[[GCM与认证加密]]、[[流密码与RC4原理]]、[[密码学-经典题型复盘方法]]

## 来源

- 见 frontmatter 的 sources 字段。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例代码与输出未实测；攻击对照表基于经验整理
