# Mathematical Algorithms — research index

> English normative | [简体中文](../i18n/zh-CN/knowledge/MATHEMATICAL_ALGORITHMS.md) | [Kernel research](../workflows/KERNEL_RESEARCH.md)

Starter map, not novelty or performance claims. Refine entries with objective, equations/shapes, actual bottleneck, assumptions, strongest inspected baseline/version, evidence, [primitives](MATHEMATICAL_PRIMITIVES.md) and [technologies](COMPUTATIONAL_TECHNOLOGIES.md).

| Family | Structure | Candidate primitive / research question |
|---|---|---|
| Entropic OT / Sinkhorn | Alternating marginal normalization, implicit pairwise cost | LSE, pairwise reduction; [FlashSinkhorn](https://arxiv.org/abs/2602.03067) |
| Discrete OT / Bregman Douglas–Rachford | Bregman splitting, marginal projections | LSE, implicit costs; inspect [GPU-BDRS](https://arxiv.org/abs/2610.04715) assumptions |
| Optimal experimental design | Xᵀdiag(w)X, solves, quadratic forms | GEMM, low-rank updates, HVP; avoid dense candidate Hessian where possible |
| Assortment optimization | Choice-model-specific probabilities and revenue | Reductions, LSE for appropriate logit formulations; search vs evaluation bottleneck |
| Submodular optimization | Marginal gains F(S∪{i})−F(S) | Max/sum, sparse gather; batch evaluation without violating adaptive dependencies |
| Fixed-point iteration | x_next=T(x); Anderson acceleration | Matvec, reductions, least squares; step dependencies |
| Bayesian / robust game equilibrium | Conditional expectations, best-response mappings/correspondences | Kernel matvec, batched subproblems; existence does not imply iteration convergence |
| Convex/nonlinear optimization, splitting | Prox, solves, gradients | GEMV/GEMM, HVP; preserve convergence |
| Dynamic programming | Bellman backups | Min/max/LSE, sparse transitions; scan only for associative reformulations |
| Robust optimization | Scenario extrema, regret, nested subproblems | Batched solves, reductions, screening; uncertainty-set semantics |

Strongest implementations and unverified gaps must be checked for each specific study. [TorchOED](https://github.com/JohnnyZPiggy/TorchOED) is a project reference, not a universal performance baseline.
