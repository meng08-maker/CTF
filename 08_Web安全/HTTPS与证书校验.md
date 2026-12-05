---
title: HTTPS与证书校验
aliases: [HTTPS, HTTP Secure, HTTP over TLS, TLS, 安全超文本传输协议]
direction: web
domains: [web, cryptography]
topic: Web基础
difficulty: L2
type: concept
status: draft
verification: 未验证
origin: AI生成
summary: HTTPS 把 HTTP 报文放进 TLS 加密通道，浏览器通过证书链签名、有效期、域名匹配、吊销状态四项校验确认服务器身份。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/概念, 难度/L2, HTTPS, 数字证书, TLS]
keywords: [TLS, X.509, SAN, OCSP, HSTS, openssl, verify, 证书链]
prerequisites: ["[[HTTP协议详解]]"]
related: ["[[TLS握手过程详解]]", "[[X.509证书与证书链]]", "[[Burp-Suite使用指南]]", "[[抓包与代理工具配置]]"]
sources:
  - "原创"
  - "IETF RFC 8446（TLS 1.3）、RFC 6797（HSTS）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-12-05
---

# HTTPS与证书校验

## 一句话结论

【事实】HTTPS 是把 HTTP 报文放进 TLS（Transport Layer Security，传输层安全）加密通道中传输；浏览器通过「证书链签名、有效期、域名匹配、吊销状态」四项校验确认服务器身份，任何一项失败都应当中断连接。

## 新手直觉理解

HTTPS 像通过密封管道递文件：密封（加密）保证路上没人偷看或篡改；对方出示的「加盖公章的工作证」（证书）证明对方确实是你要找的人。工作证上的公章要能一级一级追溯到权威机构（根证书），证件上的单位名称要与本人一致（域名匹配），而且没有过期、没有被公告作废。

## 原理详解

### TLS 提供的三项保障

| 保障 | 含义 | 实现方式 |
|---|---|---|
| 机密性 | 内容不被第三方读取 | 对称加密 |
| 完整性 | 内容不被篡改 | 认证加密或消息认证码 |
| 身份认证 | 对方确实是目标站点 | 证书与数字签名 |

【事实】TLS 1.3 定义于 2018 年发布的 RFC 8446，常规握手只需一次往返，并默认使用临时密钥交换以获得前向保密。握手细节见 [[TLS握手过程详解]]。

### 证书里有什么

【事实】HTTPS 证书采用 X.509 版本 3 格式，关键字段如下。

| 字段 | 含义 |
|---|---|
| Subject | 证书持有者 |
| Issuer | 签发机构 |
| SAN | 证书适用的域名列表 |
| Validity | 生效与失效时间 |
| 公钥 | 用于验证签名 |
| 签名 | 由签发机构私钥生成 |

【事实】域名匹配以使用者备用名称（Subject Alternative Name，SAN）为准；Chrome 自 58 版起不再信任只有通用名称（Common Name，CN）而没有 SAN 的证书。证书层级见 [[X.509证书与证书链]]。

### 证书校验四步

1. 【事实】验签：浏览器用上级证书的公钥验证当前证书的签名，一直追溯到操作系统或浏览器内置的根证书。
2. 【事实】有效期：当前时间必须落在 Validity 区间内。
3. 【事实】域名匹配：访问的主机名必须出现在 SAN 中。
4. 【事实】吊销状态：通过证书吊销列表（Certificate Revocation List，CRL）或在线证书状态协议（Online Certificate Status Protocol，OCSP）确认证书未被吊销。

## 方法与步骤

- 【经验】浏览器中点击地址栏的锁图标可以查看证书的签发者、有效期与 SAN。
- 【经验】命令行检查证书链：

```bash
openssl s_client -connect example.com:443 -servername example.com
# 输出中的 Verify return code 为 0 表示校验通过（示例说明，未实测）
```

## 示例（可复现）

```python
import requests

requests.get("https://example.com/")                # 默认校验证书链与域名
requests.get("https://example.com/", verify=False)   # 关闭校验，仅限本地自签名靶场
```

【经验】关闭校验的写法会触发 `InsecureRequestWarning` 警告，示例行为未实测。

## 进阶与边界

- 【事实】HTTP 严格传输安全（HTTP Strict Transport Security，HSTS）定义于 RFC 6797，服务器通过响应头要求浏览器在有效期内只用 HTTPS 访问，可防御降级到明文的剥离攻击。
- 【经验】证书固定在客户端写死期望的公钥或哈希，可抵抗被信任的中间人证书，但更换证书时需要同步更新客户端。

## 常见坑

- 【经验】把 `verify=False` 或 curl 的 `-k` 参数留在代码里，等于放弃了身份认证。
- 【经验】为抓包把代理工具的根证书装进系统信任库后，任何持有该根证书私钥的程序都可能被中间人；测试结束后应删除。
- 【经验】自签名证书在 curl 中会报证书校验失败（退出码 60），这是预期行为而不是故障。

## 关联

- 前置：[[HTTP协议详解]]
- 延伸：[[TLS握手过程详解]]、[[X.509证书与证书链]]、[[抓包与代理工具配置]]、[[Burp-Suite使用指南]]

## 来源

- 原创；协议依据 IETF RFC 8446、RFC 6797 与 X.509 证书格式标准。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：openssl 与 requests 的全部示例命令及输出均未实测
