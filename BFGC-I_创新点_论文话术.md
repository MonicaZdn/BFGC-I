# BFGC-I 创新点 → 论文话术（可直接落笔）

> 用途：把研究方案 §4 的五条创新点转写为论文各处的正式表述。
> 语言策略：**§2 创新点为中文正稿**（按用户指定口径撰写，可直接使用），其后附英文一行版供投稿扩写；其余章节英文为主稿并附中文。
> 写作原则：不以"复用了谁的算法"作卖点；所有"首次/优于"类断言均加限定或留待实验支撑（见 §7）。

---

## 0 落位地图

| 创新点 | 主要落位 | 辅助落位 |
|---|---|---|
| ① 指标约束构造性内嵌 | Introduction 贡献 C1；Method §3.1 Reformulation | Abstract 一句 |
| ② 单变量单次优化 | Introduction 贡献 C2；Method §3.2 Optimization | 复杂度小节 |
| ③ 双视角并置 | Introduction 贡献 C3；Method §3.3 Interpretation | Abstract 一句 |
| ④ 平衡项双重角色 | Introduction 贡献 C4；Method §3.4 Balance | 消融/灵敏度讨论 |
| ⑤ 统一两线 + 边界 | Related Work 收尾段；贡献列表备选第 5 条 | Rebuttal |

**贡献条数建议**：主稿用 4 条（C1–C4，把 ①+② 的"形式化—求解"拆为两条、③④ 各自独立）；⑤ 不进贡献列表，改写为 Related Work 的收束段——它提升立意，但列为"贡献"易被读作"把两篇工作拼起来"。

---

## 1 Abstract 级凝练（1–2 句）

**EN**
> We cast the task as a balanced ratio-association over a learned affinity that fuses smoothed node features with high-order proximity, and solve it with a single coordinate-descent pass that returns the discrete partition directly — no eigendecomposition, no spectral relaxation, and no post-hoc discretization.

**中文**
> 本文将任务刻画为"学习到的亲和矩阵上的平衡比率关联"，该亲和矩阵融合平滑后的节点特征与高阶邻近关系；模型以单次坐标下降直接输出离散划分，无需特征分解、无需谱松弛、也无需事后离散化。

---

## 2 创新点（中文正稿，可直接写入论文/开题）

> 行文风格：动作在前、效果在后，以"即可／无需／从而／避免／不再"串联短句，不堆公式、不用长定语。每条 3–4 句，末句落在机制或效用上。

**创新点 1：指标约束构造性内嵌，目标函数本身即划分**

将指示矩阵的投影直接作为待学习的图代入目标函数，使"学到的图恰好对应一个划分"由构造直接保证，而不必再引入一致性惩罚项去逼近。目标函数由四项降为三项，辅助变量与惩罚权重随之消除，模型只保留一个离散变量。图与划分之间不再存在需要靠超参去折中的松弛，划分的可读性由结构本身给出，而非由惩罚强度换取。

**创新点 2：优化目标函数直接输出簇划分，无需二次聚类**

化简后的目标是在学习到的亲和矩阵上求解平衡比率关联，优化目标函数即可得到簇划分结果，无需再一次进行谱聚类或 k-means 后处理。这既避免了谱松弛解与离散解之间的目标偏差，也减少了二次聚类在计算过程中带来的噪声。目标按行可分，逐行更新即为其精确最优解，一轮扫描的复杂度为 $O(nc)$，无需外层交替即可收敛，整个流程不再有"先学图、再分解、后取整"的三段式损耗。

**创新点 3：样本特征与结构性特征联合，更好地获取潜在样本关联关系**

亲和矩阵由滤波后的样本特征自重构与高阶邻近两部分构成，二者在同一目标中同步优化，从而利用样本特征和结构性特征，更好地获取潜在样本关联关系：自重构项刻画"特征相似"，结构项刻画"多跳可达"，两者的加权和即为学习到的亲和矩阵。在指标约束下，两项还可分别解释为特征空间的 k-means 型迹最大化与结构空间的簇内高阶邻近最大化，特征的贡献与结构的贡献因此可分离、可度量，并由 $\alpha$ 显式折中。

**创新点 4：平衡正则控制簇划分均匀，避免聚类结果一边倒**

采用平衡正则机制，控制簇划分均匀，避免出现聚类结果一边倒的现象。比率关联以簇规模归一化簇内关联，簇越小单位收益越高，目标因而倾向把高亲和节点收拢成偏斜小簇；平衡项恰惩罚这一方向，二者构成对抗而非简单叠加，故 $\lambda$ 是一个语义明确的精度—平衡旋钮。$\lambda$ 趋于 0 时模型优雅退化为无平衡约束的比率关联，不平衡数据上可按需换取平衡度而不必改动模型结构。

**落位**：四条依次对应 Introduction 贡献列表、开题报告"创新点"小节；展开为方法段时分别落在 §3.1 / §3.2 / §3.3 / §3.4。

**英文一行版（投稿时按此扩写）**
> - We substitute the projection of the indicator matrix for the auxiliary graph, so that the learned affinity *is* a partition by construction; one variable, one penalty weight, and one alternating loop are thereby removed.
> - The reduced objective is optimized directly for the cluster indicator: no spectral relaxation and no k-means post-processing, hence no relaxation gap and no noise from a second clustering pass; one incremental coordinate-descent pass at $O(nc)$ per sweep suffices.
> - The affinity fuses self-reconstruction of filtered features with high-order proximity, so that feature-level and structure-level evidence jointly determine the latent sample relations; under the indicator constraint the two terms read as a k-means-type trace maximization and an intra-cluster proximity maximization.
> - A balance regularizer keeps cluster sizes uniform and prevents one-sided partitions: because ratio-association is normalized by cluster size, the regularizer counteracts the resulting small-cluster bias, which turns $\lambda$ into an interpretable accuracy–balance knob.

---

## 3 Method 段落话术（按"动机→设计→优势"三段式，可直接粘贴）

### 3.1 重述目标（创新点①）

**Role: challenge → method**

> **Penalizing versus constructing.** A standard way to make the partition consistent with the learned graph is to keep the graph $S$ as a free variable and to add a penalty $\beta\|S-P_F\|_F^2$ that pulls it toward the partition. Consistency is then a preference: it holds to the extent that $\beta$ is large, and the model pays for it with an extra variable, an extra hyper-parameter, and an outer alternating loop in which $S$ is updated in closed form (with a matrix inversion) and $F$ by block coordinate descent. We take a different route. The projection $P_F=F(F^\top F)^{-1}F^\top$ of an indicator matrix is itself a block-constant affinity whose blocks are exactly the clusters, so substituting $S:=P_F$ makes partition-realizability hold for every feasible $F$, not merely at the optimum of a penalized problem. The substitution is not a new regularizer but a re-parameterization: the graph is no longer an object to be pulled toward the partition, it *is* the partition, viewed as an affinity.

### 3.2 求解（创新点②）

**Role: method → advantage**

> **From a block-coordinate problem to a row-separable one.** With $S$ eliminated, the objective depends on a single discrete variable $F$. Expanding the Frobenius norms, using $P_F^2=P_F$ and $\mathrm{Tr}(P_F)=c$, and dropping terms independent of $F$ gives $\max_{F\in Ind}\mathrm{Tr}(P_FW)-\lambda\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F)$ with $W=\bar{X}\bar{X}^\top+2\alpha f(A)$. The problem is row-separable: relocating node $i$ from cluster $p$ to cluster $q$ alters only the $p$- and $q$-blocks of $P_F$, so the exact gain of every candidate move is available in $O(1)$ once $s_k^\top Ws_k$ and $n_k$ are maintained. We therefore update rows one at a time to their exact maximizer and refresh the two affected blocks incrementally, which costs $O(nc)$ per sweep. Since each update is exact, the objective is monotone non-decreasing; since $\mathrm{Tr}(P_FW)\le\|W\|_F\sqrt{c}$ and the balance term is non-negative, it is bounded above; convergence follows. Compared with the penalized formulation, one variable, one hyper-parameter, one loop, and one matrix inversion are removed, and the partition is produced by the optimizer itself.

### 3.3 解释（创新点③）

**Role: insight**

> **Two familiar objectives in one.** The two data terms look abstract in their original form, but under $S=P_F$ they lose that abstraction. Because $\bar{X}^\top P_F=\bar{X}^\top F(F^\top F)^{-1}F^\top=UF^\top$ with $U$ the matrix of cluster centroids, the self-reconstruction term is precisely the matrix factorization form of k-means on the filtered features: it asks that each filtered feature vector be well approximated by its cluster centroid. Symmetrically, $\|P_F-f(A)\|_F^2=c-2\mathrm{Tr}(P_Ff(A))+\|f(A)\|_F^2$ reduces, up to constants, to maximizing $\sum_j n_j^{-1}s_j^\top f(A)s_j$, the total high-order proximity inside clusters: it asks that nodes connected by multi-hop paths share a cluster. Their sum is a ratio-association on $W$, and the two summands of $W$ carry, respectively, the feature view and the structure view. The model thus does not fuse two heuristics by hand; it places two well-understood clustering objectives side by side and lets $\alpha$ arbitrate between them.

### 3.4 平衡（创新点④）

**Role: insight → advantage**

> **From equalizing to de-biasing.** The balance term $\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F)=\sum_j n_j^2$ is normally justified by the fact that it is minimized when $n_j\equiv n/c$, i.e., it produces clusters of comparable size. We point out a second role that is decisive here. The ratio-association $\sum_j n_j^{-1}s_j^\top Ws_j$ normalizes each cluster's association by its size; the marginal return of moving a well-connected node into a *smaller* cluster is therefore higher, and the objective is systematically biased toward isolating tightly connected nodes into skewed clusters — the degenerate direction familiar from ratio-cut. The balance term penalizes precisely that direction: shrinking a cluster raises $1/n_j$ but lowers $n_j^2$ somewhere else, and the two effects oppose each other rather than add up. This is why $\lambda$ is a trade-off knob with a clear semantic instead of a generic regularizer: $\lambda\to0$ recovers unconstrained ratio-association, and increasing $\lambda$ buys balance at a measurable price in association.

---

## 4 Related Work 收束段（创新点⑤，替代"第 5 条贡献"）

**Role: positioning**

> **Where the two lines meet.** Graph learning for attributed graphs and one-stage balanced ensemble clustering have developed almost independently, yet they share an object. A partition, its idempotent projection $P_F$, and its co-association matrix are three views of the same thing: $P_F$ is symmetric and idempotent, and its entries are exactly the co-association values of the partition. Seen through this equivalence, the graph-learning line supplies the affinity — FGC builds it from filtered features and high-order proximity — while the one-stage ensemble line supplies the solver and the balance regularizer — TBAWEC optimizes the indicator directly and introduces balance into ensemble clustering. BFGC-I is where the two meet: the affinity comes from the attributed graph rather than from base clusterings, and the partition comes from the optimizer rather than from a post-processing step.

**与平衡最小割的边界（紧随其后，勿省略）**

> **Relation to balanced min-cut.** The model resembles SBMC/EBMC/LABIN in that it also optimizes a discrete indicator under an explicit balance regularizer, and this resemblance should be stated rather than avoided. The differences are three. (i) *Affinity*: they use the input graph or a hand-crafted kernel; here $W$ is learned, with a feature component and a structural component that are optimized jointly with the partition. (ii) *Objective*: they minimize a normalized cut; we maximize a non-normalized ratio-association on $W$. (iii) *Solver*: they derive dedicated iterative schemes for their respective models; here the reduced problem is row-separable, so an incremental coordinate descent suffices, with the balance term entering the per-row gain in closed form.

---

## 5 Conclusion 重述（1 段）

> We presented BFGC-I, a single-stage model for balanced fine-grained attributed graph clustering. Its central move is a re-parameterization rather than an added penalty: substituting the auxiliary graph with the projection of the indicator matrix makes partition-realizability structural, and reduces the problem to a balanced ratio-association on a learned affinity that fuses smoothed features with high-order proximity. The reduced problem is row-separable, so a single coordinate-descent pass returns the discrete partition directly at $O\big(n^2(d+ct)\big)$, and the balance term — beyond equalizing cluster sizes — counteracts the small-cluster bias inherent in ratio-type objectives, giving an interpretable accuracy–balance trade-off.

---

## 6 备选：5 条贡献版（若目标期刊偏好细颗粒贡献）

在 §2 的 C1–C4 之后追加：

> - **An explicit bridge between graph learning and one-stage ensemble clustering.** We show that a partition, its idempotent projection, and its co-association matrix are three views of the same object, which lets the affinity construction of graph-learning methods and the direct-indicator solver with balance regularization of ensemble methods be combined without either being used as a black box. This also delineates the model from balanced min-cut methods along three axes — learned versus given affinity, ratio-association versus normalized cut, direct discrete optimization versus relaxation-and-rounding.

> ⚠️ 若采用 5 条版，务必保留 C1–C4 的次序，把"bridge"放在末位：它解释的是"为什么这个组合成立"，而不是"我们做了什么新东西"，放在首位会被读作定位说明而非贡献。

---

## 7 措辞红线与自审

### 7.1 必须遵守的六条

| # | 红线 | 错误写法 | 建议写法 |
|---|---|---|---|
| 1 | 不以"复用算法"作卖点 | "Our problem is isomorphic to TBAWEC's $F$-step, so we reuse its Algorithm 1." | "The reduced problem is row-separable and therefore admits an incremental coordinate descent; its per-row gain admits a closed form."（TBAWEC 只出现在 Related Work 与实现细节） |
| 2 | "首次"必须限定 | "We are the first to unify feature and structure objectives." | "To the best of our knowledge, this is the first formulation that places a k-means-type feature objective and a proximity-maximization structural objective side by side under a single balance constraint." |
| 3 | "显著"须有检验 | "significantly outperforms" | 无配对检验/置信区间时改为 "consistently improves" 或 "improves by X points on average" |
| 4 | 不夸大平衡收益 | "solves the imbalance problem" | "improves balance (NE) at a controlled cost in ACC on highly imbalanced data" |
| 5 | 复杂度陈述须带条件 | "$O(n^2)$" | "$O\big(n^2(d+ct)\big)$ for $t$ sweeps, with $O(n^2)$ memory dominated by the dense $W$; anchor-based low-rank variants remove this dependence" |
| 6 | 不把"更简单"写成"更弱" | "BFGC-I is a simplified variant of FGC." | "BFGC-I replaces a penalized constraint with a re-parameterization, which is strictly more constrained, not less" |

### 7.2 论断—证据映射

| Claim | Evidence | Status |
|---|---|---|
| $S:=P_F$ 使划分可实现性由构造保证 | 代数：$F$ 为指标矩阵 $\Rightarrow P_F$ 块常数且 $P_FF=F$ | supported（证明） |
| 目标等价于 $W$ 上的平衡比率关联 | §3.2 的展开与常数消去 | supported（推导） |
| ① 退化为 k-means 型迹最大化 | $\bar{X}^\top P_F=UF^\top$，$\mathrm{Tr}(P_F\bar{X}\bar{X}^\top)=\sum_j n_j^{-1}\|\sum_{i\in C_j}\bar{x}_i\|^2$ | supported（推导） |
| ② 退化为簇内高阶邻近最大化 | $\|P_F-f(A)\|^2=c-2\mathrm{Tr}(P_Ff(A))+\|f(A)\|^2$ | supported（推导） |
| 单趟复杂度 $O(n^2(d+ct))$ | 复杂度表 + 预计算开销 | supported（分析） |
| 收敛 | 逐行精确最大化 $\Rightarrow$ 单调不减；$\mathrm{Tr}(P_FW)\le\|W\|_F\sqrt{c}$ 且平衡项非负 $\Rightarrow$ 有上界 | supported（证明） |
| 平衡项对冲比率关联的偏斜偏置 | 目标函数中的 $1/n_j$ 与 $n_j^2$ 对抗性分析 | supported（分析，宜配 §3.4 的小规模合成实验佐证） |
| "首次并置特征与结构目标" | 文献检索（FGC / SBMC / EBMC / TBAWEC / 平衡图聚类线） | **needs evidence**：须在 Related Work 交代检索范围并加 "to the best of our knowledge" |
| 近平衡数据上精度提升或持平更优 | Table 2–3（Cora/Citeseer/Pubmed/Wiki + ORL/Yale/PIX/COIL20） | **needs evidence** |
| 不平衡数据上平衡度（NE）提升 | Table 3（MSRA25/SPF）+ $\lambda$ 权衡曲线 | **needs evidence** |
| 快于交替式 BFGC | 运行时间表（同机同参） | **needs evidence** |
| $\lambda$ 增大时平衡度单调改善 | $\lambda$ 灵敏度图 | **needs evidence**（若不单调，改写为"存在有效区间"） |

### 7.3 三分钟自审（提交前逐项打勾）

- [ ] 四条贡献的首句都以动词开头（formulate / solve / show / identify），读者扫读即可抓到动作。
- [ ] 每条贡献都能在 Method 中找到唯一的落点小节，且小节标题与该条贡献的措辞一致。
- [ ] 全文对同一对象只用一套记号：$S$、$P_F$、$W$、$F$、$f(A)$、$\alpha$、$\lambda$；$k$（滤波阶）与 $P$（邻近阶）不与 $P_F$ 混淆。
- [ ] Related Work 中"平衡最小割三点差异"未被删减——这是最可能被质疑"增量"的位置。
- [ ] 所有 needs evidence 项在定稿前已回填具体表号与数值，或已弱化措辞。
- [ ] 摘要中不含 "novel / first / significantly" 中的任何一个无支撑用法。
