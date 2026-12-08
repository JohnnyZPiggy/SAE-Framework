<div align="center">

# SAE Framework

**科学家 · 架构师 · 工程师**

### 发现数学结构 · 设计高效算法 · 构建科学计算基础设施

[![Version](https://img.shields.io/badge/version-V3.5-blue)](i18n/zh-CN/CHANGELOG.md) [![License](https://img.shields.io/badge/license-MIT-green)](LICENSE) · [English（规范版本）](README.md) · 简体中文

<!-- 团队封面：docs/figures/sae_framework_research_lab.png -->

*由数学、GPU、咖啡和机油驱动。*

[快速开始](#快速开始) · [科研工作流](#科研工作流) · [科研知识库](#科研知识库) · [文档导航](#文档导航)

</div>

SAE 是一套以 GitHub 为协作中心的科研工程框架，融合人类科研愿景与人工智能协作能力，致力于数学发现、硬件感知算法设计、GPU 算子研发和可复现的科学计算。

## 科研使命

| 学习 | 创新 | 工程 |
| --- | --- | --- |
| **科学学习**：数学、数值分析、PyTorch 与硬件。 | **科学创新**：发现代数结构、重构算法、研发算子。 | **科学工程**：高效利用资源，构建正确、可复现的科研软件。 |

## 认识我们的科研团队

| 角色 | 科研职责 | 角色协议 |
| --- | --- | --- |
| 🐗 **Scientist · 科学家** | 确立科研目标、选择优先级、引导研究方向。 | [科学家](i18n/zh-CN/protocols/SCIENTIST.md) |
| 🧠 **Architect · 架构师** | 设计技术路线、派发有界任务、审查证据、合并符合条件的成果。 | [架构师](i18n/zh-CN/protocols/ARCHITECT.md) |
| 📐 **Mentor / Mathematician · 数学家** | 研究数学理论、梳理文献、推导算法、指导科研决策。 | [导师](i18n/zh-CN/protocols/MENTOR.md) |
| 🤖 **Engineers · 工程师** | 实现、测试、性能分析、基准实验与 CPU/GPU 算子开发。 | [工程师](i18n/zh-CN/protocols/ENGINEER.md) |

架构师与导师角色可以合并。团队可以按能力配置 AI Agent，并通过 GitHub Issue 与 PR 协调多位工程师。

![SAE 架构图](docs/figures/SAE_Framework_V3.3.zh-CN.svg)

[可编辑架构图源文件](docs/figures/SAE_Framework_V3.3.zh-CN.mmd)

## 科研方法论

**代数结构驱动的科学计算基础设施研发**

SAE 通过数学原语连接科学问题与先进的 AI/HPC 计算技术。研究代数结构，识别计算瓶颈，设计硬件感知算法，将研究成果沉淀为可复用的科学计算算子。

```mermaid
flowchart TD
    P["科学问题<br/>优化 · 统计 · 博弈"] --> M["数学结构<br/>恒等式 · 原语 · 数据流"]
    T["AI 与 HPC 基础设施<br/>Attention · GEMM · Scan · Fusion"] --> M
    M --> R["硬件感知算法重构"]
    R --> K["PyTorch 原型 · GPU 算子"]
    K --> V["数学与实验验证"]
    V --> I["可复用算子 · 科学计算基础设施"]
```

## 科研工作流

| 研究路线 | 科研与工程目标 |
| --- | --- |
| [PyTorch 张量化](i18n/zh-CN/workflows/RESEARCH.md) | 将数学算法转化为高效的张量运算。 |
| [原创算子研发](i18n/zh-CN/workflows/KERNEL_RESEARCH.md) | 匹配数学结构与 AI/HPC 技术，研发原创算法和算子，评估科研成果。 |
| [性能工程](i18n/zh-CN/workflows/PERFORMANCE.md) | 分析稳定功能的性能，利用编译技术与针对性优化提升效率。 |

### 团队协作流程

1. 架构师建立 GitHub Issue，明确科研目标、数学契约、完成标准、S/M/L 规模预算（50/200/500 行）、必需测试与任务范围。
2. 工程师完成最小的正确改动，运行所需 CPU/GPU 实验，提交 PR 与一条交接评论。
3. 架构师审查任务范围及证据，记录 `ACCEPTED`、`REQUEST_CHANGES` 或 `REQUEST_SIMPLIFY`，并依据[常设授权](i18n/zh-CN/governance/STANDING_AUTHORIZATION.md)合并符合条件的成果。

```mermaid
flowchart LR
    S["科学家"] --> A["架构师"]
    A <--> M["数学家"]
    A -->|Issue| E["工程师"]
    E -->|PR 与证据| A
    E --> C["本地 CPU / Colab GPU"]
    A -->|审查与合并| G["GitHub"]
```

## 科研知识库

四大共享知识库连接数学思想、计算技术与实现资源。团队按需查阅相关条目。

| 知识库 | 研究内容 |
| --- | --- |
| 📚 [数学算法库](i18n/zh-CN/knowledge/MATHEMATICAL_ALGORITHMS.md) | 数学优化、最优实验设计、最优传输、博弈、不动点及数值求解器。 |
| ∑ [数学原语库](i18n/zh-CN/knowledge/MATHEMATICAL_PRIMITIVES.md) | 矩阵恒等式、归约、扫描、低秩更新与矩阵自由算子。 |
| ⚡ [计算技术库](i18n/zh-CN/knowledge/COMPUTATIONAL_TECHNOLOGIES.md) | 分块、融合、访存、混合精度、稀疏性与并行计算。 |
| 💻 [算子实现库](i18n/zh-CN/knowledge/KERNEL_IMPLEMENTATIONS.md) | 开源源码、教程、AI Infra、HPC 库与性能分析工具。 |

## SAE 科研实践

**[TorchOED](https://github.com/JohnnyZPiggy/TorchOED)** — SAE 的首个科研实践项目，探索基于 PyTorch 的最优实验设计与硬件感知科学计算。

**GPU 计算：** Colab 控制器已在 T4、L4、A100 与 G4（RTX PRO 6000）设备上完成验证，记录实际设备并完成认证清零。参见 [#67](https://github.com/JohnnyZPiggy/SAE-Framework/pull/67)、[#69](https://github.com/JohnnyZPiggy/SAE-Framework/pull/69)、[#73](https://github.com/JohnnyZPiggy/SAE-Framework/pull/73)。

## 核心理念

- **简洁优先：** 满足完成标准的最小改动，就是正确的改动。
- **复用优先：** 充分利用成熟的数学方法与计算技术。
- **数学严谨性：** 以数学证明、独立数值基准和可复现证据支撑正式科研结论。
- **GitHub 共享记录：** 通过 Issue、PR 和精确 commit 协作。
- **高效计算：** 使用本地 CPU/GPU 资源及现有 Colab 权益，执行有界计算会话。

完整运行规则参见[简洁契约](i18n/zh-CN/governance/SIMPLICITY_CONTRACT.md)与[Agent 宪章](i18n/zh-CN/AGENTS.zh-CN.md)。

## 快速开始

1. 阅读 [AGENTS.md](AGENTS.md)（[中文译本](i18n/zh-CN/AGENTS.zh-CN.md)）及对应角色协议。
2. 新会话使用[启动指南](i18n/zh-CN/workflows/START.md)中的启动口令；新项目复制 [examples/project](examples/project/)，固定 SAE commit SHA 并提交 PR。
3. 选择科研工作流，从一个有界 GitHub Issue 开始。已有项目沿用所选 SAE commit，并通过显式升级更新版本。

启动口令：`推进架构师工作` · `推进导师工作` · `推进工程师工作`。

## 文档导航

| 模块 | 文档入口 |
| --- | --- |
| 宪章与治理 | [Agent 宪章](i18n/zh-CN/AGENTS.zh-CN.md) · [简洁契约](i18n/zh-CN/governance/SIMPLICITY_CONTRACT.md) · [常设授权](i18n/zh-CN/governance/STANDING_AUTHORIZATION.md) |
| 角色协议 | [科学家](i18n/zh-CN/protocols/SCIENTIST.md) · [架构师](i18n/zh-CN/protocols/ARCHITECT.md) · [导师](i18n/zh-CN/protocols/MENTOR.md) · [工程师](i18n/zh-CN/protocols/ENGINEER.md) |
| 工作流 | [启动](i18n/zh-CN/workflows/START.md) · [任务](i18n/zh-CN/workflows/TASKS.md) · [研究](i18n/zh-CN/workflows/RESEARCH.md) · [算子研发](i18n/zh-CN/workflows/KERNEL_RESEARCH.md) · [性能工程](i18n/zh-CN/workflows/PERFORMANCE.md) · [计算](i18n/zh-CN/workflows/COMPUTE.md) · [定时 Agent](i18n/zh-CN/workflows/SCHEDULED.md) |
| 知识库 | [科研知识](i18n/zh-CN/knowledge/) |
| 资源 | [模板](i18n/zh-CN/templates/) · [计算工具](tools/compute/README.zh-CN.md) · [示例](examples/) · [架构图](docs/figures/) |

英文为规范版本，中文译本随规则更新同步维护。

<div align="center">

**深入学习，大胆创新，优雅实现。**

[变更记录](i18n/zh-CN/CHANGELOG.md) · [MIT License](LICENSE) © 2026 JohnnyZPiggy

</div>
