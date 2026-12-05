---
title: PHP与Python反序列化利用
aliases: [PHP反序列化, Python反序列化, POP链, PHP对象注入, PHP Object Injection, pickle反序列化, pickle RCE]
direction: web
domains: [web]
topic: 文件与反序列化
difficulty: L3
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: PHP 在 unserialize 时调用魔术方法、Python 在 pickle 还原时执行 __reduce__ 指定的可调用对象；两者都只能用于可信数据。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/技术, 难度/L3, 反序列化, POP链, 魔术方法, pickle]
keywords: [PHP反序列化, unserialize, 魔术方法, POP链, PHP Object Injection, pickle, __reduce__, yaml.load]
prerequisites: ["[[PHP与JS与Java语法速览]]", "[[Python脚本能力基础]]"]
related: ["[[Phar与伪协议利用]]", "[[Java反序列化漏洞原理]]", "[[Python框架安全问题]]", "[[模型文件安全-pickle反序列化风险]]", "[[Web-代码审计类赛题解法]]"]
sources:
  - "原创"
  - "PHP 官方文档，序列化函数与魔术方法"
  - "Python 官方文档，pickle 模块"
  - "OWASP，PHP Object Injection"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-06-03
---

# PHP与Python反序列化利用 (Deserialization)

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】PHP 与 Python 的反序列化问题机理不同但结论相同：只要把不可信数据交给反序列化函数，就等于把「构造对象的过程」交给攻击者。PHP 在 `unserialize` 还原对象时会自动调用类的魔术方法（Magic Method），攻击者利用应用中已有类拼出 POP 链（Property-Oriented Programming，面向属性的编程）；Python 的 `pickle` 则允许数据直接指定「还原时调用哪个可调用对象」，危害更直接。

## 新手直觉理解

PHP 的序列化数据像一张「组装清单」，组装时某些零件会自动执行固定动作（魔术方法）；攻击者可以挑选零件并填写它们的属性，让动作一步步传下去。Python 的 pickle 清单更直接：清单上可以写「还原时请调用某函数并传入这些参数」。

## 原理详解

### PHP：魔术方法与 POP 链

| 魔术方法 | 触发时机 |
|---|---|
| `__destruct` | 对象被销毁时 |
| `__wakeup` | 反序列化完成时 |
| `__toString` | 对象被当作字符串使用时 |
| `__call` | 调用对象上不存在的方法时 |

【事实】POP 链的构造方法：从某个魔术方法出发，找到它调用的「属于另一个对象的属性」，再检查该属性所属类的可利用方法，依次延伸到敏感操作。链上的每个类都必须在反序列化时已经加载或可以自动加载。

### Python：pickle 的还原指令

【事实】`pickle` 协议中包含「查找全局可调用对象并调用」的指令，还原时会按数据中的指示执行。类可以通过定义 `__reduce__` 方法决定自己被序列化成什么指令。PHP 的入口除直接调用外还可能是 Phar 元数据与会话数据，见 [[Phar与伪协议利用]]。

## 方法与步骤

1. 找到反序列化入口：Cookie、请求体、缓存或文件内容中的序列化字符串。
2. PHP：列出所有带魔术方法的类，从魔术方法开始追踪调用；Python：确认加载函数是否来自 `pickle` 或不安全的加载方式。
3. 在本地构造最小对象，验证魔术方法或 `__reduce__` 确实被调用，再按链的顺序补齐各对象的属性直到到达终点。

最小演示：

```php
<?php
// 教学片段：仅观察 __destruct 被调用，不执行任何系统命令
class Demo {
    public $note = "default";
    public function __destruct() { echo "note: " . $this->note . "\n"; }
}
unserialize('O:4:"Demo":1:{s:4:"note";s:5:"world";}');
```

```python
import pickle

class Demo:
    def __reduce__(self):
        return (print, ("pickle-demo",))     # 还原时调用的函数与参数

pickle.loads(pickle.dumps(Demo()))           # 还原时执行 print("pickle-demo")
```

示例输出，未实测：`note: world` 与 `pickle-demo`。

## 常见坑

- 【经验】只盯着直接调用：PHP 的入口可能藏在 Phar、会话或框架缓存中；Python 的 `yaml.load` 与模型加载函数同样要检查。

## 检测与加固

- 检测信号：请求中出现 `O:<数字>:` 开头的 PHP 序列化特征或 pickle 的协议标记。
- 加固措施：不对外接收序列化数据，改用只含数据的格式；PHP 使用允许的类列表参数限制可还原的类；Python 不使用 `pickle` 处理不可信数据，`yaml` 使用安全加载器。
- 等保 2.0 对应控制项：入侵防范、软件容错、访问控制。

## 关联

- 前置：[[PHP与JS与Java语法速览]]、[[Python脚本能力基础]]
- 延伸：[[Phar与伪协议利用]]、[[Java反序列化漏洞原理]]、[[Python框架安全问题]]、[[模型文件安全-pickle反序列化风险]]、[[Web-代码审计类赛题解法]]

## 来源

- 原创；参考 PHP 与 Python 官方文档中序列化相关章节及 OWASP「PHP Object Injection」。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
