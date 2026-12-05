---
title: Java反序列化漏洞原理
aliases: [Java反序列化, Java Deserialization, readObject漏洞, 反序列化漏洞, Java原生反序列化]
direction: web
domains: [web]
topic: 文件与反序列化
difficulty: L4
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: ObjectInputStream 还原对象时会自动调用类的 readObject 等回调，攻击者用应用类路径上的类拼出调用链，让还原过程执行敏感操作。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Web安全, 类型/技术, 难度/L4, Java反序列化, readObject, Gadget链, JNDI]
keywords: [Java反序列化, ObjectInputStream, readObject, Gadget Chain, POP链, ysoserial, JNDI, ObjectInputFilter, JEP 290]
prerequisites: ["[[PHP与Python反序列化利用]]", "[[Java安全入门路线]]"]
related: ["[[Java组件漏洞-Shiro与Fastjson]]", "[[Log4j与Struts2经典漏洞分析]]", "[[Spring生态安全问题]]", "[[Java字节码逆向-JD-GUI与CFR]]", "[[Java与PHP代码审计概览]]"]
sources:
  - "原创"
  - "Java 官方文档，Serializable 接口与 ObjectInputFilter"
  - "JEP 290，Filter Incoming Serialization Data"
  - "FoxGlove Security，2015 年关于 Apache Commons Collections 反序列化问题的公开报告"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-web
version: 0.1
review_due: 2027-06-03
---

# Java反序列化漏洞原理 (Java Deserialization)

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

## 一句话结论

【事实】Java 原生反序列化的核心风险在于：`ObjectInputStream.readObject` 在还原对象时会自动执行类中定义的回调方法（`readObject`、`readResolve` 等），以及对象图构建过程中被间接触发的方法。攻击者可以把应用类路径上「彼此能串起来」的类拼成一条调用链（Gadget Chain），让「还原对象」这件事本身完成敏感操作。

## 新手直觉理解

反序列化像按一张「组装说明书」还原物件。说明书由攻击者提供，而工厂里许多零件在「被装上去」时会自动做点什么（转动、发声）。攻击者要做的不是闯进工厂，而是挑选一串零件，让它们按顺序完成一整套动作。

## 原理详解

### 还原过程中会执行什么

| 触发点 | 时机 | 攻击者能否利用 |
|---|---|---|
| 类的 `readObject` 等回调方法 | 还原该类对象时 | 若方法内部调用了可控对象的方法 |
| `equals`、`hashCode`、`compareTo`、`toString` | 把对象放入集合或比较时 | 常作为链条中的「自动触发点」 |

### 一条链的组成

【事实】公开的调用链通常由三部分构成：入口（反序列化时一定会被触发的对象）、中转（把一次调用转换为另一次调用的类）、终点（执行具体动作的类或方法）。

| 链的类型 | 终点 | 特点 |
|---|---|---|
| 仅触发网络解析 | 域名查询 | 无副作用，常用于验证是否存在漏洞 |
| 远程查找 | 通过目录接口加载远端对象 | 取决于远程类加载是否被允许 |

【经验】Java 环境对通过 Java 命名和目录接口（Java Naming and Directory Interface，JNDI）从远程加载类的限制随版本收紧，具体版本以官方公告为准。

## 方法与步骤

1. 找到反序列化入口：请求体、Cookie、消息队列、缓存中出现的序列化数据。
2. 确认应用使用的类库及其版本，判断是否存在已知的可用链。
3. 在本地靶场中先用「仅触发一次域名解析」的链验证入口确实会还原对象。
4. 结合题目提供的类或依赖构造最小调用链并观察结果；以公开研究资料为参考，不在本文提供生成工具。

最小演示（本地，观察还原时自动执行的回调）：

```java
// 教学片段：Demo 类的 readObject 会在还原时被自动调用
import java.io.*;

class Demo implements Serializable {
    private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
        in.defaultReadObject();
        System.out.println("readObject called");      // 仅打印
    }
}
```

示例输出，未实测：还原一个 Demo 对象后控制台出现 `readObject called`。

## 常见坑

- 【经验】把所有序列化数据都当成同一种格式：Java 原生序列化与各种跨语言格式是不同体系。
- 【经验】只关注命令执行：仅触发网络解析或文件写入的链同样说明漏洞存在，且更适合在报告中作为证据。

## 检测与加固

- 检测信号：流量中出现 Java 原生序列化格式的数据且流向原本不应接收对象的接口；应用日志中出现反序列化过滤器的拒绝记录。
- 加固措施：不对外暴露原生反序列化入口；跨进程数据改用不含类型信息的格式；必须使用原生序列化时配置序列化过滤器，只允许必要的类；移除类路径中不需要的、含已知调用链的依赖库；关闭或限制远程类加载。
- 等保 2.0 对应控制项：入侵防范、访问控制、软件容错。

## 关联

- 前置：[[Java安全入门路线]]、[[PHP与Python反序列化利用]]
- 延伸：[[Java组件漏洞-Shiro与Fastjson]]、[[Log4j与Struts2经典漏洞分析]]、[[Spring生态安全问题]]
- 工具与方法：[[Java字节码逆向-JD-GUI与CFR]]、[[Java与PHP代码审计概览]]

## 来源

- 原创；参考 Java 官方文档中序列化相关章节与 JEP 290。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：示例代码与输出均未实测

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
