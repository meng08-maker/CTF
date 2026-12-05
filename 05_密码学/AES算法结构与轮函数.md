---
title: AES算法结构与轮函数
aliases: [AES, Rijndael, 高级加密标准, Advanced Encryption Standard, S盒, MixColumns]
direction: cryptography
domains: [cryptography, reverse-engineering]
topic: 对称密码
difficulty: L3
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: AES 是 128 位分组的 SPN 型分组密码，密钥 128/192/256 位对应 10/12/14 轮，每轮做 SubBytes、ShiftRows、MixColumns、AddRoundKey；至今无实用攻击。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/密码学, 类型/概念, 难度/L3, AES, Rijndael, SPN, S盒]
keywords: [AES, Rijndael, SubBytes, ShiftRows, MixColumns, AddRoundKey, S盒, 密钥扩展, Rcon]
tools: [pycryptodome]
prerequisites: ["[[密码学-有限域基础]]"]
related: ["[[DES与3DES算法原理]]", "[[分组密码工作模式-ECB与CBC与CTR]]", "[[差分分析与线性分析概览]]", "[[逆向-对称算法识别特征-AES与TEA与RC4]]", "[[pycryptodome库使用指南]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cryptography
version: 0.1
review_due: 2027-12-05
---

# AES算法结构与轮函数

## 一句话结论

【事实】AES（Advanced Encryption Standard，FIPS-197，2001）是 Rijndael 算法的标准化版本：128 位分组，密钥 128/192/256 位对应 10/12/14 轮，采用代换—置换网络（Substitution-Permutation Network, SPN）而非 Feistel；每轮依次执行字节代换 SubBytes、行移位 ShiftRows、列混合 MixColumns、轮密钥加 AddRoundKey，末轮省去 MixColumns。【事实】截至目前没有针对完整 AES 的实用攻击，安全性上限由密钥长度决定。

## 新手直觉理解

把 16 字节状态排成 4×4 的方阵，每轮做四件事：每个字节查表替换（混淆）、每行循环左移不同格（扩散到行）、每列做一次 $GF(2^8)$ 矩阵乘（扩散到列）、再与轮密钥异或（引入密钥）。四个步骤反复 10 次，一位明文比特的变化会雪崩到整个状态。S 盒是唯一的非线性部件，其余全是线性的，这是识别与逆向的关键。

## 原理详解

### 状态与参数

状态矩阵 $S$ 为 4×4 字节，按列填充。密钥长度 $N_k$ ∈ {4, 6, 8}（32 位字），轮数 $N_r = N_k + 6$。

| 变体 | 密钥位 | 轮数 | 安全强度 |
|---|---|---|---|
| AES-128 | 128 | 10 | 128 位 |
| AES-192 | 192 | 12 | 192 位 |
| AES-256 | 256 | 14 | 256 位 |

### 四个轮步骤

- SubBytes：【事实】每个字节先在 $GF(2^8)$（模 $x^8+x^4+x^3+x+1$）求乘法逆，再做仿射变换 $b_i' = b_i \oplus b_{(i+4) \bmod 8} \oplus b_{(i+5)} \oplus b_{(i+6)} \oplus b_{(i+7)} \oplus c_i$；$S(0x00) = 0x63$，$S(0x53) = 0xED$。
- ShiftRows：第 r 行循环左移 r 字节（第 0 行不移）。
- MixColumns：【事实】每列视为 $GF(2^8)$ 上 4 次多项式，乘固定多项式 $\{03\}x^3 + \{01\}x^2 + \{01\}x + \{02\}$，等价于左乘 circulant 矩阵 $\begin{pmatrix}2&3&1&1\\1&2&3&1\\1&1&2&3\\3&1&1&2\end{pmatrix}$。
- AddRoundKey：状态与 4×4 轮密钥逐字节异或。

### 密钥扩展

【事实】初始 $N_k$ 个 32 位字即密钥；之后 $w_i = w_{i-N_k} \oplus f(w_{i-1})$，其中每 $N_k$ 步做一次 RotWord + SubWord + 异或 Rcon，Rcon 为 $\{01, 02, 04, 08, 10, 20, 40, 80, 1B, 36\}$。

### 安全性

- 【事实】最佳单密钥攻击是 Biclique 攻击（2011），复杂度约 $2^{126.1}$，相对穷举仅快约 4 倍，无实用意义。
- 【事实】Biryukov、Khovratovich 与 Keller（2009）给出相关密钥攻击可破解完整 AES-192（$2^{186}$）与 AES-256（$2^{99.5}$），但需要攻击者控制密钥间关系，实际环境难以满足。
- 【经验】现实中的 AES 事故几乎全部来自侧信道、密钥管理或工作模式误用（ECB、nonce 复用），而非算法本身。

## 示例（可复现）

运行环境：Python 3.10+，pycryptodome。

```python
from Crypto.Cipher import AES

pt = bytes.fromhex("00112233445566778899aabbccddeeff")       # FIPS-197 附录 C.1 测试向量
for key_hex, expect in [
    ("000102030405060708090a0b0c0d0e0f", "69c4e0d86a7b0430d8cdb78070b4c55a"),
    ("000102030405060708090a0b0c0d0e0f1011121314151617", "dda97ca4864cdfe06eaf70a0ec0d7191"),
    ("000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f", "8ea2b7ca516745bfeafc49904b496089"),
]:
    key = bytes.fromhex(key_hex)
    ct = AES.new(key, AES.MODE_ECB).encrypt(pt)
    print(ct.hex() == expect)                                   # True
```

示例输出，未实测：三行均为 `True`。

## 常见坑

- 【经验】ECB 模式下相同明文块产生相同密文块，加密图片会出现「企鹅轮廓」；问题在模式而非 AES。
- 【经验】逆向时常见 T 表实现（4 张 256 项的 32 位表 `Te0..Te3`），S 盒被拆进表里，直接搜 `0x63` 可能搜不到，要搜 `0xC66363A5`（Te0 首项）。
- 【经验】题面「改了 S 盒 / 改了轮数 / 改了 MixColumns 矩阵」时，标准 AES 库不可用，需要按修改后的参数手写轮函数。

## 关联

- 前置：[[密码学-有限域基础]]（$GF(2^8)$ 运算）
- 延伸：[[DES与3DES算法原理]]（Feistel 对照）、[[分组密码工作模式-ECB与CBC与CTR]]、[[差分分析与线性分析概览]]（SPN 的分析方法）
- 交叉：[[逆向-对称算法识别特征-AES与TEA与RC4]]（从常数识别 AES）
- 工具：[[pycryptodome库使用指南]]

## 来源

- 原创；参考 FIPS-197《Advanced Encryption Standard》；Daemen & Rijmen《The Design of Rijndael》(2002)；Bogdanov et al.《Biclique Cryptanalysis of the Full AES》(ASIACRYPT 2011)。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例代码与输出均未实测
