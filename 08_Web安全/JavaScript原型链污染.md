---
title: JavaScript原型链污染
aliases: [原型链污染, Prototype Pollution, 原型污染, Prototype Chain Pollution, __proto__污染]
direction: web
domains: [web]
topic: 客户端安全
difficulty: L4
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: 递归合并用户 JSON 时若不拦截 __proto__ 等键，攻击者可给 Object.prototype 添加属性，影响所有对象，进而触发逻辑绕过、XSS 或服务端代码执行。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/技术, 难度/L4, 原型链污染, Prototype Pollution, Node.js]
keywords: [Prototype Pollution, 原型链, __proto__, constructor.prototype, deep merge, Node.js, Object.create]
prerequisites: ["[[XSS跨站脚本原理与利用]]", "[[Node.js安全问题]]"]
related: ["[[DOM-clobbering攻击原理]]", "[[postMessage安全问题]]", "[[SSTI模板注入原理与利用]]", "[[Web-题目解题模式]]"]
sources:
  - "原创"
  - "PortSwigger Research，Server-side prototype pollution（系列文章）"
  - "OWASP Cheat Sheet Series，Prototype Pollution Prevention Cheat Sheet"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-06-03
---

# JavaScript原型链污染 (Prototype Pollution)

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】原型链污染（Prototype Pollution）的成因是：程序把用户可控的键名递归写入对象，且没有拦截 `__proto__`、`constructor` 等特殊键，攻击者因此可以给 `Object.prototype` 添加任意属性。此后所有普通对象都会「凭空多出」这些属性，程序中依赖「属性不存在」的判断随之失效。

## 新手直觉理解

每个对象都像一张表格，自己没填的格子会去「公共模板」上抄。原型链污染就是趁程序往表格里抄内容时，把一行字写进了公共模板，之后所有新表格都会带上这一行，而程序往往以为「这行没人填过」。

## 原理详解

### 两个入口键

| 键 | 效果 |
|---|---|
| `__proto__` | 直接指向对象的原型，向其写入等于修改原型 |
| `constructor.prototype` | 通过构造函数找到原型，效果相同 |

### 哪些代码会触发

【事实】`JSON.parse` 本身只会创建一个名为 `__proto__` 的自有属性，不会污染原型。真正发生污染的是后续把这些键「原样复制」到其他对象的代码，典型是深合并（Deep Merge）函数、按路径赋值的工具函数、把查询字符串解析成嵌套对象并合并默认值的逻辑。

### 危害类型

| 危害 | 原理 | 典型场景 |
|---|---|---|
| 逻辑绕过 | 权限判断读取了被污染的属性 | `if (user.isAdmin)` 对新对象为真 |
| XSS | 模板拼接时遍历到被污染的属性 | 为生成的标签添加了事件属性 |
| 服务端代码执行 | 某些库在合并选项时把污染属性传给敏感接口 | 模板引擎编译选项、子进程环境 |

## 方法与步骤

1. 找到接收嵌套 JSON、查询字符串或配置文件并执行合并的接口。
2. 提交含有 `__proto__` 键的对象，观察服务端是否接受（有些解析器会直接拒绝）。
3. 寻找「gadget」，即程序中读取一个通常不存在的属性并用于敏感位置的代码，并在本地最小页面中验证合并后该属性是否出现。

最小演示（Node.js，仅设置一个无害属性）：

```javascript
// 教学片段：有缺陷的深合并，未拦截 __proto__
function merge(target, src) {
  for (const key in src) {
    if (src[key] && typeof src[key] === 'object') {
      target[key] = merge(target[key] || {}, src[key]);   // key 为 __proto__ 时写入的是 Object.prototype
    } else {
      target[key] = src[key];
    }
  }
  return target;
}
const input = JSON.parse('{"__proto__":{"demoFlag":true}}');
merge({}, input);
console.log({}.demoFlag);                                  // 所有对象都被影响
```

示例输出，未实测：`true`。

## 常见坑

- 【经验】服务端原型链污染需要同时存在「会被合并的输入」与「读取意外属性的 gadget」，评估时应分别记录。
- 【经验】只测试 `__proto__`：部分库拦截了该键但遗漏了 `constructor`。

## 检测与加固

- 检测信号：请求体或参数中出现 `__proto__`、`constructor`、`prototype` 作为键名。
- 加固措施：解析用户输入时拒绝或删除 `__proto__`、`constructor`、`prototype` 键；使用 `Object.create(null)` 创建无原型对象；合并逻辑只复制白名单字段，不递归复制任意键；升级存在问题的依赖库。
- 等保 2.0 对应控制项：入侵防范、软件容错、配置管理。

## 关联

- 前置：[[XSS跨站脚本原理与利用]]、[[Node.js安全问题]]
- 延伸：[[DOM-clobbering攻击原理]]、[[postMessage安全问题]]、[[SSTI模板注入原理与利用]]

## 来源

- 原创；参考 PortSwigger Research 关于原型链污染的系列文章与 OWASP 相关速查表。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：示例代码与输出均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
