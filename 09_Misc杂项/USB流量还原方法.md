---
title: USB流量还原方法
aliases: [USB流量, USB键盘流量, HID流量还原, usb.capdata, usbmon]
direction: misc
domains: [misc, cs-fundamentals]
topic: 流量分析
difficulty: L3
type: technique
status: draft
verification: 未验证
origin: AI生成
summary: USB 抓包按传输类型取数据：键盘在 URB 中断输入的 8 字节里按修饰键加键码转字符，鼠标在 X/Y 位移字段里累加后画轨迹。
compliance: ctf
mastery: 了解
priority: 中
tags: [方向/Misc, 类型/技术, 难度/L3, USB, HID, 键盘流量, 鼠标轨迹]
keywords: [usb.capdata, URB_INTERRUPT, HID, Leftover Capture Data, usbhid, 键码表, 鼠标轨迹]
prerequisites: ["[[pcap基础与Wireshark使用]]"]
related: ["[[Misc-题型套路清单]]", "[[Python批处理解题技巧]]", "[[流量协议还原与文件提取]]"]
sources:
  - "原创；键码依据 USB HID Usage Tables（https://usb.org/hid）"
created: 2026-12-05
updated: 2026-12-05
author: kb-writer-misc
version: 0.1
review_due: 2027-06-03
---

# USB流量还原方法

> ⚠️ **场景限定**：本文仅用于 CTF 竞赛、本地靶场或已获书面授权的安全测试。示例中的域名/IP/凭据均为虚构。请勿对任何未授权目标使用文中方法——《网络安全法》第 29 条（2025 年修正，原第 27 条）、《刑法》第 285 条适用。

> [!info] 本文适合谁
> 难度 L3 ｜ 前置：[[pcap基础与Wireshark使用]] ｜ 预计阅读：10 分钟。

## 一句话结论

USB 流量题的本质是「把抓到的 USB 传输数据翻译回设备行为」：键盘流量每 8 字节是一份按键报告，按「修饰键 + 键码」查表得到字符；鼠标流量每份报告带 X/Y 相对位移，累加后绘图即得轨迹。步骤固定——确定设备类型、找到数据字段、批量导出、按规则转换。

## 新手直觉理解

键盘并不直接发「字母」，而是发「第几号键被按下」，还原就是拿「编号到字符」的对照表逐个翻译。鼠标发的是「往右几格、往上几格」的移动指令，把这些指令一步步走一遍，纸上就留下轨迹。

## 原理详解

【事实】Linux 的 usbmon 接口可以记录 USB 主机控制器上的传输，Wireshark 能直接解析；题目常把这类记录存成 pcap。

| 设备 | 传输类型 | 关键字段 | 含义 |
|---|---|---|---|
| 键盘 | 中断输入（URB_INTERRUPT, in） | 8 字节报告 | 字节 0 为修饰键，字节 2 起为键码 |
| 鼠标 | 中断输入 | 按键位 + X/Y 位移 | 位移为有符号数 |

【事实】标准键盘报告最多同时携带 6 个普通键码，键码 `0x00` 表示无键按下；大写与符号由 Shift 修饰键配合实现。

【经验】较新版本通常能在展开的 HID 数据里看到名为 `usb.capdata` 的字段，实际字段名以所用版本的官方文档为准。

## 方法与步骤

1. 用 `usb.transfer_type == 0x01` 过滤出中断传输，观察哪个端点有规律数据。
2. 看每包长度：固定 8 字节多为键盘；较短且首字节常为 0 或 1 的多为鼠标。
3. 导出数据字段：`tshark -r usb.pcap -Y "usb.capdata" -T fields -e usb.capdata`。
4. 键盘：按 HID Usage Tables 把键码映射为字符，遇 Shift 修饰键切到上档字符。
5. 鼠标：把每行 X、Y 累加成坐标序列，按按钮位决定是否落笔，再画折线。

## 示例（可复现）

```python
# 环境：Python 3；输入为 tshark 导出的 hex 串，每行一份键盘报告
# 依次按下 h、松开、按下 i、Shift+s；示例数据，未实测
REPORT = ["00000b0000000000", "0000000000000000", "0000080000000000", "02001f0000000000"]
table = {0x04: 'a', 0x05: 'b', 0x08: 'i', 0x0b: 'h', 0x1f: 's'}     # 节选自键码表
out = []
for r in REPORT:
    b = bytes.fromhex(r)
    shift = bool(b[0] & 0x22)                  # 左右 Shift 位
    for k in b[2:]:
        if k in table:
            out.append(table[k].upper() if shift else table[k])
print(''.join(out))                            # 预期输出 hiS（示例说明）
```

完整键码表请查 USB HID Usage Tables，不要凭记忆补全。

## 进阶与边界

- 【经验】部分题目对数据做了一层变换（如每字节异或固定值），先看字节分布是否合理再决定是否解码。
- 【经验】鼠标若为绝对坐标设备，报告里是位置而非位移，不需要累加。

## 常见坑

- 【经验】把「URB 提交」与「URB 完成」的数据重复导出，字符出现两遍。
- 【经验】忽略 Shift 修饰键，得到的字符串大小写全错。

## 检测与加固

- 检测信号：主机上出现未授权的 usbmon 抓包模块加载；终端出现来源不明的 USB HID 设备接入记录。
- 加固措施：限制普通用户加载抓包模块的权限；对 USB 外设接入做白名单与审计。
- 等保 2.0 对应控制项：访问控制、安全审计、入侵防范。

## 关联

- 前置：[[pcap基础与Wireshark使用]]
- 延伸：[[Python批处理解题技巧]]、[[流量协议还原与文件提取]]、[[Misc-题型套路清单]]

## 来源

- 原创；键码含义依据 USB HID Usage Tables（https://usb.org/hid）。

## 验证状态

- 状态：未验证
- 验证日期：—
- 来源：AI生成
- 未实测部分：tshark 导出命令、字段名与示例脚本均未实际运行核对；示例键码值为节选，请以官方表为准

---
*合规提示：本文为防御性/教学性内容，攻击性操作请仅在授权范围内复现。相关法规：《网络安全法》《刑法》第 285/286/287 条及法释〔2011〕19 号（具体条款适用需专业法务确认）。*
