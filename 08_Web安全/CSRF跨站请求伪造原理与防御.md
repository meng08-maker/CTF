---
title: CSRF跨站请求伪造原理与防御
aliases: [CSRF, 跨站请求伪造, Cross-Site Request Forgery, XSRF, Session Riding, 跨站请求伪造攻击]
direction: web
domains: [web]
topic: 客户端安全
difficulty: L2
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: 浏览器会自动附带 Cookie，第三方页面因此能替已登录用户发起请求；防御靠 CSRF Token、SameSite 属性与 Origin 校验三者配合。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/概念, 难度/L2, CSRF, SameSite, CSRF Token]
keywords: [CSRF, XSRF, SameSite, CSRF Token, Origin, Sec-Fetch-Site, Double Submit Cookie]
prerequisites: ["[[Cookie与Session与Token机制]]", "[[同源策略与CORS机制]]"]
related: ["[[XSS跨站脚本原理与利用]]", "[[点击劫持攻击原理与防御]]", "[[OAuth与SSO安全风险]]", "[[Burp-Suite使用指南]]", "[[Web-靶场索引资源]]"]
sources:
  - "原创"
  - "OWASP Cheat Sheet Series，Cross-Site Request Forgery Prevention Cheat Sheet"
  - "RFC 6265bis，Cookies: HTTP State Management Mechanism（SameSite 属性定义）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-12-05
---

# CSRF跨站请求伪造原理与防御 (Cross-Site Request Forgery)

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】跨站请求伪造（Cross-Site Request Forgery，CSRF）利用的是「浏览器对每个请求自动附带 Cookie」这一机制：用户已登录某站点时，若被诱导打开第三方页面，该页面就能以用户的身份向站点发送请求。CSRF 的核心条件是「Cookie 自动携带 + 请求可由第三方页面构造」，所以防御必须让请求携带只有本站页面才知道的信息，或阻止 Cookie 在跨站请求中发送。

## 新手直觉理解

网站的登录凭证（Cookie）像一张门禁卡，刷卡时不看持卡人是谁，只看卡。攻击者偷不走卡，但可以在自己的房间里放一个「自动帮你刷卡」的装置：你一进门，它就以你的卡向目标站点发出请求。服务器只看到「有效卡 + 请求」，分不出是否本人发起。

## 原理详解

### 成因的两个条件

1. 身份凭证由浏览器自动携带：会话 Cookie 存放在浏览器中，对目标域名的任何请求都会自动带上。
2. 请求可由第三方页面构造：HTML 表单可以在跨站页面中自动提交，图片、链接、脚本标签也能触发 GET 请求。

【事实】浏览器的同源策略（Same-Origin Policy）限制的是「读取响应」，不限制「发送请求」，因此跨站表单提交始终可行；这正是 CSRF 与 XSS 的根本区别，见 [[同源策略与CORS机制]]。

### 攻击面与影响

| 影响类型 | 说明 | 举例 |
|---|---|---|
| 状态修改 | 改密码、改绑定邮箱、发帖、下单 | 诱导用户提交改密表单 |
| 登录 CSRF | 把受害者登录到攻击者账号 | 后续行为被攻击者看到 |

## 方法与步骤（本地靶场复现）

1. 在本地靶场（如 DVWA 的 CSRF 页面，地址 `http://127.0.0.1/`）登录账号 A。
2. 在同一浏览器的另一个标签页打开攻击页 `http://127.0.0.1:8080/csrf.html`。
3. 观察靶场中账号 A 的密码是否被修改。

最小演示页面（仅指向本地 8080 端口）：

```html
<form action="http://127.0.0.1:8080/vulnerabilities/csrf/" method="GET">
  <input type="hidden" name="password_new" value="newpass">
  <input type="hidden" name="password_conf" value="newpass">
  <input type="hidden" name="Change" value="Change">
</form>
<script>document.forms[0].submit();</script>
```

示例输出，未实测：靶场提示密码已修改。

## 常见坑

- 【经验】校验 Referer 时写成「包含某字符串」：`https://notexample.com` 也包含 `example.com`，应比较完整主机名。
- 【经验】把 SameSite 当作唯一防线：它无法防御同站子域名下的攻击页面，也受浏览器实现差异影响。

## 检测与加固

- 检测信号：状态修改请求的 `Origin` 头或 `Sec-Fetch-Site` 头取值异常（如 `cross-site`）。
- 加固措施：
  1. 状态修改接口校验 CSRF Token（同步器模式或双提交 Cookie 模式）。
  2. 会话 Cookie 设置 `SameSite=Lax` 或 `Strict`；必须跨站携带时才用 `SameSite=None`，并同时设置 `Secure`。
  3. 服务端校验 `Origin` 或 `Referer` 的完整主机名。
- 等保 2.0 对应控制项：身份鉴别、访问控制、入侵防范。

## 关联

- 前置：[[Cookie与Session与Token机制]]、[[同源策略与CORS机制]]
- 延伸：[[XSS跨站脚本原理与利用]]、[[点击劫持攻击原理与防御]]、[[OAuth与SSO安全风险]]
- 工具与靶场：[[Burp-Suite使用指南]]、[[Web-靶场索引资源]]

## 来源

- 原创；参考 OWASP Cheat Sheet Series「Cross-Site Request Forgery Prevention」。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：示例表单与靶场路径均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
