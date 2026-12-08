# Kernel 实现知识库——源码与计算工艺参考

> [English](../../../knowledge/KERNEL_IMPLEMENTATIONS.md) 为规范版本 | [计算工艺](COMPUTATIONAL_TECHNOLOGIES.md) · [数学原语](MATHEMATICAL_PRIMITIVES.md)

这是可检索的实现入口，不是待办清单、依赖列表或性能排名。按计算原语查阅相关源码，学习数学结构、数据布局、片上状态、归约合并规则与调度方式。候选迁移不是原创性或加速结论。资源入口于 2026-12-03 检索；未逐文件审查、编译或实测。

## 学习 / 实现

| 资源 / 源码 | 可借鉴内容 |
|---|---|
| [Triton tutorials](https://triton-lang.org/main/getting-started/tutorials/) | 官方可运行示例：向量加法、融合 softmax、GEMM、layer norm、attention、分组/持久 GEMM、块缩放 GEMM。最小 kernel 的首选入口。 |
| [Triton source](https://github.com/triton-lang/triton) | 编译器与教程源码；研究 lowering、布局、语言操作与测试。 |
| [Triton Gluon introduction](https://github.com/triton-lang/triton/blob/main/python/tutorials/gluon/01-intro.py) | 显式 tile 布局与底层控制；普通 Triton 抽象遮蔽瓶颈时参考。 |
| [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) | SIMT、内存层次、同步、异步执行、CUDA Graph；明确设备约束。 |
| [CUDA Best Practices](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/) | 合并访存、内存流量、占用率与测量方法。 |
| [CUDA Samples](https://github.com/NVIDIA/cuda-samples) | CUDA 示例，包括归约、访存和启动模式；不是自研算子的正确性测试。 |
| [GPU MODE lectures](https://github.com/gpu-mode/lectures) | CUDA、Triton、profiling 与系统相关课程及代码。 |
| [Triton Puzzles](https://github.com/gpu-mode/Triton-Puzzles) | 下标、mask、tile 与归约的小型练习。 |

## 分块与线性代数

| 资源 / 源码 | 可借鉴内容 |
|---|---|
| [CUTLASS](https://github.com/NVIDIA/cutlass) | 分块 GEMM、epilogue、混合精度与流水线；从示例研究布局与调度。 |
| [CuTe DSL](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/overview.html) | Python tile/布局抽象、copy 与 MMA atom；布局关键时对比 Triton。 |
| [ThunderKittens](https://github.com/HazyResearch/ThunderKittens) | CUDA tile 原语与示例；研究共享内存布局与 warp 协作。 |
| [TileLang](https://github.com/tile-ai/tilelang) | Tile DSL 示例；比较调度与内存层级映射，而非只学语法。 |
| [TileGym](https://github.com/NVIDIA/TileGym) | CUDA Tile 示例库与教程；另一类分块实现模式。 |
| [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) | GPU BLAS、Grouped GEMM 与低精度实现；须满足精度契约。 |
| [CUDA Library Samples](https://github.com/NVIDIA/CUDALibrarySamples) | cuBLAS、cuSOLVER、cuSPARSE、cuTENSOR 示例；科学计算复用及强基线候选。 |

## Attention 与融合

| 资源 / 源码 | 可借鉴内容 |
|---|---|
| [FlashAttention](https://github.com/Dao-AILab/flash-attention) | 精确 attention、流式归一化、分块前反向、工作划分及设备专用路径；先研究数据流再借鉴设计。 |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | 推理算子；按需研究变长批次、分页访问与部分 attention 归约。 |
| [FlashMLA](https://github.com/deepseek-ai/FlashMLA) | 潜变量 attention 算子；设备专用布局与调度；不是通用低秩求解器。 |
| [xFormers](https://github.com/facebookresearch/xformers) | 优化 Transformer 模块与 attention 实现；研究分派与输入布局。 |
| [Liger Kernel](https://github.com/linkedin/Liger-Kernel) | Triton 训练算子；归一化、融合损失及 backward 示例；数学允许时避免大 logits 中间量。 |

## 扫描 / 归约 / 不规则计算

| 资源 / 源码 | 可借鉴内容 |
|---|---|
| [NVIDIA CCCL (CUB/Thrust)](https://github.com/NVIDIA/cccl) | 可复用 reduce、scan、sort、select 与分段原语；先看实现再决定是否重写。 |
| [Decoupled look-back scan](https://research.nvidia.com/index.php/publication/2016-03_single-pass-parallel-prefix-scan-decoupled-look-back) | 单遍通信规避前缀扫描；论文连接额外计算与减少全局访存。 |
| [Mamba](https://github.com/state-spaces/mamba) | 选择性状态空间扫描；研究结合式组合、递推结构与状态访存。 |
| [causal-conv1d](https://github.com/Dao-AILab/causal-conv1d) | CUDA depthwise 一维卷积；局部 stencil、短窗口复用与布局。 |
| [DeepEP](https://github.com/deepseek-ai/DeepEP) | 专家并行通信；不规则路由、dispatch/combine；仅在通信相关时参考多 GPU。 |

## 科学计算迁移与基线

| 资源 / 源码 | 可借鉴内容 |
|---|---|
| [FlashSinkhorn](https://github.com/ot-triton-lab/flash-sinkhorn) | Triton 流式 OT、运输算子、梯度及支持的 HVP；Attention 式 IO 思路迁移案例。 |
| [FlashSinkhorn 2](https://arxiv.org/abs/2610.02395) | 块稀疏熵正则 OT；在同一上游仓库查多尺度实现及条件。 |
| [GPU-BDRS](https://arxiv.org/abs/2610.04715) | 显式、点云及可分离网格成本的等价分裂迭代；研究论文，本索引尚无已核实源码链接。 |
| [KeOps](https://github.com/getkeops/keops) | 符号成对 map-reduce、惰性 kernel 与 autodiff；强 matrix-free 基线候选。 |
| [Ginkgo](https://github.com/ginkgo-project/ginkgo) | 稀疏数值线性代数及迭代求解器算子；参考预条件与稀疏运算。 |
| [cuOpt](https://github.com/NVIDIA/cuopt) | GPU 决策优化；查具体求解器源码，并针对适用 LP/优化负载比较。 |

## PyTorch 集成

| 资源 / 源码 | 可借鉴内容 |
|---|---|
| [PyTorch custom operators](https://docs.pytorch.org/tutorials/advanced/custom_ops_landing_page.html) | 按需注册、mutation/aliasing、fake tensor、autograd 与 vmap。 |
| [Triton with torch.compile](https://docs.pytorch.org/tutorials/recipes/torch_compile_user_defined_triton_kernel_tutorial.html) | 直接 Triton 调用、triton_op/wrap_triton、编译与 autograd 组合。 |
| [torch.library](https://docs.pytorch.org/docs/main/library.html) | API 契约；opcheck 查注册，gradcheck 查数学梯度；用版本匹配文档。 |

## 性能剖析 / 基准

| 资源 / 源码 | 可借鉴内容 |
|---|---|
| [Nsight Compute](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html) | kernel 级计数器、内存、占用率与 roofline；针对真实瓶颈选指标。 |
| [Nsight Systems](https://docs.nvidia.com/nsight-systems/UserGuide/index.html) | 时间线、启动/同步及 CPU/GPU 重叠；研究端到端行为。 |
| [Compute Sanitizer](https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html) | 内存与同步诊断；针对已知风险使用，不强制每次探针。 |
| [KernelBench](https://github.com/ScalingIntelligence/KernelBench) | Torch-to-kernel 基准任务及评估方法；不证明新求解器正确或加速。 |
| [GPU MODE reference kernels](https://github.com/gpu-mode/reference-kernels) | 小型 benchmark 任务及参考实现，用于算子练习。 |

## 持续发现

| 资源 / 源码 | 可借鉴内容 |
|---|---|
| [GPU MODE resource stream](https://github.com/gpu-mode/resource-stream) | GPU 编程资料索引，用来发现新工作；声称结论前核查原始来源。 |

## 从原语定位实现

| 数学计算原语 | 优先参考 | 可探索的优化问题（尚待查新） |
|---|---|---|
| 成对 map-reduce / LSE | FlashAttention、KeOps、FlashSinkhorn | OT、离散选择、类型条件期望 |
| GEMM / GEMV / 二次型 / 低秩更新 | Triton GEMM、CUTLASS、CuTe、DeepGEMM、CUDA Library Samples | OED、二阶优化、批量最优响应 |
| 归约 / argmax / top-k / 分段归约 | CCCL、Triton softmax、FlashInfer | 边际收益、子模优化、情景鲁棒优化 |
| 结合式 scan / 局部 stencil | CCCL、Mamba、causal-conv1d | 可结合递推、结构化动态规划 |
| 异构分组 / 稀疏 gather-scatter | Group GEMM 教程、CCCL、DeepEP | 异构子问题、稀疏候选与场景分组 |
| 融合前向/反向、隐式导数 | Liger Kernel、FlashSinkhorn、KeOps | 目标函数、梯度、HVP；验证数学和精度 |

## 使用方法（按需，不增加关口）
1. 从现有 Issue 的数学原语或瓶颈选一至三个相关入口，查看实际实现、测试和适用硬件，不按项目名盲目迁移。
2. 提取最小可复用恒等式/数据流、shape、dtype、依赖、访存、同步与精度假设；记录来源、版本或 commit、许可证及限制。源码参考不等于复制授权。
3. 优先尝试原生/已有实现；仅有具体收益假设才做自定义 kernel，走现有 EXPLORE / VALIDATE。按需使用 profiler、独立 oracle 与强基线；不把排行榜或论文数字当成自己的实测。
4. 可复用发现补回本索引或三大知识库；项目专属实验留在项目。禁止为扩充索引单独生成周期任务或冷启动全量阅读。

见[算子研发](../workflows/KERNEL_RESEARCH.md)与[简洁契约](../governance/SIMPLICITY_CONTRACT.md)。

## 补充 AI/HPC 与优化实现资源

来源入口检索于 2026-12-08；作为按需阅读索引。

| 资源 | 研究重点 |
| --- | --- |
| [Flash Linear Attention](https://github.com/fla-org/flash-linear-attention) | 分块状态更新、线性注意力、递推 kernel 与反向传播。 |
| [SGLang attention backends](https://github.com/sgl-project/sglang/blob/main/docs/docs/advanced_features/attention_backend.mdx) | 按工作负载、布局及硬件调度后端；追踪相关实现。 |
| [MathDx samples](https://github.com/NVIDIA/CUDALibrarySamples/tree/main/MathDx) | cuBLASDx、cuSolverDx、cuFFTDx 与 cuRANDDx 设备端组合。 |
| [NVIDIA MatX](https://github.com/NVIDIA/MatX) | 表达式式 GPU 数值操作、张量变换与 JIT 执行。 |
| [CUDA-X](https://developer.nvidia.com/cuda/cuda-x-libraries) | cuBLAS、cuSOLVER、cuSPARSE、cuDSS、cuTENSOR、cuFFT 及 AmgX 官方入口。 |
| [ROCm libraries](https://rocm.docs.amd.com/en/latest/components/core.html) / [rocPRIM](https://github.com/ROCm/rocPRIM) | AMD 对应参考：可组合 kernel、scan/reduce 与厂商数学库。 |
| [Kokkos Batched](https://kokkos.org/kokkos-kernels/docs/API/batched-index.html) | 可移植分层稠密及稀疏批量算子。 |
| [NVIDIA Warp](https://github.com/NVIDIA/warp) | Python GPU kernel、仿真算子与可微编程。 |
| [libCEED](https://github.com/CEED/libCEED) | 矩阵自由张量积算子与 CUDA/HIP 后端。 |
| [Merge SpMV source](https://github.com/dumerrill/merge-spmv) | CSR 负载均衡与分段累加。 |
| [cuPDLP-C](https://github.com/COPT-Public/cuPDLP-C) / [cuPDLPx](https://github.com/MIT-Lu-Lab/cuPDLPx) | GPU LP 迭代、稀疏算子作用、重启与残差计算。 |
| [OSQP backends](https://github.com/osqp/osqp/blob/master/docs/backends/index.rst) | 凸 QP CUDA 后端及求解器拆解。 |
| [MadNLP GPU tutorial](https://github.com/madsuite-org/MadNLP.jl/blob/master/docs/src/tutorials/gpu.md) / [ExaModels](https://github.com/madsuite-org/ExaModels.jl) | GPU 非线性优化、并行导数与 KKT 求解器集成。 |
| [OTT-JAX](https://github.com/ott-jax/ott) | JAX OT 几何、求解迭代及可微 OT 参考。 |
