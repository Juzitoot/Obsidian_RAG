---
title: NeuroFusion-Manager任务序列调度
type: requirement
product: NeuroFusion
status: active
date: 2026-12-17
confidence: judgment
tags: [需求, NeuroFusion, Manager, 任务调度]
summary: Manager任务调度V1.1：四类任务+依赖+三档质量闸门+并行上限自动推荐+失败四类+排序
---

# NeuroFusion · Manager 任务序列调度

> 信息性质（2026-12-22 回标）：本篇整体为【判断】——需求与设计均为人为规划，不代表已实现；引用须带「据 X（日期）设计」。已实现状态以项目笔记与原型为准。待核项见 [[规范-通用-待核台账]]。

依据《Manager任务序列调度设计方案 V1.1_20261217》实现，原型 v9.155 已上线。三档闸门口径（2026-12-17 主人确认）：未达入库不自动、可手动；有坏导可自动，但坏导通道不参与；并行上限自动推荐。

## 四类任务

| 任务 | 粒度 | 键 | 依赖 |
|---|---|---|---|
| recon | 患者级 | `pid\|task\|idx` | 无 |
| fusion | 患者级，仅 `mgrHasIm` | 同上 | recon |
| dq 数据质量评估 | 文件级 | 同上 | 无 |
| ai | 文件级 | 同上 | dq |

## 状态与闸门

- 六态：none / waiting（等前置）/ queued / running / done / failed
- 三档闸门 `mgrGate`：`!q.ok` → bad「未达入库」；`q.nb>0` → warn「坏导 n」；否则 ok
- dq done 且 gate=bad 时，ai 置 blocked，需点「仍然分析」才继续
- 失败四类 `FAIL_CLS`：A 资源环境 / B 输入缺失 / C 数据质量 / D 未知错误；B、C 不参与「全部开始」

## 并行与排序

- 并行上限 `mgrAutoPar`：按 `hw(cores*0.8 / mem*0.8)` 贪心装填，GPU 同时 1；manual / auto 两档；运行中不重算（防抖）
- 排序：`MGR.order` + pin + seqTime；拖拽 / 置顶 / 上下移 / 取消 / 恢复默认序
- 弹窗 `#mgr-ov-par`、`#mgr-ov-fail`；`#mgr-ov-queue` 8 列；患者行 4 胶囊、文件行双胶囊

## 验证与遗留

- 验证：node --check 通过；smoke 测试 init done 9 / none 25 / failed 4，「全部开始」后 done 35 / failed 2 / waiting 1；云电脑浏览器实测无 JS 报错、8 列不错位
- 失败种子：25-05-19-02 recon:A、同患者 ai|1:C（非 bad 降级 D）、25-02-26-01 dq|0:B、25-03-14-01 dq|0:D
- **遗留**：需求说明书 `Apollo_Manager与SEEG_需求说明书_V1.6_v9.153.docx` 尚未同步 V1.1 条目

## 相关笔记

- [[项目-NeuroFusion-通用原型与需求说明书]]（原型 v9.155）
- [[NeuroFusion]] · [[规范-通用-原型与需求文档维护规范]]
