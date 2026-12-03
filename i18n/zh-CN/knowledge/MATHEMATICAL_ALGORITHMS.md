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
