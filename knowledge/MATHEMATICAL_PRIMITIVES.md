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
