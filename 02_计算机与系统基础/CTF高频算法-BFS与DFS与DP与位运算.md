---
title: CTF高频算法-BFS与DFS与DP与位运算
aliases: [BFS, DFS, Dynamic Programming, Bit Manipulation, 广度优先搜索, 深度优先搜索, 动态规划]
direction: cs-fundamentals
domains: [cs-fundamentals, misc, reverse-engineering]
topic: 数据结构与算法
difficulty: L2
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: BFS 求无权最短步数、DFS 求所有方案、DP 靠状态转移避免重复计算、位运算做集合压缩与状态标记，四者是 CTF 编程题的通用工具。
compliance: safe
mastery: 了解
priority: 中
tags: [方向/计算机基础, 类型/技术, 难度/L2, BFS, 动态规划, 位运算]
keywords: [BFS, DFS, 01背包, 状态压缩, lowbit, heapq, collections.deque]
prerequisites: ["[[树与图遍历算法]]", "[[排序与查找及复杂度分析]]"]
related: ["[[逆向-迷宫与图搜索类题目]]", "[[Python脚本能力基础]]", "[[Python批处理解题技巧]]", "[[线性结构-数组与链表与栈与队列]]"]
sources:
  - "原创"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-cs-fundamentals
version: 0.1
review_due: 2027-06-03
---

# CTF高频算法-BFS与DFS与DP与位运算

> [!info] 本文适合谁
> 难度 L2 ｜ 类型 技术 ｜ 前置：[[树与图遍历算法]] ｜ 适合做 Misc 编程题与逆向迷宫题需要写小脚本求解的读者。

## 一句话结论

BFS 配队列求无权图最少步数，DFS 配递归枚举所有方案，动态规划（Dynamic Programming，DP）用「状态 + 转移 + 初值」消除重叠子问题，位运算把小集合压进一个整数。四者的共同前提是先把题目抽象成状态与转移。

## 新手直觉理解

BFS 像水波纹一圈圈扩散，DFS 像走迷宫走到底再回头；DP 像填表格，每一格只算一次并记下来；位运算像一排开关，一个整数表示 32 到 64 个开关的状态。

## 原理详解

- 【事实】BFS 用 `collections.deque`，每步代价相同即可当最短路；双向 BFS 从起点终点同时扩展，状态数减少约一个数量级。
- 【事实】DFS 可用递归或显式栈；回溯要做「选择 → 递归 → 撤销」。
- 【事实】DP 的条件是最优子结构与无后效性。写法顺序是定义状态、写出转移方程、确定计算顺序（滚动数组时逆序遍历容量）、定边界值。
- 【事实】位运算速记：`x & 1` 取最低位，`x >> k` 取第 k 位，`1 << k` 造掩码，`x & -x` 取最低位的 1，`x & (x - 1)` 去掉最低位的 1（可用来数 1 的个数）。

## 方法与步骤

解题时的选择顺序：

- 求最少步数、操作次数 → BFS 或 DP。
- 求方案数、输出所有路径 → DFS 或 DP 计数。
- 状态含「已用过哪些物品」且数量不超过约 20 → 状态压缩 DP。
- 需要按优先级取当前最优 → `heapq`。

## 示例（可复现）

运行环境：Python 3.10。两个模板：迷宫最短步数与 0-1 背包。

```python
# bfs_knapsack.py
from collections import deque

def shortest_path(grid, start, goal):
    """grid: 二维列表，0 可走 1 是墙；返回最少步数，不可达返回 -1"""
    rows, cols = len(grid), len(grid[0])
    dist = {start: 0}
    q = deque([start])
    while q:
        r, c = q.popleft()
        if (r, c) == goal:
            return dist[(r, c)]
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and not grid[nr][nc] and (nr, nc) not in dist:
                dist[(nr, nc)] = dist[(r, c)] + 1
                q.append((nr, nc))
    return -1

def knapsack01(weights, values, cap):
    """0-1 背包：dp[j] 为容量 j 时的最大价值"""
    dp = [0] * (cap + 1)
    for w, v in zip(weights, values):
        for j in range(cap, w - 1, -1):     # 必须逆序，保证每件只取一次
            dp[j] = max(dp[j], dp[j - w] + v)
    return dp[cap]

grid = [[0, 0, 1], [1, 0, 0], [0, 0, 0]]
print(shortest_path(grid, (0, 0), (2, 2)))   # 示例输出，未实测：4
print(knapsack01([2, 1, 3], [3, 2, 4], 4))  # 示例输出，未实测：6
```

【经验】背包容量循环若写成升序，物品会被重复选取，变成完全背包，是最常见的错误。

【事实】一秒约执行 10⁶ 到 10⁷ 次简单 Python 运算，状态数超过 10⁷ 时应改用 C 或优化状态。逆向迷宫题的通用做法见 [[逆向-迷宫与图搜索类题目]]。

## 进阶与边界

- 优先队列 BFS（Dijkstra）适用带权图。
- 【事实】连通块计数、岛屿数量、树直径常用 DFS 或并查集。
- 位运算做集合：用 `frozenset` 与 `&`、`|` 运算等价于整数掩码，掩码更快。

## 常见坑

- BFS 丢掉 `deque` 改用 `list.pop(0)`，复杂度退化为 O(n²)。
- DP 用递归但忘了加缓存（`functools.lru_cache`），重复计算爆炸。
- Python 的负数右移向下取整且没有无符号类型，`(~x)` 也不按定长位模式解释，逆向里按固定位宽写的位运算要自己掩码。

## 关联

- 前置：[[树与图遍历算法]]、[[排序与查找及复杂度分析]]
- 延伸：[[逆向-迷宫与图搜索类题目]]、[[Python脚本能力基础]]、[[Python批处理解题技巧]]
- 相关结构：[[线性结构-数组与链表与栈与队列]]

## 来源

- 原创；参考《算法竞赛入门经典》第 8 到 10 章与 Python 官方文档 `collections`、`heapq` 页。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：全部示例命令与输出均未实测
