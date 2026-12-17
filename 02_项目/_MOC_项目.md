---
title: 项目 MOC
type: moc
date: 2026-12-17
tags: [moc]
---

# 项目 MOC

```dataview
TABLE product, status, date
FROM "02_项目"
WHERE file.name != this.file.name
SORT date DESC
```

返回 [[00_开始这里]]
