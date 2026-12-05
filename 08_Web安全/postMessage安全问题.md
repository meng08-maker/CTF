---
title: postMessage安全问题
aliases: [postMessage, window.postMessage, 跨文档消息传递, Cross-Document Messaging, postMessage劫持]
direction: web
domains: [web]
topic: 客户端安全
difficulty: L3
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: postMessage 让跨窗口通信成为可能，但接收方若不校验 origin 就信任数据，或发送方用星号作为目标来源，就会造成 XSS 与数据泄露。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/技术, 难度/L3, postMessage, origin校验, iframe]
keywords: [postMessage, MessageEvent, origin, targetOrigin, addEventListener, iframe, DOM XSS]
prerequisites: ["[[同源策略与CORS机制]]", "[[XSS跨站脚本原理与利用]]"]
related: ["[[DOM-clobbering攻击原理]]", "[[点击劫持攻击原理与防御]]", "[[JavaScript原型链污染]]", "[[浏览器安全模型]]", "[[Burp-Suite使用指南]]"]
sources:
  - "原创"
  - "MDN Web Docs，Window.postMessage()"
  - "HTML Standard，Cross-document messaging（WHATWG）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-06-03
---

# postMessage安全问题 (window.postMessage)

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】`window.postMessage()` 是浏览器提供的跨窗口消息接口，用于让不同源的页面之间安全传递数据。安全性完全依赖两处约定：发送方必须指定准确的目标来源（targetOrigin），接收方必须校验事件来源（`event.origin`）再处理数据。任何一处偷懒，都会变成跨站脚本（XSS）或敏感数据泄露。

## 新手直觉理解

postMessage 像公司之间的内部信箱：任何人都能投信。收件人如果「见信就拆、照做」，外人也能投信冒充指令。正确做法是先核对寄件单位（`origin`），再检查信的格式（`event.data` 结构）。

## 原理详解

### 接口与事件对象

【事实】接收方通过 `window.addEventListener('message', handler)` 收到事件，事件对象包含三个关键属性：`data`（消息内容）、`origin`（发送页面的协议、主机与端口）、`source`（发送窗口的引用）。`origin` 由浏览器根据发送页面的实际来源填充，无法伪造。

### 两类缺陷

| 缺陷位置 | 错误写法 | 后果 |
|---|---|---|
| 接收方 | 不检查 `event.origin`，或只检查 `event.source` | 任意站点可向页面注入数据 |
| 接收方 | 把 `event.data` 直接写入 `innerHTML` 或 `eval` | 任意站点可执行脚本 |
| 发送方 | `targetOrigin` 写成 `'*'` | 任何能嵌入该页面的站点都能读到消息 |

### 常见的错误校验

| 错误写法 | 为什么不安全 |
|---|---|
| `event.origin.includes('example.com')` | `notexample.com` 同样匹配 |

## 方法与步骤（本地靶场复现）

1. 在 `http://127.0.0.1:8000` 启动一个包含消息监听器的页面。
2. 在 `http://127.0.0.1:8001` 启动另一个页面，用 `window.open` 或 iframe 打开前者。
3. 从第二个页面向前者发送消息，观察前者是否处理；再换成任意第三方页面发送，对比结果。

最小漏洞与修复对照：

```javascript
// 有缺陷：不校验来源，且把数据直接写进页面
window.addEventListener('message', (e) => {
  document.getElementById('box').innerHTML = e.data.html;   // 任意站点可注入 HTML
});

// 修复：先精确校验 origin，再以纯文本写入
window.addEventListener('message', (e) => {
  if (e.origin !== 'http://127.0.0.1:8001') return;
  document.getElementById('box').textContent = String(e.data);
});
```

## 常见坑

- 【经验】端口不同即视为不同源，校验 `origin` 时必须带上协议与端口。
- 【经验】在代码里搜索 `postMessage` 只看发送方：接收方的监听器才是主要风险点。
- 【经验】用正则表达式匹配 `origin` 时未转义点号，会匹配到非预期来源。

## 检测与加固

- 检测信号：代码审计发现 `addEventListener('message'` 的处理函数中没有 `origin` 比较；页面中出现 `postMessage(..., '*')`。
- 加固措施：接收方精确比对 `origin`；对 `event.data` 做类型与结构校验；以纯文本方式写入页面；发送方明确指定目标来源。
- 等保 2.0 对应控制项：入侵防范、软件容错、安全审计。

## 关联

- 前置：[[同源策略与CORS机制]]、[[XSS跨站脚本原理与利用]]
- 延伸：[[DOM-clobbering攻击原理]]、[[JavaScript原型链污染]]、[[点击劫持攻击原理与防御]]
- 背景：[[浏览器安全模型]]

## 来源

- 原创；参考 MDN「Window.postMessage()」与 HTML 标准中的跨文档消息章节。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：示例代码与本地复现步骤均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
