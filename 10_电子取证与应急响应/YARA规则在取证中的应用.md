---
title: YARA规则在取证中的应用
aliases: [YARA取证应用, YARA规则, YARA, 规则扫描取证, 恶意文件识别规则]
direction: forensics-ir
domains: [forensics-ir, malware-analysis]
topic: 工具与靶场
difficulty: L3
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: YARA 用「字符串加条件」描述文件特征，取证中用它批量搜索已知样本、扫描提取出的文件，并按先精确后泛化的顺序控制误报。
compliance: safe
mastery: 未学
priority: 低
tags: [方向/取证与应急响应, 类型/工具, 难度/L3, YARA, 检测规则, 样本识别, 误报控制]
keywords: [YARA, yara, yarac, rule, strings, condition, nocase, wide, 私有规则, 误报, 特征规则]
tool_version: latest@2026-12
prerequisites: ["[[YARA规则编写与应用]]"]
related: ["[[取证-常见后门识别方法]]", "[[Webshell查杀方法与工具]]", "[[Velociraptor终端取证工具]]", "[[Volatility进阶与插件使用]]", "[[恶意样本-字符串与资源提取]]"]
sources:
  - "原创；语法依据 YARA 官方文档（https://yara.readthedocs.io/），未实测"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-forensics-ir
version: 0.1
review_due: 2027-03-06
---

# YARA规则在取证中的应用

> [!info] 本文适合谁
> 已会用 YARA 扫描单个文件，想把它用进取证流程的读者。难度 L3 ｜ 类型 工具使用。规则编写基础见 [[YARA规则编写与应用]]，本文讲取证场景下的用法。

## 一句话结论

YARA 是用「**字符串（strings）加条件（condition）**」描述文件特征的开源规则语言。取证中有三个用途：①拿到已知样本后**反查其他文件与镜像**；②对提取出的文件批量**分类打标**；③把确认的特征交给主机采集工具做全量搜索。关键做法是**先精确后泛化**：先写只命中已知样本的规则，再逐步放宽，并用正常文件集控制误报。

## 是什么与解决什么问题

取证常面对「数十万个文件，只知道其中一个样本长什么样」。YARA 把样本的特征写成可复用的规则文件，配合命令行或取证平台批量扫描，把人工逐个查看变成机器筛选。

## 安装与环境

- 【经验】多数 Linux 发行版可通过包管理器安装；其他平台可在官方仓库获取，方式以官方文档为准。
- 【经验】规则文件与待扫描文件分目录存放，扫描结果重定向到文件。

## 快速上手

以下规则为语法示例，字符串为虚构占位，未实测。

```yara
rule Demo_Marker {
  meta:
    author = "kb-writer-forensics-ir"
    description = "语法示例，仅用于教学"
  strings:
    $a = "DEMO-STRING-PLACEHOLDER" ascii wide nocase
    $b = { 4D 5A ?? ?? ?? ?? 00 00 }
  condition:
    uint16(0) == 0x5A4D and all of them
}
```

## 核心用法速查

| 命令形式 | 作用 | 说明 |
|---|---|---|
| `yara -r rules.yar /path` | 递归扫描目录 | 范围越大越慢 |
| `yara -s rules.yar file` | 显示命中的字符串 | 便于复核 |
| `yara -m rules.yar file` | 显示规则元信息 | 输出作者与说明 |
| `yarac rules.yar out.yarc` | 编译规则 | 提升重复扫描效率 |

参数以 YARA 官方文档为准。

## 典型场景

1. 反查样本：对已确认的样本提取稳定特征，写成规则后在镜像或提取目录中扫描。
2. 批量排查：把规则交给 [[Velociraptor终端取证工具]]，在多台主机上搜索。
3. 辅助分类：对 [[Webshell查杀方法与工具]] 中命中的一批文件打标分组。
4. 内存镜像：用 Volatility 的 YARA 扫描插件检索内存中的特征，插件名以官方文档为准。

## 常见坑

- 【经验】规则只用单个字符串且没有其他条件，正常文件大量误报。
- 【经验】特征选自通用代码片段，几乎所有同类程序都命中，失去区分意义。
- 【经验】扫描结果不记录规则版本，事后无法解释为什么命中。

## 版本与验证

- 语法与参数随 YARA 版本略有变化，本文示例未在真实环境核对。

## 关联

- 前置：[[YARA规则编写与应用]]
- 延伸：[[取证-常见后门识别方法]]、[[Webshell查杀方法与工具]]、[[Velociraptor终端取证工具]]、[[Volatility进阶与插件使用]]、[[恶意样本-字符串与资源提取]]

## 来源

- 原创；语法依据 YARA 官方文档（https://yara.readthedocs.io/）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：规则示例与命令参数未在真实环境核对
