---
title: 网络工具箱-Burp与nmap速查
aliases: [Burp and nmap Cheat Sheet, Burp Suite, nmap速查, Burp速查]
direction: toolchain
domains: [toolchain, web]
topic: 网络工具箱
difficulty: L1
type: cheatsheet
status: draft
verification: 未验证
origin: AI生成
summary: nmap 负责找主机、端口与服务，Burp Suite 负责看与改 HTTP 流量；先 nmap 画出攻击面，再用 Burp 抓包、改包、重放，两者只对授权目标使用。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/工具链, 类型/速查, 难度/L1, Burp Suite, nmap, 网络工具]
keywords: [Burp Suite, nmap, Proxy, Repeater, Intruder, -sV, -sC, -oA, HTTP history]
tools: [Burp Suite Community, nmap]
prerequisites: ["[[抓包与代理工具配置]]"]
related: ["[[Burp-Suite使用指南]]", "[[nmap扫描使用指南]]", "[[扫描与爆破工具速查]]", "[[Web技术栈指纹识别]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-toolchain
version: 0.1
review_due: 2027-06-03
---

# 网络工具箱-Burp与nmap速查

> [!info] 本文适合谁
> 做 Web 题需要抓包改包、或需要快速摸清靶机开放端口的人。难度 L1 ｜ 类型 速查 ｜ 全部命令未实测，示例目标均为虚构地址，只对授权目标使用。

## 一句话结论

【经验】nmap 负责找主机、端口与服务，Burp Suite 负责看与改 HTTP 流量；先用 nmap 画出攻击面，再用 Burp 抓包、改包、重放。

## 新手直觉理解

nmap 像逐个敲门看哪扇门有人应；Burp 像坐在浏览器与网站之间的传话员，每句话都能先看一眼、改一改再传出去。

## 原理详解

- 【事实】nmap 通过发送探测包并根据响应判断主机存活、端口状态与服务版本。
- 【事实】Burp 作为 HTTP 代理工作，浏览器把请求发给它，它转发给服务器；解密 HTTPS 需要浏览器信任它的证书。
- 【经验】Burp 社区版免费，Intruder 模块有速率限制，日常做题够用。

## 速查表一：nmap

| 目标 | 命令 | 说明 |
|---|---|---|
| 主机存活 | `nmap -sn 192.0.2.0/24` | 不扫端口 |
| 默认 1000 端口 | `nmap 192.0.2.10` | 最常用 |
| 全端口 | `nmap -p- --min-rate 2000 192.0.2.10` | 提高速率 |
| 指定端口服务 | `nmap -sV -sC -p 80,443,8080 192.0.2.10` | 版本与默认脚本 |
| 综合探测 | `nmap -A -T4 192.0.2.10` | 含系统识别，需管理员 |
| 保存结果 | 加 `-oA result` | 生成三种格式 |
| 读目标文件 | `-iL targets.txt` | 一行一个目标 |

【事实】半连接扫描与系统识别需要管理员权限；Windows 安装包自带 Npcap。更多用法见 [[nmap扫描使用指南]]。

## 速查表二：Burp Suite

| 目标 | 操作 | 说明 |
|---|---|---|
| 安装 | 官网下载社区版 | 免费 |
| 配代理 | Proxy 设置监听 `127.0.0.1:8080` | 浏览器代理指向它 |
| 信任证书 | 浏览器经代理访问证书下载页安装 CA | 否则 HTTPS 报错 |
| 开关拦截 | Proxy → Intercept | 平时关闭，只看历史 |
| 看历史 | Proxy → HTTP history | 所有经过的请求 |
| 重放 | 选中请求 `Ctrl+R` → Repeater → Send | 手工改参数 |
| 批量 | 选中请求 `Ctrl+I` → Intruder | 社区版限速 |
| 编解码 | Decoder | URL、Base64 等 |
| 对比 | Comparer | 比较两次响应 |

详细流程见 [[Burp-Suite使用指南]]。

## 方法与步骤

1. 确认目标在书面授权范围内，见 [[授权测试Scope与测试规则]]。
2. `nmap -sn` 确认存活，再 `-p-` 找开放端口。
3. 对 Web 端口 `-sV -sC` 识别服务与框架。
4. 浏览器走 Burp 代理浏览站点，看历史理清参数。
5. 把可疑请求发到 Repeater 逐个验证。

## 示例（可复现）

```bash
nmap -sV -p 80,8080 192.0.2.10
# 示例输出，未实测：
# PORT     STATE SERVICE VERSION
# 80/tcp   open  http    nginx 1.18.0
# 8080/tcp open  http    Apache httpd 2.4.54
```

## 常见坑

- 【经验】浏览器不走代理，Burp 什么也看不到；确认代理与证书两步都做了。
- 【经验】拦截开关忘记关闭，页面一直转圈。
- 【经验】目标有防火墙时全显示被过滤，加 `-Pn` 把主机视为存活。
- 【经验】扫描速度拉满导致漏报，全端口扫描后再对开放端口慢扫一遍。
- 【经验】目录扫描与模板验证用专门工具，见 [[扫描与爆破工具速查]]。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证（参考 nmap 7.x、Burp Suite 社区版 2026-12） |
| 验证日期 | — |
| 已知版本差异 | Burp 新版界面把 Options 改名为 Settings，快捷键不变 |
| 下次复审 | 2027-06-03（速查类 180 天） |

## 关联

- 前置：[[抓包与代理工具配置]]
- 延伸：[[Burp-Suite使用指南]]、[[nmap扫描使用指南]]、[[扫描与爆破工具速查]]、[[Web技术栈指纹识别]]

## 来源

- 原创；参考 nmap 官方参考指南（Reference Guide）与 PortSwigger 官方 Burp Suite 文档入门章节。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测（nmap 各参数、Burp 快捷键与证书安装）
