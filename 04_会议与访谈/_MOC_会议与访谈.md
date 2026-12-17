---
title: 会议与访谈 MOC
type: moc
date: 2026-12-17
tags: [moc]
summary: 会议与访谈分区 MOC：访谈 1 篇（三博BCI病房合作方向）
---

# 会议与访谈 MOC

命名：会议 `YYYY-MM-DD 会议-主题`，访谈 `YYYY-MM-DD 访谈-对象`。按日期倒序。

## 清单

- [[2026-12-15 访谈-三博脑机接口病房]]（2026-12-15，BCI）：三博谈 BCI 病房合作——建议只做「脑磁+功能电刺激」一个起点；三博定位学术高地、商业另找天坛华山宣武

> 下面的 dataview 是给主人看的视图，Agent 读不到结果，以上面的清单为准。

```dataview
TABLE product, status, date
FROM "04_会议与访谈"
WHERE file.name != this.file.name
SORT date DESC
```

返回 [[00_开始这里]]
