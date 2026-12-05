---
title: DOM-clobbering攻击原理
aliases: [DOM Clobbering, DOM覆盖攻击, DOM篡改, 元素名覆盖全局变量]
direction: web
domains: [web]
topic: 客户端安全
difficulty: L4
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: 带有 id 或 name 属性的 HTML 元素会成为全局变量，攻击者注入此类元素可覆盖页面脚本依赖的对象，导致逻辑绕过或 XSS。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/技术, 难度/L4, DOM Clobbering, 全局变量, XSS]
keywords: [DOM Clobbering, id, name, window全局变量, named access, innerHTML, XSS]
prerequisites: ["[[XSS跨站脚本原理与利用]]", "[[浏览器安全模型]]"]
related: ["[[postMessage安全问题]]", "[[JavaScript原型链污染]]", "[[CTF-Web过滤绕过套路]]", "[[Web-题目解题模式]]"]
sources:
  - "原创"
  - "PortSwigger Research，DOM Clobbering strikes back（2020）"
  - "HTML Standard，The Window object（named access on the Window object）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-06-03
---

# DOM-clobbering攻击原理 (DOM Clobbering)

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】DOM 覆盖攻击（DOM Clobbering）利用的是浏览器的命名访问机制（Named Access）：页面中带有 `id` 或 `name` 属性的元素，会自动成为 `window` 对象上的同名属性。攻击者只要能向页面注入一小段 HTML（哪怕不允许脚本），就能「顶替」页面脚本依赖的某个对象，让脚本读到攻击者控制的值，进而绕过逻辑或触发跨站脚本（XSS）。

## 新手直觉理解

页面脚本就像一份写着「请找 `config` 这个人拿地址」的说明书。正常情况下 `config` 是程序自己创建的对象。但浏览器有个老习惯：页面上任何贴着「config」名牌的元素，都会被登记到同一个通讯录里。攻击者无法运行代码，却可以贴一块假名牌，让脚本去找他安排的人。

## 原理详解

### 命名访问如何发生

【事实】HTML 标准规定，`id` 为 `x` 的元素可以通过 `window.x` 访问；`name` 为 `y` 的元素也可以通过 `window.y` 访问。脚本中未声明的变量 `x` 会沿作用域链查找到 `window`，最终拿到这个元素。

### 构造嵌套属性

【事实】单个元素只能覆盖一层。要伪造 `config.baseUrl` 这样的两层结构，可利用「同名多个元素形成集合」的规则：

```html
<!-- 教学片段：仅演示 window.config.baseUrl 会指向该链接元素 -->
<a id="config"></a><a id="config" name="baseUrl" href="http://127.0.0.1:9999/x"></a>
```

【事实】当 `id="config"` 的元素有两个时，`window.config` 是一个 HTMLCollection，其中 `name="baseUrl"` 的元素可通过集合的命名属性访问，于是 `window.config.baseUrl` 得到一个 `<a>` 元素，它的字符串值是 `href` 属性。

### 危害类型

| 危害 | 触发条件 | 表现 |
|---|---|---|
| 逻辑绕过 | 脚本用 `if (window.isAdmin)` 判断权限 | 注入 `<a id=isAdmin>` 即为真值 |
| XSS | 脚本把被覆盖对象的属性写入 `innerHTML` | 控制写入的 HTML 片段 |
| 配置篡改 | 脚本从全局对象读取接口地址 | 请求被导向其他地址 |

## 方法与步骤

1. 找到注入点：允许写入部分 HTML 但过滤了脚本标签的位置。
2. 阅读页面脚本，寻找未声明就使用的全局变量，或对 `window.x` 的访问。
3. 确认该变量在脚本中被如何使用（布尔判断、取属性、写入页面）。
4. 按目标的层数构造元素：一层用 `id`，两层用「同名 id 加 name」，三层可用嵌套的 `<form>` 元素配合其子元素。
5. 在本地页面中验证：打开浏览器控制台，确认 `window.目标` 已指向注入的元素。

## 常见坑

- 【事实】部分 HTML 净化器会移除事件属性与脚本标签，但允许保留 `id` 与 `name`，因此净化通过不代表安全。
- 【经验】注入的元素被插入在脚本执行之后，脚本读取时元素尚不存在。
- 【经验】只尝试 `id`：`name` 属性同样参与命名访问，且是构造多层结构的必要条件。

## 检测与加固

- 检测信号：代码中存在对未声明全局变量的直接读取；渲染用户 HTML 时保留了 `id`、`name` 属性。
- 加固措施：所有变量显式声明，避免使用全局变量承载配置；读取全局对象前用类型检查确认其不是 DOM 元素；对用户提交的 HTML 在净化时移除 `id` 与 `name`。
- 等保 2.0 对应控制项：入侵防范、软件容错。

## 关联

- 前置：[[XSS跨站脚本原理与利用]]、[[浏览器安全模型]]
- 延伸：[[postMessage安全问题]]、[[JavaScript原型链污染]]
- 套路：[[CTF-Web过滤绕过套路]]、[[Web-题目解题模式]]

## 来源

- 原创；参考 PortSwigger Research 关于 DOM Clobbering 的研究文章与 WHATWG HTML Standard 中 Window 对象命名访问的定义。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：示例片段在各浏览器中的具体表现未实测，以 HTML 标准与浏览器实现为准

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
