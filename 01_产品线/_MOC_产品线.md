---
title: 产品线 MOC
type: moc
date: 2026-12-17
tags: [moc]
summary: 产品线 MOC：六条产品线 + 跨产品线通用入口
---

# 产品线 MOC

## 六条产品线（2026-12-17 主人确认）

- [[脑电大数据平台]]：诊断平台 / 科研平台 / 远程平台
- [[Apollo智能读图软件]]
- [[数字化脑电图机与Artemis]]
- [[NeuroFusion]]：即 SEEG 与灵融
- [[便携式脑电采集系统]]：便携放大器 + 采集软件
- [[脑机接口病房]]：以脑功能数据为主线的住院单元整体方案

## 子页（按产品线）

- Apollo：[[产品-Apollo-AI能力图谱与边界]]
- NeuroFusion：[[产品-NeuroFusion-功能清单V2.2]]、[[产品-NeuroFusion-算法窗口与输出粒度]]

## 跨产品线通用

- [[产品-通用-各产品线算法能力汇总]]：算法能力一张表，对外宣称前必看
- [[规范-通用-对外口径与合规红线]]：对外表述必读
- [[规范-通用-原型与需求文档维护规范]]
- [[文献-通用-脑电高证据指标体系]]

## 全部产品线笔记

> 下面的 dataview 是给主人看的视图，Agent 读不到结果，以上面的清单为准。

```dataview
TABLE product, status, date
FROM "01_产品线"
WHERE file.name != this.file.name
SORT date DESC
```

返回 [[00_开始这里]]
