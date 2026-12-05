---
title: YARA规则编写与应用
aliases: [YARA, YARA规则, YARA规则编写, 恶意软件检测规则]
direction: malware-analysis
domains: [malware-analysis, forensics-ir]
topic: 静态特征分析
difficulty: L2
type: tool
status: draft
verification: 未验证
origin: AI生成
summary: YARA 用「字符串组合加文件条件」描述样本家族特征；写好规则的关键是多信号联合、用良性样本测误报，并在元数据里记录技术编号。
compliance: safe
mastery: 未学
priority: 低
tags: [方向/恶意样本分析, 类型/工具, 难度/L2, YARA, 检测规则, 误报测试]
keywords: [yara, strings, condition, pe模块, 误报测试, IOC, 私有规则]
prerequisites: ["[[恶意样本-字符串与资源提取]]"]
related: ["[[YARA规则在取证中的应用]]", "[[恶意样本-PE与ELF结构异常识别]]", "[[恶意样本-分析工具链总览]]", "[[威胁狩猎基础与方法论]]"]
sources:
  - "YARA 官方文档（语法、模块与命令行参数）https://yara.readthedocs.io/"
  - "MITRE ATT&CK（规则元数据中的技术编号）https://attack.mitre.org/"
  - "原创"
tool_version: latest@2026-12
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-malware-analysis
version: 0.1
review_due: 2027-03-06
---

# YARA规则编写与应用

> [!info] 本文适合谁
> 想把一次分析结果变成可复用检测规则的读者。难度 L2 ｜ 类型 工具使用。本文为分析者视角：规则只用于检测，示例为虚构样本，语法与参数以官方文档为准。

## 一句话结论

【事实】YARA 是一种描述「文件长什么样」的规则语言：一组字符串条件加一条逻辑条件。可靠的规则靠**多个稳定信号联合**，而不是单个通用字符串；写完必须用良性样本集测误报，并在元数据里写清家族与 ATT&CK 技术编号。

## 新手直觉理解

YARA 规则像海关的「特征通缉令」：列几个特征（字符串），再写一条判据（同时满足其中几个才拦截）。只写一个特征会拦下一堆无辜旅客；写得太细又会漏掉整过容的嫌犯。好的通缉令取的是「稳定又不易撞」的特征组合。

## 原理详解

### 规则的三段结构

| 段落 | 作用 | 示例内容 |
|---|---|---|
| 元数据 | 给人和系统看的信息 | 作者、用途、技术编号 |
| 字符串 | 被匹配的内容 | 文本、十六进制、正则 |
| 条件 | 触发判据 | 字符串组合加文件属性 |

- 【事实】字符串可声明为同时匹配单字节与宽字符；十六进制串支持通配与跳转，用来容忍小变异。
- 【事实】模块可读取文件结构字段（例如可执行文件头），让条件更精确。

### 选特征的三条经验

- 【经验】优先选配置片段、固定互斥体、独特路径等样本作者不易改动的字符串。
- 【经验】不选编译器运行时自带的通用字符串，它们在无数良性程序里都存在。
- 【经验】通用片段（例如某个壳的标识）只能作为辅助条件，不能单独定家族。

## 方法与步骤

1. 从静态分析中整理稳定字符串，方法见 [[恶意样本-字符串与资源提取]]。
2. 写规则：元数据写清用途，字符串命名分组，条件要求多信号同时满足。
3. 对样本集测试命中，再对良性样本集测试误报。
4. 误报多则收紧条件；漏报多则改用更稳定的片段。
5. 规则入库并记录版本与验证日期。

示例规则（针对虚构的教学样本，语法未实测）：

```yara
import "pe"

rule Teaching_Client_Fake
{
    meta:
        author = "kb-writer-malware-analysis"
        purpose = "教学用虚构规则"
        attck = "T1105"
    strings:
        $cfg = "http://198.51.100.25/gate" wide ascii
        $ua  = "TeachingClient/1.0" ascii
        $key = "Software\\ExampleClient" wide ascii
    condition:
        uint16(0) == 0x5A4D and pe.number_of_sections >= 3 and 2 of them
}
```

命令行用法（示例，未实测）：

```bash
# 扫描单个文件；-s 显示命中的字符串，-m 显示元数据
yara -s -m rule.yar sample.bin
# 递归扫描目录
yara -r rule.yar ./samples/
```

## 常见坑

- 【经验】条件只写一条通用字符串，上线后大量误报，规则被迫下线。
- 【经验】在加壳样本的外层特征上写规则，样本重新打包后立即失效。
- 【经验】把真实样本的哈希与地址直接写进公开规则，造成信息泄露。
- 【经验】没有版本记录，无法判断某条告警对应哪一版规则。

## 关联

- 前置：[[恶意样本-字符串与资源提取]]
- 延伸：[[YARA规则在取证中的应用]]、[[恶意样本-PE与ELF结构异常识别]]、[[威胁狩猎基础与方法论]]、[[恶意样本-分析工具链总览]]

## 来源

- YARA 官方文档 https://yara.readthedocs.io/
- MITRE ATT&CK https://attack.mitre.org/
- 原创整理。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：示例规则与命令均未实测，语法与参数以官方文档为准
