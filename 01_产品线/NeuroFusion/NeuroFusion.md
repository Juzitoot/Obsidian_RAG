---
title: NeuroFusion
type: product
product: NeuroFusion
status: active
date: 2026-12-17
confidence: mixed
tags: [产品线]
summary: 颅内SEEG多模态平台：融合+电极三维+AI定量+虚拟手术规划；SEEG与灵融是同一产品
---

# NeuroFusion（SEEG 与灵融）

> 信息性质（2026-12-22 回标）：本篇为 mixed——未标【判断】的章节按【事实】读（来源见文末，数字带截至日期）；标【判断】的章节为人为判断/规划，均未验证。待核项见 [[规范-通用-待核台账]]。

## 定位

颅内电极（SEEG）场景的多模态分析平台：影像融合 + 电极三维可视化 + AI 定量分析 + 虚拟手术规划。**SEEG 与灵融是同一个产品**，NeuroFusion 是统一品牌。

## 统一口径（对外必读）

- 产品行名称：**SEEG 融合可视化和手术规划系统**（状态：已部署，升级中）
- **宣武** = 落地项目背书（「已在宣武医院功能神经外科临床落地」）
- **灵融 NeuroFusion** = 产品名称与升级迭代形态，未完成部分如实标注开发验证阶段

详见 [[规范-通用-对外口径与合规红线]]

## 核心功能

- 多模态影像融合：MR / CT / PET 与电极数据同空间系（三维重建六件套 T1/PET/CT/皮层网格/电极/配色）
- 电极三维可视化：电极组 / 触点列表（真实病例 9 组 77 触点、双极导联 70 道）
- 三正交切片 + PET 融合 + 皮层 3D，切片与三维联动
- DSI 白质纤维：全脑 + 10 束（CST/AF/SLF I-III/UF/ILF/IFOF/CG/Fx/OR/CC）
- 触点 MNI 标准脑映射导出（CSV/XLSX、Slicer fcsv+mrk.json、BIDS electrodes.tsv、JSON）
- AI 图表导出（PNG/SVG/CSV）、3D 翻转录制（MP4 720p/24fps）
- 虚拟手术规划：脑区参考、区域布尔运算 → [[需求-NeuroFusion-手术模拟区域设计]]
- 频域功能连接分析（PLI 等）

## AI 定量分析（验证状态，决定能不能对外宣称）

| 方法 | 验证状态 |
|---|---|
| 发作起始区 EI | 精确度 0.70–0.74，**成熟可宣称** |
| HFO 检测 | 精确度 0.79 / 召回 0.70 / AUC 0.81，**成熟可宣称** |
| 刺激监测 SS | 73% 复现审计，宣称需谨慎 |
| 脆弱性分析 | 76% 复现审计，宣称需谨慎 |
| 非周期分析 | 不设 AUC 线，探索阶段 |
| SEEG-Net（棘波，第 6 类） | 验证状态待补 |

金标准 = Engel I+2+1 盲判 ≥12 月随访；路径 Phase 0 摸底 → Phase 1 回顾性 40–60 例 → Phase 2 前瞻性。完整算法口径见 [[产品-通用-各产品线算法能力汇总]]。

算法名：**HFEI = 致痫指数**（旧版只算高频，新版另补全频段 EI）；**SEEG-Net = 棘波算法**（第六类）。时间规格（计算窗口 / 步长 / 输出粒度）见 [[产品-NeuroFusion-算法窗口与输出粒度]]：HFO 逐采样点、Aperiodic/SourceSink 每 60 秒、Neural Fragility 125 ms、SEEG-Net 每秒。

## 【判断】升级方向

六类算法（含 SEEG-Net 棘波）、虚拟手术规划（脑区参考 + 布尔运算）、DSI/MEG 多模态扩展、DK/BA 图谱皮层着色、模型中心 / 科研分析 / 报告中心。

## 产品形态与现状

- 通用主版本：`Apollo_SEEG.html` v9.154 → [[项目-NeuroFusion-通用原型与需求说明书]]
- 宣武版：V1.2.67 → [[项目-NeuroFusion-宣武融合复刻原型]]
- 需求基线：需求说明书 V1.6_v9.153（222 条）⚠️ 线上已到 v9.172 / V1.6_v9.172（231 条，2026-12-18），库内暂不同步（主人 2026-12-22 定）→ [[项目-NeuroFusion-通用原型与需求说明书]]
- 售前功能清单：[[产品-NeuroFusion-功能清单V2.2]]

## 本产品线笔记

```dataview
LIST
FROM "01_产品线/NeuroFusion"
WHERE file.name != this.file.name
SORT file.mtime DESC
```

返回 [[_MOC_产品线]]
