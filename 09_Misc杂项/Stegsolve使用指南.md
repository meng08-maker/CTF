---
title: Stegsolve使用指南
aliases: [Stegsolve, Stegsolve使用, Stegsolve教程, Stegsolve 1.3, 位平面查看器]
direction: misc
domains: [misc]
topic: 图片隐写
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Stegsolve 是 Java 编写的图片隐写查看器，核心功能是逐通道逐位查看位平面、按指定规则提取比特、对两图做运算合成。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Misc, 类型/工具, 难度/L2, Stegsolve, 位平面, 图片隐写]
keywords: [Stegsolve, Analyse, Data Extract, Image Combiner, Stereogram, bit plane, Red0, Java]
prerequisites: ["[[图片LSB隐写原理与提取]]"]
related: ["[[图片LSB隐写原理与提取]]", "[[双图与盲水印隐写]]", "[[Misc-工具箱总览]]", "[[隐写检测通用流程]]"]
tools: [stegsolve]
tool_version: 1.3
sources:
  - "原创"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-misc
version: 0.1
review_due: 2027-03-06
---

# Stegsolve使用指南 (Stegsolve)

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

> [!info] 本文适合谁
> 难度 L2 ｜ 前置：[[图片LSB隐写原理与提取]] ｜ 预计阅读：8 分钟。

## 一句话结论

【经验】Stegsolve 是一个 Java 编写的图片隐写查看器，做三件事：用左右方向键逐个查看各通道各二进制位的位平面（Bit Plane），用 Data Extract 按规则把比特拼成文本，用 Image Combiner 对两张图做加减与或异或。它是图片题最快的「肉眼初筛」工具。

## 是什么与解决什么问题

解决「图片看起来正常，但怀疑低位有东西」的问题。人眼看不到最低位的变化，但把最低位单独抽出来显示成黑白图，隐藏的文字会立刻显形。

## 安装与环境

【经验】需要 Java 运行环境；程序以 jar 包形式发布，从作者发布页获取。安装与环境细节见 [[Misc-工具箱总览]]。

```bash
java -jar Stegsolve.jar        # 启动图形界面（示例，未实测）
```

## 快速上手

1. 【经验】`File → Open` 打开图片。
2. 【经验】按键盘左右方向键，在 `Red[0]`、`Red[1]` … `Alpha[7]` 之间切换，方括号里的 0 是最低位。
3. 【经验】看到有文字或图案的位平面后，记下通道名与位号。

## 核心用法速查

| 菜单 | 功能 | 关键选项 |
|---|---|---|
| Analyse → File Format | 显示文件结构与可见字符串 | 无 |
| Analyse → Data Extract | 按规则提取比特并预览 | 通道位、遍历顺序、比特序 |
| Analyse → Stereogram | 辅助观察随机点立体图 | 偏移量 |
| Analyse → Image Combiner | 两图逐像素运算 | ADD、SUB、AND、OR、XOR |
| File → Save As | 保存当前显示的位平面 | 输出为图片 |

### Data Extract 的三组选项

| 选项 | 含义 | 对应脚本参数 |
|---|---|---|
| 勾选 `Red[0]` 等 | 取哪些通道的哪一位 | 通道 |
| Row order / Column order | 行优先或列优先 | 遍历顺序 |
| MSB first / LSB first | 高位或低位在前 | 比特序 |

【经验】勾选完毕后预览框显示文本或十六进制；出现可读字符串时再保存为文件。

## 典型场景

1. 【经验】单图 LSB：逐个位平面查看，再走 [[图片LSB隐写原理与提取]] 的脚本验证。
2. 【经验】双图：Image Combiner 依次试 SUB 与 XOR，详见 [[双图与盲水印隐写]]。
3. 【经验】立体图：Stereogram 视图调整偏移。

## 常见坑

- 【经验】只看 `Red[0]`，遗漏 Green、Blue 与 Alpha 通道的最低位。
- 【经验】Data Extract 预览是乱码就直接关闭，没有换比特序和遍历顺序。
- 【经验】对 JPEG 使用位平面功能，结果是有损压缩噪声，不代表存在隐写。
- 【经验】透明通道全为 255 时，`Alpha` 位平面是纯白，属正常现象。

## 检测与加固

- 检测信号：某通道最低位平面呈现与画面无关的规整文字或条纹；全图低位平面噪声分布与高位平面的画面结构完全无关。
- 加固措施：对外发布图片统一重编码并缩放；见 [[图片LSB隐写原理与提取]] 的加固部分。
- 等保 2.0 对应控制项：安全计算环境「数据保密性」【经验：按控制项名称做的映射】。

## 版本与验证

- 本文按 Stegsolve 1.3 的界面描述书写，菜单名称以实际版本为准；未在本机运行验证。

## 关联

- 前置：[[图片LSB隐写原理与提取]]
- 延伸：[[双图与盲水印隐写]]、[[图片文件结构隐藏信息]]、[[Misc-工具箱总览]]

## 来源

- 原创；界面与菜单依据公开发布版本的截图与使用说明【推测：未对照当前版本】。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部菜单名称与操作步骤未实测，下载来源未核实
