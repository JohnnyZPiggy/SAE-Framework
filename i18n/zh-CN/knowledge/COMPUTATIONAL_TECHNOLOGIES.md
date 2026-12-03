# 计算工艺——科研索引

> [English](../../../knowledge/COMPUTATIONAL_TECHNOLOGIES.md) 为规范版本 | [算子研发](../workflows/KERNEL_RESEARCH.md)

初始索引。记录来源/版本、原语、不变量、硬件机制、目标成本、条件、局限及已证迁移案例。候选迁移和加速须另有证据。

| 工艺 | 机制 / 前提 | 目标 / 限制 |
|---|---|---|
| [FlashAttention](https://arxiv.org/abs/2205.14135) | 分块成对 score、流式归一化、重计算 | HBM IO 与存储，不普遍减少 FLOPs |
| [FlashAttention-2](https://arxiv.org/abs/2307.08691)、[3](https://arxiv.org/abs/2407.08608) | 工作划分、流水线/异步、硬件特定执行 | 占用率/重叠；依赖设备 |
| [Online softmax](https://arxiv.org/abs/1805.02867) | 可合并最大值/移位指数和 | 稳定流式 LSE；空块/mask |
| 分块、融合、重计算 | 片上保存块/中间量 | IO；寄存器/共享内存压力、额外计算 |
| Tensor Core、混合精度 | 支持的块/dtype、适当累积 | 吞吐；舍入与条件数 |
| Block sparsity、筛选 | 已知结构或有依据的排除 | 避免计算；不规则性、精确/近似义务 |
| Parallel scan | 结合式部分状态组合 | 前缀计算；非任意递推 |
| Grouped GEMM / MoE 式分派 | 独立异构问题 | 启动/利用率；不均衡与布局 |
| CUDA Graph | 兼容重复启动图 | 主机开销；capture/形状限制 |
| 分布式分块/归约 | 数据划分、部分状态合并 | 容量；通信成本 |

见[原语](MATHEMATICAL_PRIMITIVES.md)与[算法](MATHEMATICAL_ALGORITHMS.md)。FlashSinkhorn 是 Attention 式 IO-aware 计算迁移到 Sinkhorn 的文献案例；GPU-BDRS 共享流式归约思想，不必然存在直接引用谱系。优先原始来源及上游源码。

按原语查具体源码、可运行教程及工具：[Kernel 实现知识库](KERNEL_IMPLEMENTATIONS.md)（按需阅读，不增加科研关口）。
