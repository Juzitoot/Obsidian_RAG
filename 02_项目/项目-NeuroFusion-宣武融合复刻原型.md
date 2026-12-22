---
title: 宣武SEEG融合复刻原型
type: project
product: NeuroFusion
status: active
date: 2026-12-17
confidence: mixed
tags: [项目, 原型]
summary: 宣武PRD一比一复刻，V1.2.67，线上 tcxz6tkgyj.page.coze.site
---

# 宣武SEEG融合复刻原型

> 信息性质（2026-12-22 回标）：本篇为 mixed——未标【判断】的章节按【事实】读（来源见文末，数字带截至日期）；标【判断】的章节为人为判断/规划，均未验证。待核项见 [[规范-通用-待核台账]]。

## 目标

按宣武医院 PRD 一比一复刻并持续迭代的 SEEG 融合可视化原型，跑在宣武真实数据上，线上给客户看。

## 现状

- 源目录：`宣武SEEG融合复刻_20261019/`，当前 **V1.2.67**
- 线上：`xuanwu_online` → tcxz6tkgyj.page.coze.site（当前 v13）
- **规则：SEEG 通用版本的需求，须同步到宣武版**

## 近期版本

| 版本 | 要点 |
|---|---|
| V1.2.55 | DSI 不透明度恢复 + MEG 独立不透明度；二维三视图叠加红色偶极子 |
| V1.2.56 | 影像工具栏 6 个一级弹层固定定位在影像窗口左上角 |
| V1.2.57–61 | 影像 AI 分析 MEG 表精简（脑区 / 侧别 / 偶极子数量），数量降序 |
| V1.2.62 | 影像融合弹层加「叠加偶极子」独立开关（只控二维） |
| V1.2.63 | 二维偶极子尺寸改 mm 口径（球 2.2mm / 线 9mm / 线宽 0.55mm） |
| V1.2.64 | 三/二维偶极子方向线段长度统一 6mm |
| V1.2.65 | 三维偶极子统一红色，取消幅度分级色 |
| V1.2.66 | SEEG 电极弹层总开关接入引擎（三维触点/导线/名称 + 二维投影） |
| V1.2.67 | 偶极子线段宽 1mm（三维改 16 边圆柱管） |

## 数据与踩坑

- 真实数据渲染 V0.2：用户 T1 / PET / fcsv 重建三正交切片 + PET 融合 + 皮层 3D，9 组 77 触点
- DSI 接入：GE SIGNA Premier，258 方向 b=7000 裸 DICOM 序列分拣
- 修过一个长期 bug：`t1_affine` 4×4 嵌套导致 `inv4/voxToWorld` 按一维索引返回 NaN（二维电极投影与三维电极定位长期失效）
- UI 在 script#2、引擎在 script#5，跨 script 用 `window.__megAlpha` / `window.__xwRedraw` 传值
- 线上会 minify 剥注释，版本验证改用代码特征而不是版本注释

## 相关笔记

- [[NeuroFusion]] · [[项目-NeuroFusion-通用原型与需求说明书]]
- [[需求-NeuroFusion-手术模拟区域设计]]
