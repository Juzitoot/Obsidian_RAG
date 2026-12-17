---
title: 会议与访谈 MOC
type: moc
date: 2026-12-17
tags: [moc]
summary: 会议与访谈分区 MOC，暂无笔记
---

# 会议与访谈 MOC

暂无笔记。命名：会议 `YYYY-MM-DD 会议-主题`，访谈 `YYYY-MM-DD 访谈-对象`。

> 下面的 dataview 是给主人看的视图，Agent 读不到结果，以上面的清单为准。

```dataview
TABLE product, status, date
FROM "04_会议与访谈"
WHERE file.name != this.file.name
SORT date DESC
```

返回 [[00_开始这里]]
