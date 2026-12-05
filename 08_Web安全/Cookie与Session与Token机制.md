---
title: Cookie与Session与Token机制
aliases: [Cookie, Session, Token, JWT, JSON Web Token, 会话机制]
direction: web
domains: [web, cryptography]
topic: Web基础
difficulty: L2
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: Cookie 由浏览器按属性规则存储并回传；Session 把状态放在服务端只下发会话标识；Token 把状态编码进令牌并由签名防篡改。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/概念, 难度/L2, 会话管理, JWT]
keywords: [Set-Cookie, HttpOnly, SameSite, Secure, PHPSESSID, JSESSIONID, JWT, HS256]
prerequisites: ["[[HTTP协议详解]]"]
related: ["[[JWT结构与安全问题]]", "[[同源策略与CORS机制]]", "[[XSS跨站脚本原理与利用]]", "[[CSRF跨站请求伪造原理与防御]]"]
sources:
  - "原创"
  - "IETF RFC 7519（JWT）、RFC 6265（Cookie）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-12-05
---

# Cookie与Session与Token机制

## 一句话结论

【事实】Web 用「浏览器保存标识、服务端或令牌自身保存状态」来弥补 HTTP 的无状态：Cookie 是浏览器按属性规则存储并回传的小段数据，Session 把状态放在服务端、只下发一个会话标识，Token（典型为 JWT）把状态编码进令牌自身、由签名保证不可篡改。

## 新手直觉理解

三种机制对应三种「证明我是谁」的方式：Cookie 像前台发给你、每次都要出示的号码牌；Session 像前台的花名册，号码牌只是用来在花名册里找到你；Token 像一张盖了防伪章的门票，检票员不用查花名册，验章即可，但也因此很难在门票到期前作废它。

## 原理详解

### Cookie

【事实】服务器通过 `Set-Cookie` 响应头向浏览器下发 Cookie，浏览器之后对匹配的请求自动携带 `Cookie` 请求头。

```http
Set-Cookie: session_id=<REDACTED>; Path=/; Secure; HttpOnly; SameSite=Lax
```

| 属性 | 作用 |
|---|---|
| Domain、Path | 决定哪些请求会携带 |
| Expires、Max-Age | 有效期，缺省为浏览器关闭即失效 |
| Secure | 只通过 HTTPS 发送 |
| HttpOnly | 页面脚本无法读取 |
| SameSite | 限制跨站请求携带 |
| `__Host-` 前缀 | 必须同时具备 Secure、无 Domain、Path 为根路径 |

【事实】HttpOnly 可以降低脚本窃取会话标识的风险，是 [[XSS跨站脚本原理与利用]]的缓解手段之一；SameSite 是 [[CSRF跨站请求伪造原理与防御]]的核心防御之一。

### Session

【事实】服务端把用户状态保存在内存、文件或缓存中，浏览器只保存会话标识。【事实】PHP 的默认会话 Cookie 名是 `PHPSESSID`，Tomcat 的默认名是 `JSESSIONID`。会话在超时、用户登出或服务端销毁时失效。

### Token 与 JWT

【事实】JWT（JSON Web Token）由头部、载荷、签名三段组成，前两段是去除填充的 Base64URL 编码，可以直接解码阅读。

```python
import base64

def b64url_decode(s):                      # 按需补齐 Base64 填充
    return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))

print(b64url_decode("eyJhbGciOiJIUzI1NiJ9"))   # 某个 JWT 的头部，示例输出 {"alg":"HS256"}，未实测
```

【事实】HS256 使用对称密钥签名，RS256 使用私钥签名、公钥验签；JWT 默认只签名不加密，载荷内容任何人都能读到。JWT 的安全问题见 [[JWT结构与安全问题]]。

### 三者对比

| 项目 | Cookie | Session | JWT |
|---|---|---|---|
| 状态存放 | 浏览器 | 服务端 | 令牌自身 |
| 服务端能否即时撤销 | 删除即可 | 可以 | 较难 |
| 典型风险 | 被窃取 | 标识可预测或固定 | 密钥泄露、不设过期 |

## 方法与步骤

1. 【经验】拿到题目先在开发者工具的 Network 面板查看登录前后的 `Set-Cookie`，确认会话载体的名称与属性。
2. 【经验】发现请求头中有 `Authorization: Bearer` 开头的长字符串时，先解码前两段查看其中的字段。
3. 【经验】自己搭建靶场服务时，会话 Cookie 至少加上 HttpOnly、SameSite，HTTPS 环境再加 Secure。

## 示例（可复现）

```http
GET /profile HTTP/1.1
Host: example.com
Cookie: session_id=<REDACTED>
```

【事实】上述请求把会话标识带回服务器，服务器据此找到对应的登录状态；报文为示例，未实测。

## 进阶与边界

- 【经验】存放在浏览器本地存储中的 Token 不受 HttpOnly 保护，页面一旦被注入脚本即可被读取。
- 【经验】会话标识应当由密码学安全的随机数生成，避免使用可预测的编号。

## 常见坑

- 【经验】在页面脚本里读不到某个 Cookie，误以为它不存在；它很可能带有 HttpOnly。
- 【经验】把 JWT 当作加密手段，把敏感信息写进载荷。
- 【经验】用户登出后只清除了浏览器端，服务端会话仍然有效。

## 关联

- 前置：[[HTTP协议详解]]
- 延伸：[[JWT结构与安全问题]]、[[同源策略与CORS机制]]、[[XSS跨站脚本原理与利用]]、[[CSRF跨站请求伪造原理与防御]]

## 来源

- 原创；格式定义依据 IETF RFC 7519、RFC 6265 系列。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：Base64URL 解码示例与全部请求报文均未实测
