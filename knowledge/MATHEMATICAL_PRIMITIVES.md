# Mathematical Primitives — research index

> English normative | [简体中文](../i18n/zh-CN/knowledge/MATHEMATICAL_PRIMITIVES.md) | [Kernel research](../workflows/KERNEL_RESEARCH.md)

Bridge [algorithms](MATHEMATICAL_ALGORITHMS.md) and [technologies](COMPUTATIONAL_TECHNOLOGIES.md). Record shapes, identity/domain, dependencies or merge rule, costs, numerical limits, known uses and sources.

| Primitive | Form / condition | Candidate algorithm ↔ technique |
|---|---|---|
| GEMV / GEMM | Ax, AB; compatible dimensions | OED, fixed point ↔ tiling/vendor GEMM |
| Pairwise map-reduce | z_i=reduce_j φ(x_i,y_j); mergeable reduction | OT, kernels, games ↔ Flash-style tiling |
| LSE / softmax | m=max(z), s=Σ exp(z−m), LSE=m+log(s); merge (m,s) by rescaling to common max; handle empty state | Sinkhorn, logit ↔ online normalization |
| Associative reduction | Combine partial states; floating-point order affects accuracy | Extrema, gains ↔ tree reduction |
| Prefix scan | Associative composition yields prefixes | Structured recurrences ↔ scan |
| Low-rank update | A+UVᵀ; inverse identities require invertibility/stability | OED, quasi-Newton ↔ small solves |
| Quadratic forms | diag(ZBZᵀ) = row sums of (ZB)⊙Z | OED sensitivity/HVP ↔ fusion |
| HVP / JVP / VJP | H v, J v, Jᵀv without full derivatives where available | Nonlinear optimization ↔ matrix-free AD/analytic ops |
| Tensor contraction / Kronecker | (A⊗B) vec(X)=vec(BXAᵀ), column-major vec | Structured models ↔ GEMM |
| Sparse gather/scatter | Indexed read/update; specify collisions | Coverage, graphs ↔ sparse kernels |
| Prox / batched solves | Stated metric, or A_i x_i=b_i; independent instances | Splitting ↔ grouped operations |

D-optimal illustration: for SPD M=LLᵀ, Z=XL⁻ᵀ with rows z_iᵀ, H_ij=−(z_iᵀz_j)². Then H v=−rowsum((ZB)⊙Z), B=Zᵀdiag(v)Z. After Z is available, this avoids n×n Hessian and replaces pairwise O(n²p) work with O(np²) for n candidates and p features. Storage depends on implementation. Algebraic illustration, not a novelty or performance claim.

For source code, runnable tutorials and tools indexed by primitive, see the [Kernel Implementation Library](KERNEL_IMPLEMENTATIONS.md) (on demand, no new research gate).

## Additional algebraic and operator patterns

Source entry points located 2026-12-08; use as an on-demand reading index.

| Primitive | Identity / contract | Research link |
| --- | --- | --- |
| Weighted Gram / SYRK | Xᵀdiag(w)X = YᵀY with Y=diag(√w)X for w≥0; signed weights require a different factorization. | [CUDA-X](https://developer.nvidia.com/cuda/cuda-x-libraries) |
| Triangular solve / Cholesky | M=LLᵀ for SPD M; solve with L and Lᵀ instead of explicit inverse. | [MathDx](https://github.com/NVIDIA/CUDALibrarySamples/tree/main/MathDx) |
| Schur complement | For invertible A, eliminate x from Ax+By=f to obtain (D−CA⁻¹B)y=g−CA⁻¹f. | [MadNLP](https://github.com/madsuite-org/MadNLP.jl) |
| Woodbury update | (A+UCVᵀ)⁻¹=A⁻¹−A⁻¹U(C⁻¹+VᵀA⁻¹U)⁻¹VᵀA⁻¹ when stated inverses exist. | [cuSOLVER](https://developer.nvidia.com/cusolver/) |
| Sparse SpMV / SpMM | CSR row segments; y=Ax or Y=AX; empty rows and skewed lengths matter. | [Merge SpMV](https://mgarland.org/papers/2016/spmv/) / [SpMM](https://arxiv.org/abs/1803.08601) |
| Affine recurrence composition | (B,b)∘(A,a)=(BA,Ba+b); associative for compatible shapes; composition cost matters. | [Flash Linear Attention](https://github.com/fla-org/flash-linear-attention) |
| Online weighted moments | Merge count, mean and centered sum of squares; use count-weighted mean and between-block correction. | [CCCL](https://github.com/NVIDIA/cccl) |
| Randomized trace | E[zᵀAz]=tr(A) if E[zzᵀ]=I; variance and confidence depend on probes and A. | [Hutch++](https://arxiv.org/abs/2010.09649) |
| Randomized range finder | Y=AΩ, Q=orth(Y), approximate A by QQᵀA; rank and error depend on spectrum and sampling. | [Halko et al.](https://doi.org/10.1137/090771806) |
| Factored local operator | Apply EᵀBᵀDBE without materializing global matrix; E gather, B basis, D quadrature action. | [libCEED](https://github.com/CEED/libCEED) |
| Krylov operator application | Repeated Av, inner products and vector updates; CG requires SPD in the standard formulation. | [Ginkgo](https://github.com/ginkgo-project/ginkgo) |
| Implicit differentiation | F(x,θ)=0 implies Fₓ dx/dθ=−Fθ where Fₓ is invertible and F differentiable; adjoint solves avoid explicit Jacobian of x. | [OTT-JAX](https://github.com/ott-jax/ott) |
