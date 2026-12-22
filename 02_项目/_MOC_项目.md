---
title: 项目 MOC
type: moc
date: 2026-12-17
tags: [moc]
summary: 项目分区 MOC：6 篇项目笔记显式清单
---

# 项目 MOC

- [[项目-Apollo-儿童医院头皮脑电纵向科研]]：十余位患儿干预前后头皮脑电配对分析；发育效应是主要方法学风险
- [[项目-Apollo-报告模块原型]]：Apollo 报告模块改版原型，头皮+SEEG 双报告，Apollo_SE_V2.0.html
- [[项目-NeuroFusion-宣武融合复刻原型]]：宣武 PRD 一比一复刻，V1.2.67，线上 tcxz6tkgyj.page.coze.site
- [[项目-NeuroFusion-桌面vsWeb形态评估]]：结论混合 C（桌面主路径+Web 协同）；瓶颈在逐对象渲染
- [[项目-NeuroFusion-通用原型与需求说明书]]：Apollo_SEEG.html v9.154 + 需求说明书 V1.6（222 条）
- [[项目-大数据平台-竞标]]：主对标光电、次麦迪克斯；打法=数据中立聚合
- [[项目-实时监测-广妇儿NICU脑电项目]]：广妇儿三系统（大数据平台+实时监测报警+Apollo AI报告）；实时监测未在NICU启用、尼高力数据不能实时解析

> 下面的 dataview 是给主人看的视图，Agent 读不到结果，以上面的清单为准。

```dataview
TABLE product, status, date
FROM "02_项目"
WHERE file.name != this.file.name
SORT date DESC
```

返回 [[00_开始这里]]
