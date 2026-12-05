---
title: Java安全入门路线
aliases: [Java安全, Java安全学习路线, Java Web安全, Java安全入门]
direction: web
domains: [web]
topic: 题型与学习路线
difficulty: L2
type: resource
status: draft
verification: 未验证
origin: AI生成
summary: Java 安全按「语言与 Web 基础、反序列化、常见组件漏洞、内存马与 Agent、代码审计」五个阶段递进，每阶段配一个靶场，先复现再修复。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/资源, 难度/L2, Java安全, 学习路线]
keywords: [Java安全, 学习路线, 反序列化, 反射, 类加载, Shiro, Fastjson, 内存马, 代码审计]
prerequisites: ["[[PHP与JS与Java语法速览]]", "[[Web-靶场索引资源]]"]
related: ["[[Java反序列化漏洞原理]]", "[[Java组件漏洞-Shiro与Fastjson]]", "[[内存马原理与检测]]", "[[Java与PHP代码审计概览]]", "[[安全学习资源体系总览]]"]
sources:
  - "原创"
  - "OWASP WebGoat（https://github.com/WebGoat/WebGoat）"
  - "JavaSecCode（https://github.com/JoyChou93/JavaSecCode）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-12-05
---

# Java安全入门路线

## 一句话结论

【事实】Java 安全应按五个阶段递进：语言与 Web 基础、反序列化、常见组件漏洞、内存马与 Agent、代码审计。每个阶段都配一个靶场，按「复现、抓包、修复、记录」四步走。跳过基础直接背利用链，遇到版本变化就无法迁移。

## 适合谁

- 会一点其他语言的 Web 安全学习者，想转向 Java 方向。
- 做过 PHP 题、被 Java 题卡住的 CTF 选手。
- 需要审计 Java 项目的开发或安全人员。

## 内容概览

| 阶段 | 要学什么 | 对应笔记 |
|---|---|---|
| 基础 | 语法、反射、类加载、请求处理流程 | [[PHP与JS与Java语法速览]]、[[Web服务器与中间件基础]] |
| 反序列化 | 序列化格式、触发点、常见链的结构 | [[序列化格式与安全风险]]、[[Java反序列化漏洞原理]] |
| 组件 | 认证组件、JSON 库、日志库、框架的历史问题 | [[Java组件漏洞-Shiro与Fastjson]]、[[Log4j与Struts2经典漏洞分析]]、[[Spring生态安全问题]] |
| 内存马 | 注册方式与检测方法 | [[内存马原理与检测]] |
| 审计 | 入口定位与危险函数 | [[Java与PHP代码审计概览]]、[[CodeQL与Semgrep使用指南]] |

### 辅助能力

| 能力 | 用途 | 对应笔记 |
|---|---|---|
| 阅读字节码与反编译结果 | 看懂没有源码的组件 | [[Java字节码逆向-JD-GUI与CFR]] |
| 抓包与重放 | 观察利用时的流量形态 | [[Burp-Suite使用指南]] |
| 查历史漏洞 | 判断组件版本是否有已知问题 | [[通杀组件识别与历史漏洞案例]] |

## 使用方式

1. 每个阶段先读本库对应笔记，再用靶场复现一次。
2. 复现时抓包，看清请求与响应的形态，而不是只跑通工具。
3. 复现后给漏洞代码写一个修复补丁，确认修复后利用失效。
4. 把「入口、根因、修复」三行记录写回笔记，见 [[题型驱动学习法]]。
5. 靶场选择：基础与 Web 流程用 OWASP WebGoat；常见漏洞类型用公开的 Java 漏洞练习项目；真实组件问题用 [[Web-靶场索引资源]] 中的漏洞环境型靶场。

## 注意事项

- 全部复现只在本地隔离环境进行，见 [[实验环境隔离原则]]。
- 利用链只读源码理解结构，不收集、不传播成品利用工具包。
- JDK 与组件版本差异很大，同一写法在不同版本上结果可能不同，以官方发行说明为准。
- 【经验】从零到能独立完成常规 Java 题通常以月为单位，前两个阶段最枯燥也最关键。
- 更多通用学习资源见 [[安全学习资源体系总览]]。

## 关联

- 前置：[[PHP与JS与Java语法速览]]、[[Web-靶场索引资源]]
- 延伸：[[Java反序列化漏洞原理]]、[[Java组件漏洞-Shiro与Fastjson]]、[[内存马原理与检测]]、[[Java与PHP代码审计概览]]
- 总览：[[安全学习资源体系总览]]

## 来源

- 原创；参考 OWASP WebGoat（https://github.com/WebGoat/WebGoat）与 JavaSecCode（https://github.com/JoyChou93/JavaSecCode）两个公开项目的定位，链接可用性以官方页面为准。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：各靶场当前版本与链接可用性未核对
