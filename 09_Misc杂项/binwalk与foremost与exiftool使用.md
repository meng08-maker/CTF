---
title: binwalk与foremost与exiftool使用
aliases: [binwalk, foremost, exiftool, 文件 carving, 文件分离三件套, 嵌入文件提取]
direction: misc
domains: [misc, toolchain, forensics-ir]
topic: 工具与题型套路
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: 三个工具各管一段：binwalk 扫描文件内嵌的签名并给出偏移，foremost 按类型 carving 分离，exiftool 读写元数据；先识别再提取，最后用魔数核对结果。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Misc, 类型/工具, 难度/L2, binwalk, foremost, exiftool, 文件分离]
keywords: [binwalk, foremost, exiftool, carve, 文件雕刻, 签名扫描, 元数据, 嵌入文件, binwalk -e]
tool_version: latest@2026-12
review_due: 2027-03-05
prerequisites: ["[[文件头与魔数识别]]"]
related: ["[[文件格式识别-magic与file与binwalk]]", "[[EXIF与图片元数据分析]]", "[[图片文件结构隐藏信息]]", "[[010-Editor与文件模板使用]]"]
sources:
  - "原创；参数依据各工具官方文档与手册页"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-misc
version: 0.1
---

# binwalk与foremost与exiftool使用

> [!info] 本文适合谁
> 拿到一个「可能是文件套文件」的附件、想知道里面藏了什么的读者。难度 L2 ｜ 前置：[[文件头与魔数识别]] ｜ 预计阅读：8 分钟。

## 一句话结论

三个工具对应三件事：**binwalk 负责看**（扫描文件内部出现的文件签名并报告偏移）、**foremost 负责拆**（按文件类型把嵌入内容分离出来）、**exiftool 负责读说明**（查看图片、文档等文件携带的元数据）。使用顺序固定：先扫描看有什么，再分离或按偏移手工截取，最后用魔数确认得到的文件是否完整。

## 是什么与解决什么问题

【事实】把一个文件的内容直接追加到另一个文件末尾，或在图片的数据区中嵌入压缩包，操作系统不会提示异常，但文件内部会留下被嵌入文件的头部特征。上述工具就是针对这类情况的。

| 工具 | 输入 | 输出 | 典型用途 |
|---|---|---|---|
| binwalk | 任意文件 | 签名与偏移列表 | 判断有无嵌入物及位置 |
| foremost | 任意文件 | 按类型分目录的文件 | 自动分离嵌入的图片、压缩包 |
| exiftool | 图片、文档等 | 键值形式的元数据 | 查看与修改元数据字段 |

## 安装与环境

| 平台 | 方式 |
|---|---|
| Linux | 包管理器安装 binwalk、foremost、libimage-exiftool 或 exiftool |
| Windows | 各工具官网或包管理器提供，名称以官方说明为准 |
| macOS | 包管理器安装 |

## 快速上手

```bash
# 环境：Linux；示例说明，未实测
binwalk sample.jpg                 # 列出内部发现的签名与偏移
binwalk -e sample.jpg              # 自动提取可识别的嵌入内容
exiftool sample.jpg                # 打印全部元数据字段
```

## 核心用法速查

| 目标 | 命令 | 说明 |
|---|---|---|
| 扫描嵌入签名 | `binwalk file` | 关注偏移与签名描述 |
| 自动提取 | `binwalk -e file` | 输出到当前目录下的子目录 |
| 按类型分离 | `foremost -i file -o out` | 支持 jpg、png、zip 等类型 |
| 只分离指定类型 | `foremost -t png -i file` | 减少噪声 |
| 查看全部元数据 | `exiftool file` | 包括非 EXIF 的字段 |
| 只看指定字段 | `exiftool -GPSPosition file` | 读取坐标字段 |
| 导出为 JSON | `exiftool -j file` | 便于脚本处理 |

参数以各工具手册页为准。

## 典型场景

- 图片后追加了压缩包：binwalk 显示文件末尾有压缩包签名，用偏移截取或 `foremost` 分离。
- 图片数据区被嵌入另一张小图：扫描显示图片内部还有图片签名，手工按偏移截取。
- 题目提示「信息在照片的属性里」：用 exiftool 查看全部字段，思路见 [[EXIF与图片元数据分析]]。

## 常见坑

- 【经验】把 binwalk 的每一条输出都当作嵌入文件：部分签名是文件格式自身的正常结构（如图片内部的缩略图）。
- 【经验】分离出的文件没有扩展名，需要按魔数自行补全，参见 [[文件头与魔数识别]]。
- 【经验】在原目录直接执行提取，生成的文件与原文件混在一起，应先新建工作目录。
- 【经验】对提取结果做了修改后又去覆盖原文件，无法回退。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未实测 |
| 参数依据 | 各工具手册页，具体参数以官方文档为准 |

## 关联

- 前置：[[文件头与魔数识别]]
- 延伸：[[文件格式识别-magic与file与binwalk]]、[[EXIF与图片元数据分析]]、[[图片文件结构隐藏信息]]、[[010-Editor与文件模板使用]]、[[隐写检测通用流程]]

## 来源

- 原创；参数依据 binwalk、foremost、exiftool 的官方文档与手册页。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部命令与参数均未实际运行核对
