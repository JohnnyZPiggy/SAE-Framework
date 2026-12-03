# Kernel Research — Dual-Driven Hardware-Aware Optimization (V3.5)

> English normative | [简体中文](../i18n/zh-CN/workflows/KERNEL_RESEARCH.md)

## Scope
An optional research route for original algorithms and kernels, alongside [PyTorch tensorization](RESEARCH.md) and [maintenance patches](PERFORMANCE.md). Reuse the existing roles, R1–R3 mathematical evidence gate, Issues/PRs, compute policy and [Simplicity Contract](../governance/SIMPLICITY_CONTRACT.md). No new roles, mandatory reports, approvals or scheduler.

## I. Dual-driven discovery
```mermaid
flowchart TD
 P["Problem-driven: important mathematical problem"] --> A["Model · algorithm · bottleneck · structure"]
 T["Technology-driven: frontier AI/HPC kernels"] --> B["Hardware technique · mathematical primitive"]
 A --> M["Mathematical–computational matching"]
 B --> M
 M --> N["Novelty · application value · feasibility"]
 N --> R["Hardware-aware reformulation"]
 R --> K["PyTorch reference · custom kernel"]
 K --> V["Theory · numerical and performance evaluation"]
 V --> O["Research result · reusable knowledge · software"]
 V -. "failed hypothesis" .-> M
```
Either entry point suffices. Find a real workload and falsifiable opportunity before building. Primitives bridge both routes. Prefer algebraic reductions in work to accelerating unnecessary work. Similarity to Attention does not prove novelty or speed.

## II. Research stages (questions, not mandatory tasks)
| Stage | Research question | Useful result |
|---|---|---|
| KR1 Mathematical modeling | What important problem and application? | Objective, domain, workload |
| KR2 Algorithm analysis | Where is the real bottleneck? | Baseline, cost hypothesis/profile |
| KR3 Linear algebra | Matvec, GEMM, tensors, reductions or other primitives? | Equations and shapes |
| KR4 Structural analysis | Sparse, low-rank, Kronecker, separable, symmetric or other structure? | Identity and assumptions |
| KR5 Frontier kernels | Which AI/HPC methods address similar costs? | Source and transferable technique |
| KR6 Primitive abstraction | What operation makes the technique possible? | Primitive, invariants, limits |
| KR7 Matching and novelty | Valuable application, valid mapping, real gap? | Scoped hypothesis and prior art |
| KR8 Matrix-free | Which intermediates can be implicit, streamed, factored or recomputed? | Storage/work trade-off |
| KR9 Parallelism and IO | Which work is independent, fusible, tiled, associative or pipelined? | Dependencies, traffic, synchronization |
| KR10 Algorithm reformulation | Can work or iteration structure be improved? | Equivalent or explicitly approximate algorithm, proof obligations |
| KR11 PyTorch prototype | Does it agree with an independent reference? | Minimal executable baseline, numerical contract |
| KR12 Kernel design | Can custom kernels address a measured or analytically justified bottleneck? | Triton/CUDA prototype, layout and precision |
| KR13 Theory and experiments | Work, memory, IO, convergence, stability, accuracy and performance? | Proof where claimed, measurements and limitations |
| KR14 Research outcome | Useful and defensible contribution? | Algorithm, kernel, paper evidence, reusable knowledge or negative result |

Skip, reorder or revisit stages. Reuse R1–R3 rather than duplicate them. One short [study](../templates/KERNEL_RESEARCH_STUDY.md) or extension of an existing research note is sufficient. Record prior art with source/version/date and precise scope; an unchecked gap is not novelty.

## III. Shared knowledge
- [Mathematical algorithms](../knowledge/MATHEMATICAL_ALGORITHMS.md): models, equations, bottlenecks, structural assumptions, references.
- [Computational technologies](../knowledge/COMPUTATIONAL_TECHNOLOGIES.md): techniques, mathematical prerequisites, hardware mechanisms, constraints, sources.
- [Mathematical primitives](../knowledge/MATHEMATICAL_PRIMITIVES.md): identities, shapes, merge/dependency rules, links between algorithms and technologies.

Read relevant entries at the pinned SAE SHA only on demand. Project-specific hypotheses, proofs and measurements stay in the project; reusable findings may be proposed back through a normal PR. Improve existing entries rather than collecting documents. No database, automated harvesting or periodic maintenance.

For source code, runnable tutorials and tools indexed by primitive, see the [Kernel Implementation Library](../knowledge/KERNEL_IMPLEMENTATIONS.md) (on demand, no new research gate).

## IV. Research to engineering
- Scientist chooses goals and priorities, may stop or redirect; no routine approval.
- Mentor actively derives or falsifies a concrete reformulation, checks prior art, identifies limitations, supplies R1–R3 decision, independent oracle and tolerance. Reading alone is preparation.
- Architect chooses REUSE / ADAPT / BUILD, simplest candidate, fair baseline and predeclared scientific objective; dispatches one bounded Issue and reviews/merges under existing authorization.
- Engineer builds the specified reference/prototype/kernel, performs CPU/GPU experiments and reports at exact SHA; no self-approval or merge.

Use [Tasks](TASKS.md) EXPLORE for bounded falsification (including pre-merge kernel probes) and VALIDATE for formal claims. Research kernels may be explored before a stable feature merges or compile options are exhausted, when an Issue names the structure, bottleneck and testable benefit. Prefer native/vendor/library kernels where adequate; Triton first for custom kernels, CUDA C++ with justification. Keep a simple PyTorch reference when practical and an independent oracle; no dense oracle at infeasible sizes. Specify shapes, dtype, layout/strides, precision/accumulation, non-multiple tiles and autograd/compile support only as relevant. Research-only prototypes need not introduce a production fallback; public fast paths follow the project API contract.

Formal acceptance uses R1–R3 and predeclared Issue criteria: same problem, accuracy, dtype, workloads and observed hardware; compare strong feasible baselines (native/compiled PyTorch where applicable, relevant published solver/library). Report warmup, synchronization, repeated timing, peak memory, compile/setup separately, and end-to-end or explicitly scoped kernel time. Distinguish theoretical costs from measured evidence. Record OOM/limits rather than invent timings. Establish equivalence or quantify approximation and analyze convergence where changed. Research thresholds depend on objective (e.g., memory capacity at matched accuracy, speed or work reduction); maintenance patches still obey [Performance](PERFORMANCE.md), including its 1.3× rule. No gain, no novel gap or failed hypothesis may close the study; no follow-up without a concrete new hypothesis.
