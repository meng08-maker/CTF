---
title: AFL++使用与实战
aliases: [AFL++, AFLplusplus, American Fuzzy Lop plus, afl-fuzz]
direction: vulnerability
domains: [vulnerability, toolchain]
topic: 模糊测试Fuzzing
difficulty: L3
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: AFL++ 是覆盖率引导 Fuzzing 的常用工具，流程固定为插桩编译、准备种子、afl-fuzz 运行、afl-tmin 最小化，再用 Sanitizer 分诊。
compliance: ctf
mastery: 未学
priority: 低
tags: [方向/漏洞原理, 类型/工具, 难度/L3, AFL++, Fuzzing, 覆盖率引导]
keywords: [AFL++, afl-fuzz, afl-clang-fast, afl-tmin, afl-cmin, 持久化模式, cmplog]
prerequisites: ["[[模糊测试Fuzzing原理]]"]
uses: ["[[语料与字典构造方法]]"]
tools: [AFL++, clang]
tool_version: latest@2026-12（未实测）
related: ["[[libFuzzer使用指南]]", "[[honggfuzz使用指南]]", "[[覆盖率引导与持久化模式]]", "[[crash分诊与去重方法]]"]
sources:
  - "AFL++ 官方文档 https://aflplus.plus/"
  - "AFL++ 源码仓库 https://github.com/AFLplusplus/AFLplusplus"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-vulnerability
version: 0.1
review_due: 2027-03-06
---

# AFL++使用与实战 (AFL++)

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】AFL++（AFLplusplus）是在原版 AFL（American Fuzzy Lop）基础上持续维护的覆盖率引导模糊测试器，是 C/C++ 程序 Fuzzing 的常用选择。流程固定为「插桩编译 → 准备种子 → `afl-fuzz` 运行 → `afl-tmin` 最小化 → 用 Sanitizer 分诊」。目标限定为开源软件或自行编译的本地程序。

## 是什么与解决什么问题

- 解决的问题：手工测试难以到达深层解析分支，盲测效率低。
- 方案：编译期插桩记录边覆盖，只把带来新覆盖的输入保留进队列。
- 组件：主 Fuzzer `afl-fuzz`、插桩编译器 `afl-clang-fast`、单用例最小化 `afl-tmin`、语料精简 `afl-cmin`。

## 安装与环境

| 平台 | 方式 | 命令 | 备注 |
|---|---|---|---|
| Linux | 源码编译 | `make && sudo make install` | 需 clang 与 LLVM 开发包 |
| Linux | 发行版包 | `sudo apt install afl++` | 包版本可能滞后 |

【经验】macOS 与 Windows 支持有限，一般用 Linux 虚拟机或 WSL2。

## 快速上手

1. 插桩编译：`AFL_USE_ASAN=1 afl-clang-fast -g -o parse parse.c`。
2. 准备种子：`mkdir in`，放入几个体积小、格式合法的样例。
3. 运行：`afl-fuzz -i in -o out -m none -t 2000 -- ./parse @@`。
4. 结果：`out/default/queue` 为新覆盖用例，`crashes` 为异常用例；用 `./parse crashes/<文件名>` 复现。

## 核心用法速查

| 目标 | 写法 | 说明 |
|---|---|---|
| 从标准输入读 | `afl-fuzz -i in -o out -- ./parse` | 不写占位符 |
| 从文件读 | `... -- ./parse @@` | `@@` 被替换为用例路径，可配合固定参数 |
| 使用字典 | `-x dict.txt` | 格式见 [[语料与字典构造方法]] |
| 关闭内存限制 | `-m none` | 使用 ASan 时通常需要 |
| 超时 | `-t 1000+` | 单位毫秒 |
| 多核并行 | `-M main0` 与 `-S sec1` | 主从实例共享结果 |
| 比较日志 | 编译时设 `AFL_LLVM_CMPLOG=1`，运行加 `-c <cmplog二进制>` | 改进魔法数比较 |

【经验】开启 ASan 后需要较大的内存上限，缺少 `-m none` 时目标可能因内存限制被判定为崩溃。云主机上常需 `AFL_SKIP_CPUFREQ=1` 跳过 CPU 频率检查。初始化开销大的目标可用持久化模式，见 [[覆盖率引导与持久化模式]]。

## 常见坑

- 【经验】核心转储配置指向外部程序时 AFL++ 会拒绝启动，按提示调整，或在实验环境设 `AFL_I_DONT_CARE_ABOUT_MISSING_CRASHES=1`。
- 【经验】种子本身会崩溃时 Fuzzer 不会继续，应移除该种子或用 `AFL_SKIP_CRASHES=1` 跳过。
- 插桩覆盖率图太小时按提示设置 `AFL_MAP_SIZE`；未插桩的二进制则退化为盲测。

## 检测与加固

- 检测信号：被测服务短时间内收到大量结构相似的畸形请求或 Sanitizer 报错。
- 加固措施：把崩溃用例转为回归测试；在持续集成中加入短时 Fuzzing 冒烟任务。
- 等保 2.0 对应控制项：入侵防范、安全审计。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未实测 |
| 验证日期 | — |
| 已知版本差异 | 环境变量与参数在不同版本间有增减，以 `afl-fuzz -h` 为准 |
| 下次复审 | 2027-03-06 |

## 关联

- 前置：[[模糊测试Fuzzing原理]]
- 延伸：[[libFuzzer使用指南]]、[[honggfuzz使用指南]]、[[crash分诊与去重方法]]、[[覆盖率引导与持久化模式]]
- 配套：[[语料与字典构造方法]]

## 来源

- AFL++ 官方文档（https://aflplus.plus/）与源码仓库（https://github.com/AFLplusplus/AFLplusplus）；命令与参数未实测。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：安装步骤、全部命令参数、界面输出与预期行为均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
