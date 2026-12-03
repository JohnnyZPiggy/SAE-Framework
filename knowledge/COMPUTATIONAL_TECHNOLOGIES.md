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
