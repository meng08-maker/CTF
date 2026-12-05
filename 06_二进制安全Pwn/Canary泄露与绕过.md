---
title: Canary泄露与绕过
aliases: [Canary 绕过, 栈保护绕过, Stack Canary Bypass, 金丝雀泄露, 逐字节爆破 Canary]
direction: pwn
domains: [pwn, vulnerability]
topic: 栈溢出
difficulty: L3
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: 开启 Canary 后有四条路：先泄露再原样填回、借助 fork 服务逐字节爆破、覆盖 TLS 中的副本、或在 Partial RELRO 下劫持 __stack_chk_fail。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Pwn, 类型/技术, 难度/L3, Canary, 栈保护]
keywords: [Canary, __stack_chk_fail, TLS, 逐字节爆破, 金丝雀, stack smashing]
prerequisites: ["[[程序保护机制-NX与PIE与RELRO与Canary]]", "[[栈溢出原理]]"]
related: ["[[格式化字符串-内存泄露]]", "[[ret2libc利用]]", "[[PIE绕过方法]]", "[[防御性编程实践]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-pwn
version: 0.1
review_due: 2027-06-03
---

# Canary泄露与绕过

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】Canary 的防护逻辑是「函数返回前比较栈上的值与 TLS 中的原始值，不一致就终止」，因此绕过只有两条根本路线：让栈上的值保持不变（先泄露、再在 payload 中原样填回；或逐字节爆破），或者让比较本身失效（同时覆盖 TLS 中的副本、劫持 `__stack_chk_fail`）。最常用的是第一条：借助泄露原语拿到 Canary，后续 payload 在该位置填入正确值即可越过检查。

## 新手直觉理解

Canary 像门上的封条：出门时门卫（函数返回前的检查）会核对封条编号。破解办法不是「不贴封条」，而是「照着原封条再贴一张一模一样的」。想照着贴，先得看一眼封条（泄露）；看不了就一次次试编号（爆破）；或者干脆把门卫手里的登记册也改了（覆盖 TLS 副本）。

## 原理详解

### 四条路线对照

| 路线 | 前提 | 说明 |
|---|---|---|
| 泄露后填回 | 存在输出原语 | 格式化字符串、未截断的 `puts` 等 |
| 逐字节爆破 | 进程每次连接重新 fork 且不重新随机 Canary | 每字节最多 256 次尝试 |
| 覆盖 TLS 副本 | 溢出长度可延伸到线程控制块所在页 | 栈与 TLS 相邻，具体布局以调试为准 |
| 劫持 `__stack_chk_fail` | Partial RELRO，GOT 可写 | 检查失败时反而跳到目标函数 |

### 泄露的两种常见形态

1. 【事实】Canary 最低字节恒为 `0x00`。`read` 不补结尾零，若输入刚好填到 Canary 之前，`puts` 会把缓冲区与 Canary 连着输出，直到 Canary 的 `0x00` 才停，只能得到 0 字节。常见做法是故意覆盖 Canary 最低字节为非零值，让 `puts` 吐出高 7 字节，填回时最低字节写 `0x00`。
2. 【经验】Canary 位于 `rbp-8`，格式化字符串用定位参数即可直接读出，方法见 [[格式化字符串-内存泄露]]。

## 方法与步骤

1. 确认程序存在二次输入或循环输入，否则泄露后没有再次溢出的机会。
2. 选泄露原语，记录 Canary 的栈偏移。
3. 构造 payload：`填充 + 泄露原语 + 返回到 main`，收到 Canary。
4. 第二段：`填充 + p64(canary) + 8 字节 rbp 占位 + 目标地址`。
5. 爆破路线：每次连接只覆盖到当前字节，未触发 `stack smashing detected` 即说明该字节正确。

## 示例（可复现）

```python
# 片段：把泄露到的 7 字节补全成 Canary，再按布局填回
canary = u64(leaked.rjust(8, b'\x00'))
payload = b'a' * 24 + p64(canary) + p64(0) + p64(target)
```

运行环境：pwntools 4.x。示例输出，未实测：第二段发送后程序跳到 `target`，不出现 `stack smashing detected`。

## 检测与加固

- 检测信号：日志中出现 `*** stack smashing detected ***` 且来源 IP 高频重试；短时间大量连接崩溃后立即重连。
- 加固措施：服务进程对崩溃做限速与告警；开启 Full RELRO 使 `__stack_chk_fail` 的 GOT 不可写；配合 NX、PIE 与 CFI 类缓解（见 [[ASLR与DEP与CFI与CET缓解机制]]）。
- 等保 2.0 对应控制项：入侵防范、安全审计。

## 进阶与边界

- Canary 泄露后往往还要再泄露代码地址才能完成 PIE 基址计算，见 [[PIE绕过方法]]。

## 常见坑

- 【经验】爆破时每次都从连接开始重放完整流程，且依赖服务端 fork 模型；服务端若重新执行程序而非 fork，每次 Canary 都变。
- 【经验】泄露到 7 字节却忘记最低位补 `0x00`，填回的值整体错一位。
- 【经验】开了 PIE 却按固定偏移处理 Canary 位置，偏移随缓冲区布局变化，应每次用调试器确认。

## 关联

- 前置：[[程序保护机制-NX与PIE与RELRO与Canary]]、[[栈溢出原理]]
- 延伸：[[格式化字符串-内存泄露]]、[[PIE绕过方法]]、[[栈迁移与stack-pivot]]、[[ret2libc利用]]
- 防御：[[防御性编程实践]]

## 来源

- 原创，综合公开 CTF 教学材料中 Canary 绕过的常见路线整理。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例代码与输出均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
