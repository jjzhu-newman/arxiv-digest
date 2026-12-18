# 12/18 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Friday, 18 December 2026** 的公告，覆盖美东周四 14:00 至周五 14:00 的投稿；整理时各分类的 new 列表页均已标注为该日期。列表中新投稿为：cond-mat 108、quant-ph 108、hep-th 55、math-ph 13、cs.LG 157、stat.ML 10；交叉为：cond-mat 46、quant-ph 33、hep-th 38、math-ph 43、cs.LG 138、stat.ML 16。本批交叉中有 1 篇（2612.26436）为周四批次的新投稿，已去重；已排除此前已荐的 689 篇，未收替换稿。

今天非厄米/开放系统与交错磁两条线都很扎实。非厄米与开放系统有四篇：精确后选择动力学把非厄米与非马尔可夫记忆结合起来并看到纯记忆驱动的例外点穿越，双曲晶格上的非厄米 Anderson 局域化揭示复能谱迁移率边与共振稀释效应，双光子耗散各向异性 Rabi 模型里跨 Liouvillian 例外点维持量子强 Mpemba 效应，以及参量驱动非厄米双腔中的稳态纠缠调控。交错磁与自旋/拓扑方向有四篇：无序空位在量子顺磁体中诱导出体相交错磁，第一性原理揭示交错磁 $\text{CaCrO}_3$ 中轨道序诱导的金属–绝缘体转变与 $d+d$ 波自旋劈裂，Rashba 双层超导体中配对对称性主导的层间磁交换各向异性，以及莫尔陈能带中决定斯格明子能量的拓扑磁化。AI 与量子交叉有四篇：神经网络量子态首次系统处理带 $\theta$ 项的 $3+1$ 维 $\mathrm{SU}(3)$ 格点规范理论、PINN 非对称损失平衡在 PINNacle 基准上的系统评估、循环控制调节纠缠增长的交互式量子机器学习，以及量子传感网络多函数估计的半正定规划极限。按兴趣锚点筛了 **12 篇**，11 篇新投稿、1 篇交叉。本日无法直连本地 Zotero 库，对照了缓存的 arXiv ID 列表（187）与本地库副本题名：**短名单无同 ID，也无同题**。库中有 *Generalization of non-hermitian spectral topology to hyperbolic lattices*、*Minimal fractional topological insulator in half-filled conjugate moiré chern bands*、*Detecting exceptional points through dynamics in non-hermitian systems*，分别与 2612.28707、2612.29097、2612.29436 主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Neither Hermitian nor Markovian: memory and exceptional points in exact post-selected quantum dynamics** —— 用 Schwinger–Keldysh 轮廓建立非马尔可夫无跃迁后选择动力学的精确非厄米主方程，并在耗散二聚体中看到纯由环境记忆驱动的含时例外点穿越。
2. **Disorder-induced altermagnetism in quantum paramagnets** —— 在带交错磁对称性的双层棋盘格二聚体量子顺磁体中，仅需百分比量级的非磁性空位即可诱导出体相交错磁序与手性劈裂磁振子。
3. **3+1d SU(3) Yang-Mills with the theta-term using neural-network quantum states** —— 首次用神经网络量子态在连续 $\mathrm{SU}(3)$ 规范自由度上做 $3+1$ 维哈密顿变分蒙特卡洛，绕开含 $\theta$ 项欧氏格点 QCD 的符号问题。

---

### 1. Neither Hermitian nor Markovian: memory and exceptional points in exact post-selected quantum dynamics
- **作者**：Guglielmo Pellitteri, Antonio D'Abbruzzo, Vasco Cavina
- **arXiv**：[2612.29436](https://arxiv.org/abs/2612.29436)（`quant-ph`；交叉 `cond-mat.stat-mech`，新投稿）
- **贴合点**：把无跃迁后选择的非厄米有效动力学推进到强耦合非马尔可夫区，直接打通非厄米例外点与开放系统记忆效应。
- **要点**：作者基于 Schwinger–Keldysh 轮廓形式建立了非马尔可夫后选择量子动力学的分析框架，定义了后选择映射的可分性及其判据，并给出了后选择环境关联函数的基本选择定则。对于后选择在环境真空态的高斯系统，导出了在任意强耦合下成立的精确非厄米主方程。将该方程用于后选择 Caldeira–Leggett 模型刻画非马尔可夫动力学特征，并在耗散二聚体中观察到完全由环境记忆驱动的含时例外点穿越。

### 2. Disorder-induced altermagnetism in quantum paramagnets
- **作者**：Urban F. P. Seifert, Matthias Vojta
- **arXiv**：[2612.27353](https://arxiv.org/abs/2612.27353)（`cond-mat.str-el`；交叉 `cond-mat.mtrl-sci`，新投稿）
- **贴合点**：提出用非磁性缺陷在量子顺磁体中“按需诱导”体相交错磁的新机制，直击交错磁与关联磁性方向。
- **要点**：作者研究双层棋盘格晶格上满足交错磁对称性的自旋-$1/2$ 耦合二聚体海森堡模型，其纯净相为有能隙的量子顺磁体。通过场论分析单个磁空位诱导的局域磁织构，并借助非均匀键算符方法追踪诱导磁序及激发随缺陷浓度的演化。结果表明，仅引入百分比量级的非磁性空位即可把量子顺磁体转变为交错磁体，并产生可观测的体相交错磁信号（手性劈裂磁振子与自旋劈裂能带）。

### 3. 3+1d SU(3) Yang-Mills with the theta-term using neural-network quantum states
- **作者**：Joshua Lin, Jane Kim, Alessandro Lovato, Yong Zhao
- **arXiv**：[2612.29381](https://arxiv.org/abs/2612.29381)（`hep-lat`；交叉 `hep-ph`、`quant-ph`，交叉）
- **贴合点**：把神经网络量子态（NQS）推广到 $3+1$ 维连续非阿贝尔规范群并绕开 $\theta$ 项符号问题，属于 NQS 前沿硬核应用。
- **要点**：欧氏路径积分下的格点 QCD 加入 $\theta$ 项会产生严重符号问题，而哈密顿量框架下的精确对角化与量子计算受限于小体积和强希尔伯特空间截断。作者改用哈密顿变分蒙特卡洛结合神经网络量子态，用连续 $\mathrm{SU}(3)$ 规范自由度上的非线性变分流形取代显式线性截断。工作首次展示了 $3+1$ 维 $\mathrm{SU}(3)$ 格点规范理论的系统可控 NQS 参数化，为在非零 $\theta$ 下直接计算物理可观测量铺路。

### 4. Non-Hermitian Anderson Localization on Hyperbolic Lattices
- **作者**：Akashdeep Karan, Sudeep Kumar Ghosh
- **arXiv**：[2612.28707](https://arxiv.org/abs/2612.28707)（`cond-mat.dis-nn`，新投稿）
- **贴合点**：研究负曲率双曲晶格上的非厄米无序局域化与复能谱迁移率边（本地库中有 *Generalization of non-hermitian spectral topology to hyperbolic lattices* 等相近题名，但非同一篇）。
- **要点**：负曲率会因抑制返回路径权重而强烈削弱厄米 Anderson 局域化。作者在 $\{3,8\}$ 与 $\{4,8\}$ 双曲晶格上考察对称类 $\mathrm{AI}^{\dagger}$ 和 $\mathrm{A}$ 的复在位无序，通过平均复能级间距比的尺寸无关交叉及逆参与率有限尺寸标度，证实了连续局域化相变与复能谱迁移率边（中心区为扩展态、谱边界附近为强局域态）。与厄米双曲晶格相比，非厄米情形的临界无序显著降低，作者将其归因于复能平面上的“共振稀释”效应。

### 5. Quantum strong Mpemba effect across Liouvillian exceptional points in the anisotropic Rabi model with two-photon relaxation
- **作者**：Qing-Feng Gong, Qi-Yue Shen, Zi-Cheng Liu, Zi-Min Li
- **arXiv**：[2612.28926](https://arxiv.org/abs/2612.28926)（`quant-ph`，新投稿）
- **贴合点**：在双光子耗散开放量子系统中结合 Liouvillian 例外点（LEP）与量子强 Mpemba 加速弛豫。
- **要点**：在 LEP 处两个最慢衰减本征算符并合，仅抑制单一最慢模态不足以维持量子强 Mpemba 效应。作者在双光子耗散各向异性 Rabi 模型的正宇称扇区中发现，尽管两次 LEP 并合引入了时间加权衰减，二维慢衰减子空间依然保持孤立并随耗散平滑演化。令初态在该二维子空间上的谱投影为零，可给出连续调节两裸态权重与相位的统一判据；同时指出在两 LEP 之间，达到中等目标迹距离时仅抑制最慢模的初态反而可能因次慢模与第三模部分抵消而更快。

### 6. Parametric control of steady-state quantum correlations in a non-Hermitian cavity dimer
- **作者**：Faisal Farooq, Muzaffar Qadir Lone
- **arXiv**：[2612.28710](https://arxiv.org/abs/2612.28710)（`quant-ph`，新投稿）
- **贴合点**：集齐驱动耗散非厄米二聚体、$\mathcal{PT}$ 对称破缺、例外点与稳态量子纠缠调控。
- **要点**：作者采用 Schwinger–Keldysh 泛函方法研究带平衡增益–损耗与参量驱动的耦合双腔稳态动力学。参量驱动破缺精确 $\mathcal{PT}$ 对称性并诱导出腔间粒子数失衡，强耗散下趋于饱和，呈现驱动诱导局域化与类 Zeno 抑制。用纠缠负度刻画模间量子关联，揭示了驱动依赖的纠缠产生阈值与有限耗散下的纠缠猝死；此外，例外点附近的涨落放大导致稳态纯度出现极小值，而参量驱动可解除谱简并并重构稳态相干特性。

### 7. Effects of Orbital Order and Structural Distortions on the Electronic Properties of Altermagnetic $\text{CaCrO}_3$
- **作者**：Alejandro González Pacheco, Maxime Braun, Andrés Cano, Quintin N. Meier
- **arXiv**：[2612.28559](https://arxiv.org/abs/2612.28559)（`cond-mat.mtrl-sci`；交叉 `cond-mat.str-el`，新投稿）
- **贴合点**：从第一性原理剖析典型交错磁钙钛矿 $\text{CaCrO}_3$ 中轨道序与非相对论自旋劈裂的耦合机制。
- **要点**：$\text{CaCrO}_3$ 是 $Pnma$ 对称性的 $d^2$ 交错磁钙钛矿，实验上兼具金属与绝缘体报道。作者通过第一性原理计算发现其中的轨道有序不稳定性，揭示轨道序可驱动金属–绝缘体转变，并给出相互竞争的 C 型（保持 $Pnma$）与 G 型（降为 $P2_1/c$）轨道序能量图景。进一步表明轨道序通过增强 Cr 位磁八极矩显著放大非相对论自旋劈裂，且 G 型轨道序会产生两个非零八极分量，形成 $d+d$ 波非相对论自旋劈裂。

### 8. Pairing-induced anisotropy of interlayer magnetic exchange in a Rashba bilayer
- **作者**：Yufei Zhu
- **arXiv**：[2612.28248](https://arxiv.org/abs/2612.28248)（`cond-mat.supr-con`；交叉 `cond-mat.mes-hall`，新投稿）
- **贴合点**：把 Rashba 自旋轨道耦合、层间 RKKY 磁交换各向异性与非常规超导配对直接联系起来。
- **要点**：在具有相反 Rashba 耦合的无偏压双层正常态中，反演关联跨层磁性杂质间的 RKKY 相互作用是各向同性的；进入超导态后，反常格林函数在局域交换耦合 $J_{\rm K}$ 二阶项上诱导出交换各向异性。作者比较均匀层内单态（$A_{1g}$）、交错层内单态（$A_{2u}$）与层间三态（$A_{1u}$）：$A_{1g}$ 下旋转平行面内磁矩不耗能，而 $A_{2u}$ 倾向径向排列、$A_{1u}$ 倾向横向排列。在完整两带 Dirac 模型中，两者转动能之比精确为 $-(t_{\perp}/\mu)^2$（即共同的费米面超导适配度），且无层间跃迁时 $A_{1u}$ 配对本身即可独立介导长程层间磁交换。

### 9. Topological magnetization and the energetics of spin skyrmions in moiré Chern bands
- **作者**：Jeyong Park, Achim Rosch
- **arXiv**：[2612.29097](https://arxiv.org/abs/2612.29097)（`cond-mat.str-el`；交叉 `cond-mat.mtrl-sci`，新投稿）
- **贴合点**：在莫尔陈能带中定义“拓扑磁化”并解析刻画带电自旋斯格明子的能量竞争（本地库中有 *Minimal fractional topological insulator in half-filled conjugate moiré chern bands* 等相近题名，但非同一篇）。
- **要点**：铁磁陈绝缘体掺杂时既可直接占据陈能带，也可形成带电自旋斯格明子织构。作者指出大斯格明子与反斯格明子的能量 $E_\pm = 4\pi\rho_s \mp \mathcal{M}_T$ 由自旋刚度 $\rho_s$ 和对卷绕数呈奇性的“拓扑磁化” $\mathcal{M}_T$ 共同决定（$\mathcal{M}_T$ 与轨道磁化相关但不同）。借助高效 Hartree–Fock 算法计算位移场下 $|C|=2$ 扭转单–双层石墨烯，发现 $\mathcal{M}_T$ 与 $4\pi\rho_s$ 同量级，从而在相图大片区域内令单一掺杂符号的 $\pm 2e$ 斯格明子激发比常规准粒子能量更低。

### 10. Adaptive Asymmetric Loss Balancing for Physics-Informed Neural Networks
- **作者**：Ben Duffus, Simon Denman, Ethan Goan, Matthew J. Aburn
- **arXiv**：[2612.27867](https://arxiv.org/abs/2612.27867)（`cs.LG`；交叉 `cs.AI`，新投稿）
- **贴合点**：直击 PINN 训练中 PDE 残差与边初值梯度冲突的痛点，并在 22 题基准上给出诚实的统计结论。
- **要点**：作者把 PINN 训练建模为非对称多任务优化，提出梯度信号渐进加权（GSPW）：将 PDE 残差设为主目标，用梯度范数尺度校准与梯度自洽门控的乘积动态调节各辅助约束权重。在固定超参数的 22 题 PINNacle 基准上，GSPW 取得了最低平均相对 $\ell_2$ 误差和最佳平均排名，且训练时间约为精度相近对比方法的一半。作者同时诚实报告：增益高度依赖具体问题（部分算例提升一个量级），合并全部算例时各方法并无全局统计显著差异，也没有任何单一方案能在所有问题上全面压过均匀权重基线。

### 11. Interactive Quantum Machine Learning with Recurrence-Regulated Entanglement
- **作者**：Tailong Xiao, Xiaoyang Deng, Jingkun Liu, Yiwei Sun, Yi Yang, Hao Xiong, Jianping Fan, Guihua Zeng
- **arXiv**：[2612.27779](https://arxiv.org/abs/2612.27779)（`quant-ph`，新投稿）
- **贴合点**：用循环神经网络动态控制参数化量子电路的纠缠增长，兼顾量子机器学习可训练性与纠缠物理诊断。
- **要点**：针对参数化量子电路面临的荒原高原与高训练成本，作者提出交互式量子机器学习框架：先用循环神经网络序列化处理经典输入并生成隐控制变量，再映射到连续量子层的门参数，把时间记忆关联引入量子电路。物理诊断显示，循环控制下相邻层参数相关性趋近于 1，而半链纠缠熵呈受控增长而非过早饱和。该框架同时支持经典数据与量子态输入，在非线性预测、序列到序列转换及量子基态估计任务上验证了有效性。

### 12. Optimal multifunction estimation in quantum sensor networks
- **作者**：Lorcán O Conlon, Erfan Abbasgholinejad, Zhi-Yuan Wei, Jacob Bringewatt, Alexey V. Gorshkov
- **arXiv**：[2612.27374](https://arxiv.org/abs/2612.27374)（`quant-ph`，新投稿）
- **贴合点**：把量子传感网络多函数同时估计的根本精度极限转化为可解的半正定规划，直击量子传感/计量方向。
- **要点**：量子传感网络常需同时估计未知哈密顿参数的多个函数，联合优化探针态、测量与控制历来棘手。作者在无噪、不含时哈密顿量的局域估计框架下证明，无需动态控制即可达到最终精度极限，从而可将精确局域无偏最优解表为半正定规划，并直接给出最优探针态与测量方案。对能量受限的玻色位移估计证明高斯探针即最优；在多比特算例中展示了不同程度测量不相容下对现有协议的渐增优势，并给出一个有限样本估计协议以迈向实用化。
