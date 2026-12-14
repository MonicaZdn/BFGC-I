# BFGC-I 缺失条件与实验数据清单

> 依据：`BFGC-I_Indicator-Constrained_Fine-Grained_Clustering_研究方案.md`、`BFGC-I_研究现状_关键问题_创新点.md`、`左丹妮-证据表示与共识学习：大规模集成聚类研究综述.pdf`、`参考论文逻辑.pdf`，以及当前 `src/` 实现和已有汇总文件。
>
> 用途：把论文主张、缺失条件与实验数据逐项对应。实验跑完后按本清单回收原始数据，再回填 `BFGC-I_manuscript` 中的表和图。

---

## 1. 判定基准

### 1.1 参考论文的逻辑转译

参考论文 FedLGD 的组织方式是：问题观察 -> 方法 -> 理论 -> 主结果 -> 多条件验证 -> 消融/可视化 -> 效率与附加属性 -> 结论。BFGC-I 沿用同一证据链，内容替换为属性图聚类。

| 参考论文环节 | 参考论文的功能 | BFGC-I 对应内容 |
|---|---|---|
| Abstract | 问题、方法、可量化结果闭合 | 两阶段缺口、\(P_F\) 桥接、单阶段求解、实验结论 |
| Introduction | 用一个小观察把问题量化，再给出方法与贡献 | 图学习与划分分离的残差；比例关联的簇规模偏斜；两条证据线的接合 |
| Method | 总览图、组件、算法 | \(W=\bar X\bar X^\top+2\alpha f(A)\)、\(P_F\)、逐行坐标下降 |
| Theory | 在明确假设下给出引理/定理 | 投影性质、精确等价、有限收敛；需补非空簇的可行域 |
| Main experiment | 多数据集、多基线、统一协议 | 属性图与图像图上的 ACC/NMI/ARI/F1 或 PUR/NE |
| Multi-condition experiment | 架构、采样比例等条件轴 | 数据集族、平衡程度、构图方式、规模、初始化与随机种子 |
| Ablation | 正则项、迭代次数、步数 | \(\lambda\)、\(\alpha\)、滤波阶 \(k\)、邻近阶 \(P\)、特征/结构分量、构图方式 |
| Visualization | t-SNE 解释机制 | \(\bar X\)、\(UF^\top\)、平衡前后簇大小直方图 |
| Efficiency | 计算量随轮次/数据集变化 | \(W\) 构造、初始化、坐标下降、扫描轮数、峰值内存 |
| Secondary property | 隐私保护与攻击实验 | 平衡行为：ACC-NE 曲线、簇大小分布、最小/最大簇占比 |
| Conclusion | 回收证据、限定适用范围、给出扩展 | 中规模属性图主结论；锚点、多视图、软隶属作为扩展 |

### 1.2 综述给出的四条硬约束

| 综述结论 | 对 BFGC-I 的直接要求 |
|---|---|
| 证据表示是在计算/存储预算下压缩证据，并承担相应误差 | 必须报告 \(W\) 的 \(O(n^2)\) 存储、构图时间、求解时间与峰值内存；锚点版本必须单独报告 \(m\)、覆盖条件与相对全模型的误差 |
| 不同证据表示必须匹配相应的共识机制 | 在同一个 \(W\) 上比较“谱松弛 + k-means”和“直接离散更新”，分离亲和构造与求解器两类贡献 |
| 效率—质量权衡须作为一条曲线报告，而非只报单点精度 | 主结果之外必须有时间—精度、ACC—NE、规模—质量三类曲线 |
| 锚点近似的误差随 \(m\) 衰减、覆盖不足时的失效边界需要定量刻画 | 论文若保留锚点扩展，必须给出 \(m/n\)、质量和时间随 \(m\) 的变化；若不保留，主文范围固定在中规模 |

### 1.3 当前资产与缺口

| 资产 | 已具备 | 仍需补齐 |
|---|---|---|
| 模型与理论 | \(P_F\) 投影/共联解释、三项目标、精确等价、逐行增益、有限收敛 | 可行域中“每簇非空”的形式定义；复杂度与当前实现路径的对应 |
| `src/` 实现 | 三种初始化、空簇补齐、逐行更新、单调性检查、KNN 回退 | 运行时间/内存未落盘；候选得分未缓存 \(Ws_j\)，与论文附录中的缓存写法不一致 |
| `BFGC-I_ablation_summary.xlsx` | 6 个 D 编号数据集上的部分消融，ACC/NMI 均值与标准差 | 缺 ARI、NE、F1/PUR、时间、扫描轮数、簇大小；缺 \(\alpha=0\)、纯结构 \(W\)、滤波阶 \(k\) |
| `src/outs/additions_bfgc_i.json` | 20 个 D 编号数据集上的 BFGC-I ACC/NMI/ARI 均值与标准差 | 只有 BFGC-I；无数据集名称/统计；无基线、NE、F1/PUR、时间、收敛与簇大小 |
| 论文框架 | 数据集表、主表、平衡图、消融表、收敛图、可视化图、运行表均已预留 | 全部数值为 `TBD`；数据集名称与正在运行的 D 编号尚未冻结 |
| 基线名单 | `实验/候选数据集.txt` 已列出 10 个聚类/集成对照；论文框架另列 FGC、AGC、SBMC 等 | 两份名单需要合并为一套：图学习、平衡割、集成/共识、内部受控基线四组 |

---

## 2. 缺少的条件

### C1 数据集身份、角色与预处理条件（P0）

**当前缺口。** 正在运行的结果使用 `D1`、`D3`、`D54` 等编号，而论文框架使用 Cora、Citeseer、Pubmed、Wiki、ORL 等公开名称；`additions_bfgc_i.json` 的 `datasets` 字段为空。当前消融汇总表的页脚只给出部分 D 编号名称，例如 `D3=vowel15_data`、`D54=CNAE9_data`、`D68=binalpha_uni`、`D70=Mpeg7_uni`、`D73=corel_5k_uni`、`D84=TDT2_20_uni`。

**必须满足。**

1. 冻结一套最终数据集名单，并为每个 D 编号建立唯一映射：公开名称、来源、版本、许可证、节点数 \(n\)、边数或非零数 \(m\)、特征维数 \(d\)、簇数 \(c\)、类别计数、最大/最小类别比例（不平衡比）、图密度、连通分量数。
2. 标注每个数据集的任务角色：主精度、平衡压力、规模、扩展。一个数据集只承担一个主角色，避免同一结果同时支撑多条互不相关的结论。
3. 固定预处理：特征是否 `mapminmax` 到 \([0,1]\)、是否标准化、构图来自原始图还是 KNN、KNN 的 \(k\)、是否对称化、是否去自环。所有方法共用同一份处理后的 \((X,A,c)\)。
4. 标签只用于评价；任何用标签挑超参数的配置必须标记为 `oracle` 或在正文中单列，主结果使用统一的无标签选参或固定选参协议。

**通过标准。** 论文表 1 的每一行都能由 `dataset_manifest.csv` 追溯到原始文件；主表、消融表、平衡图、规模表中的每个数据集都出现在同一份 manifest 中。

### C2 基线可比性与调参协议条件（P0）

**当前缺口。** 论文框架将 FGC、AGC、MGAE、DAEGC、SBMC、EBMC、LABIN、TBAWEC 与证据累积放在四组基线中；`实验/候选数据集.txt` 则列出 k-means、SC、U-SPEC、ECPCS-HC、ECPCS-MC、ACMK、ECCMS、TBAWEC、FSEC。两套名单需要在主表前收口。当前 `BFGC_I_demo.m` 对 k-means 取 10 次中 ACC 最高的一次，对 BFGC-I 报 10 次均值；主表若沿用该聚合方式，基线会获得不同的统计待遇。

**必须满足。**

1. 基线分四组：属性图学习（FGC、AGC）；平衡割（SBMC、EBMC、LABIN）；集成/共识（TBAWEC、LWEA、ECPCS、U-SPEC、ACMK、ECCMS、FSEC 中实际跑通的子集）；内部受控（`KMeans(\(\bar X\))`、`Spectral(\(W\))+KMeans`、`\(\lambda=0\)` 的比率关联）。
2. 所有方法使用同一 \(c\)、同一输入版本、同一运行次数与同一聚合方式。主表统一报 10 次均值±标准差；`best-of-10` 仅作为诊断行或附录，不进入主表。
3. 超参数搜索预算一致。论文中明确写：搜索空间、搜索次数、选参准则、是否使用标签。无标签选参与 oracle 选参分别成表。
4. 对集成类基线单独写清基划分协议：基划分数量 \(M\)、基聚类器、随机种子、子采样或特征子集、是否使用图结构。若使用同一 \(X/A\) 生成基划分，必须固定该生成器。
5. 给出每方法配置清单：实现版本、公开代码链接、停止准则、默认参数覆盖、运行硬件。

**通过标准。** 主表中任一单元格都能追溯到一次同协议的运行；同一数据集上，所有方法共享同一预处理哈希、同一 \(c\) 和同一随机种子集合。

### C3 度量方向与平衡证据条件（P0）

**当前缺口。** 当前实现 `Nentro.m` 计算 \(H/\log_2 K\)：簇大小越均匀，NE 越接近 1，因此 **NE 越高越均衡**；论文框架表 2 的说明写成“NE 越低越好”。此外，框架主表使用 F1，而当前输出只有 ACC/NMI/ARI/NE，没有 F1 或 PUR。

**必须满足。**

1. 主表只保留一套已实现、已核对的指标。推荐：ACC、NMI、ARI、PUR；若保留 F1，需明确是 pair-F1 还是 macro-F1，并补算所有方法。不要在同一主表里混用未定义方向的分数。
2. NE 的正式定义写清：
   \[
   \mathrm{NE}=\frac{-\sum_{j=1}^{c}p_j\log_2 p_j}{\log_2 c},
   \qquad p_j=n_j/n,
   \]
   并注明 **NE 越高越均衡**。若采用误差记法，统一写 \(\mathrm{NE}_{loss}=1-\mathrm{NE}\)，并在表头注明方向。
3. 同时报告簇大小向量、最小簇占比、最大簇占比、簇大小变异系数
   \[
   \mathrm{CV}=\frac{\operatorname{std}(n_1,\ldots,n_c)}
   {\operatorname{mean}(n_1,\ldots,n_c)}.
   \]
   CV 越低越均衡，和 NE 形成互补。
4. 所有主结果同时记录预测簇数 `predicted_c`。若预测簇数少于目标 \(c\)，该次运行记为 `invalid`，不得用单簇的 NE 进入主表。

**通过标准。** 主表、平衡图、簇大小直方图、文本表述使用同一套 NE 方向；平衡结论能由“ACC/NMI + NE + CV + 簇大小直方图”四类证据互相复核。

### C4 证据表示拆解条件（P0）

**当前缺口。** 现有消融覆盖完整模型、去滤波、\(\lambda=0\)、\(P=1\)、\(P=3\)，新汇总文件另有一个共联对照；缺 \(\alpha=0\)、纯结构 \(\bar W=2\alpha f(A)\)、滤波阶 \(k\) 的变化和统一的 ARI/NE/时间。

**必须满足。**

至少跑下列 8 个变体，且使用同一份数据和同一组 10 个种子：

| 变体 | 构造 | 回答的问题 |
|---|---|---|
| Full | \(W=\bar X\bar X^\top+2\alpha f(A)\) | 完整模型 |
| \(\lambda=0\) | 去掉平衡项 | 平衡项贡献 |
| \(\alpha=0\) | \(W=\bar X\bar X^\top\) | 结构分量的边际贡献 |
| Pure structure | \(W=2\alpha f(A)\) | 仅结构证据时的上限与退化 |
| Raw \(X\) | 用 \(X\) 替代 \(\bar X\) | 低通滤波贡献 |
| Filter \(k=1,2,3\) | 改变 \(k\) | 特征感受野 |
| Proximity \(P=1,2,3\) | 改变 \(P\) | 高阶邻近阶数 |
| Graph construction | 原始图 vs KNN \(k=3,5,10\) | 构图敏感性；有原始图的数据集才跑 |

**通过标准。** 每个变体都报告 ACC、NMI、ARI、NE（以及选定的 PUR/F1）、运行时间；相对 Full 的差值同时给绝对差与百分比。结论至少要在两个数据集族上方向一致，不能由单个数据集决定。

### C5 优化行为、初始化与实现一致性条件（P0）

**当前缺口。**

1. 论文可行域目前写成 \(F\mathbf 1=\mathbf 1\)，而证明使用“每簇非空”。需把可行域正式写成
   \[
   \mathcal I=\left\{F\in\{0,1\}^{n\times c}:\;F\mathbf 1_c=\mathbf 1_n,\;F^\top\mathbf 1_n\ge\mathbf 1_c\right\}.
   \]
   当前实现通过“大小为 1 的簇不能移出最后成员”和空簇补齐保证这一点，论文与代码需使用同一表述。
2. 论文附录写到缓存 \(Ws_j\) 后做逐行更新；当前 `bfgc_cd.m` 在每次候选评分中计算 `F(:,j)'*W(:,i)`，没有维护 \(Ws_j\)。因此单轮实际代价与论文声明的 \(O(nc)\) 路径不同。
3. 三种初始化 `spec`、`kmX`、`kmW` 目前只保留目标值最高的一个；需要报告三种初始化各自的最终目标、扫描轮数、ACC/NMI，以及胜出频率。

**必须满足。**

- 论文的方法/复杂度小节与最终代码路径一致：保留当前实现，就按实际列扫描路径描述；采用 \(Ws_j\) 缓存，就补齐缓存维护并重新测量运行时间。
- 每次运行保存完整 `objHist`、每轮接受移动数、达到 \(\varepsilon=10^{-6}\) 或实际阈值的轮数、是否出现单调性下降、最终空簇数。
- 以 10 个固定种子比较三种初始化，并比较“单初始化”与“三初始化取最优”的均值、标准差和时间开销。
- 正式证明和实验都使用含非空簇约束的 \(\mathcal I\)。

**通过标准。** 所有主结果运行的目标历史单调不减；扫描轮数有上限并落盘；三种初始化的波动范围可量化；论文中的复杂度声明能在运行剖析中对应到具体阶段。

### C6 规模、内存与锚点压缩条件（P0，若保留大规模主张）

**当前缺口。** `bfgc_build_W.m` 显式拒绝 \(n>20000\)；\(W\) 为 \(n\times n\) 稠密矩阵。综述指出锚点级证据可将存储降到 \(O(nm)\)、分解降到 \(O(m^3)\)，但会引入锚点覆盖不足与低秩误差。当前论文只有“锚点扩展”文字，没有对应数据。

**必须满足。**

1. 先固定主模型支持范围：中规模属性图，\(n\le 20000\)，主表报告实际规模。主文不使用未运行的“大规模”措辞。
2. 若保留锚点扩展，单独定义：锚点来源（k-means、BKHK、随机采样）、锚点数 \(m\)、锚图 \(Z\)、近似 \(\hat W\)、更新公式与复杂度。
3. 画规模阶梯：\(n\) 至少覆盖 4 个档位，报告构图时间、初始化时间、求解时间、扫描轮数、峰值内存和 ACC/NMI；给出全模型与锚点模型的质量差与时间/内存收益。
4. 报告 \(m/n\)、锚点覆盖率或重构误差 \(\|W-\hat W\|_F/\|W\|_F\)，并注明质量下降允许区间。

**通过标准。** 时间和内存曲线随 \(n\) 增长可解释；锚点模型有相对全模型的明确质量—成本区间；主文结论与支持规模一致。

### C7 多条件鲁棒性与统计条件（P1）

**当前缺口。** 参考论文在主结果后继续改变架构、每类样本数、客户端采样比例和真实数据；BFGC-I 当前只有单配置主结果与局部消融，尚无多条件表和统计检验。

**必须满足。**

1. 条件轴至少覆盖：属性图族 vs 图像图族；平衡数据 vs 不平衡数据；原始图 vs KNN 构图；小/中规模；10 个随机种子。
2. 参数敏感性用一维扫描与一个小型二维网格：\(\alpha,\lambda\in\{10^{-4},10^{-3},10^{-2},10^{-1},1\}\)，\(k\in\{1,2,3\}\)，\(P\in\{1,2,3\}\)。对每个设置报告均值、标准差和稳定区间。
3. 统计：10 次运行给均值±95% 置信区间；同种子配对比较用 Wilcoxon 符号秩检验；多数据集平均排名用 Friedman + Nemenyi；报告效应量或均值差置信区间。
4. 选参协议写清：固定选参、无标签目标选参、oracle 选参三种分别标注。主表只用其中一种作为统一协议。

**通过标准。** 主结论在至少两个数据集族和两个构图设置上成立；显著性表述只在有检验结果时出现。

### C8 可视化与主张—证据闭环条件（P1）

**当前缺口。** 论文框架的图 3–5 仍是占位；图 5 的 t-SNE 还没有指定数据来源、运行种子、标签配色和平衡案例。

**必须满足。**

1. 图 3：\(\lambda\) 扫描曲线 + 代表性 \(\lambda\) 的簇大小直方图；每个点对应 10 次均值，误差条为方差。
2. 图 4：每个数据集组的 `objHist` 随扫描轮次曲线；标注收敛阈值和实际轮数。
3. 图 5：同一固定种子的 \(\bar X\)、\(UF^\top\) 二维嵌入；颜色用真实标签或预测标签中的一种并固定；同时给出 λ 前后两组簇大小直方图。
4. 所有图的数据落盘为 CSV；图注写清运行种子、模型配置和选择的代表性运行规则（例如按目标中位数选，不按 ACC 最高挑）。
5. 维护一张“主张—实验—表/图”映射表；摘要和贡献列表中的每个定量结论都指向一个具体表或图。

**通过标准。** 任一正文结论都能回到一张表或图；任一图都能回到原始 run；图的代表性运行规则可复现。

---

## 3. 需要回收的实验数据

### E1 数据集清单（P0）

**回答的问题。** 论文到底在哪些数据上成立？每个数据集承担什么角色？

**字段。**

`dataset_id, public_name, source, version_or_year, license, role, n, m_edges, d, c, class_counts, imbalance_ratio, graph_source, knn_k, feature_preprocess, connected_components, data_hash`

`role` 仅允许 `main_graph`、`balance_balanced`、`balance_unbalanced`、`scale`、`extension`。

**产物。** `dataset_manifest.csv`，以及 D 编号到公开名称的唯一映射。

### E2a 问题观察诊断（P1，引言使用定量观察时必跑）

**回答的问题。** 两阶段图学习与最终离散划分之间有多大目标残差？无平衡的比率关联把簇大小推向多偏斜？

**字段。**

`dataset_id, method, stage, run_id, seed, continuous_objective, discrete_objective, relative_gap, affinity_partition_residual, target_c, predicted_c, cluster_size_cv, NE, ACC, NMI`

`stage` 取 `spectral_continuous`、`rounded_partition`、`direct_discrete`、`ratio_no_balance`、`bfgc_balanced`。

**建议覆盖。**

- 2 个属性图和 2 个图像图；
- 10 个固定种子；
- FGC 的 \(S\)、谱连续解、k-means 离散解分别记录目标值；
- 计算 `affinity_partition_residual` \(=\|S-P_{F}\|_F^2/\|S\|_F^2\)，其中 \(F\) 为对应离散划分；
- 对 \(\lambda=0\) 与选定 \(\lambda\) 记录簇大小 CV、NE 与精度。

**产物。** `motivation_diagnostic.csv`，用于引言中的问题量化；若引言只保留概念图，可将本项留在附录。

### E2 主对比实验（P0）

**回答的问题。** 在同一 \(c\)、同一输入和同一运行预算下，BFGC-I 的 ACC/NMI/ARI/PUR（或 F1）与 NE 是否优于各组基线？

**字段。**

`dataset_id, method, method_group, variant, run_id, seed, alpha, lambda, filter_k, neighbor_P, graph_variant, metric, value, predicted_c, sweeps, runtime_sec, peak_memory_mb, selected_flag`

每个 `run_id` 同时保存预测标签文件 `labels/{dataset_id}_{method}_run{run_id}.csv`。

**最低覆盖。**

- 数据集：最终主表的全部数据集；
- 方法：四组基线按 C2 收口后的最终名单；
- 次数：10 次；
- 指标：ACC、NMI、ARI、PUR 或 F1、NE；
- 聚合：统一均值±标准差，不混用 best-of-10。

**产物。** `results_long.csv`、`labels/`、主表汇总与排名/W-T-L 表。

### E3 平衡行为实验（P0）

**回答的问题。** \(\lambda\) 是否在保持精度的同时提高 NE、降低 CV，并把簇大小从偏斜推向均匀？

**字段。**

`dataset_id, method, run_id, seed, alpha, lambda, filter_k, neighbor_P, cluster_id, cluster_size, target_c, predicted_c, ACC, NMI, ARI, PUR_or_F1, NE, CV, min_size, max_size, objective_total, objective_association, objective_balance, sweeps`

**最低覆盖。**

- 平衡数据集与不平衡数据集各至少 2 个；
- \(\lambda\) 至少 5 个档位，包含 0；
- 每个设置 10 次运行；
- 每个运行保存完整簇大小向量。

**产物。** `cluster_sizes.csv`、ACC-NE 曲线数据、簇大小直方图数据、平衡表。

### E4 组件消融（P0）

**回答的问题。** 特征重构、图滤波、高阶邻近、平衡项各自贡献多少？

**字段。**

`dataset_id, variant_id, variant_name, alpha, lambda, filter_k, neighbor_P, graph_variant, run_id, seed, ACC, NMI, ARI, PUR_or_F1, NE, runtime_sec, sweeps, delta_ACC, delta_NMI, delta_NE`

**变体。** Full、\(\lambda=0\)、\(\alpha=0\)、Pure structure、Raw \(X\)、\(k=1/2/3\)、\(P=1/2/3\)、原始图 vs KNN。每个变体使用同一组种子；若另跑“变体各自调参最优”，另建 `oracle` 表。

**产物。** 消融长表、主消融表、附录完整表。

### E5 收敛、初始化与运行剖析（P0）

**回答的问题。** 逐行更新是否稳定、有限轮收敛？三初始化差异多大？时间花在哪一段？

**字段。**

`dataset_id, method, variant, init_method, run_id, seed, sweep, objective, accepted_moves, cumulative_time_sec, final_objective, converged, sweeps_to_tol, empty_clusters, monotone_ok, build_graph_sec, filter_sec, fA_sec, W_sec, init_sec, solver_sec, metric_sec, peak_memory_mb`

**最低覆盖。**

- 每种初始化 `spec/kmX/kmW` 各 10 次；
- 至少 4 个代表数据集（属性图、图像平衡、图像不平衡、大规模）；
- 每个运行保存完整 `objHist`；
- 记录实际收敛阈值 \(10^{-6}\) 下的轮数和时间。

**产物。** `convergence.csv`、`init_stability.csv`、`runtime_memory.csv`、收敛图。

### E6 参数敏感性（P1）

**回答的问题。** \(\alpha,\lambda,k,P\) 的稳定区间在哪里？性能是否存在单一脆弱的“甜点”？

**字段。**

`dataset_id, alpha, lambda, filter_k, neighbor_P, run_id, seed, ACC, NMI, ARI, PUR_or_F1, NE, final_objective, sweeps, runtime_sec, selected_by`

`selected_by` 仅允许 `fixed`、`unsupervised_objective`、`oracle_label`。

**最低覆盖。**

- 一维扫描：每个参数 5 档；
- 二维网格：\(\alpha\)-\(\lambda\) 至少 \(5\times5\)；
- 每个设置至少 3 次运行；主结果显示 10 次。

**产物。** `sensitivity.csv`、参数稳定区间表、附录完整网格。

### E7 效率与规模实验（P0/P1）

**回答的问题。** \(W\) 的稠密构图是否可接受？求解器相对全谱方法是否更省？规模扩展到哪里？

**字段。**

`dataset_id, model_type, n, d, c, m_edges, m_anchors, build_graph_sec, filter_sec, fA_sec, W_sec, init_sec, solver_sec, total_sec, peak_memory_mb, sweeps, ACC, NMI, ARI, NE, quality_gap_vs_full, anchor_coverage, reconstruction_error`

`model_type` 取 `full` 或 `anchor`。桌面硬件、CPU/GPU、MATLAB 版本、并行设置另存 `environment.txt`。

**最低覆盖。**

- 至少 4 个规模档位（实际数据集或固定子采样）；
- 全模型与锚点模型在相同节点集上比较；
- 报告 \(n\) 增长时的时间/内存曲线；
- 锚点版本报告 \(m/n\) 与质量差。

**产物。** `runtime_memory.csv`、`scale_anchor.csv`、运行表、规模曲线。

### E8 多条件鲁棒性（P1）

**回答的问题。** 结果是否对构图、平衡程度、规模、种子和轻度扰动稳定？

**条件轴。**

- 构图：原始图 / KNN \(k=3,5,10\)；
- 平衡：近平衡 / 不平衡；
- 规模：中规模 / 大规模；
- 种子：10 个；
- 可选扰动：5%/10%/20% 边删除，或固定比例特征噪声。

**字段。**

`dataset_id, condition_axis, condition_value, method, run_id, seed, ACC, NMI, ARI, PUR_or_F1, NE, runtime_sec, sweeps`

**产物。** `robustness.csv`、多条件表（对应参考论文的第二张主结果表）。

### E9 可视化数据（P1）

**回答的问题。** 学到的划分在几何上是否把同簇节点聚拢，平衡项是否改变簇大小分布？

**字段。**

`dataset_id, method, variant, lambda, run_id, seed, node_id, embedding_name, coord_1, coord_2, true_label, predicted_label, cluster_id`

`embedding_name` 取 `Xbar`、`UFt`、可选 `W_spectral`。

**产物。** `embeddings.csv`、`cluster_sizes.csv`、Figure 5 面板数据、作图脚本。

### E10 统计与复现实验（P1）

**回答的问题。** 性能差是否稳定、显著、可复现？

**字段。**

`comparison_id, dataset_id, metric, baseline, ours, mean_diff, ci_low, ci_high, p_value, effect_size, correction, n_runs, test_name`

**另存。** 随机种子表、硬件环境、MATLAB 版本、代码提交号、数据哈希、选参日志、完整命令。

**产物。** `stats_tests.csv`、`reproducibility.md`、用于摘要的定量结论表。

---

## 4. 统一数据包格式

建议在实验目录下建立以下文件，所有文件使用 UTF-8，长表一行一运行/一指标：

| 文件 | 用途 |
|---|---|
| `dataset_manifest.csv` | 数据集身份、规模、类别分布、构图与角色 |
| `motivation_diagnostic.csv` | 两阶段残差与比例关联偏斜的量化观察 |
| `results_long.csv` | 主对比与消融的逐运行长表 |
| `cluster_sizes.csv` | 每次运行的簇大小向量、NE、CV |
| `convergence.csv` | 每轮目标值、接受移动数、累计时间 |
| `init_stability.csv` | 三种初始化各自的目标、轮数、指标 |
| `runtime_memory.csv` | 构图/滤波/\(f(A)\)/\(W\)/初始化/求解/评价各阶段时间与峰值内存 |
| `sensitivity.csv` | \(\alpha,\lambda,k,P\) 扫描与选参方式 |
| `scale_anchor.csv` | 规模阶梯与锚点模型的质量—成本 |
| `robustness.csv` | 构图、平衡、规模、扰动、种子条件 |
| `embeddings.csv` | 可视化的二维坐标与标签 |
| `stats_tests.csv` | 配对检验、置信区间、效应量与多重比较校正 |
| `labels/` | 每个 run 的节点级预测标签 |

聚合表由上述长表生成。论文表和图不得直接从未记录的单元格复制，所有均值、标准差、最优标记、显著性都要能回到长表。

---

## 5. 表、图与数据源的对应

| 论文位置 | 回答的问题 | 数据源 | 必填字段 |
|---|---|---|---|
| Table 1 数据集统计 | 实验对象是什么 | `dataset_manifest.csv` | \(n,m,d,c\)、类别分布、构图、角色 |
| Table 2 主对比 | 总体精度和平衡是否更优 | `results_long.csv` + `stats_tests.csv` | 方法、10 次均值±标准差、主指标、NE、排名 |
| Table 3 消融 | 各组件贡献多少 | `results_long.csv`（variant 行） | 变体、各指标、相对 Full 差值、时间 |
| Table 4 运行开销 | 复杂度与实现是否一致 | `runtime_memory.csv`、`scale_anchor.csv` | 构图/求解时间、轮数、峰值内存、ACC |
| Figure 3 ACC-NE + 簇大小 | \(\lambda\) 是否是连续旋钮 | `sensitivity.csv`、`cluster_sizes.csv` | 每个 \(\lambda\) 的均值/方差、簇大小向量、CV |
| Figure 4 收敛 | 目标是否单调有界 | `convergence.csv` | sweep、objective、阈值轮数 |
| Figure 5 t-SNE + 直方图 | 表示和平衡如何变化 | `embeddings.csv`、`cluster_sizes.csv` | 固定种子、二维坐标、真实/预测标签、簇大小 |
| Appendix 参数网格 | 稳定区间在哪里 | `sensitivity.csv` | 全网格、选参方式、均值/标准差 |
| Appendix 初始化 | 三初始化是否稳定 | `init_stability.csv` | 目标、轮数、指标、胜出次数 |
| Appendix 锚点规模 | 压缩证据的质量—成本 | `scale_anchor.csv` | \(n,m,n/m\)、时间、内存、质量差、误差 |

---

## 6. 数据量与最小交付包

### P0 最小交付包

1. **数据集 manifest**：最终主表所有数据集。
2. **主对比长表**：至少 8 个数据集 × 最终方法集 × 10 次 × 5 个指标。若主表有 10 个方法，记录量约为 \(8\times10\times10\times5=4000\) 行。
3. **簇大小与平衡表**：所有主结果运行；平衡子集至少 \(4\) 个数据集 × 5 个 \(\lambda\) × 10 次。
4. **完整消融**：至少 6 个数据集 × 8 个变体 × 10 次 × 4 个指标；记录量约为 \(6\times8\times10\times4=1920\) 行。
5. **收敛/初始化/时间**：至少 4 个代表数据集 × 3 种初始化 × 10 次，保存逐轮历史。
6. **规模表**：至少 4 个规模档位，全模型与锚点模型各一行组。
7. **可视化数据**：至少 2 个数据集、1 个平衡案例、1 个不平衡案例。
8. **统计表**：主对比的配对检验与置信区间。

### P1 增强交付包

- 完整 \(\alpha\)-\(\lambda\)-\(k\)-\(P\) 网格；
- 构图敏感性（原始图 vs KNN \(k=3,5,10\)）；
- 边扰动/特征扰动；
- 跨数据集 Friedman/Nemenyi 排名；
- 每个数据集的失败案例与退化案例（空簇、单簇、极端不平衡）。

---

## 7. 建议的执行顺序

1. **冻结数据集与 D 编号映射**，先产出 `dataset_manifest.csv`；未映射的数据不进入主表。
2. **冻结基线名单与聚合协议**：主表统一 10 次均值±标准差，集成基线固定基划分生成协议。
3. **冻结指标定义**：NE 采用“越高越均衡”，补 CV、min/max 簇占比；F1/PUR 二者只选一个进入主表。
4. **若引言保留定量问题观察，先跑 E2a**；若只保留概念图，则将 E2a 数据放入附录。
5. **先跑 E2/E3/E4**，同时保存每次运行的标签与簇大小，避免后续重跑主结果。
6. **再跑 E5/E6/E7**，记录完整 `objHist`、扫描轮数、各阶段运行时间和峰值内存。
7. **最后跑 E8/E9/E10**，做多条件表、可视化与统计检验。
8. 用 `results_long.csv` 生成论文表 2–4；用 `cluster_sizes.csv` 生成平衡表与 Figure 3/5；用 `convergence.csv` 生成 Figure 4；用 `stats_tests.csv` 约束摘要中的定量措辞。

---

## 8. 本文档对应的结论口径

| 论文主张 | 需要的直接证据 | 对应实验 |
|---|---|---|
| \(P_F\) 把划分表示为共联亲和 | 投影/共联恒等式、残差诊断 | 定理 + E2/E4 |
| 直接离散优化优于谱后处理 | 同一 \(W\) 上 `Spectral(W)+KMeans` vs BFGC-I | E2、E4 |
| 数据驱动 \(W\) 同时利用特征与结构 | \(\alpha=0\)、Pure structure、Raw \(X\)、\(k/P\) 消融 | E4 |
| 平衡项提供可调精度—平衡旋钮 | \(\lambda\) 扫描、NE、CV、簇大小直方图 | E3 |
| 单阶段求解经济且可扩展 | 运行剖析、规模曲线、锚点质量—成本 | E5、E7 |
| 结果对条件与随机性稳定 | 初始化、种子、构图、平衡、规模条件表 | E5、E6、E8、E10 |

无对应数据的定性断言保留在方法解释中；进入摘要、贡献列表和实验结论的定量断言，以本表列出的表、图和统计结果为准。
