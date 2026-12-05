---
title: Android-四大组件暴露原理与检测
aliases: [Android四大组件暴露, 组件导出风险, exported组件暴露, Component Exposure, Android组件安全]
direction: emerging
domains: [emerging]
topic: 移动安全
difficulty: L3
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: 组件能否被外部应用调用由 exported 标志与权限校验共同决定，导出却不校验调用方就把内部能力变成任意应用的入口。
compliance: ctf
mastery: 未学
priority: 低
tags: [方向/新兴领域, 类型/概念, 难度/L3, Android, 组件暴露]
keywords: [exported, Activity, Service, BroadcastReceiver, ContentProvider, dumpsys, Intent]
prerequisites: ["[[Android-DEX与Smali逆向基础]]"]
related: ["[[Android-Frida-Hook原理与检测]]", "[[OWASP-Mobile-Top10漏洞清单]]", "[[移动-安全靶场与测试环境]]", "[[权限逻辑漏洞原理]]"]
cve: ["CVE-2020-0096"]
sources:
  - "Android 开发者文档：清单文件中 android:exported 的说明（在 developer.android.com 检索 exported）"
  - "NVD CVE-2020-0096 https://nvd.nist.gov/vuln/detail/CVE-2020-0096"
created: 2026-12-06
updated: 2026-12-06
author: kb-writer-emerging
version: 0.1
review_due: 2027-12-06
---

# Android-四大组件暴露原理与检测

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】Android 应用之间通过意图（Intent）互相调用，四大组件能否被其他应用启动或读写，由清单文件（AndroidManifest）里的 `android:exported` 标志与权限声明共同决定。组件被导出却不校验调用方，等于把内部能力变成了任意应用的入口。排查顺序是列导出组件、核对权限与输入校验、在靶场 App 上验证。

## 新手直觉理解

把应用想成一栋楼：活动是前台的门，服务是后台作业间，广播接收器是传达室，内容提供器是档案柜。`exported` 就是「是否挂牌对外」。挂了牌却不查证件，任何路人都能进去。

## 原理详解

### 四类组件与暴露含义

| 组件 | 作用 | 导出后的典型风险 |
|---|---|---|
| 活动（Activity） | 一个界面 | 被直接拉起进入内部界面 |
| 服务（Service） | 后台长任务 | 被未授权启动后台逻辑 |
| 广播接收器（BroadcastReceiver） | 接收系统或应用事件 | 收到伪造广播触发逻辑 |
| 内容提供器（ContentProvider） | 对外共享数据 | 被未授权读写数据 |

- 【事实】不带意图过滤器（IntentFilter）的组件默认不导出。
- 【事实】带意图过滤器且未显式声明时，旧版本系统默认导出。
- 【事实】目标版本为 Android 12 及以上的应用，带意图过滤器的组件必须显式声明 `exported`，否则无法安装。
- 【事实】`exported=false` 不是绝对隔离，同 UID 应用与系统级权限的调用方仍可访问。

### 暴露的成因

1. 开发阶段为方便调试把组件设为可导出，发布时忘记收回。
2. 组件必须有对外入口，却没有在代码里校验调用方身份。
3. 权限声明了保护级别却用了普通权限（normal），任何应用申请即可获得。
4. 内容提供器按 URI 开放，但未实现按记录的访问控制。

### 相关公开漏洞

- 【事实】CVE-2020-0096 是系统任务管理组件的缺陷，公开名称 StrandHogg 2.0，与活动亲和性有关，可使恶意应用冒充其他应用的界面；细节以 NVD 为准。

## 方法与步骤

1. 取得测试 App 的清单文件，找出全部组件及其 `exported` 值与权限声明。
2. 对每个导出组件阅读处理逻辑：是否校验调用方、是否信任外部传入的参数。
3. 用系统诊断命令在测试设备上核对实际状态。
4. 在靶场 App 上用最小示例验证影响范围，并记录证据。

```bash
# 环境：测试设备或模拟器已通过 adb 连接；以下为只读诊断命令，示例输出，未实测
adb shell dumpsys package com.example.demo   # 查看包内组件及导出状态
adb logcat | grep -i "Permission Denial"      # 观察被系统拒绝的跨应用调用
```

## 检测与加固

### 检测信号

- 清单文件中出现导出且无权限保护的活动、服务、广播接收器。
- 日志中出现对本应用组件的大量外部调用，来源包名与预期不符。
- 内容提供器的访问日志里出现陌生的调用方 UID。

### 加固措施

- 无对外需求的组件一律设为不导出。
- 必须导出的组件加权限校验，敏感操作使用签名级权限。
- 导出组件对所有入参做白名单校验，不把外部数据直接用于文件路径或数据库拼接。
- 内容提供器实现按记录的访问控制，不依赖 URI 的不可猜测性。
- 发布前用组件导出扫描复查一遍，测试环境见 [[移动-安全靶场与测试环境]]。

### 等保 2.0 对应控制项

- 访问控制、入侵防范、安全审计。

## 进阶与边界

- 【经验】组件暴露本身是功能需要，判定为漏洞的条件是「导出且缺校验并造成越权影响」。
- 运行时观察组件调用可配合 [[Android-Frida-Hook原理与检测]]，但只用于自有应用或靶场 App。

## 常见坑

- 【经验】只看清单文件不看代码：有的组件运行时才注册，清单里没有记录。
- 【经验】把「有权限声明」当成安全：普通级权限不构成有效约束。

## 关联

- 前置：[[Android-DEX与Smali逆向基础]]
- 延伸：[[Android-Frida-Hook原理与检测]]、[[OWASP-Mobile-Top10漏洞清单]]、[[移动-安全靶场与测试环境]]、[[权限逻辑漏洞原理]]

## 来源

- Android 开发者文档：清单文件 `android:exported` 说明与 Android 12 行为变更页面。
- NVD CVE-2020-0096：https://nvd.nist.gov/vuln/detail/CVE-2020-0096

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：诊断命令的输出与各版本默认值均未在设备上核对，以官方文档为准

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
