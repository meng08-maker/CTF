---
title: Misc-工具箱总览
aliases: [Misc工具箱, Misc Tools, Misc工具清单, 隐写工具箱, CTF Misc Toolkit]
direction: misc
domains: [misc, toolchain]
topic: 编码与隐写基础
difficulty: L1
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: Misc 工具按用途分为识别、图片、音视频、压缩包、编码、流量与脚本七类，建议在 Kali 或 WSL 中统一安装并按需调用。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Misc, 类型/工具, 难度/L1, 工具箱, 环境搭建]
keywords: [binwalk, zsteg, stegsolve, steghide, exiftool, ffmpeg, sox, john, hashcat, bkcrack, CyberChef, Wireshark, Kali]
prerequisites: []
related: ["[[隐写检测通用流程]]", "[[Stegsolve使用指南]]", "[[binwalk与foremost与exiftool使用]]", "[[010-Editor与文件模板使用]]", "[[CyberChef全解]]", "[[pcap基础与Wireshark使用]]", "[[Misc-靶场与资源索引]]"]
uses: ["[[binwalk与foremost与exiftool使用]]", "[[CyberChef全解]]", "[[pcap基础与Wireshark使用]]"]
tools: [binwalk, zsteg, stegsolve, steghide, exiftool, ffmpeg, sox, john, hashcat, bkcrack, wireshark]
tool_version: latest@2026-12
sources:
  - "各工具官方仓库与文档"
  - "Kali Linux 工具清单"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-misc
version: 0.1
review_due: 2027-03-06
---

# Misc-工具箱总览 (Misc Tools)

> [!info] 本文适合谁
> 难度 L1 ｜ 类型 工具使用 ｜ 预计阅读：6 分钟。

## 一句话结论

【经验】Misc 工具按用途分成识别、图片、音视频、压缩包、编码、流量、脚本七类即可覆盖绝大多数题目；把环境统一装在 Kali Linux 或 WSL 里，比赛时只需要「选对类、用对参数」。

## 是什么与解决什么问题

解决两个问题：不知道该用什么工具，以及工具装了一堆却跑不起来。本篇是索引，每个工具的细节在对应笔记中展开。

| 类别 | 工具 | 用途 |
|---|---|---|
| 识别 | file、xxd、binwalk | 判断类型、找内嵌文件 |
| 十六进制 | 010 Editor、xxd | 逐字段看结构 |
| 图片 | zsteg、stegsolve | LSB 检测、位平面 |
| 图片 | steghide、exiftool | 口令隐写、元数据 |
| 音视频 | Audacity、SoX | 看波形与频谱 |
| 音视频 | ffmpeg、ffprobe | 抽帧、转码、看轨道 |
| 压缩包 | 7z、zipinfo | 解包、看标志位 |
| 口令 | john、hashcat | 字典与掩码爆破 |
| 口令 | bkcrack | Zip 明文攻击 |
| 编码 | CyberChef、Python | 解码与脚本处理 |
| 流量 | Wireshark、tshark | 协议分析 |

## 安装与环境

【经验】推荐 Kali Linux 或 WSL2 的 Ubuntu，Debian 系一条命令可装齐大部分：

```bash
sudo apt update
sudo apt install -y binwalk foremost exiftool steghide outguess p7zip-full \
    john hashcat ffmpeg sox audacity wireshark default-jre python3-pip
sudo gem install zsteg                      # zsteg 是 Ruby 工具
```

【经验】Stegsolve 是 Java 程序，以 jar 包形式发布，安装好 `default-jre` 后 `java -jar Stegsolve.jar` 即可运行；bkcrack 需要从源码编译。两者的获取方式以官方发布页为准。

## 快速上手

```bash
file flag.png && binwalk flag.png     # 这是什么、里面还有什么
zsteg flag.png                        # PNG/BMP 的 LSB 快速检测
exiftool flag.jpg                     # 元数据
```

## 核心用法速查

| 场景 | 首选 | 备选 |
|---|---|---|
| PNG 看起来正常 | zsteg | stegsolve、手写脚本 |
| JPEG 带口令 | steghide | exiftool |
| 音频听不出异常 | Audacity 频谱 | SoX、ffmpeg |
| 视频疑似藏帧 | ffmpeg 抽帧 | ffprobe 看帧数 |
| ZIP 要密码 | zip2john + john | hashcat、bkcrack |
| 一串奇怪字符 | CyberChef | Python |

## 典型场景

1. 【经验】拿到一堆杂乱附件：先用识别类工具分类，再按 [[隐写检测通用流程]] 逐个处理。
2. 【经验】图片类：流程与工具见 [[图片LSB隐写原理与提取]] 和 [[Stegsolve使用指南]]。
3. 【经验】音视频类：见 [[音频频谱隐写原理与提取]] 与 [[视频帧隐写与提取]]。
4. 【经验】压缩包类：见 [[压缩包字典爆破方法]] 与 [[压缩包明文攻击]]。

## 常见坑

- 【经验】在 Windows 上直接装 Linux 工具，路径、编码、换行符问题层出不穷；统一到 WSL。
- 【经验】把所有工具都点一遍，不按流程走，既慢又容易破坏原件。
- 【经验】忘了 Java 或 Ruby 依赖，Stegsolve、zsteg 报「命令找不到」。

## 版本与验证

- 本文工具版本未逐一核对，`tool_version` 仅为编写时的占位记录；参数与行为以各项目官方文档为准。

## 关联

- 延伸：[[隐写检测通用流程]]、[[Stegsolve使用指南]]、[[binwalk与foremost与exiftool使用]]、[[010-Editor与文件模板使用]]、[[CyberChef全解]]、[[pcap基础与Wireshark使用]]、[[hashcat与john哈希破解工具]]、[[Misc-靶场与资源索引]]

## 来源

- 各工具的官方仓库与文档；Kali Linux 官方工具清单。安装命令为按包管理器惯例书写，未在本机实测。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：安装命令、包名、工具参数与版本均未实测
