# Computational Technologies — research index

> English normative | [简体中文](../i18n/zh-CN/knowledge/COMPUTATIONAL_TECHNOLOGIES.md) | [Kernel research](../workflows/KERNEL_RESEARCH.md)

Starter map. Record source/version, primitive, invariant, hardware mechanism, targeted cost, conditions, limits and demonstrated transfer. Proposed transfers and speedups require separate evidence.

| Technique | Mechanism / prerequisite | Target / limitation |
|---|---|---|
| [FlashAttention](https://arxiv.org/abs/2205.14135) | Tiled pairwise scores, online normalization, recomputation | HBM IO and storage, not generic FLOP reduction |
| [FlashAttention-2](https://arxiv.org/abs/2307.08691), [3](https://arxiv.org/abs/2407.08608) | Work partition, pipelines/asynchrony, hardware-specific execution | Occupancy/overlap; device dependent |
| [Online softmax](https://arxiv.org/abs/1805.02867) | Mergeable max/shifted exponential sum | Stable streamed LSE; empty/masked tiles |
| Tiling, fusion, recomputation | Keep tiles/intermediates on chip | IO; register/shared-memory pressure, extra work |
| Tensor Cores, mixed precision | Supported tile/dtype, suitable accumulation | Throughput; rounding and conditioning |
| Block sparsity, screening | Known structure or justified exclusion | Avoid work; irregularity, exactness/approximation |
| Parallel scan | Associative partial-state composition | Prefix computation; not arbitrary recurrence |
| Grouped GEMM / MoE-style dispatch | Independent heterogeneous problems | Launch/utilization; imbalance and layout |
| CUDA Graph | Repeated compatible launch graph | Host overhead; capture/shape restrictions |
| Distributed tiling/reduction | Partition data, merge partial states | Capacity; communication cost |

See [primitives](MATHEMATICAL_PRIMITIVES.md) and [algorithms](MATHEMATICAL_ALGORITHMS.md). FlashSinkhorn is a literature example of attention-style IO-aware computation transferred to Sinkhorn; GPU-BDRS shares streamed reduction ideas, not necessarily direct citation lineage. Prefer primary sources and upstream code.

For source code, runnable tutorials and tools indexed by primitive, see the [Kernel Implementation Library](KERNEL_IMPLEMENTATIONS.md) (on demand, no new research gate).

## Additional hardware-aware techniques

Source entry points located 2026-12-08; use as an on-demand reading index.

| Technique / source | Mechanism and target |
| --- | --- |
| [MathDx](https://github.com/NVIDIA/CUDALibrarySamples/tree/main/MathDx) | Device-side BLAS, FFT and factorization inside a kernel; fuse small solves with surrounding work, inspect supported sizes and resources. |
| [Kokkos Batched](https://kokkos.org/kokkos-kernels/docs/API/batched-index.html) | Hierarchical parallelism and composable batched dense/sparse kernels; exploit locality between operations. |
| [Merge-path SpMV](https://mgarland.org/papers/2016/spmv/) / [CSR5](https://arxiv.org/abs/1503.05032) | Balance irregular sparse work over nonzeros; inspect segmented reduction and format overhead. |
| [GPU SpMM](https://arxiv.org/abs/1803.08601) | Combine sparse workload balancing with coalesced access to dense operands. |
| [Flash Linear Attention](https://github.com/fla-org/flash-linear-attention) | Chunked recurrence and state passing; exploit associative or factored updates when supported by the math. |
| [libCEED](https://github.com/CEED/libCEED) | Partial assembly and matrix-free operator evaluation; local basis contractions and memory savings. |
| [ExaModels](https://github.com/madsuite-org/ExaModels.jl) | SIMD-style repeated model structure and sparse derivative evaluation; parallelize homogeneous terms. |
| [ROCm math/compute libraries](https://rocm.docs.amd.com/en/latest/components/core.html) | AMD primitives, BLAS, sparse algebra, FFT and composable kernels; compare layouts, wavefronts and precision. |
| [Randomized low-rank methods](https://doi.org/10.1137/090771806) | Reduce work and data passes with batched sketches; control approximation error and orthogonalization costs. |
| [CUDA-X libraries](https://developer.nvidia.com/cuda/cuda-x-libraries) | Vendor math and sparse/direct solver paths; compare native library dispatch before custom kernels. |
