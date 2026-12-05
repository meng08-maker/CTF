---
title: CRC校验与LCG攻击
aliases: [CRC32, LCG, Linear Congruential Generator, 线性同余生成器, CRC 绕过, CRC 线性性质, 线性同余攻击]
direction: cryptography
domains: [cryptography, misc, reverse-engineering]
topic: 密码分析技术
difficulty: L3
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: CRC 是 GF(2) 上的线性校验、毫无抗篡改能力；LCG 是模 m 上的线性递推，连续 3 个输出即可解出 a 与 c，截断输出用格或 z3。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/密码学, 类型/技术, 难度/L3, CRC, LCG]
keywords: [CRC32, 0xEDB88320, 0xCBF43926, LCG, 线性同余, 1664525, 1013904223, 截断 LCG, z3, lattice, 参数恢复]
prerequisites: ["[[密码学-同余与模运算]]", "[[密码学-模逆元与扩展欧几里得]]"]
related: ["[[MT19937伪随机数预测]]", "[[伪随机数攻击方法]]", "[[图片宽高修改与CRC修复]]", "[[CRC32爆破方法]]", "[[逆向-常量与魔数检索-CRC表与S盒]]", "[[CTF密码学-LCG与MT题型套路]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cryptography
version: 0.1
review_due: 2027-06-03
---

# CRC校验与LCG攻击

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

> [!info] 本文适合谁
> 难度 L3 ｜ 前置：[[密码学-同余与模运算]] ｜ 预计阅读：10 分钟。

## 一句话结论

CRC（Cyclic Redundancy Check，循环冗余校验）只是 GF(2) 上的线性映射，只能防随机误码、不能防人为篡改；LCG（Linear Congruential Generator，线性同余生成器）是模 m 上的线性递推 `x_{n+1} = a·x_n + c (mod m)`，已知连续输出时 `a = (x2 − x1)·(x1 − x0)^{-1} mod m`、`c = x1 − a·x0` 三步还原，于是后续输出全部可预测。两者的共同弱点都是「线性」。

## 新手直觉理解

CRC 像「给包裹称重」：运输颠簸（随机误码）会改变重量，但故意调包的人只要把重量配平就照样通过。LCG 像「每次都在上一次数的基础上乘一个数再加一个数」——只要知道连续三次的结果，就能反推出「乘的数」和「加的数」，之后比程序自己还先知道下一个数。

## 原理详解

### CRC 的定义与性质

【事实】CRC-32（IEEE 802.3）：生成多项式 `0x04C11DB7`，反射形式 `0xEDB88320`，初值 `0xFFFFFFFF`，结果异或 `0xFFFFFFFF`，标准校验值 `CRC32("123456789") = 0xCBF43926`（本地核对）。

【事实】去掉初值与最终异或后，CRC 是 GF(2) 上的线性映射：`CRC(A ⊕ B) = CRC(A) ⊕ CRC(B) ⊕ CRC(0)`，且 `CRC(A ‖ B)` 可以由 `CRC(A)` 与 `B` 的内容直接递推。因此：

1. 篡改数据后只需在末尾追加 4 个字节即可把 CRC 调回任意目标值，原理是解一个 32 元的 GF(2) 线性方程组。
2. CRC32 只有 32 位，对短内容（如 4–6 字节口令）直接穷举比解方程更快，这就是 [[CRC32爆破方法]]。

### LCG 的参数恢复

【事实】设 `m` 已知，连续输出 `x0, x1, x2`：

- `x1 − x0 = a(x0 − x_{-1})` 无法直接用，但 `x2 − x1 = a(x1 − x0) (mod m)`，所以 `a = (x2 − x1) · (x1 − x0)^{-1} mod m`（要求 `x1 − x0` 与 m 互素）。
- `c = (x1 − a·x0) mod m`。
- 之后 `x_{n+1} = a·x_n + c mod m` 可任意预测；给定某个输出还能反推种子 `x0`。

【事实】若 `m` 未知，用更多输出：`t_i = x_{i+1} − x_i`，则 `t_{i+1} = a·t_i (mod m)`，于是 `m` 整除 `t_{i+2}·t_i − t_{i+1}²`，取若干个这样的值的 gcd 得到 `m`（可能是其倍数）。

### 截断 LCG

【事实】CTF 常只给每个输出的低 k 位或高 k 位：`y_i = x_i mod 2^k`。写 `x_i = y_i + 2^k·z_i` 代入递推，得到关于未知高位 `z_i` 的线性同余方程，可用格基约化（LLL）或 z3 约束求解，详见 [[密码学-线性代数与格基础]] 与 [[CTF密码学-LCG与MT题型套路]]。

## 方法与步骤

```python
m, a, c = 2**32, 1664525, 1013904223          # Numerical Recipes 常见参数，教学用
s = 1
xs = []
for _ in range(3):                             # 生成 3 个连续输出
    s = (a * s + c) % m
    xs.append(s)
print(xs)                                      # [1015568748, 1586005467, 2165703038]（本地核对）

x0, x1, x2 = xs
a_rec = (x2 - x1) * pow(x1 - x0, -1, m) % m    # 模逆用扩展欧几里得
c_rec = (x1 - a_rec * x0) % m
print(a_rec, c_rec)                            # 1664525 1013904223（本地核对）
print((a_rec * x2 + c_rec) % m == (a * x2 + c) % m)   # True：下一个输出可预测
```

CRC32 代码：

```python
import zlib
print(hex(zlib.crc32(b"123456789")))            # 0xcbf43926（本地核对）
```

## 检测与加固

- 检测信号：代码中出现 `srand(time(0))`、`rand() % N`、常量 `1103515245`/`12345`（glibc）、`1664525`/`1013904223`、`0x5DEECE66D`（Java）；协议校验字段只有 4 字节且算法为 CRC。
- 加固措施：完整性校验改用 HMAC（见 [[MAC与HMAC消息认证]]）；随机数改用 CSPRNG（见 [[熵与种子管理]]）；LCG 只用于模拟与洗牌等非安全场景。
- 等保 2.0 对应控制项：数据完整性（安全计算环境）、密码管理、身份鉴别。

## 进阶与边界

- 【经验】逆向题中的 LCG 识别：看到 `imul`、`add`、`and 0x7FFFFFFF` 的三连操作，再对照 [[逆向-常量与魔数检索-CRC表与S盒]] 的常量表，基本可以确认。
- 【事实】glibc `random()` 不是 LCG 而是 31 项的加法-反馈生成器（`r_i = r_{i−3} + r_{i−31} mod 2^32`，输出 `r_i >> 1`），需要 34 个连续输出才能恢复，不要套 LCG 公式。
- 【事实】Java `java.util.Random` 是 48 位 LCG：`seed = (seed · 0x5DEECE66D + 0xB) mod 2^48`，`nextInt()` 返回 `seed >> 16` 的低 32 位，连续两个输出即可暴力恢复 16 位未知高位。

## 常见坑

- 【经验】`x1 − x0` 与 m 不互素时模逆不存在，需要换一组输出或对 m 的因子分别求解。
- 【经验】把 CRC 当成「哈希」做安全性判断：CRC 对碰撞毫无抵抗，任意 4 字节都能配平。
- 【经验】Python 的 `random` 模块不是 LCG 而是 MT19937，见 [[MT19937伪随机数预测]]。

## 关联

- 前置：[[密码学-同余与模运算]]、[[密码学-模逆元与扩展欧几里得]]
- 延伸：[[MT19937伪随机数预测]]、[[伪随机数攻击方法]]、[[图片宽高修改与CRC修复]]、[[CRC32爆破方法]]、[[CTF密码学-LCG与MT题型套路]]
- 交叉：[[逆向-常量与魔数检索-CRC表与S盒]]

## 来源

- 原创；CRC-32 参数依据 ISO 3309 / ITU-T V.42；LCG 参数恢复推导依据《计算机程序设计艺术》第 2 卷 3.2.1 节与 Trappe & Washington《Introduction to Cryptography with Coding Theory》。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：LCG 与 CRC32 示例已在本地核对但未按验证流程登记；截断 LCG 的格解法与 glibc/Java 参数未实测
