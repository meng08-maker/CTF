---
title: Python脚本能力基础
aliases: [Python Scripting Basics, Python for CTF, Python 脚本, CTF 脚本基础]
direction: cs-fundamentals
domains: [cs-fundamentals, misc, cryptography]
topic: 编程语言基础
difficulty: L2
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: Python 适合把读文件、变换字节、输出结果这类 CTF 小任务快速脚本化；掌握字节与字符串转换、struct 打包、文件读写与命令行参数即可应付多数题目。
compliance: safe
mastery: 了解
priority: 中
tools: [python, pip]
tags: [方向/计算机基础, 类型/技术, 难度/L2, Python, 脚本, 字节处理]
keywords: [bytes, str, encode, decode, struct, from_bytes, to_bytes, fromhex, argparse, re, itertools, venv, pip, xor]
prerequisites: ["[[字节序与数据对齐]]"]
related: ["[[Python批处理解题技巧]]", "[[pwntools使用指南]]", "[[逆向-用Python与Sage复现加密流程]]", "[[Shell与PowerShell脚本基础]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-06-03
---

# Python脚本能力基础

## 一句话结论

【经验】CTF 中 Python 的主要用途是把「读入数据、按字节变换、输出结果」这类小任务快速脚本化。要写得稳，关键是四块：字节与字符串的区分与转换、按指定字节序打包与解包、文件与标准输入输出读写、命令行参数解析。

## 新手直觉理解

把数据想成两种形态：给人看的文字（`str`）和给机器存的字节（`bytes`）。文件、网络、题目附件都是字节，打印出来看的是文字，两者之间必须明确「用哪种编码」转换，不许混着拼接。

## 原理详解

### 字节与字符串

- 【事实】`bytes` 是不可变的字节序列，元素是 0 到 255 的整数；`str` 是 Unicode 文本；`bytearray` 是可变的字节序列。
- 【事实】`b"abc".decode("utf-8")` 把字节转成文本，`"abc".encode("utf-8")` 反向转换，解码失败时可用 `errors="ignore"` 跳过。
- 【事实】十六进制转换：`bytes.fromhex("1234")` 得到两个字节，`b"\x12\x34".hex()` 得到字符串 `"1234"`。

### 整数与字节互转

- 【事实】`int.from_bytes(b, "little")` 按小端把字节转成整数，`n.to_bytes(4, "little")` 反向转换，长度不足会抛异常。
- 【事实】`struct` 模块按格式串打包：`<I` 是小端 32 位无符号数，`>H` 是大端 16 位无符号数。字节序概念见 [[字节序与数据对齐]]。

### 文件与参数

- 【事实】读二进制文件必须用 `open(路径, "rb")`，否则文本模式会做换行转换并破坏数据。
- 【事实】`sys.stdin.buffer` 与 `sys.stdout.buffer` 是字节流，管道传入的原始数据从这里读取。
- 【事实】`argparse` 模块为脚本生成参数解析与帮助信息；`re` 做正则搜索，`itertools` 做排列组合，`zlib` 等库解压常见压缩格式。

## 方法与步骤

1. 把交互式解释器当计算器，先手工走通一小段数据的变换。
2. 把走通的步骤整理成函数，用 `argparse` 接收输入输出路径。
3. 用几组已知答案的小数据验证，再处理完整数据。

## 示例（可复现）

运行环境：Ubuntu 22.04，Python 3.10。示例为教学用的单字节异或还原。

```python
#!/usr/bin/env python3
"""逐个尝试 0 到 255 的单字节异或密钥，只打印已知前缀开头的结果。"""
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("hexdata", help="十六进制形式的密文")
args = parser.parse_args()
cipher = bytes.fromhex(args.hexdata)
for key in range(256):
    plain = bytes(b ^ key for b in cipher)     # 逐字节异或
    if plain.startswith(b"flag{"):             # 已知前缀作为筛选条件
        print(key, plain)
```

```bash
python3 xor_demo.py <十六进制密文>
python3 -c "import struct; print(struct.pack('<I', 0x12345678))"
```

示例输出，未实测：

```text
120 b'flag{demo_example}'
b'xV4\x12'
```

## 进阶与边界

- 面向对象、装饰器、异步编程属于语言进阶内容，CTF 脚本一般用不到。批量处理技巧见 [[Python批处理解题技巧]]，与远程题目交互用 pwntools，见 [[pwntools使用指南]]。

## 常见坑

- 把 `str` 与 `bytes` 直接拼接会抛出类型错误，先统一转成 `bytes`。
- 用文本模式读取二进制文件，回车换行被合并，数据被破坏。
- 用 `subprocess` 时把不可信输入直接拼进 `shell=True` 的命令串，造成命令注入风险，应传入参数列表。

## 关联

- 前置：[[字节序与数据对齐]]
- 延伸：[[Python批处理解题技巧]]、[[pwntools使用指南]]、[[逆向-用Python与Sage复现加密流程]]、[[Shell与PowerShell脚本基础]]

## 来源

- 原创。参考 Python 官方文档 Library Reference 中 `bytes`、`struct`、`argparse` 各节。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
