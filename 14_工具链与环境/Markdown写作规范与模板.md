---
title: Markdown写作规范与模板
aliases: [Markdown Style Guide, Markdown syntax, Markdown模板, GFM, Markdown语法]
direction: toolchain
domains: [toolchain, security-basics]
topic: 效率与知识管理
difficulty: L1
type: resource
status: draft
verification: 未验证
origin: AI生成
summary: 知识库的 Markdown 只用 CommonMark 与 GFM 的常用语法，再加 Obsidian 双链与标注块；规则是一篇一个一级标题、标题不跳级、代码块标语言、表格单元格短、frontmatter 放元数据。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/工具链, 类型/资源, 难度/L1, Markdown, 写作规范, 模板]
keywords: [Markdown, GFM, CommonMark, frontmatter, callout, wikilink, 表格, 代码块]
tools: [Obsidian]
prerequisites: []
related: ["[[统一编写规范]]", "[[笔记模板与自动化脚本]]", "[[逆向-笔记写作规范]]", "[[赛后复盘方法与Writeup写作规范]]", "[[AI-Agent检索与切块规范]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-toolchain
version: 0.1
review_due: 2027-12-05
---

# Markdown写作规范与模板

> [!info] 本文适合谁
> 刚接触 Markdown、要按本库规范写笔记的人。难度 L1 ｜ 类型 资源 ｜ 字段要求以 [[统一编写规范]] 为准。

## 一句话结论

【经验】知识库的 Markdown 只用常用语法（标题、列表、表格、代码块、双链、引用），守四条规则：一篇一个一级标题、标题不跳级、代码块标语言、表格单元格写短。

## 新手直觉理解

Markdown 像用符号做的排版速记：`#` 是标题，`-` 是列表，三反引号围起来的是代码。文件本身是纯文本，任何编辑器都能打开。

## 适合谁

- 新手：先看下方语法速查表，够用为止。
- 写题解的人：套用文末模板。
- 给 AI 检索用的笔记：遵守自包含与结论先行，见 [[AI-Agent检索与切块规范]]。

## 内容概览

| 元素 | 写法 | 说明 |
|---|---|---|
| 标题 | `## 二级` 到 `#### 四级` | 一篇只有一个 `#` |
| 粗体 / 斜体 | `**粗体**` / `*斜体*` | — |
| 无序列表 | `- 项目` | 缩进两空格表示下级 |
| 有序列表 | `1. 项目` | — |
| 任务清单 | `- [ ] 待办` / `- [x] 完成` | — |
| 行内代码 | `` `命令` `` | — |
| 代码块 | 三反引号加语言名 | 【经验】必须标语言 |
| 表格 | `\| a \| b \|` 加分隔行 | 单元格写短 |
| 链接 | `[文字](URL)` | — |
| 双链 | `[[文件名]]` / `[[文件名\|显示文字]]` | 最短形式 |
| 引用 | `> 引用内容` | — |
| 标注块 | `> [!info] 标题` | Obsidian 扩展 |
| 分隔线 | `---` 单独一行 | — |
| 脚注 | `[^1]` | 可选 |

## 使用方式

- 【经验】中文与英文、数字之间留一个空格，易读且检索友好。
- 【经验】表格只放短字段，长解释改成列表。
- 【经验】代码块旁写明运行环境与工具版本，关键行加注释。
- 【事实】frontmatter 放在文件最开头，两条三横线之间写字段，供脚本读取。
- 模板中用尖括号标出待填项，用完删掉。

最小笔记模板：

```markdown
---
title: <与文件名相同>
aliases: [<英文名>, <缩写>]
direction: <方向编码>
domains: [<方向编码>]
topic: <二级主题>
difficulty: <L1-L5>
type: <类型编码>
status: draft
verification: 未验证
origin: AI生成
summary: <不超过 80 字的结论>
compliance: safe
mastery: 了解
priority: 中
tags: [方向/<名称>, 类型/<名称>, 难度/<L?>, <主题词>]
keywords: [<检索词>]
prerequisites: []
related: []
sources:
  - "原创"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
author: <编写者>
version: 0.1
---

# <文件名>

## 一句话结论

<结论先行，三到五行>

## 关联

- 延伸：<相关笔记的双链>

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
```

## 注意事项

- 【事实】表格单元格里出现竖线会截断表格，双链的别名竖线要写成 `\|`。
- 【事实】frontmatter 的值里有冒号加空格或井号时必须加双引号，否则整段失效。
- 【经验】不要用 HTML 标签排版，Agent 检索与导出工具兼容性差。
- 【经验】图片放 `_附件/` 并在下方写一行说明；首轮内容不插图。
- 【经验】列表项统一用 `- ` 加两个空格缩进，不混用制表符。

## 版本与验证

| 项目 | 内容 |
|---|---|
| 验证版本 | 未验证（参考 CommonMark 与 GFM 现行规范） |
| 验证日期 | — |
| 已知版本差异 | 标注块为 Obsidian 扩展语法，其他渲染器不识别 |
| 下次复审 | 2027-12-05（资源类 365 天） |

## 关联

- 延伸：[[统一编写规范]]、[[笔记模板与自动化脚本]]、[[逆向-笔记写作规范]]、[[赛后复盘方法与Writeup写作规范]]

## 来源

- 原创；参考 CommonMark 规范、GitHub Flavored Markdown 规范与 Obsidian 官方帮助的语法页面。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：模板未通过本库校验脚本实测；各渲染器对扩展语法的支持未实测
