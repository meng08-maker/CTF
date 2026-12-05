---
title: Makefile与构建系统入门
aliases: [Makefile, GNU Make, CMake, 构建系统, Build System]
direction: cs-fundamentals
domains: [cs-fundamentals, toolchain]
topic: 编译链接与调试基础
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Make 按目标、依赖、命令三行规则工作，只重建比依赖旧的文件；Makefile 的命令必须用 Tab 缩进，CMake 生成构建文件解决跨平台。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/工具, 难度/L2, Makefile, CMake, 构建]
keywords: [make, Makefile, .PHONY, 自动变量, CMakeLists.txt, cmake, ninja]
tools: [make, cmake, gcc]
tool_version: "latest@2026-12"
prerequisites: ["[[从预处理到链接的编译流程]]"]
related: ["[[从预处理到链接的编译流程]]", "[[包管理与软件编译安装]]", "[[程序保护机制-NX与PIE与RELRO与Canary]]", "[[gdb调试入门与core-dump分析]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-03-05
---

# Makefile与构建系统入门

> [!info] 本文适合谁
> 难度 L2 ｜ 类型 工具 ｜ 前置：[[从预处理到链接的编译流程]] ｜ 验证版本：未验证 ｜ 适合要自己编译练习程序、看懂开源项目里 Makefile 的读者。

## 一句话结论

`make` 读取 Makefile 里的「目标、依赖、命令」规则，只在目标比依赖旧时才重新执行命令，从而实现增量构建；跨平台项目通常用 CMake 生成 Makefile 或 Ninja 文件。写 Makefile 最容易踩的坑是命令行必须用 Tab 缩进。

## 是什么与解决什么问题

【事实】多文件项目每次改一个文件都要记住完整的编译命令，`make` 把命令写进规则并自动判断哪些目标需要重建。编译阶段本身的解释见 [[从预处理到链接的编译流程]]。

## 安装与环境

| 平台 | 方式 | 命令/入口 | 备注 |
|---|---|---|---|
| Linux | 包管理器 | `sudo apt install build-essential cmake` | 含 gcc、make |
| Windows | WSL 或 MSYS2 | 同上 | 原生 cmd 不带 make，WSL 见 [[WSL使用与常见坑点]] |
| macOS | Xcode 命令行工具 | `xcode-select --install` | 另可 `brew install cmake` |

## 快速上手

运行环境：Ubuntu 22.04，GNU Make 4.3。目录下有 `hello.c`：

```makefile
hello: hello.c
	gcc -g -O0 -o $@ $<      # Tab 缩进；$@ 目标，$< 第一个依赖
```

```bash
make                     # 首次构建
# 示例输出，未实测：
# gcc -g -O0 -o hello hello.c
make                     # 无改动，不重新编译
# 示例输出，未实测：
# make: 'hello' is up to date.
```

## 核心用法速查

| 目标 | 写法 | 说明 |
|---|---|---|
| 赋值 | `CFLAGS := -g -O0` | `:=` 立即展开，`=` 用到时才展开 |
| 多文件 | `OBJ := $(SRC:.c=.o)` | 后缀替换 |
| 模式规则 | `%.o: %.c` | 一条规则匹配所有同类目标 |
| 自动变量 | `$@`、`$<`、`$^` | 目标、第一个依赖、全部依赖 |
| 通配 | `$(wildcard *.c)` | 取当前目录源文件 |
| 伪目标 | `.PHONY: clean` | 避免与同名文件冲突 |
| 传参 | `make CC=clang` | 命令行变量覆盖 Makefile |
| 并行 | `make -j4` | 无依赖关系的规则并行跑 |
| 预览 | `make -n` | 只打印命令不执行 |
| 子目录 | `make -C subdir` | 进入目录再构建 |

## 典型场景

运行环境：Ubuntu 22.04。给 CTF 练习用的小工程写一份 Makefile，关掉部分保护便于练习，保护机制本身的说明见 [[程序保护机制-NX与PIE与RELRO与Canary]]。

```makefile
# Makefile —— 在目录下执行 make
CC      := gcc
CFLAGS  := -g -O0 -Wall -fno-stack-protector -no-pie
SRC     := $(wildcard *.c)
OBJ     := $(SRC:.c=.o)

all: chal

chal: $(OBJ)
	$(CC) $(CFLAGS) -o $@ $^

%.o: %.c
	$(CC) $(CFLAGS) -MMD -MP -c $< -o $@   # -MMD 自动生成头文件依赖

-include $(OBJ:.o=.d)                    # 包含自动生成的依赖

clean:
	rm -f $(OBJ) $(OBJ:.o=.d) chal

.PHONY: all clean
```

工程变大或需要跨平台时改用 CMake：

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.16)
project(demo C)
add_compile_options(-g -O0)
add_executable(chal chal.c util.c)
```

```bash
cmake -S . -B build && cmake --build build -j     # 生成到 build 目录，保持源码目录干净
```

【经验】拿到开源工具源码时先看有没有 `Makefile`、`CMakeLists.txt`、`configure`，按「README 写的构建工具」操作，顺序见 [[包管理与软件编译安装]]。

## 常见坑

- 用空格代替 Tab，报「missing separator. Stop」。
- 没写头文件依赖，改头文件后 `.o` 不更新，产生难查的不一致。
- `clean` 里用 `rm` 不加 `-f`，文件不存在时中断。
- 并行构建 `-j` 下规则之间有隐含顺序，随机失败。
- 在 Makefile 里硬编码绝对路径或库版本，换机器构建失败。
- 以为 `make` 会自动重编所有文件：只按修改时间比较，手工 `touch` 会让它误以为没改。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证 |
| 验证日期 | — |
| 已知版本差异 | GNU Make 3.82 可用 `.RECIPEPREFIX` 改缩进字符；CMake 3.13 起支持 `-S`/`-B` |
| 下次复审 | 90 天后 |

## 关联

- 前置：[[从预处理到链接的编译流程]]
- 延伸：[[包管理与软件编译安装]]、[[静态链接与动态链接]]、[[gdb调试入门与core-dump分析]]
- 平台补充：[[WSL使用与常见坑点]]
- 相关保护机制：[[程序保护机制-NX与PIE与RELRO与Canary]]

## 来源

- 原创；参考 GNU Make 官方手册第 3 到 4 章、CMake 官方教程步骤 1 到 2。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
