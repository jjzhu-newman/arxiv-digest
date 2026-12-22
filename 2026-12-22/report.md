# 12/22 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Tuesday, 22 December 2026** 的公告，覆盖美东周一 14:00 至周二 14:00 的投稿；截至整理时，arXiv 公开的 new 列表页仍停留在周一 12/21 的标注，因此本日按已公开的论文记录归入周二批次。按主分类计，这批新投稿为：cond-mat 208、quant-ph 150、hep-th 55、math-ph 26、stat.ML 27（交叉另计：cond-mat 63、quant-ph 51、hep-th 33、math-ph 65、stat.ML 36；`cs.LG` 侧另做了物理信息与量子方向定向检索）。已对照此前已荐的 713 篇去重（本批无重复），未收替换稿。

今天非厄米拓扑、交错磁/自旋电子学与物理信息 AI/神经网络量子态几条线都有硬货。交错磁与自旋拓扑方向有三篇：二维平面手性打破 $d$ 波交错磁的节点钉扎并实现四态手性自旋输运区分，大规模第一性原理有效磁模型高通量筛出 458 个交错磁候选（含 18 个室温以上）与 67 个磁性拓扑候选，以及动量空间斯格明子即使在 Bloch 波函数拓扑平庸时也能锁定 Edelstein 效应的拓扑绕数。非厄米与开放系统有四篇：Zongping Gong 与 Takahiro Sagawa 建立强 $U(1)$ 对称量子多体测量–反馈控制的点能隙拓扑理论，准周期辛 Hatano–Nelson 模型把 $PT$ 破缺、安德森局域化、自旋轨道耦合与纠缠相变统一解析刻画，耗散自旋轨道耦合 SSH 链在规范相位与 AAH 调制下展现趋肤–金属–无标度局域化过渡，以及把例外点附近本征值编织拓扑直接映射到相位刚度临界指数。Floquet 与量子传感方向有三篇：偏振光选择性调控二维 $\mathrm{In}_2\mathrm{Te}_3$ 多个能带反转并编程陈数相图，增益–损耗平衡在耗散临界量子计量中保住随时间增长的精度资源，以及无源网络局域频率传感中互易性给出的严格量子费舍尔信息上界。物理信息 AI 与神经网络量子态另有两篇：Carleo 团队用对称不变迹算符与 WKB 包络构造 $SU(2)$ 极小 BMN 矩阵模型的神经网络量子态，以及对称精确的物理信息 Transformer 模型 NextHAM-V2 将角向耦合复杂度从 $\mathcal{O}(L^6)$ 降至 $\mathcal{O}(L^3)$ 并跨周期表精准预测 Rashba 劈裂、本征自旋霍尔电导与贝里曲率。按兴趣锚点筛了 **12 篇**，全部为新投稿。本日无法直连本地 Zotero 库，对照了缓存的 arXiv ID 列表（187）与本地库副本题名：**短名单无同 ID，也无同题**。库中有 *Topological phase transition and bipolar skin effect in the su-schrieffer-heeger chain with nonreciprocal spin-orbital coupling* 与 *Topological states in one-dimensional $\mathcal{PT}$-symmetric non-hermitian spin-orbit-coupled su–schrieffer–heeger lattices*，与 2612.34866 主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Planar-Chiral $d$-Wave Altermagnetism** —— 平面手性解除 $d$ 波交错磁节点与高对称轴的绑定，把自旋劈裂几何与整体符号翻转解耦，并给出二维共价网络候选材料 PLY4-TOP。
2. **Non-Hermitian topology of quantum many-body feedback control** —— 把量子测量–反馈控制的非厄米点能隙拓扑推广到强 $U(1)$ 对称多体系统，揭示即使反馈哈密顿量无显式相互作用也能催生集体拓扑动力学。
3. **Symmetry Aware Neural Quantum States for the SU(2) Minimal BMN** —— 面向矩阵模型的对称感知神经网络量子态，结合不变迹基底与 WKB 大场包络将局域能量标准差压低近四个量级。

---

### 一、交错磁、自旋电子学与拓扑物态

**1. Planar-Chiral $d$-Wave Altermagnetism**
- 作者：Yifan Li, Yixuan Che, Haifeng Lv, Xiaojun Wu, Jinlong Yang
- 链接：[arXiv:2612.34905](https://arxiv.org/abs/2612.34905)（`cond-mat.mtrl-sci`，新投稿）
- 为何贴合：直击交错磁核心兴趣，把“平面手性”作为独立于时间反演的新自由度引入 $d$ 波交错磁的自旋劈裂几何与自旋输运调控。
- 内容要点：作者指出四重自旋群对称性只约束 $d$ 波交错磁非相对论自旋劈裂的交替符号，并不固定节点方向；引入平面手性会破除将节点钉扎在高对称轴上的附加对称性，使两个 $d$ 波谐波发生混合。在垂直于四重轴的二维八带紧束缚模型中，体系出现弯曲的自旋简并线及由平面手性 $\chi$ 和交换构型 $\eta$ 标记的四个对称关联态，反转手性反射节点织构而时间反演仅翻转劈裂符号。第一性原理计算预言二维菲那烯基共价网络 PLY4-TOP 为候选材料，电子掺杂后四个态可通过纵向与横向自旋电导加以区分。

**2. Discovering advanced spin functionalities through large-scale DFT-based effective magnetic models**
- 作者：Yingwei Chen, Liangliang Hong, Hongyu Yu, Xiangang Wan, Hongjun Xiang, Xingao Gong
- 链接：[arXiv:2612.31830](https://arxiv.org/abs/2612.31830)（`cond-mat.mtrl-sci`，新投稿）
- 为何贴合：大规模高通量筛选室温交错磁体与磁性拓扑材料，提供一批可直接查证的候选体系清单。
- 内容要点：作者构建了一套从第一性原理能量与自旋力自动拟合对称受限自旋哈密顿量的高通量流程，并用蒙特卡罗方法在超胞中搜索 4,462 种已合成材料的磁序与有序温度。磁对称分析识别出 458 个交错磁候选（其中 18 个计算有序温度不低于室温），结合自旋轨道耦合能带计算还筛出 67 个室温以上磁性拓扑候选。文中重点给出铁磁半导体 $\mathrm{NaMn}_3\mathrm{F}_{10}$、kagome 金属 $\mathrm{ScCr}_6\mathrm{Ge}_6$ 的近共面非共线磁序以及铁磁 $\mathrm{NiAsS}$ 费米面附近的相反手性外尔点等具体实验目标。

**3. Topological Edelstein effect of momentum space skyrmions**
- 作者：Junha Kang, Seung Hun Lee, Taekoo Oh
- 链接：[arXiv:2612.32924](https://arxiv.org/abs/2612.32924)（`cond-mat.mes-hall`，新投稿）
- 为何贴合：聚焦自旋轨道织构与拓扑输运响应，揭示 Bloch 波函数平庸时自旋织构自身如何主导拓扑化的 Edelstein 效应。
- 内容要点：能带自旋织构在动量空间可以携带非平庸斯格明子数，即便底层 Bloch 波函数拓扑平庸、不存在体边对应。作者追踪旋转弱恒定电场时诱导自旋密度的指向演化，证明在零温与恒定弛豫时间下，围绕动量空间斯格明子的足够小费米口袋所产生的 Edelstein 自旋密度具有与自旋织构相同的斯格明子数（正负号取决于电子型或空穴型口袋）。这一结果说明动量空间自旋织构本身携带独立于体边对应的可观测拓扑输运响应。

---

### 二、非厄米拓扑、开放系统与纠缠

**4. Non-Hermitian topology of quantum many-body feedback control**
- 作者：Junxuan Wen, Zongping Gong, Takahiro Sagawa
- 链接：[arXiv:2612.33054](https://arxiv.org/abs/2612.33054)（`cond-mat.mes-hall` / `quant-ph`，新投稿）
- 为何贴合：把非厄米点能隙拓扑推进到开放多体测量–反馈控制场景，直接衔接开放系统与多体拓扑两条主线。
- 内容要点：作者为具有强 $U(1)$ 对称性的一维量子多体离散测量–反馈控制建立了点能隙拓扑框架，利用磁通插入下的谱绕数定义多体拓扑不变量，并在单粒子极限下自然退化回已知定义。关键在于该不变量必须依赖完整的反馈控制协议本身，而非仅由约化量子通道决定。通过典型模型，作者展示即便反馈哈密顿量不含显式粒子间相互作用，测量条件反馈仍能诱导出带有非平庸拓扑的集体输运与弛豫动力学。

**5. Symplectic Hatano-Nelson quasicrystal: $PT$ symmetry-breaking, localization, and entanglement phase transitions**
- 作者：Shenlin Wu, Longwen Zhou
- 链接：[arXiv:2612.33131](https://arxiv.org/abs/2612.33131)（`quant-ph` / `cond-mat.mes-hall`，新投稿）
- 为何贴合：一次性串起非互易非厄米趋肤效应、自旋轨道耦合、$PT$ 破缺、局域化与纠缠熵相变多个核心关切。
- 内容要点：作者提出准周期辛 Hatano–Nelson 模型，从能谱、本征态分布与纠缠熵三方面解析确定了非互易性、无序与自旋轨道耦合竞争下的全部相边界。周期边界下，弱无序即触发 $PT$ 对称破缺，$PT$ 守恒与破缺区在不同无序阈值处发生安德森局域化，并伴随纠缠熵从体积律/对数律到面积律的相变；而复谱出现仅取决于非互易性是否超过阈值。开边界下，趋肤局域化与安德森局域化的竞争进一步导致面积律到面积律的纠缠相变，相边界上则呈现由临界态与边界条件共同决定的次体积标度律。

**6. Non-Hermitian Skin Effect and Scale-Free Localization in a Phase-Modulated Spin--Orbit Coupled Su--Schrieffer--Heeger Dissipative Chain**
- 作者：Avra Banerjee, Koustav Roy, Shreya Debnath, Saurabh Basu
- 链接：[arXiv:2612.34866](https://arxiv.org/abs/2612.34866)（`cond-mat.mes-hall`，新投稿）
- 为何贴合：Lindblad 开放量子链、自旋轨道耦合、非厄米趋肤效应与无标度局域化的直接交叉；库中已有非互易 SOC-SSH 链相关文献，这篇把问题推进到耗散相位调制与实时动力学。
- 内容要点：作者研究与热库耦合的一维自旋轨道耦合 SSH 链的 Lindblad 动力学，在局域增益/损耗通道中引入静态规范相位与 Aubry–André–Harper 相位调制，使单粒子阻尼矩阵映射为具可调非互易胞内跃迁的广义二聚化准晶。复能谱、有限尺寸标度与协方差演化分析揭示了随准周期调制增强的绝缘体–金属–混合态跨界：本征态从指数边界趋肤模演化为点能隙塌缩对应的离域金属相，最终进入无标度局域化混合区。中心激发后的局域密度实时传播直观对应这一从强左向手性阻尼、对称双向扩散到弱右偏衰减扩散的动力学转变。

**7. Braiding-resolved Exceptional Points and Phase Rigidity**
- 作者：Shang-En Xie, Peng Ye, Yao Zhou
- 链接：[arXiv:2612.33012](https://arxiv.org/abs/2612.33012)（`quant-ph` / `cond-mat.mes-hall`，新投稿）
- 为何贴合：把非厄米例外点的全局本征值编织拓扑落地到局域可观测量（相位刚度临界指数），兼顾拓扑分类与实验可测性。
- 内容要点：针对单 Jordan 块例外点，作者利用本征值的 Puiseux 展开建立了预测例外点附近相位刚度临界指数的统一框架。在局域全纯条件下，本征值编织中同一循环内的各分支共享相同临界指数，而同一例外点的不同循环可以具有不同指数。作者进一步证明这些临界指数完全由各循环的扭缠数（writhe）及循环间的链环数（linking numbers）决定，因此哪怕是平带也能仅凭链环数获得非零临界指数，为实验检验本征值编织的拓扑鲁棒性提供了局域观测量。

---

### 三、Floquet 驱动与量子传感/计量

**8. Symmetry-selective Floquet engineering of multiple band inversions in two dimensions**
- 作者：Sangmin Lee, Miyoung Kim, Philip Kim, Young-Kyun Kwon
- 链接：[arXiv:2612.32994](https://arxiv.org/abs/2612.32994)（`cond-mat.mes-hall` / `cond-mat.mtrl-sci`，新投稿）
- 为何贴合：将 Floquet 拓扑调控从单个狄拉克锥拓展到多能带反转的对称选择性编程，并有第一性原理材料体系支撑。
- 内容要点：针对平衡态在三个 $M$ 点存在三重能带反转且具非平庸 $\mathbb{Z}_2$ 指标的五原子层单层 $\mathrm{In}_2\mathrm{Te}_3$，作者用基于第一性原理的 Floquet 计算表明多个对称关联反转可作为可编程调控资源。离共振线偏振光在保持 Floquet 时间反演对称的同时降低晶体对称性，可按振幅与偏振方位角单个、成对或依次消除能带反转；圆偏振与椭圆偏振光则破缺时间反演对称并诱导 $|C|=1,2,3$ 的陈相，陈数符号随光手性翻转。振幅、方位角与带符号椭圆率三个光学参数即可选择拓扑类、相变路径及不变量大小与符号。

**9. Maintaining time resource in criticality-enhanced quantum metrology by dissipation suppression with gain-loss balance**
- 作者：Qiu-Yi Chen, Zu-Jian Ying
- 链接：[arXiv:2612.33558](https://arxiv.org/abs/2612.33558)（`quant-ph`，新投稿）
- 为何贴合：把非厄米/开放系统里的增益–损耗平衡直接用到临界增强量子计量，正好跨在开放系统与量子传感交汇处。
- 内容要点：临界增强量子计量在理想无耗散下可让测量精度及量子费舍尔信息（QFI）随演化时间呈二次律增长，但真实耗散会在长时演化中造成指数衰减、摧毁时间资源。作者求解一般二次玻色模的 Lindblad 主方程，解析与数值证明引入增益–损耗平衡后，耗散抑制被抵消，精度与 QFI 在长时演化中恢复为持续线性增长，增大增益还可重新取回二次标度。文中同时给出了可饱和 QFI 上界的最优测量方案。

**10. Reciprocity bounds quantum sensing of local frequency shifts in passive networks**
- 作者：Juste Deuyekbe, Carolle Tchodimou, Philippe Djorwé, Serge Guy Nana Engo
- 链接：[arXiv:2612.33601](https://arxiv.org/abs/2612.33601)（`quant-ph`，新投稿）
- 为何贴合：从信息论上界刻画互易性对无源网络量子传感的根本制约，连接非互易物理与量子传感/计量。
- 内容要点：作者针对源端口与探测端口分离、目标热库不可直接访问的无源网络，建立了局域频移传感的严格量子信息上界：在平均光子数 $E$、目标耦合率 $g$ 与访问积 $p$ 给定下，一般无源网络的上确界为 $4Ep/g^2$，而互易网络被严格压低至 $4Ep/[g^2(1+\sqrt{1-p})^2]$。进一步地，“单占据源模（任意平均能量）”与“至多单入射光子（任意有限端口维数）”两种约束共享更低的互易前沿，且均可由互易三端口的无参考光子计数达到；引入对目标暗的第二源模则可在无需源模纠缠的情况下通过量子噪声压缩逼近无约束互易前沿。

---

### 四、神经网络量子态与物理信息 AI

**11. Symmetry Aware Neural Quantum States for the SU(2) Minimal BMN**
- 作者：Giuseppe Carleo, Joseph Dominicus Lap, J. M. Viana Parente Lopes, José Matos, Júlio Oliveira, João Penedones
- 链接：[arXiv:2612.31492](https://arxiv.org/abs/2612.31492)（`hep-th` / `cond-mat.dis-nn`，新投稿）
- 为何贴合：Carleo 团队的神经网络量子态（NNQS）新作，展示如何把规范对称性与渐近解析结构硬编码进变分波函数。
- 内容要点：作者用神经网络量子态研究 $SU(2)$ 极小 BMN 矩阵模型的基态与低能谱，通过不变迹算符基底精确嵌入对称性，并引入受 WKB 启发的大场渐近包络，使局域能量标准差相对无约束高斯拟设降低近四个量级。文中还将基态 BPS 方程化简为两个不变坐标下的线性微分方程以作数值基准，在耦合高达 $g=45$ 的范围内得到基态观测量及变分误差界，并结合自然激发态变分法算出了零 $SO(2)$ 荷 $SU(2)$ 单态扇区最低八个能级，与哈密顿量截断结果吻合。

**12. NextHAM-V2: Accurate and Symmetry-Exact Hamiltonian Learning for Quantum Responses across the Periodic Table**
- 作者：Xinyang Pan, Shi Yin, Zujian Dai, Lixin He
- 链接：[arXiv:2612.33916](https://arxiv.org/abs/2612.33916)（`cond-mat.mtrl-sci`，新投稿）
- 为何贴合：物理信息等变架构直接服务于凝聚态电子结构与自旋/拓扑量子响应计算（Rashba 劈裂、本征自旋霍尔电导、贝里曲率）。
- 内容要点：仅把实空间哈密顿量矩阵元拟合准并不足以保证量子响应可靠。作者提出物理信息 Transformer 模型 NextHAM-V2，将空间反演宇称嵌入局域坐标系 $SO(2)$ 算符，建立所有对称允许的方向 $O(3)$ 张量积路径的双射重参数化，在保持严格 $O(3)$ 等变的同时把角向耦合复杂度从 $\mathcal{O}(L^6)$ 降至 $\mathcal{O}(L^3)$，并联合实空间与倒空间监督兼顾哈密顿量精度与波函数保真度。在涵盖 68 种元素的 3,000 个结构上，该模型将实空间哈密顿量误差较 V1 降低 46%（1.417 降至 0.770 meV），在中心对称晶体中将对称禁戒的二阶光学响应伪信号压低四到五个量级，且无需针对性微调即可准确捕捉 Rashba 劈裂、本征自旋霍尔电导与贝里曲率。
