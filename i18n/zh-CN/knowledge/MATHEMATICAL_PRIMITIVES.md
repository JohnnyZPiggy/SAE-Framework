# 数学原语——科研索引

> [English](../../../knowledge/MATHEMATICAL_PRIMITIVES.md) 为规范版本 | [算子研发](../workflows/KERNEL_RESEARCH.md)

连接[算法](MATHEMATICAL_ALGORITHMS.md)和[工艺](COMPUTATIONAL_TECHNOLOGIES.md)。记录形状、恒等式/定义域、依赖或合并规则、成本、数值局限、用途与来源。

| 原语 | 形式 / 条件 | 候选算法 ↔ 工艺 |
|---|---|---|
| GEMV / GEMM | Ax、AB；维度匹配 | OED、不动点 ↔ 分块/厂商 GEMM |
| 成对 map-reduce | z_i=reduce_j φ(x_i,y_j)；可合并归约 | OT、核方法、博弈 ↔ Flash 式分块 |
| LSE / softmax | m=max(z)，s=Σ exp(z−m)，LSE=m+log(s)；按共同最大值重缩放合并 (m,s)，处理空状态 | Sinkhorn、logit ↔ 流式归一化 |
| 结合式归约 | 部分状态组合；浮点顺序影响精度 | 极值、收益 ↔ 树形归约 |
| Prefix scan | 结合式组合得到前缀 | 结构化递推 ↔ scan |
| 低秩更新 | A+UVᵀ；逆矩阵恒等式要求可逆/稳定 | OED、拟牛顿 ↔ 小规模求解 |
| 二次型 | diag(ZBZᵀ) = (ZB)⊙Z 行和 | OED 灵敏度/HVP ↔ 融合 |
| HVP / JVP / VJP | H v、J v、Jᵀv；可行时不构造完整导数矩阵 | 非线性优化 ↔ matrix-free AD/解析算子 |
| 张量收缩 / Kronecker | 列优先 vec 下 (A⊗B) vec(X)=vec(BXAᵀ) | 结构化模型 ↔ GEMM |
| 稀疏 gather/scatter | 索引读取/更新；明确冲突 | 覆盖、图 ↔ 稀疏 kernel |
| Prox / 批量求解 | 指定度量或 A_i x_i=b_i；独立实例 | 分裂 ↔ 分组计算 |

D-optimal 示例：正定 M=LLᵀ，Z=XL⁻ᵀ 的行为 z_iᵀ，H_ij=−(z_iᵀz_j)²。于是 H v=−rowsum((ZB)⊙Z)，B=Zᵀdiag(v)Z。Z 已知时避免 n×n Hessian，将成对 O(n²p) 计算替换为 O(np²)，n 为候选数、p 为特征数。存储取决于实现。只是代数示例，不是原创性或性能结论。

按原语查具体源码、可运行教程及工具：[Kernel 实现知识库](KERNEL_IMPLEMENTATIONS.md)（按需阅读，不增加科研关口）。
