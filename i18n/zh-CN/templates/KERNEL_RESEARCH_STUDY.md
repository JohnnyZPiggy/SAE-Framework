# 算子研究笔记——<主题>

> [English](../../../templates/KERNEL_RESEARCH_STUDY.md) 为规范版本 | 简体中文译本

算法项目内使用 `docs/research/<topic>-kernel.md` 或扩充 R1–R3 笔记。仅保留相关部分。

**Issue：** #… · **入口：** 问题 / 技术 · **来源：** … · **决定：** RESEARCH_READY / RESEARCH_BLOCKED / NOT_TENSORIZABLE

## 匹配与查新
重要负载；原公式与瓶颈；候选原语/工艺；已查最强基线、版本/日期及空白。标明未验证空白。

## 重构
原始 → 候选、形状/定义域、结构恒等式、matrix-free/IO/并行、等价或近似义务、受影响的稳定性与收敛性。按需比较复用、直接 PyTorch 和自定义候选。理论不是实测。

## 原型与验收
最小可证伪实验；独立 oracle、指标/容差、规模、dtype/设备、相关退化区间；必要的 kernel 布局/精度/支持；公平基线；预声明成功标准。

## 决定与交接
已证明 / 假设 / 未验证；链接证据和精确 SHA；一个下一 Issue 或停止。可选复用知识链接。
