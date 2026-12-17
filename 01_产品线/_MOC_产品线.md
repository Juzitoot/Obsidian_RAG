---
title: 产品线 MOC
type: moc
date: 2026-12-17
tags: [moc]
---

# 产品线 MOC

## 五条产品线（2026-12-17 主人确认）

- [[脑电大数据平台]]：诊断平台 / 科研平台 / 远程平台
- [[Apollo智能读图软件]]
- [[数字化脑电图机与Artemis]]
- [[NeuroFusion]]：即 SEEG 与灵融
- [[便携式脑电采集系统]]：便携放大器 + 采集软件

## 检测类产品（暂独立存放）

- [[Soulcare_Emotion]]：抑郁相关脑电辅助评估，归属待确认

## 跨产品线通用

- [[各产品线算法能力汇总]]：算法能力一张表，对外宣称前必看
- [[对外口径与合规红线]]：对外表述必读
- [[原型与需求文档维护规范]]
- [[脑电高证据指标体系]]

## 全部产品线笔记

```dataview
TABLE product, status, date
FROM "01_产品线"
WHERE file.name != this.file.name
SORT date DESC
```

返回 [[00_开始这里]]
