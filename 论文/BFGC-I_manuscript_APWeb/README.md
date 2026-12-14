# BFGC-I APWeb 稿件框架

## 目录内容

| 文件 | 作用 |
|---|---|
| `BFGC-I.tex` | APWeb/Springer LNCS 会议论文框架，含摘要、正文、表图占位、算法与理论陈述 |
| `BFGC-I.bib` | 当前引用的 BibTeX 数据库 |
| `llncs.cls` | 从 `LaTeX2e+Proceedings+Template+ZIP` 复制的 Springer LNCS 类文件 |
| `splncs04.bst` | 从同一模板复制的 LNCS 参考文献样式 |
| `BFGC-I.pdf` | 当前框架的编译预览 |

## 论证结构

全文按参考论文的证据链组织：

1. **Introduction**：双源属性图聚类 → 细粒度图学习的表示接口 → \(P_F\) 桥接 → 三项目标 → 求解与贡献。
2. **Related Work**：属性图聚类、平衡聚类、共联表示三条线索在 \(P_F\) 处交汇。
3. **Problem Formulation and Method**：图形定义 → 非空硬划分 → 指标约束目标 → 平衡 ratio-association 等价 → 逐行坐标下降。
4. **Theoretical Analysis**：投影几何 → 目标等价 → 精确行增益 → 单调有限收敛。
5. **Experiments**：协议 → 主对比 → 多条件与规模 → 消融 → 平衡与可视化 → 效率。
6. **Discussion**：单阶段构造、平衡建模维度、范围与扩展。
7. **Conclusion**：回收证据与后续接口。

## 表图与数据源

| 位置 | 内容 | 回填数据 |
|---|---|---|
| Table 1 | 三条研究线索的建模轴 | 定性表；按正文最终表述冻结 |
| Table 2 | 数据集清单 \(n,m,d,c\)、族与角色 | `dataset_manifest.csv` |
| Table 3 | 主对比 ACC/NMI/ARI/NE/CV | `results_long.csv`、`cluster_sizes.csv`、`stats_tests.csv` |
| Table 4 | 构图、平衡、规模、初始化、种子条件 | `robustness.csv`、`init_stability.csv`、`scale_anchor.csv` |
| Table 5 | 组件消融 | `results_long.csv` 的 `variant` 行 |
| Table 6 | 运行时间、轮数、峰值内存 | `runtime_memory.csv` |
| Figure 1 | 投影桥接与 BFGC-I 流水线 | 论文绘图文件 |
| Figure 2 | ACC–NE、CV–NE 与簇大小直方图 | `sensitivity.csv`、`cluster_sizes.csv` |
| Figure 3 | 收敛目标与每轮接受移动数 | `convergence.csv` |
| Figure 4 | \(\bar X\)、\(UF^\top\) 嵌入与簇大小分布 | `embeddings.csv`、`cluster_sizes.csv` |

## 指标口径

- ACC、NMI、ARI：越高越好。
- NE：
  \[
  \mathrm{NE}=\frac{-\sum_{j=1}^{c}p_j\log_2 p_j}{\log_2 c},
  \qquad p_j=n_j/n.
  \]
  NE 越高，簇规模越均衡。
- CV：簇规模标准差与均值之比，越低越均衡。
- 主表统一采用十次运行均值与标准差；标签只参与评价，超参数由无监督目标或预先固定的网格给出。
- 可行域采用
  \[
  \mathcal I=\{F\in\{0,1\}^{n\times c}:
  F\mathbf 1_c=\mathbf 1_n,\;F^\top\mathbf 1_n\geq\mathbf 1_c\},
  \]
  每簇非空约束与实现中的非空保护保持一致。

## 编译

在 `BFGC-I_manuscript_APWeb` 目录运行：

```powershell
pdflatex -interaction=nonstopmode -halt-on-error BFGC-I.tex
bibtex BFGC-I
pdflatex -interaction=nonstopmode -halt-on-error BFGC-I.tex
pdflatex -interaction=nonstopmode -halt-on-error BFGC-I.tex
```

当前编译得到 17 页预览，交叉引用与参考文献编号均已解析。正式投稿时按 APWeb 当年页数上限压缩正文，并优先保留主对比、平衡曲线、消融和运行剖面。

字体说明：框架保留 `llncs.cls` 的 LNCS 版式；为在当前 MiKTeX 环境稳定编译，正文使用 `mathptmx` 的 Times 兼容字体。完整 TeX 安装可直接切换回模板中的 `newtxtext` 与 `newtxmath`。

## 回填顺序

1. 冻结 `dataset_manifest.csv`，填入 Table 2。
2. 汇总 `results_long.csv`，生成 Table 3 与 Table 5。
3. 汇总 `cluster_sizes.csv`，生成 NE/CV 列、Figure 2 与 Figure 4 的尺寸面板。
4. 汇总 `robustness.csv`、`init_stability.csv`、`scale_anchor.csv`，填入 Table 4。
5. 汇总 `runtime_memory.csv`，填入 Table 6 与复杂度对应段。
6. 由 `convergence.csv` 生成 Figure 3。
7. 由 `stats_tests.csv` 约束摘要、贡献列表与各结果段的定量措辞。
8. 用最终表图替换四个占位框，并将摘要中的 `Result slot` 改写为定量结论。

## 提交检查

- 摘要、贡献列表和实验结论中的每个数字都指向具体表或图。
- 主表的方法集合、数据集合、运行次数和聚合方式保持一致。
- NE 与 CV 的方向在正文、表头和图表注释中保持一致。
- 算法伪代码的更新时间与最终实现路径一致。
- 页数、作者信息、基金信息和 APWeb 投稿声明按当年 CFP 更新。
