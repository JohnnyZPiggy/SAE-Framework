# 数学算法——科研索引

> [English](../../../knowledge/MATHEMATICAL_ALGORITHMS.md) 为规范版本 | [算子研发](../workflows/KERNEL_RESEARCH.md)

初始索引，不是原创性或性能结论。按需补充目标、公式/形状、真实瓶颈、条件、已查最强基线/版本、证据、[原语](MATHEMATICAL_PRIMITIVES.md)和[工艺](COMPUTATIONAL_TECHNOLOGIES.md)。

| 算法族 | 结构 | 候选原语 / 科研问题 |
|---|---|---|
| 熵正则 OT / Sinkhorn | 交替边际归一化、隐式成对成本 | LSE、成对归约；[FlashSinkhorn](https://arxiv.org/abs/2602.03067) |
| 离散 OT / Bregman Douglas–Rachford | Bregman 分裂、边际投影 | LSE、隐式成本；查 [GPU-BDRS](https://arxiv.org/abs/2610.04715) 条件 |
| 最优实验设计 | Xᵀdiag(w)X、求解、二次型 | GEMM、低秩更新、HVP；可行时避免稠密候选 Hessian |
| 商品组合优化 | 选择模型特定概率与收益 | 归约、适用 logit 形式的 LSE；搜索还是评估瓶颈 |
| 子模优化 | 边际收益 F(S∪{i})−F(S) | max/sum、稀疏 gather；不破坏自适应依赖的批量评估 |
| 不动点迭代 | x_next=T(x)；Anderson 加速 | matvec、归约、最小二乘；步间依赖 |
| 贝叶斯/鲁棒博弈均衡 | 条件期望、最优响应映射/对应 | 核 matvec、批量子问题；存在性不推出迭代收敛 |
| 凸/非线性优化、分裂 | prox、求解、梯度 | GEMV/GEMM、HVP；保持收敛性 |
| 动态规划 | Bellman 更新 | min/max/LSE、稀疏转移；scan 仅适用于结合式重构 |
| 鲁棒优化 | 情景极值、遗憾、嵌套子问题 | 批量求解、归约、筛选；不确定集语义 |

最强实现与未验证空白须针对具体研究查证。[TorchOED](https://github.com/JohnnyZPiggy/TorchOED) 是项目参考，不是通用性能基线。

## 补充算法族与参考资料

来源入口检索于 2026-12-08；作为按需阅读索引。

| 算法族 / 来源 | 结构与研究方向 |
| --- | --- |
| [cuPDLP-C](https://github.com/COPT-Public/cuPDLP-C) / [cuPDLPx](https://github.com/MIT-Lu-Lab/cuPDLPx) | 线性规划原始—对偶一阶迭代；稀疏 A/Aᵀ 作用、投影、残差归约与重启。 |
| [OSQP](https://github.com/osqp/osqp/blob/master/docs/backends/index.rst) | 算子分裂凸二次规划；重复线性求解、投影与残差；对照 CUDA 后端。 |
| [MadNLP](https://github.com/madsuite-org/MadNLP.jl/blob/master/docs/src/tutorials/gpu.md) / [ExaModels](https://github.com/madsuite-org/ExaModels.jl) | 非线性规划；稀疏导数、结构化 KKT 求解与并行模型求值。 |
| [OTT-JAX](https://github.com/ott-jax/ott) | 可微最优传输；研究隐式几何、Sinkhorn、低秩形式与微分。 |
| [Halko–Martinsson–Tropp](https://doi.org/10.1137/090771806) | 随机低秩近似；草图 Y=AΩ、正交化及小规模 SVD；选择过采样与误差要求。 |
| [Hutch++](https://arxiv.org/abs/2010.09649) | 基于矩阵向量积与低秩降方差的随机迹估计；适用于迹准则与隐式逆。 |
| [Ginkgo](https://github.com/ginkgo-project/ginkgo) | Krylov 迭代求解器及预条件；研究 SpMV、内积、残差停止与条件数。 |
| [libCEED](https://github.com/CEED/libCEED) | 矩阵自由有限元算子；张量积基、局部求积与 gather/scatter。 |
| [Merge-based SpMV](https://mgarland.org/papers/2016/spmv/) | 稀疏矩阵向量积；利用非零元与行边界平衡工作量。 |
| [CSR5](https://arxiv.org/abs/1503.05032) | 分块稀疏格式；分段归约与格式转换成本的摊销。 |
| [GPU SpMM](https://arxiv.org/abs/1803.08601) | 稀疏—稠密乘法；利用稠密特征维度与负载均衡。 |
