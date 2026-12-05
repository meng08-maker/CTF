---
title: Base家族编码全解
aliases: [Base64, Base32, Base16, Base58, Base62, Base85, Base91, Base Encoding, 多进制编码, Base family]
direction: cryptography
domains: [cryptography, misc, reverse-engineering]
topic: 编码与表示
difficulty: L1
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: Base 家族是把字节流按 4/5/6/…位一组映射到固定字母表的可逆编码，不含密钥；看字母表与填充符即可判定成员。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/密码学, 类型/概念, 难度/L1, Base64, 编码]
keywords: [Base64, Base32, Base16, Base58, Base62, Base85, Base91, 字母表, 填充, =, URL-safe, RFC 4648]
prerequisites: []
related: ["[[Hex与URL与Unicode编码]]", "[[趣味编码与冷门编码识别]]", "[[编码与加密与隐写的区别]]", "[[逆向-Base家族与自定义编码识别]]", "[[CyberChef全解]]"]
tools: [base64, CyberChef]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cryptography
version: 0.1
review_due: 2027-12-05
---

# Base家族编码全解

> [!info] 本文适合谁
> 难度 L1 ｜ 前置：二进制与字节概念 ｜ 预计阅读：8 分钟。

## 一句话结论

Base16/32/64/85 都是把字节流按固定比特数分组、再查一张固定字母表得到的可逆编码；Base58/62 则是把整段字节当成大整数做除法取余。它们全部没有密钥、不能提供保密性，区别只在「每组多少位」和「字母表长什么样」，看字母表与填充符就能判定是哪一种。

## 新手直觉理解

编码像「转写」而不是「上锁」：同一句话用拼音写、用注音写，谁都能按规则读回去。Base64 把每 3 个字节（24 位）切成 4 个 6 位块，每块对应 64 个字符中的一个；Base32 把每 5 个字节切成 8 个 5 位块；Base16 最简单，每个字节写成两个十六进制字符。因为是公开规则，编码只能用于「让二进制能安全通过文本通道」，不能用来保密。

## 原理详解

### 位分组型（Base16/32/64/85）

| 成员 | 每组比特 | 字母表 | 填充 | 3 字节示例 `abc` |
|---|---|---|---|---|
| Base16（Hex） | 4 | `0-9 A-F` | 无 | `616263` |
| Base32 | 5 | `A-Z 2-7` | `=` | `MFRGG===` |
| Base64 | 6 | `A-Z a-z 0-9 + /` | `=` | `YWJj` |
| Base64 URL-safe | 6 | 同上但 `+`→`-`、`/`→`_` | 可省 | `YWJj` |
| Base85（Ascii85） | 可变，常用 4 字节→5 字符 | `!` 到 `u` | 无 | `@:E^` |

【事实】Base64 的长度公式：输出字节数 `4 × ceil(n / 3)`；末尾不足 3 字节时补 1 或 2 个 `=`。Base32 输出 `8 × ceil(n / 5)`，末尾补 0–6 个 `=`。大量 `=` 结尾、且只含大小写字母与数字的字符串，第一反应应是 Base64。

【事实】RFC 4648 定义了 Base16、Base32、Base64 的标准字母表与填充规则；Base85 有 Ascii85 与 Z85 两种字母表，两者前段相同、后段不同。

### 大整数型（Base58/62）

【事实】Base58 与 Base62 把整段字节按大端解释成大整数 `N`，反复 `N mod 58` / `N div 58` 得到各位，字母表依次拼接。它们没有固定分组，所以不存在 `=` 填充，输出长度随输入值变化。

- Base58 字母表去掉了 `0 O I l` 以及 `+ /`，避免视觉混淆；比特币地址、IPFS CID 都用它。前导零字节编码为前导字符 `1`。
- Base62 字母表为 `0-9 A-Z a-z`，常用于短链接。

【事实】示例：`abc` 的 Base58 是 `ZiCa`，Base62 是 `QmIN`；`"hello"` 的 Base58 是 `Cn8eVZg`，Base62 是 `7tQLFHz`（本地 Python 实现核对）。

### 冷门成员速览

| 成员 | 特点 | 常见场景 |
|---|---|---|
| Base36 | `0-9 A-Z` | YouTube 视频 ID 风格 |
| Base45 | `0-9 A-Z 空格符号` | 欧盟新冠二维码 |
| Base56 | Base58 去掉 `1` 与 `o` | 少见 |
| Base91 | 91 字符，变长分组 | 老式邮件附件 |
| Base92 | 92 字符 | 学术编码 |
| Base122 | UTF-16 友好 | 体积优化实验 |

## 方法与步骤

Python 标准库覆盖 Base16/32/64/85（输出已本地核对，按草稿口径仍标未实测）：

```python
import base64

raw = b"abc"
print(raw.hex())                               # 616263
print(base64.b32encode(raw))                   # b'MFRGG==='
print(base64.b64encode(raw))                   # b'YWJj'
print(base64.urlsafe_b64encode(b"\xfb\xff?"))  # b'-_8_'（+ / 变为 - _）
print(base64.a85encode(raw))                   # b'@:E^'
```

Base58/62 需要自行实现或使用 `base58` 第三方库，核心循环只有 `divmod(n, 58)`。

## 进阶与边界

- 【经验】CTF 中「换了字母表顺序」的自定义 Base64 极常见：先统计字符集确认是 Base64 字母表，再用_freq 分析或已知前缀（如 flag{ 的 Base64 以 `ZmxhZ3` 开头）建立映射，详见 [[逆向-Base家族与自定义编码识别]]。
- 【事实】Base64 末尾 `=` 个数可反推原文长度：1 个 `=` 对应原长 `≡ 2 (mod 3)`，2 个对应 `≡ 1 (mod 3)`。
- 【事实】编码与加密的本质区别在 [[编码与加密与隐写的区别]]：编码无密钥，任何人都能逆转。

## 常见坑

- 【经验】看到 `==` 就当 Base64 解码，结果得到乱码：可能是 Base32（全大写）或自定义字母表。
- 【经验】Base64 解码前忘记把 URL-safe 的 `-_` 换回 `+/`，或漏掉被省略的填充 `=`。
- 【经验】把 Base58 结果当字节串直接 `bytes.fromhex`：Base58 输出不是十六进制，需要按大整数逆算。

## 关联

- 延伸：[[Hex与URL与Unicode编码]]、[[趣味编码与冷门编码识别]]、[[编码与加密与隐写的区别]]、[[CyberChef全解]]
- 交叉：[[逆向-Base家族与自定义编码识别]]、[[CTF密码学-编码题套路]]

## 来源

- 原创；标准字母表依据 RFC 4648，Base85 依据 RFC 1924 的相关说明。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例代码与输出均未实测（标准库输出已在 Python 3.13 本地核对，但未按验证流程登记）
