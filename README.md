<div align="center">

# SAE Framework

**Scientist · Architect · Engineer**

### Discover Mathematics. Design Algorithms. Build Scientific Infrastructure.

[![Version](https://img.shields.io/badge/version-V3.5-blue)](CHANGELOG.md) [![License](https://img.shields.io/badge/license-MIT-green)](LICENSE) · [English (normative)](README.md) · [简体中文](README.zh-CN.md)

<!-- Team illustration: docs/figures/sae_framework_research_lab.png -->

*Powered by mathematics, GPUs, coffee & motor oil.*

[Quick Start](#quick-start) · [Research Workflows](#research-workflows) · [Knowledge Libraries](#knowledge-libraries) · [Documentation](#documentation)

</div>

SAE is a GitHub-first collaborative research and engineering framework that combines human scientific vision with AI-driven mathematical research, hardware-aware algorithm design, GPU kernel development, and reproducible scientific computing.

## Our Mission

| Learn | Innovate | Engineer |
| --- | --- | --- |
| **Scientific learning** — mathematics, numerical analysis, PyTorch, and hardware. | **Scientific innovation** — discover structures, reformulate algorithms, and develop kernels. | **Scientific engineering** — build correct, reproducible scientific software with efficient use of resources. |

## Meet the Team

| Role | Focus | Protocol |
| --- | --- | --- |
| 🐗 **Scientist** | Set research goals, choose priorities, guide the team. | [Scientist](protocols/SCIENTIST.md) |
| 🧠 **Architect** | Design the technical roadmap, dispatch bounded Issues, review evidence, and merge eligible work. | [Architect](protocols/ARCHITECT.md) |
| 📐 **Mentor / Mathematician** | Develop mathematical arguments, study prior art, derive algorithms, and guide research decisions. | [Mentor](protocols/MENTOR.md) |
| 🤖 **Engineers** | Implement, test, profile, benchmark, and develop CPU/GPU operators. | [Engineer](protocols/ENGINEER.md) |

The Architect and Mentor roles can be combined. Teams can assign any capable AI agent to a role and coordinate multiple Engineers through GitHub Issues and PRs.

![SAE architecture](docs/figures/SAE_Framework_V3.3.en.svg)

[Editable architecture diagram](docs/figures/SAE_Framework_V3.3.en.mmd)

## Research Methodology

**Algebraic Structure-Driven Scientific Infrastructure**

SAE connects scientific problems with advanced AI and HPC computing techniques through mathematical primitives. Study the algebra, identify the computational bottleneck, design a hardware-aware reformulation, and turn the result into reusable scientific operators.

```mermaid
flowchart TD
    P["Scientific problems<br/>optimization · statistics · games"] --> M["Mathematical structure<br/>identities · primitives · dataflow"]
    T["AI and HPC infrastructure<br/>Attention · GEMM · scan · fusion"] --> M
    M --> R["Hardware-aware reformulation"]
    R --> K["PyTorch prototype · GPU kernel"]
    K --> V["Mathematical and experimental evidence"]
    V --> I["Reusable operators · scientific infrastructure"]
```

## Research Workflows

| Route | Research and engineering objective |
| --- | --- |
| [PyTorch tensorization](workflows/RESEARCH.md) | Transform mathematical algorithms into efficient tensor operations. |
| [Kernel research](workflows/KERNEL_RESEARCH.md) | Match algebraic structures with AI/HPC techniques, develop original algorithms and kernels, and evaluate them. |
| [Performance engineering](workflows/PERFORMANCE.md) | Profile stable features, use compilation, and develop targeted performance improvements. |

### How the team works

1. The Architect defines a GitHub Issue with a scientific objective, mathematical contract, Definition of Done, S/M/L budget (50/200/500 lines), required tests, and scope.
2. Engineers implement the smallest correct change, run required CPU/GPU experiments, and open a PR with one handoff comment.
3. The Architect reviews scope and evidence, then records `ACCEPTED`, `REQUEST_CHANGES`, or `REQUEST_SIMPLIFY` and merges eligible work under [Standing Authorization](governance/STANDING_AUTHORIZATION.md).

```mermaid
flowchart LR
    S["Scientist"] --> A["Architect"]
    A <--> M["Mentor"]
    A -->|Issue| E["Engineers"]
    E -->|PR and evidence| A
    E --> C["Local CPU / Colab GPU"]
    A -->|Review and merge| G["GitHub"]
```

## Knowledge Libraries

Four shared research libraries connect mathematical ideas, computational techniques, and implementation references. Agents consult relevant entries on demand.

| Library | Explore |
| --- | --- |
| 📚 [Mathematical Algorithms](knowledge/MATHEMATICAL_ALGORITHMS.md) | Optimization, optimal design, transport, games, fixed-point methods, and numerical solvers. |
| ∑ [Mathematical Primitives](knowledge/MATHEMATICAL_PRIMITIVES.md) | Matrix identities, reductions, scans, low-rank updates, and matrix-free operators. |
| ⚡ [Computational Technologies](knowledge/COMPUTATIONAL_TECHNOLOGIES.md) | Tiling, fusion, memory traffic, mixed precision, sparsity, and parallelism. |
| 💻 [Kernel Implementations](knowledge/KERNEL_IMPLEMENTATIONS.md) | Source code, tutorials, AI infrastructure, HPC libraries, and profiling tools. |

## SAE in Action

**[TorchOED](https://github.com/JohnnyZPiggy/TorchOED)** — the first SAE research project, exploring PyTorch-based optimal experimental design and hardware-aware scientific computing.

**GPU computing:** the Colab controller has been verified on T4, L4, A100, and G4 (RTX PRO 6000), with observed device identity and authenticated-zero cleanup. See [#67](https://github.com/JohnnyZPiggy/SAE-Framework/pull/67), [#69](https://github.com/JohnnyZPiggy/SAE-Framework/pull/69), and [#73](https://github.com/JohnnyZPiggy/SAE-Framework/pull/73).

## Core Philosophy

- **Simplicity first:** the smallest change that meets the Definition of Done is the correct change.
- **Reuse first:** build on established mathematical and computational tools.
- **Mathematical rigor:** ground formal claims in proofs, numerical oracles, and reproducible evidence.
- **GitHub as the shared record:** coordinate research through Issues, PRs, and exact commits.
- **Efficient computing:** use local CPU/GPU resources and existing Colab entitlements with bounded sessions.

Explore the [Simplicity Contract](governance/SIMPLICITY_CONTRACT.md) and [Agent Constitution](AGENTS.md) for the complete operating rules.

## Quick Start

1. Read [AGENTS.md](AGENTS.md), then the relevant role protocol.
2. For a new session, use the copy-ready prompts in [Start](workflows/START.md). For a new project, copy [examples/project](examples/project/), pin an exact SAE commit, and open a PR.
3. Select a research workflow and begin with a bounded GitHub Issue. Existing projects retain their selected SAE commit until an explicit upgrade.

Trigger commands: `推进架构师工作` · `推进导师工作` · `推进工程师工作`.

## Documentation

| Area | Entry points |
| --- | --- |
| Constitution & governance | [AGENTS.md](AGENTS.md) · [Simplicity Contract](governance/SIMPLICITY_CONTRACT.md) · [Standing Authorization](governance/STANDING_AUTHORIZATION.md) |
| Role protocols | [Scientist](protocols/SCIENTIST.md) · [Architect](protocols/ARCHITECT.md) · [Mentor](protocols/MENTOR.md) · [Engineer](protocols/ENGINEER.md) |
| Workflows | [Start](workflows/START.md) · [Tasks](workflows/TASKS.md) · [Research](workflows/RESEARCH.md) · [Kernel Research](workflows/KERNEL_RESEARCH.md) · [Performance](workflows/PERFORMANCE.md) · [Compute](workflows/COMPUTE.md) · [Scheduled Agents](workflows/SCHEDULED.md) |
| Research libraries | [Knowledge](knowledge/) |
| Resources | [Templates](templates/) · [Compute tools](tools/compute/README.md) · [Examples](examples/) · [Architecture diagrams](docs/figures/) |

<div align="center">

**Learn deeply. Innovate boldly. Engineer elegantly.**

[Changelog](CHANGELOG.md) · [MIT License](LICENSE) © 2026 JohnnyZPiggy

</div>
