---
title: angr符号执行框架使用
aliases: [angr, angr 框架, claripy, pyvex]
direction: vulnerability
domains: [vulnerability, reverse-engineering]
topic: 符号执行与程序分析
difficulty: L4
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: angr 是用 Python 对二进制做符号执行的框架，流程为加载程序、建立状态、用 explore 搜索到目标地址，再用求解器得到满足路径条件的输入。
compliance: safe
mastery: 未学
priority: 低
tags: [方向/漏洞原理, 类型/工具, 难度/L4, angr, 符号执行, 约束求解]
keywords: [angr, symbolic execution, explore, hook, claripy, path explosion, 路径爆炸]
prerequisites: ["[[约束求解器原理与使用]]", "[[ELF文件头与程序头与节头]]"]
uses: ["[[约束求解器原理与使用]]"]
tools: [angr, python3]
tool_version: latest@2026-12（未实测）
related: ["[[KLEE符号执行工具]]", "[[抽象解释与程序分析]]", "[[逆向-flag校验类-分支还原与约束求解]]", "[[逆向-方程组与z3求解类题目]]"]
sources:
  - "angr 官方文档 https://docs.angr.io/"
  - "angr 源码仓库 https://github.com/angr/angr"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-vulnerability
version: 0.1
review_due: 2027-03-06
---

# angr符号执行框架使用 (angr)

## 一句话结论

【事实】angr 是用 Python 编写、直接作用于可执行文件的符号执行（Symbolic Execution）框架：加载程序、建立初始状态、沿路径搜索到目标地址，再用约束求解器求出能走到该地址的输入。它适合自写程序的可达性验证与逆向题的约束求解，不适合大规模真实软件的全路径分析。本文示例均为自写程序。

## 是什么与解决什么问题

- 解决的问题：想知道「什么输入能让程序走到某个分支」，手工推导代价高。
- 方案：把输入设为符号值，沿每条分支收集路径条件（Path Condition），交给求解器。
- 相关组件：加载器负责解析文件格式；中间表示基于 VEX；求解接口把公式转给 Z3 等求解器，原理见 [[约束求解器原理与使用]]。

## 安装与环境

| 平台 | 方式 | 命令 | 备注 |
|---|---|---|---|
| Linux | pip 安装 | `python3 -m venv venv && source venv/bin/activate && pip install angr` | 建议在虚拟环境中安装 |
| macOS | pip 安装 | 同上 | 依赖较多，安装较慢 |
| Windows | WSL2 | 在 Linux 子系统内安装 | 原生支持有限 |

## 快速上手

1. 准备一个自写的小程序，确定目标分支的地址（可用反汇编查看）。
2. 加载程序并建立入口状态。
3. 用 `explore` 指定要到达与要避开的地址。
4. 从找到的状态导出标准输入内容。

```python
# angr 基本用法：加载自写程序，从入口探索到指定地址（示例，未实测）
import angr

proj = angr.Project("./crackme", auto_load_libs=False)   # 加载 ELF
state = proj.factory.entry_state()                         # 入口状态
simgr = proj.factory.simgr(state)                          # 路径管理器

TARGET, BAD = 0x401200, 0x401300       # 教学假设地址，需按实际程序修改
simgr.explore(find=TARGET, avoid=BAD)  # 搜索一条到达 TARGET 的路径

if simgr.found:
    print(simgr.found[0].posix.dumps(0))   # 导出对应的标准输入
```

## 核心用法速查

| 目标 | 写法 | 说明 |
|---|---|---|
| 加载程序 | `angr.Project(path, auto_load_libs=False)` | 不加载系统库可减少噪声 |
| 指定地址开始 | `proj.factory.blank_state(addr=...)` | 跳过初始化代码 |
| 读写寄存器 | `state.regs.rax` | 读出的是符号表达式 |
| 创建符号值 | `claripy.BVS("x", 32)` | 32 位符号位向量 |
| 求一个可行解 | `state.solver.eval(expr)` | 返回一个整数 |
| 检查可满足性 | `state.solver.satisfiable()` | 返回布尔值 |
| 路径搜索 | `simgr.explore(find=..., avoid=...)` | 最常用的搜索方式 |
| 替换函数 | `proj.hook(addr, my_func, length=n)` | 常用于跳过库函数 |
| 查看基本块 | `proj.factory.block(addr).capstone.insns` | 反汇编某地址附近 |

## 典型场景

- 验证自写程序中某个错误分支是否可达。
- 逆向题中根据比较逻辑反推输入，见 [[逆向-flag校验类-分支还原与约束求解]]。
- 为测试生成能到达指定分支的输入。

## 常见坑

- 【经验】路径爆炸（Path Explosion）：分支随循环迅速增长，需要限制状态数、设置超时或缩小分析范围。
- 【经验】库函数未被替换，执行卡在动态链接与库初始化上。
- 地址不符：程序启用了位置无关加载时，分析使用的基址与实际运行地址不同。
- 遇到浮点、向量指令或系统调用时精度下降或直接卡住。
- 求解超时：路径条件里含复杂的非线性运算。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未实测 |
| 验证日期 | — |
| 已知版本差异 | 接口与默认选项变化较快，以官方文档为准 |
| 下次复审 | 2027-03-06 |

## 关联

- 前置：[[约束求解器原理与使用]]
- 延伸：[[KLEE符号执行工具]]、[[抽象解释与程序分析]]、[[逆向-flag校验类-分支还原与约束求解]]、[[逆向-方程组与z3求解类题目]]

## 来源

- angr 官方文档（https://docs.angr.io/）与源码仓库（https://github.com/angr/angr）；接口调用未实测。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：安装步骤、示例代码、接口名称与预期输出均未实测
