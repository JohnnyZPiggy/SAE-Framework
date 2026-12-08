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

## Additional algorithm families and references

Source entry points located 2026-12-08; use as an on-demand reading index.

| Family / source | Structure and research direction |
| --- | --- |
| [cuPDLP-C](https://github.com/COPT-Public/cuPDLP-C) / [cuPDLPx](https://github.com/MIT-Lu-Lab/cuPDLPx) | Linear programming via primal-dual first-order iterations; sparse A/Aᵀ applications, projections, residual reductions, restart. |
| [OSQP](https://github.com/osqp/osqp/blob/master/docs/backends/index.rst) | Convex QP via operator splitting; repeated linear solves, projections and residuals; compare CUDA backend. |
| [MadNLP](https://github.com/madsuite-org/MadNLP.jl/blob/master/docs/src/tutorials/gpu.md) / [ExaModels](https://github.com/madsuite-org/ExaModels.jl) | Nonlinear programming; sparse derivatives, structured KKT solves, parallel model evaluation. |
| [OTT-JAX](https://github.com/ott-jax/ott) | Differentiable optimal transport; compare implicit geometry, Sinkhorn, low-rank formulations and differentiation. |
| [Halko–Martinsson–Tropp](https://doi.org/10.1137/090771806) | Randomized low-rank approximation; sketch Y=AΩ, orthogonalization and small SVD; choose oversampling/error contract. |
| [Hutch++](https://arxiv.org/abs/2010.09649) | Stochastic trace estimation via matvecs and low-rank variance reduction; useful for trace criteria and implicit inverses. |
| [Ginkgo](https://github.com/ginkgo-project/ginkgo) | Krylov iterative solvers and preconditioners; study SpMV, dot products, residual stopping and conditioning. |
| [libCEED](https://github.com/CEED/libCEED) | Matrix-free finite element operators; tensor-product basis, local quadrature, gather/scatter. |
| [Merge-based SpMV](https://mgarland.org/papers/2016/spmv/) | Sparse matrix-vector products; balance work by nonzeros and row boundaries. |
| [CSR5](https://arxiv.org/abs/1503.05032) | Tiled sparse format; segmented reduction and conversion/amortization trade-offs. |
| [GPU SpMM](https://arxiv.org/abs/1803.08601) | Sparse-dense multiplication; exploit dense feature dimension and load balance. |
