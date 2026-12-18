---
title: 需求与PRD MOC
type: moc
date: 2026-12-17
tags: [moc]
summary: 需求分区 MOC：6 篇需求笔记显式清单
---

# 需求与PRD MOC

- [[需求-Apollo-人工事件标注通道级设计]]：事件按物理电极对存储、三条标注路径；V1.0 待评审
- [[需求-Apollo-可交互阿波罗PRD三件套]]：可交互阿波罗三份 PRD：定位 / Manager / Web 平台
- [[需求-Apollo-新生儿脑电AI自动报告]]：PRD V1.0；异常放电+发作事件，δ刷列 P0 排除
- [[需求-NeuroFusion-AI-SEEG报告内容设计方案]]：V1.5 待评审；间期 11 项+发作期 15 项，模式词五档
- [[需求-NeuroFusion-手术模拟区域设计]]
- [[需求-NeuroFusion-Manager任务序列调度]]：Manager 任务序列调度 V1.1（v9.155 已实现）：虚拟手术规划脑区参考：引用式数据+二级脑区+边界吸附
- [[需求-大数据平台-功能列表V1.0]]：7 个一级模块 / 44 个功能组（2026-11-19）

> 下面的 dataview 是给主人看的视图，Agent 读不到结果，以上面的清单为准。

```dataview
TABLE product, status, date
FROM "03_需求与PRD"
WHERE file.name != this.file.name
SORT date DESC
```

返回 [[00_开始这里]]
