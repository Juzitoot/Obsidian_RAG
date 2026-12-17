---
title: 会议与访谈 MOC
type: moc
date: 2026-12-17
tags: [moc]
---

# 会议与访谈 MOC

```dataview
TABLE product, status, date
FROM "04_会议与访谈"
WHERE file.name != this.file.name
SORT date DESC
```

返回 [[00_开始这里]]
