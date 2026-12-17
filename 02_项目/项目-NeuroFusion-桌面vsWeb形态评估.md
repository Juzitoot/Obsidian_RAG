---
title: 桌面vsWeb形态评估
type: project
product: NeuroFusion
status: done
date: 2026-12-09
tags: [项目, 架构选型]
summary: 结论混合C（桌面主路径+Web协同）；瓶颈在逐对象渲染，先修渲染再谈迁形态
---

# 桌面 vs Web 形态评估

## 结论

推荐**混合形态 C：桌面主路径 + Web 协同**（决策矩阵默认 C 400 > A 340 > B 345）。

## 核心证据

DSI 实测：打开 11.3 s、关闭 633 s、旋转 3 fps，但解码只占 65 ms（0.6%）→ 瓶颈在**逐对象渲染路径**，不在平台本身。先修渲染，再谈迁形态。

## 路线与反转条件

- 四阶段路线：先修渲染 → 再迁形态
- 设四条反转条件（触发则改判 Web 优先）

## 相关笔记

- [[NeuroFusion]] · [[项目-NeuroFusion-通用原型与需求说明书]]
