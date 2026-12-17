# BFGC-I：指标约束型细粒度属性图聚类（三项目标函数）

> 顶刊投稿研究方案 · 组会汇报版（独立备选路线）
> 基础文献：[1] Fine-grained Attributed Graph Clustering（FGC, SDM 2022）；[2] Toward Balance Adaptive Weighted Ensemble Clustering（TBAWEC, IEEE TCSVT 2025）
> 关联文档：`BFGC_Balanced_Fine-Grained_Clustering_研究方案.md`（含一致性项的 BFGC 主模型，本档为其去第三项变体）
> 集成化变体：`BFGC-E_Ensemble_Evidence_Balanced_Indicator_Clustering_研究方案.md`（将 $f(A)$ 替换为多基聚类证据的 0—3 阶随机游走扩散等权矩阵 $E$）

---

## 目录

1. [背景与设计动机](#1-背景与设计动机)
2. [三项目标函数构造](#2-三项目标函数构造)
3. [逐项语义与数学化简](#3-逐项语义与数学化简)
4. [创新点](#4-创新点)
5. [算法原理](#5-算法原理)
6. [与原 BFGC（含一致性项）的对比](#6-与原-bfgc含一致性项的对比)
7. [扩展](#7-扩展)
8. [实验设计](#8-实验设计)
9. [风险与应对](#9-风险与应对)
10. [与两篇原文目标函数的映射对照表](#10-与两篇原文目标函数的映射对照表)
11. [设计取舍小结](#11-设计取舍小结)

---

## 1. 背景与设计动机

### 1.1 两篇基础文献的同一内核

**FGC** 的核心目标函数（特征空间自表示 + 结构先验）：

$$\min_S \ \|\bar{X}^\top - \bar{X}^\top S\|_F^2 \;+\; \alpha\|S - f(A)\|_F^2$$

其中 $\bar{X}=(I-\tfrac12L)^k X$ 为 $k$ 阶低通滤波（平滑）特征，$f(A)=A+A^2+\cdots+A^P$ 为高阶邻近。学到细粒度图 $S$ 后，再做谱聚类 + k-means（**两阶段**，后处理丢信息）。

**TBAWEC** 的核心目标函数（CA 空间自表示 + 平衡）：

$$\min_{F,\alpha}\ \Big\|\textstyle\sum_i\alpha_i M_i - P_F\Big\|_F^2 \;+\; \lambda\,\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F) \;+\; \gamma\|\alpha\|_2^2$$

其中 $P_F=F(F^\top F)^{-1}F^\top$ 是划分 $F$ 的投影矩阵 **= 该划分自身的共联矩阵**。直接优化 $F$（**单阶段**），平衡项控制簇大小。

**关键桥接事实**：$P_F=F(F^\top F)^{-1}F^\top$ 恰等于划分 $F$ 的共联矩阵 ⟹ **"一个划分 ⟺ 一个幂等对称投影/共联矩阵"**。

### 1.2 本例的设计动机

原 BFGC 主模型为了"让划分从图读出"，引入**第三项一致性惩罚** $\beta\|S-P_F\|^2$，配合闭式 $S$ 步与坐标下降 $F$ 步交替优化。

本设计方案追求**更极简、更干净**的路线：**去掉第三项**，把指示矩阵约束**直接"构造性地"长进前两项**。

$$\underbrace{\text{惩罚式约束}}_{S\text{ 自由，用 }\beta\|S-P_F\|^2\text{ 拉}}\quad\Longrightarrow\quad\underbrace{\text{硬构造约束}}_{S:=P_F,\text{ 指示矩阵直接进入前两项}}$$

于是得到**三项目标函数**：自重构（指标结构化）+ 结构正则（指标结构化）+ 平衡项。

---

## 2. 三项目标函数构造

$$\boxed{\ \min_{F\in Ind}\ \underbrace{\|\bar{X}^\top - \bar{X}^\top P_F\|_F^2}_{\text{① 自重构（指标结构化）}} \;+\; \alpha\underbrace{\|P_F - f(A)\|_F^2}_{\text{② 结构正则（指标结构化）}} \;+\; \lambda\underbrace{\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F)}_{\text{③ 平衡项}}\ }$$

- 记号：$P_F=F(F^\top F)^{-1}F^\top$；$\bar{X}=X$（最终实现不做低通滤波，见下方框注）；$T=D^{-1}A$（零度节点行置零），结构先验取
  \[
  f(A)=\tfrac12\bigl[(T+T^2)+(T+T^2)^\top\bigr]
  \]
  即 2 阶随机游走的对称化扩散矩阵；$F\in\{0,1\}^{n\times c}$，$F\mathbf{1}_c=\mathbf{1}_n$（指标矩阵，每行一个 1）。
- **仅有一个离散变量 $F$**：$S$ 被 $P_F$ 完全替代，$\beta$ 消失。

> **【原低通滤波部分：保留作对照，已不采用】**
>
> 原设定为 $\bar{X}=(I-\tfrac12L)^kX$，其中 $L$ 为图拉普拉斯、$k$ 为滤波阶数。
>
> **实验结果表明，不做低通滤波的效果更好。最终模型取 $\bar{X}:=X$（等价于 $k=0$），即直接使用原始特征；下文继续保留 $\bar{X}$ 记号仅用于与 FGC 公式逐项对照。**

### 确认：这是三项目标函数（非四项）

| 项序 | 表达式 | 语义 |
|---|---|---|
| ① | $\|\bar{X}^\top - \bar{X}^\top P_F\|_F^2$ | 自重构（指标结构化） |
| ② | $\alpha\|P_F - f(A)\|_F^2$ | 结构正则（指标结构化） |
| ③ | $\lambda\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F)$ | 平衡项（exclusive lasso） |

原 BFGC 的第三项（一致性 $\beta\|S-P_F\|^2$）连同变量 $S$、超参 $\beta$ **一并消除**；其"让划分从图读出"的作用被 $S:=P_F$ **结构性吸收**（不是新增惩罚项），故不存在"第四项以别的形式残存"。化简后的 max 形式（§3）更只显含 2 项（亲和关联 + 平衡）。

---

## 3. 逐项语义与数学化简

### 3.1 ① 自重构 = k-means 型迹最大化（特征项）

利用投影性质 $P^2=P$、$\mathrm{Tr}(P)=c$：

$$\|\bar{X}^\top - \bar{X}^\top P_F\|_F^2 = \|\bar{X}\|_F^2 - \mathrm{Tr}(P_F\bar{X}\bar{X}^\top)$$

更关键的性质：

$$\bar{X}^\top P_F = \underbrace{\bar{X}^\top F (F^\top F)^{-1}}_{=\ U\ (\text{簇质心矩阵})}\ F^\top = U F^\top$$

即 `① = ‖X̄ᵀ − U Fᵀ‖²` —— **恰是 k-means 的矩阵因子化形式**（滤波特征被分解为簇质心 $U$ 与指示 $F$）。等价地：

$$\mathrm{Tr}(P_F\bar{X}\bar{X}^\top) = \sum_{j=1}^c \frac{1}{n_j}\Big\|\sum_{i\in C_j}\bar{x}_i\Big\|^2$$

**语义**：把相似（滤波后）特征聚到一起，每簇贡献其质心范数的归一化和。这是**特征视角**的聚类目标。

### 3.2 ② 结构正则 = 簇内 2 阶随机游走扩散最大化（结构项）

$$\|P_F - f(A)\|_F^2 = c - 2\,\mathrm{Tr}(P_F f(A)) + \|f(A)\|_F^2$$

其中 $\mathrm{Tr}(P_F f(A))=\sum_j \tfrac{1}{n_j}s_j^\top f(A) s_j$ 为**簇内 2 阶随机游走扩散强度之和**。

**语义**：让划分把"在图上有 2 阶随机游走可达关系"的节点聚到一起。这是**结构视角**的聚类目标。

### 3.3 合并 → 平衡 ratio-association

代入并约掉与 $F$ 无关的常数，目标等价于：

$$\max_{F\in Ind}\ \underbrace{\mathrm{Tr}\big(P_F W\big)}_{\text{ratio association}} \;-\; \underbrace{\lambda\,\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F)}_{\text{平衡惩罚}},\qquad \boxed{\,W=\bar{X}\bar{X}^\top + 2\alpha f(A)\,}$$

- $\mathrm{Tr}(P_F W)=\sum_j \tfrac{1}{n_j}s_j^\top W s_j$ 是在**学习到的亲和矩阵 $W$** 上的 **ratio-association**。
- $W$ 由两个数据驱动分量构成：**自重构 Gram $\bar{X}\bar{X}^\top$（特征）** + **2 阶随机游走扩散 $2\alpha f(A)$（结构）**，$\alpha$ 为二者折中。
- 平衡项 $\lambda\sum_j n_j^2$ 均匀化簇大小。

> 系数注记：由平方展开，$f(A)$ 项的显式系数为 $2\alpha$；把 $\alpha$ 重定标即可写作上式，文档/论文中注明即可。

### 3.4 平衡项的双重角色（理论叙事亮点）

1. **簇大小均匀化**：$\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F)=\sum_j n_j^2$，在 $n_j\equiv n/c$ 时取最小。
2. **抑制 ratio-association 退化**：$\sum_j \tfrac{1}{n_j}s_j^\top W s_j$ 除以 $n_j$，倾向于把高亲和节点聚成**偏斜的小簇**以抬高单位收益；平衡项惩罚过小/过大簇，**对冲这种偏斜**。

### 3.5 与既有谱聚类/平衡聚类方法的异同

| 方法 | 亲和矩阵 | 聚类目标 | 划分获取 |
|---|---|---|---|
| RatioCut / ratio association | 手工构造 | 标准化割 | 谱松弛 + k-means |
| SBMC / EBMC（自平衡最小割） | 原始图 $A$ | **归一化最小割** + 平衡 | 谱松弛 + 后处理 |
| FGC | 学到的 $S$ | 最小化式 (3.5) | **谱后处理**（两阶段） |
| **BFGC-I** | **学到的 $W=\bar{X}\bar{X}^\top+2\alpha f(A)$** | **非归一化 ratio-association** + 平衡 | **直接优化 $F$，无谱松弛/后处理** |

**三点区分**：(i) $W$ 是**数据驱动**的（特征自重构 + 结构先验），非手工/原始图；(ii) 用**非归一化 ratio-association** 而非归一化最小割；(iii) $F$ **直接优化**（坐标下降），不走谱松弛再加一步聚类。

---

## 4. 创新点

**创新点 1：指标约束"构造性"内嵌（惩罚 → 硬构造）**
不再用一致性惩罚项，而是令 $S:=P_F$，把"图可划分周期实现（partition-realizable by construction）"直接长进自重构与结构正则两项。目标函数由四项降为三项，变量由 $\{S,F\}$ 降为 $\{F\}$，超参去掉 $\beta$。

**创新点 2：单变量、单次优化（无交替、无 $S$ 闭式解）**
目标化简后恰为 TBAWEC 的 $F$ 步子问题结构（$H:=W$，$\lambda_{\text{eff}}:=2\lambda$）——**一次加速坐标下降即得解**，是比原 BFGC（需交替迭代）更简的流水线。

**创新点 3：逐项新解释——双重视角并置**
- ① 在指标约束下退化为 **k-means 型迹最大化**（特征项，$X^\top P_F = UF^\top$，$U$ 为质心）；
- ② 退化为 **簇内 2 阶随机游走扩散最大化**（结构项）；
- 二者合成"学习到的亲和 $W$ 上的平衡 ratio-association"。
首个把**特征聚类目标（k-means 型）与结构聚类目标（邻近最大化）显式并置**、并统一加平衡约束的方法。

**创新点 4：平衡项双重角色**
均匀化簇大小 + 对冲 ratio-association 的偏斜退化；提供显式精度-平衡旋钮 $\lambda$。

**创新点 5：与 SBMC/EBMC 的清晰边界**
用数据驱动 $W$（非原始图）、非归一化 ratio-association（非最小割）、直接优化 $F$（非谱松弛）——见 §3.5 对比表。

---

## 5. 算法原理

### 5.1 单次加速坐标下降（复用 TBAWEC Algorithm 1）

目标 $\max_{F\in Ind}\ \mathrm{Tr}(P_F W)-\lambda\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F)$ 与 TBAWEC Eq.(6) 同构（$H:=W$，$F^\top\mathbf{1}\mathbf{1}^\top F$ 前系数 $\lambda$ 对应其 $\tfrac{\lambda}{2}$，即 $\lambda_{\text{TBAWEC}}:=2\lambda$）。逐行更新式（沿用 TBAWEC Eq.14–15）：

设节点 $i$ 当前在簇 $p$，$w_i$ 为 $W$ 第 $i$ 列，$s_k$ 为簇 $k$ 的指示向量：

- 候选 $k\neq p$（把 $i$ 移入簇 $k$）：
$$\phi(k)=\frac{s_k^\top W s_k+2s_k^\top w_i+w_{ii}}{n_k+1}-\frac{s_k^\top W s_k}{n_k}-\lambda(1+2n_k)$$
- 候选 $k=p$（$i$ 留在簇 $p$）：
$$\phi(p)=\frac{s_p^\top W s_p}{n_p}-\frac{s_p^\top W s_p-2s_p^\top w_i+w_{ii}}{n_p-1}+\lambda(1-2n_p)$$

更新规则：$f_{ij}=1 \iff j=\arg\max_k \phi(k)$。若 $i$ 从 $p$ 移入 $q$，按 TBAWEC Eq.(17) 增量更新 $s_p^\top W s_p\leftarrow s_p^\top W s_p-2s_p^\top w_i+w_{ii}$、$n_p\leftarrow n_p-1$ 与 $s_q^\top W s_q\leftarrow s_q^\top W s_q+2s_q^\top w_i+w_{ii}$、$n_q\leftarrow n_q+1$。

预计算 $s_k^\top W s_k$、$n_k=s_k^\top s_k$、$W$ 各列 $w_i$ 后，每轮完整扫描 $O(nc)$。

> **【禁止空簇 / 单节点簇保护（待验证）】**
>
> 模型不允许空簇，最终必须保持 $c$ 个非空簇。初始化阶段若出现空簇，先从当前最大簇重播种；坐标下降中若节点 $i$ 所在簇满足 $n_p=1$，则禁止移出最后一个成员：可直接跳过该节点的移动，或令 $\phi(p)=+\infty$。当 $n_p>1$ 时仍按原更新式，此时 $n_p-1>0$，不会出现除法奇异。由于只有 $n_p=1$ 的簇被锁定，其他簇的节点移出后若变为单节点簇，其最后一个成员也不会再被移走，因此空簇不会产生。
>
> **待验证：** 单节点簇保护是否会造成节点被“锁死”并增加局部最优风险；该规则与当前 `bfgc_cd.m` 的 `matD(m)==1` 保护逻辑一致，需在实验中比较加/不加该保护的精度、收敛轮数和簇大小分布。

### 5.2 伪代码

```
算法 BFGC-I
输入: 邻接矩阵 A, 特征矩阵 X, 簇数 c,
      超参 α, λ, 收敛阈值 ε
1  X̄ = X                                 # 不做低通滤波（原滤波设定见§2框注）
2  T = D^{-1}A                          # 2阶随机游走转移矩阵，零度行置零
3  f(A) = T + T²
4  f(A) = (f(A) + f(A)ᵀ)/2              # 对称化，保持 W 对称、坐标更新式不变
5  W = X̄X̄ᵀ + 2α f(A)                    # 学习到的亲和矩阵
6  初始化 F（谱聚类于 f(A)，或 k-means 于 X̄，或 W 前 c 个特征向量）
7  repeat   # 加速坐标下降（TBAWEC Algorithm 1, H=W, λ_eff=2λ）
8      for i = 1 to n do
9          按 φ(k) 公式计算各候选簇得分；若 n_p=1，禁止移出该节点
10         f_{ij} = 1 ⟺ j = argmax_k φ(k)      # 逐行贪心
11         增量更新 s_kᵀWs_k 与 n_k
12  until 目标变化 < ε
13 返回 F（最终保持 c 个非空簇）
```

### 5.3 复杂度

| 阶段 | 复杂度 |
|---|---|
| $f(A)=T+T^2$ | 稀疏矩阵乘；最坏 $O(n^3)$，$T^2$ 可能稠密 |
| $W=\bar{X}\bar{X}^\top+2\alpha f(A)$ | $O(n^2d)$（+$f(A)$ 项） |
| 坐标下降每轮 | $O(nc)$；预计算 $O(n^2c)$ |
| **总计** | 最坏 $O\big(n^3+n^2(d+ct)\big)$，内存 $O(n^2)$ |

**比原 BFGC 更省**：无外层交替、无 $S$ 步及其 Woodbury 求逆。

### 5.4 收敛性

- 坐标下降**逐行精确最大化** ⇒ 目标单调不减（max 形式）。
- 目标有上界：$0\le \mathrm{Tr}(P_F W)\le\|W\|_F\,\|P_F\|_F=\|W\|_F\sqrt{c}$（$\|P_F\|_F^2=\mathrm{Tr}(P_F)=c$），且平衡项 $\sum n_j^2\ge0$ ⇒ 有上界。
- 单调递增（且有界）⇒ **收敛**（论证与 TBAWEC §III-E 同构）。

### 5.5 初始化与稳健性

- 三选一：谱聚类于 $f(A)$、k-means 于 $\bar{X}$、k-means 于 $W$ 的前 $c$ 个特征向量；取坐标下降后目标值最高者。
- 遵循 TBAWEC 惯例：10 次随机重启，报告均值 ± 标准差。

---

## 6. 与原 BFGC（含一致性项）的对比

供组会取舍：两条路线选哪个作为主投稿。

| 维度 | BFGC（含第三项） | **BFGC-I（去第三项，本例）** |
|---|---|---|
| 目标函数项数 | 4 | **3** |
| 优化变量 | $S$ + $F$（块坐标交替） | 仅 $F$（单次坐标下降） |
| 超参 | $\alpha,\beta,\lambda,k,P$ | $\alpha,\lambda$（无 $\beta$；随机游走阶数固定为 2） |
| 是否迭代交替 | 是（外层交替） | 否（单次） |
| 细粒度图 $S$ | 有（可输出、可重叠展开） | 无（$S$ 固定为块常数 $P_F$） |
| $S$ 表达力 | 可非块常数（更细） | 限于块常数（更省、更硬） |
| 理论叙事 | 两阶段→单阶段（惩罚约束） | 指标约束**构造性内嵌**（硬构造） |
| 靠近既有工作 | 结构更新颖 | 更接近"平衡谱聚类"（需强调 $W$ 数据驱动） |

- **BFGC-I 优点**：极简、理论干净、无 $\beta$、每项物理意义清晰、快。
- **BFGC（含一致性项）优点**：可输出细粒度图，便于下游任务/可视/重叠展开，结构更远离已知方法。
- **建议**：若主投"独创性/图学习叙事"选 BFGC；若主投"极简优雅/单目标优化"选 BFGC-I。两者共享同一批实验与基线，可作为互为 baseline 的消融。

---

## 7. 扩展

### 7.1 $S=FC F^\top$ 可学习簇亲和（广义化，将 $S:=P_F$ 作为特例）

保留块结构但引入可学习 $c\times c$ 簇亲和 $C$：$S=F C F^\top$。记 $B=\bar{X}^\top F\in\mathbb{R}^{d\times c}$、$N=F^\top F=\mathrm{diag}(n_j)$。

$$\min_{F\in Ind,\ C}\ \|\bar{X}^\top - B C F^\top\|_F^2 \;+\; \alpha\|F C F^\top - f(A)\|_F^2 \;+\; \lambda\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F)$$

- **$C$ 步闭式解**：$(B^\top B+\alpha N)\,C\,N = B^\top B+\alpha F^\top f(A)F \Rightarrow C=(B^\top B+\alpha N)^{-1}(B^\top B+\alpha F^\top f(A)F)\,N^{-1}$（c×c 求逆，廉价）。
- **一致性印证**：当 $C=N^{-1}$ 时 $S=F N^{-1}F^\top=P_F$，恰好回退到第 §2 的硬指标设计。
- $F$ 步逐行评估（$B$ 随移动节点自更新，类似 k-means 自更新质心），较 $P_F$ 情形更繁；作为"更高表达力"的扩展。

### 7.2 软聚类（平衡重叠社区）

松弛 $F\ge0,\ F\mathbf{1}=\mathbf{1}$（软隶属）。$P_F$ 仍为 $\mathrm{col}(F)$ 上的投影、平衡项变为"软簇大小"均匀化。$F$ 步由逐行离散 argmax 改为逐行二次规划/投影梯度。应用：Facebook ego-networks 重叠社区（衔接 FGC 重叠实验）。

### 7.3 多视图 + 自适应视图权重

$$\min_{F,\omega}\ \sum_{v=1}^{V}\Big[W \text{ 的各视图版本}\Big]+\lambda\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F)+\gamma\|\omega\|_2^2$$

把 $W$ 扩展为多视图：$W=\sum_v \omega_v W_v$（$W_v=\bar{X}_v\bar{X}_v^\top + 2\alpha_v f(A_v)$），$\omega\ge0,\mathbf{1}^\top\omega=1$。$\omega$ 步为凸二次规划（同 TBAWEC α 步，$A_{vw}=\mathrm{Tr}(W_vW_w)$）——恢复 TBAWEC 的"自适应权重"要素，自动去冗余。

### 7.4 Anchor 加速（大规模）

用 $m$ 个锚点使 $\bar{W}$ 低秩化，坐标下降复杂度降至 $O(nmc)$（衔接 FGC 提及的 anchor 思路）。

---

## 8. 实验设计

### 8.1 数据集 / 指标 / 基线

同 BFGC 主文档：
- **属性图**：Cora、Citeseer、Pubmed、Wiki、Large Cora。
- **平衡/不平衡展示**：ORL32/64、Yale32/64、PIX、COIL20（平衡）+ MSRA25、SPF（不平衡）。
- **重叠**：Facebook ego-networks（软变体）。
- **构图协议**：属性图使用数据集原始邻接矩阵；图像数据先做 PCA 降维，再固定 $k=10$ 构造对称二值 kNN 图（$A\leftarrow\max(A,A^\top)$）。不把 $k$ 作为主调参变量，附录报告 $k=5/10/15$ 的灵敏度。
- **指标**：ACC、NMI、F1、ARI + NE（归一化熵，平衡度）。
- **基线**：(a) 图聚类 FGC、AGC、GMM-VGAE、DAEGC、MGAE、Spectral；(b) 平衡聚类 SBMC、EBMC、FCBC、FCBE；(c) 集成 TBAWEC、LWEA；(d) 重叠 BigCLAM、vGraph。

### 8.2 消融（无 β，聚焦三项作用）

| 消融 | 移除项 | 退化 | 结论 |
|---|---|---|---|
| $\lambda=0$ | 平衡项 ③ | 无平衡 ratio-association | 平衡项价值（对照 NE/精度） |
| $\alpha=0$（或 $f(A)=0$） | 结构先验 ②内 | 纯特征（k-means 型） | 结构项价值 |
| 加入低通滤波（代 $X$） | 原始特征 | 滤波特征 | 验证滤波是否增益（当前实验：不滤波更优） |
| 一阶 vs 二阶随机游走 | 结构先验阶数 | $T$ vs $T+T^2$ | 验证 2 阶扩散是否增益（待验证） |

### 8.3 关键对比实验

- **BFGC-I vs 原 BFGC（含一致性项）**：精度/时间对比表，证明单变量模型性能可比或更优且更快。
- **BFGC-I vs SBMC/EBMC**：证明"数据驱动 $W$ + 直接优化 $F$"相对于"原始图 + 谱松弛"的优势。

### 8.4 灵敏度 / 收敛 / 可视化

- 网格：$\alpha,\lambda\in\{10^{-4},10^{-3},10^{-2},10^{-1},1\}$、$k$、$P$（FGC"固定 k 搜 α" + TBAWEC 网格风格）。
- 收敛曲线（目标随轮次上升，TBAWEC 样式）。
- t-SNE 嵌入、簇大小分布直方图。设置：10 次运行取均值±方差。

---

## 9. 风险与应对

| 风险 | 应对 |
|---|---|
| "就是平衡谱聚类 / 平衡 k-means 变体" | §3.5 对比表：$W$ 数据驱动 + 非归一化 ratio-association + 直接优化 $F$ + 平衡约束 |
| 位常数 $S$ 表达力弱（丢掉细粒度图） | $FCF^\top$ 扩展（§7.1）恢复表达力；软聚类扩展（§7.2） |
| 坐标下降局部最优 | 三重初始化 + 10 次重启（TBAWEC 惯例） |
| 不平衡数据上平衡项牺牲精度 | λ 灵敏度 + NE/ACC 权衡曲线；λ→0 优雅退化 |
| $O(n^2)$ 规模 | anchor 扩展（§7.4） |
| 超参多 | 逐个固定网格 + 灵敏度图 |

**性能把握的诚实边界**：在**近平衡数据**上，单阶段免谱后处理（几乎必增）+ 平衡项引导（TBAWEC 消融实证增精度）+ 数据驱动 $W$（优于内积/纯图），定位有较高把握提升精度或平衡度；**高度不平衡数据**上，提升主要体现于平衡度 NE 而非 ACC/NMI。故"提升把握"限定为"平衡数据 + 精度或平衡择一"，并配权衡曲线背书，不过度承诺。

---

## 10. 与两篇原文目标函数的映射对照表

| 本模型项 | 原文出处 | 原文记号 | 在本模型中角色 | 消解的原短板 |
|---|---|---|---|---|
| ① $\|\bar{X}^\top-\bar{X}^\top P_F\|_F^2$ | FGC Eq.3.5 第一项（$S{:=}P_F$ 硬约束化） | $\|\bar{X}^\top-\bar{X}^\top S\|_F^2$ | 特征自重构（k-means 型迹），指示矩阵内嵌 | 手工相似图不可靠；谱后处理丢信息 |
| ② $\alpha\|P_F-f(A)\|_F^2$ | FGC Eq.3.5 第二项（$S{:=}P_F$） | $\alpha\|S-f(A)\|_F^2$ | 高阶结构先验，簇内邻近最大化 | 卷积隐式用图不足 |
| ③ $\lambda\mathrm{Tr}(F^\top\mathbf{1}\mathbf{1}^\top F)$ | TBAWEC Eq.3 第二项 | 同上 | 平衡正则（exclusive lasso） | 无平衡控制 |
| （扩展）$\gamma\|\omega\|_2^2$ | TBAWEC Eq.3 第三项 | $\gamma\|\alpha\|_2^2$ | 多视图自适应权重（§7.3） | $f(A)$ 各阶等权 / 冗余 |

> 一句话总结：**BFGC-I = FGC 的"自重构 + 结构正则"（$S$ 被硬约束为划分投影 $P_F$）× TBAWEC 的"平衡项"，去掉一致性项与变量 $S$，得到三项目标函数，化简为"学习到的亲和 $W=\bar{X}\bar{X}^\top+2\alpha f(A)$ 上的平衡 ratio-association"，单次坐标下降直接输出平衡划分。**

---

## 11. 设计取舍小结

1. **为什么去掉第三项**：一致性惩罚 $\beta\|S-P_F\|^2$ 虽然让划分能从图读出，但引入了 $S$ 变量、$\beta$ 超参与外层交替。用 $S:=P_F$ 的硬构造约束可达到同样的"划分从图读出"目的，而把问题降为**单变量、单次优化**、目标函数由 4 项→3 项。
2. **为什么选 $S:=P_F$（而非 $S=FC F^\top$）**：硬指标结构是"指示矩阵约束"最直接的表达，理论化简干净、实现极简；表达力的损失由 $FCF^\top$ 扩展补充。
3. **BFGC-I vs BFGC 何时选**：追求"极简、可解释、省参数、快"选 BFGC-I；追求"细粒度图可输出/可重叠展开、更远离已知方法"选 BFGC。两者共享实验与基线，互为消融。
4. **把握边界**：三项目标在近平衡数据上较有把握提升（精度或平衡），在不平衡数据上提升限于平衡度，以权衡曲线背书。
