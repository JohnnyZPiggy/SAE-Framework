# Kernel Implementation Library — source and technique references

> English normative | [简体中文](../i18n/zh-CN/knowledge/KERNEL_IMPLEMENTATIONS.md) | [Technologies](COMPUTATIONAL_TECHNOLOGIES.md) · [Primitives](MATHEMATICAL_PRIMITIVES.md)

A searchable implementation index, not a task queue, dependency list or performance ranking. Look up relevant source by mathematical primitive; study structure, layout, on-chip state, merge rules and scheduling. Candidate transfers do not establish novelty or speedup. Resource entry points searched on 2026-12-03; individual files were not exhaustively audited, compiled or benchmarked.

## Learn / implement

| Resource / source | What to study |
|---|---|
| [Triton tutorials](https://triton-lang.org/main/getting-started/tutorials/) | Official runnable examples: vector add, fused softmax, GEMM, layer norm, attention, grouped/persistent GEMM, block-scaled GEMM. Start here for a minimal kernel. |
| [Triton source](https://github.com/triton-lang/triton) | Compiler and tutorial source; inspect lowering, layout, language operations and tests. |
| [Triton Gluon introduction](https://github.com/triton-lang/triton/blob/main/python/tutorials/gluon/01-intro.py) | Explicit tile layouts and low-level control; useful when ordinary Triton abstractions hide a bottleneck. |
| [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) | SIMT, memory hierarchy, synchronization, asynchronous execution, CUDA graphs; establish device-specific constraints. |
| [CUDA Best Practices](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/) | Coalescing, memory traffic, occupancy, measurement methodology. |
| [CUDA Samples](https://github.com/NVIDIA/cuda-samples) | Concrete CUDA examples, including reductions and memory/launch patterns; not a correctness suite for your kernel. |
| [GPU MODE lectures](https://github.com/gpu-mode/lectures) | Lectures and runnable material across CUDA, Triton, profiling and systems. |
| [Triton Puzzles](https://github.com/gpu-mode/Triton-Puzzles) | Small exercises for indexing, masks, tiles and reductions. |

## Tile and linear algebra

| Resource / source | What to study |
|---|---|
| [CUTLASS](https://github.com/NVIDIA/cutlass) | Tiled GEMM, epilogues, mixed precision, pipelines; inspect examples for layout and scheduling. |
| [CuTe DSL](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/overview.html) | Python tile/layout abstractions, copy and MMA atoms; compare to Triton when layout is central. |
| [ThunderKittens](https://github.com/HazyResearch/ThunderKittens) | CUDA tile primitives and examples; study shared-memory layouts and warp-level cooperation. |
| [TileLang](https://github.com/tile-ai/tilelang) | Tile DSL examples; compare scheduling and memory-level mapping, not just language syntax. |
| [TileGym](https://github.com/NVIDIA/TileGym) | CUDA Tile example library and tutorials; alternative tile-based implementation patterns. |
| [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) | GPU BLAS kernels, grouped GEMM and low-precision implementation patterns; precision contract matters. |
| [CUDA Library Samples](https://github.com/NVIDIA/CUDALibrarySamples) | cuBLAS, cuSOLVER, cuSPARSE, cuTENSOR examples; strong reuse/baseline candidates for scientific computing. |

## Attention and fusion

| Resource / source | What to study |
|---|---|
| [FlashAttention](https://github.com/Dao-AILab/flash-attention) | Exact attention, streamed normalization, tiled forward/backward, work partition and hardware-specific paths. Study data movement before copying kernel design. |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | Serving kernels; inspect variable-length batches, paged data access and partial attention reductions as applicable. |
| [FlashMLA](https://github.com/deepseek-ai/FlashMLA) | Latent attention kernels; hardware-specific data layouts and scheduling. Not a universal low-rank solver. |
| [xFormers](https://github.com/facebookresearch/xformers) | Optimized transformer blocks and attention implementations; study dispatch and supported input layouts. |
| [Liger Kernel](https://github.com/linkedin/Liger-Kernel) | Triton training kernels; normalization, fused loss and backward examples; avoid materializing large intermediate logits when the math permits. |

## Scan / reductions / irregular work

| Resource / source | What to study |
|---|---|
| [NVIDIA CCCL (CUB/Thrust)](https://github.com/NVIDIA/cccl) | Reusable reduce, scan, sort, select and segmented primitives; inspect implementation before reinventing. |
| [Decoupled look-back scan](https://research.nvidia.com/index.php/publication/2016-03_single-pass-parallel-prefix-scan-decoupled-look-back) | Single-pass communication-avoiding prefix scan; paper connects redundant computation and reduced global traffic. |
| [Mamba](https://github.com/state-spaces/mamba) | Selective state-space scan; examine associative composition, recurrence structure and memory-conscious state updates. |
| [causal-conv1d](https://github.com/Dao-AILab/causal-conv1d) | CUDA depthwise 1-D convolution; local stencil, short-window reuse and layout patterns. |
| [DeepEP](https://github.com/deepseek-ai/DeepEP) | Expert-parallel communication; irregular routing and dispatch/combine patterns. Multi-GPU reference only when communication matters. |

## Scientific transfer and baselines

| Resource / source | What to study |
|---|---|
| [FlashSinkhorn](https://github.com/ot-triton-lab/flash-sinkhorn) | Triton streamed OT, transport application, gradients and supported HVPs; concrete transfer of attention-style IO ideas. |
| [FlashSinkhorn 2](https://arxiv.org/abs/2610.02395) | Block-sparse entropic OT; inspect the same upstream repository for multiscale code and conditions. |
| [GPU-BDRS](https://arxiv.org/abs/2610.04715) | Equivalent splitting iterations for explicit, point-cloud and separable-grid costs; study paper, no verified code link in this index. |
| [KeOps](https://github.com/getkeops/keops) | Symbolic pairwise map-reduce, lazy kernels and autodiff; strong matrix-free baseline. |
| [Ginkgo](https://github.com/ginkgo-project/ginkgo) | Sparse numerical linear algebra and iterative solver kernels; reference for preconditioning and sparse operators. |
| [cuOpt](https://github.com/NVIDIA/cuopt) | GPU decision optimization; inspect solver-specific source and benchmark against appropriate LP/optimization workloads. |

## PyTorch integration

| Resource / source | What to study |
|---|---|
| [PyTorch custom operators](https://docs.pytorch.org/tutorials/advanced/custom_ops_landing_page.html) | Registration, mutation/aliasing, fake tensors, autograd and vmap when needed. |
| [Triton with torch.compile](https://docs.pytorch.org/tutorials/recipes/torch_compile_user_defined_triton_kernel_tutorial.html) | Direct Triton calls, triton_op/wrap_triton, compilation and autograd composition. |
| [torch.library](https://docs.pytorch.org/docs/main/library.html) | API contract, opcheck for registration and gradcheck for mathematical gradients; use version-matched docs. |

## Profiling / benchmarks

| Resource / source | What to study |
|---|---|
| [Nsight Compute](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html) | Kernel-level counters, memory, occupancy and roofline; select metrics for the actual bottleneck. |
| [Nsight Systems](https://docs.nvidia.com/nsight-systems/UserGuide/index.html) | Timeline, launch/synchronization and CPU/GPU overlap; investigate end-to-end behavior. |
| [Compute Sanitizer](https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html) | Memory and synchronization diagnostics; use for named risks, not mandatory for every probe. |
| [KernelBench](https://github.com/ScalingIntelligence/KernelBench) | Torch-to-kernel benchmark tasks and evaluation patterns; not proof of correctness or speed for a new solver. |
| [GPU MODE reference kernels](https://github.com/gpu-mode/reference-kernels) | Small benchmark tasks and reference implementations for kernel practice. |

## Discovery

| Resource / source | What to study |
|---|---|
| [GPU MODE resource stream](https://github.com/gpu-mode/resource-stream) | Curated GPU programming links for finding newer work; verify primary sources before claiming results. |

## Lookup by primitive

| Mathematical primitive | First references | Candidate optimization applications (novelty unverified) |
|---|---|---|
| Pairwise map-reduce / LSE | FlashAttention, KeOps, FlashSinkhorn | OT, discrete choice, type-conditional expectation |
| GEMM / GEMV / quadratic form / low-rank update | Triton GEMM, CUTLASS, CuTe, DeepGEMM, CUDA Library Samples | OED, second-order optimization, batched best responses |
| Reduction / argmax / top-k / segmented reduction | CCCL, Triton softmax, FlashInfer | Marginal gains, submodular and scenario-robust optimization |
| Associative scan / local stencil | CCCL, Mamba, causal-conv1d | Associative recurrences, structured dynamic programming |
| Heterogeneous grouping / sparse gather-scatter | Group GEMM tutorial, CCCL, DeepEP | Heterogeneous subproblems, sparse candidates and scenario grouping |
| Fused forward/backward, implicit derivatives | Liger Kernel, FlashSinkhorn, KeOps | Objectives, gradients, HVPs; verify mathematics and accuracy |

## How to use (on demand, no new gate)
1. Select one to three relevant sources from the current Issue's primitive or bottleneck; inspect actual implementation, tests and supported hardware rather than matching by project name.
2. Extract the smallest reusable identity/dataflow, shapes, dtype, dependencies, traffic, synchronization and precision assumptions; record source, version or commit, license and limitations. A source link does not grant copying rights.
3. Prefer native/upstream reuse; build a custom kernel only for a concrete benefit hypothesis under existing EXPLORE / VALIDATE. Use profiler, independent oracle and strong baseline as relevant; never report leaderboard or paper timings as your own measurements.
4. Propose reusable findings to this index or the three knowledge indexes; project-specific experiments stay in the project. No separate periodic collection tasks or full cold-start reading.

See [Kernel Research](../workflows/KERNEL_RESEARCH.md) and the [Simplicity Contract](../governance/SIMPLICITY_CONTRACT.md).

## Additional AI/HPC and optimization implementation references

Source entry points located 2026-12-08; use as an on-demand reading index.

| Resource | What to inspect |
| --- | --- |
| [Flash Linear Attention](https://github.com/fla-org/flash-linear-attention) | Chunkwise state updates, linear attention, recurrence kernels and backward paths. |
| [SGLang attention backends](https://github.com/sgl-project/sglang/blob/main/docs/docs/advanced_features/attention_backend.mdx) | Backend dispatch by workload, layout and hardware; follow relevant implementations. |
| [MathDx samples](https://github.com/NVIDIA/CUDALibrarySamples/tree/main/MathDx) | cuBLASDx, cuSolverDx, cuFFTDx and cuRANDDx device-side composition. |
| [NVIDIA MatX](https://github.com/NVIDIA/MatX) | Expression-based numerical GPU operations, tensor transforms and JIT execution. |
| [CUDA-X](https://developer.nvidia.com/cuda/cuda-x-libraries) | Direct entry points to cuBLAS, cuSOLVER, cuSPARSE, cuDSS, cuTENSOR, cuFFT and AmgX. |
| [ROCm libraries](https://rocm.docs.amd.com/en/latest/components/core.html) / [rocPRIM](https://github.com/ROCm/rocPRIM) | AMD counterpart references: composable kernels, scan/reduce and vendor math libraries. |
| [Kokkos Batched](https://kokkos.org/kokkos-kernels/docs/API/batched-index.html) | Portable hierarchical dense and sparse batched operators. |
| [NVIDIA Warp](https://github.com/NVIDIA/warp) | Python-to-GPU kernels, simulation operators and differentiable programming. |
| [libCEED](https://github.com/CEED/libCEED) | Matrix-free tensor-product operators and CUDA/HIP backends. |
| [Merge SpMV source](https://github.com/dumerrill/merge-spmv) | CSR load balancing and segmented accumulation. |
| [cuPDLP-C](https://github.com/COPT-Public/cuPDLP-C) / [cuPDLPx](https://github.com/MIT-Lu-Lab/cuPDLPx) | GPU LP iterations, sparse operator application, restart and residual computation. |
| [OSQP backends](https://github.com/osqp/osqp/blob/master/docs/backends/index.rst) | CUDA backend and solver decomposition for convex QP. |
| [MadNLP GPU tutorial](https://github.com/madsuite-org/MadNLP.jl/blob/master/docs/src/tutorials/gpu.md) / [ExaModels](https://github.com/madsuite-org/ExaModels.jl) | GPU nonlinear optimization, parallel derivatives and KKT solver integration. |
| [OTT-JAX](https://github.com/ott-jax/ott) | JAX OT geometry, solver loops and differentiable OT references. |
