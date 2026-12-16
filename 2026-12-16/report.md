# 12/16 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Wednesday, 16 December 2026** 的公告，覆盖美东周二 14:00 至周三 14:00 的投稿；整理时各分类的 new 列表页均已标注为该日期。列表中新投稿为：cond-mat 104、quant-ph 105、hep-th 49、math-ph 20、cs.LG 119、stat.ML 17；交叉为：cond-mat 38、quant-ph 22、hep-th 47、math-ph 40、cs.LG 129、stat.ML 23。其中 quant-ph、hep-th、math-ph 各有 1、2、1 篇交叉是周二批次已作为新投稿列出的论文，本日不再重复收录。已排除此前已荐的 677 篇，未收替换稿。

本日交错磁条目较多：一篇用太赫兹脉冲把 $PT$ 对称反铁磁体变成自旋劈裂振荡的交错磁体，一篇在自旋三重态交错磁超导体中讨论半量子涡旋的稳定，一篇用宽场双色磁光显微成像 $\alpha$-MnTe 的交错磁畴，一篇提出中心对称交错磁中非线性电流诱导磁八极的理论；另有一篇关于 $p$ 波磁体中内禀二维 Zak 拓扑相。神经网络量子态方面，一篇用跨时间步汇集抑制实时演化中的采样偏差，把模拟推进到一千个自旋。非厄米方面有相互作用例外点处的普适关联。纠缠方面有手性反铁磁双层腔磁振子的稳态纠缠。量子机器学习方面有在 100 量子比特处理器上部署的自旋系综量子生成模型；物理信息学习方面有神经算子无标签训练的在线自动预条件。另有固态自旋转动传感和时变介质中的时间拓扑。按兴趣锚点筛了 **12 篇**，10 篇新投稿、2 篇交叉。本日用户机 Zotero 离线，对照了缓存的 arXiv ID 列表（187）和一份本地库副本的题名：**短名单无同 ID，也无同题**。库中有 *P-wave magnetism in a metal*、*Interplay between altermagnetism and superconductivity in two dimensions: Intertwined symmetries and singlet-triplet mixing*、*Strain-induced phase transition from antiferromagnet to altermagnet* 和 *Physics-informed neural operators for generalizable and label-free inference of temperature-dependent thermoelectric properties*，分别与 2612.24337、2612.23445、2612.23730、2612.23320 主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Accurate and scalable simulation of quantum many-body dynamics by pooling across time** —— 跨时间步汇集抑制神经网络量子态演化中的采样偏差，在三维金刚石晶格上胜过量子退火器——神经网络量子态。
2. **Intrinsic two-dimensional Zak topological phases in $p$-wave magnets** —— $p$ 波磁体的内禀 Zak 拓扑与反螺旋边缘态，近邻超导后出现 Majorana Kramers 平带——非常规磁性 × 拓扑。
3. **Terahertz-induced conversion of a $PT$-symmetric antiferromagnet into an oscillating altermagnet** —— 太赫兹脉冲通过位移离子诱导随时间振荡的交错磁自旋劈裂——交错磁 × 超快驱动。

---

### 1. Accurate and scalable simulation of quantum many-body dynamics by pooling across time
Yi-Ran Xue · Chenan Wei · Yuxuan Zhang 等 · [arXiv:2612.23539](https://arxiv.org/abs/2612.23539) · quant-ph · new

**为何相关：** 提出跨时间步汇集的方法，抑制神经网络量子态实时演化中有限采样噪声带来的偏差累积，在三维金刚石晶格和时间晶体模拟上优于量子退火器或标准神经网络演化——神经网络量子态。

要点：神经网络量子态（NQS）能表示高度纠缠的态，但长期存在一个障碍：有限采样噪声使每次变分更新带有偏差，偏差累积限制了可模拟的演化时间。作者提出延迟校正矩汇集（LAMP），把连续时间步上量子几何张量和变分力的估计汇集起来，并校正由此产生的延迟，从而抑制这一偏差。在被用来宣称量子优势的三维金刚石晶格上，LAMP 比量子退火器更准确，并在独立交叉验证的精度下扩展到一千个自旋。在具有体积律纠缠、传统张量网络不再高效的稠密连接双团上，LAMP 仍优于量子退火器，规模超过其嵌入极限。在时间晶体模拟中，LAMP 能到达标准神经网络演化发散的时刻，成本低一个数量级；作者还将其用于莫尔材料和分子。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 2. Intrinsic two-dimensional Zak topological phases in $p$-wave magnets
Pei-Hao Fu · Jorge Cayao · [arXiv:2612.24337](https://arxiv.org/abs/2612.24337) · cond-mat.mes-hall · new

**为何相关：** 证明奇宇称 $p$ 波磁体是具有量子化 Zak 相和反螺旋边缘态的半狄拉克金属态，与超导近邻耦合后出现 Majorana Kramers 平带——非常规磁性 × 拓扑。

要点：作者证明 $p$ 波磁体构成半狄拉克金属态，具有量子化的 Zak 相和反螺旋边缘态。体态色散高度各向异性并带有半狄拉克点；定义 $p$ 波磁性的对称性（自旋旋转结合半个单胞平移）在动量空间中给出各向异性的拓扑 Zak 相，由此形成成对、同向传播的边缘态，作者称之为反螺旋边缘态。由于半个单胞平移交换子晶格，这些边缘态的自旋极化与终止子晶格绑定。这一绑定效应带来逆磁阻响应，既可作为探测该拓扑相的方案，也提供了不同于 Datta–Das 自旋晶体管的自旋电子学机制。与常规超导体耦合时，该拓扑相承载 Majorana Kramers 平带，其共面非共线自旋极化继承自 $p$ 波磁体。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 3. Terahertz-induced conversion of a $PT$-symmetric antiferromagnet into an oscillating altermagnet
Nurhaliza Jalil · Tasrief Surungan · Ahmad R. T. Nugraha · [arXiv:2612.23730](https://arxiv.org/abs/2612.23730) · cond-mat.mes-hall · new

**为何相关：** 给出对称性规则，说明太赫兹脉冲如何通过位移离子把 $PT$ 对称的共线反铁磁体变成自旋劈裂随时间振荡的交错磁体——交错磁 × 超快驱动。

要点：在共线反铁磁体中，当反演交换两个磁子晶格时，相反自旋可以具有相同的能带能量；太赫兹脉冲可以通过位移离子解除这一简并。作者导出一条对称性规则，指出哪些场方向和晶格振动会产生在动量空间中变号的劈裂，即交错磁的标志性能带特征。频率依赖的响应包含直接的电子贡献和来自红外活性振动的共振贡献。在屈曲方格层的紧束缚模型中，峰值场 0.7 MV/cm 的 5 THz 脉冲产生 74 meV 的价带劈裂，每 100 fs 反转一次；模拟的自旋分辨光电子能谱跟随这一反转。在蜂窝层中，转动面内偏振会使劈裂图案反向转动一半角度。对空穴掺杂的方格层，单束斜入射脉冲可同时位移离子并驱动载流子，其关联运动产生整流自旋流，其中声子贡献在共振两侧变号。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 4. Vortex fractionalization in altermagnetic superconductors
M. Franz · [arXiv:2612.23445](https://arxiv.org/abs/2612.23445) · cond-mat.supr-con · new

**为何相关：** 指出交错磁电子结构为涡旋分数化提供内禀机制，使半量子涡旋在自旋三重态交错磁超导体中热力学稳定——交错磁 × 超导拓扑缺陷。

要点：半量子涡旋是多分量超导体的分数化拓扑缺陷，但在体材料中通常不如常规涡旋能量上有利。作者表明，交错磁电子结构为涡旋分数化提供了内禀机制，使半量子涡旋在自旋三重态交错磁超导体磁相图的相当一部分区域内热力学稳定。在非相对论极限下，$d$ 波交错磁支持两个不能锁相的等自旋三重态凝聚；两个凝聚正交的各向异性使共同的涡旋晶格受到几何阻挫，自旋涨落则产生分量间的 Andreev–Bashkin 拖曳。带有微观导出系数的 Ginzburg–Landau 理论表明，这些效应在强 II 类体材料的 $H_{c2}$ 附近以及薄膜中毫特斯拉量级的磁场下稳定分裂的半量子涡旋晶格，包括非公度晶格和条纹晶体。拖曳的符号由费米面拓扑决定：闭合费米面有利于分离的半量子涡旋，开放费米面则把它们束缚成复合涡旋。同一 Lifshitz 转变使每个凝聚的陈数从 $\pm1$ 变为 0，因此拖曳有利于分离半量子涡旋的区域，也是孤立半量子涡旋束缚 Majorana 零模的区域。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 5. Wide-field two-colour magneto-optical microscopy of altermagnetic domains in α-MnTe
Oliver J. Amin · Michal Hubert · Elisa M. Dawa 等 · [arXiv:2612.23394](https://arxiv.org/abs/2612.23394) · cond-mat.mtrl-sci · new

**为何相关：** 用宽场双色磁光显微成像薄膜 $\alpha$-MnTe 的交错磁畴，区分时间反演畴和 Néel 矢量取向——交错磁（实验）。

要点：交错磁兼具补偿磁序和电子结构的时间反演对称破缺，但现有磁光显微技术逐点扫描较慢，限制了对扩展磁结构的单次成像。作者展示一种对称性分辨的宽场光学显微技术，用于成像薄膜 $\alpha$-MnTe 中的取向畴和时间反演畴。把照明调到极性磁光光谱符号相反的极值处，可在宽视场内获得微观交错磁态的差分对比快照。在限制 Néel 矢量轴向的光刻光栅中，可制备宏观均匀区域（$>100 \times 80\ \mu\mathrm{m}^2$），并通过在 $\pm 80$ mT 面外磁场中的热循环实现可逆翻转。分离对磁态时间反演为奇和为偶的贡献，分别得到 Kerr 和 Voigt 分量，从而分辨交错磁序的符号以及 Néel 矢量相对光偏振的取向。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 6. Current Induced Magnetic Octupole in Centrosymmetric Altermagnets
Wei Du · Xukun Feng · Jin Cao 等 · [arXiv:2612.24417](https://arxiv.org/abs/2612.24417) · cond-mat.mtrl-sci · new

**为何相关：** 建立 Bloch 电子场修正自旋八极矩的公式，并提出中心对称交错磁中非线性电流诱导磁八极的理论——交错磁 × 自旋电子学。

要点：自旋磁八极在交错磁研究中受到关注，但如何电学操控它仍是挑战；由于八极的非局域性，如何表述电流诱导的八极也是 Bloch 电子理论中的基本问题。作者建立了 Bloch 电子场修正自旋八极矩的基本公式，并揭示其能带几何起源。在此基础上，他们提出中心对称交错磁中非线性电流诱导八极的理论，重点讨论来自反常自旋磁八极极化率动量空间偶极的时间反演偶响应，以及来自磁八极矩动量空间四极的时间反演奇效应。对称性分析表明，该效应在交错磁的所有磁对称类中都被允许。结合第一性原理计算，作者预言 $d$ 波交错磁 V$_2$Te$_2$O 和 $g$ 波交错磁 CrSb 中有显著的八极生成。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 7. Universality and decay at an interacting exceptional point
Balázs Dóra · Cătălin Paşcu Moca · [arXiv:2612.24014](https://arxiv.org/abs/2612.24014) · cond-mat.str-el · new

**为何相关：** 研究带纯虚（非厄米）背散射的一维费米子，发现无相互作用时例外点给出指数 $3/2$ 的幂律关联，相互作用则把关联变成指数衰减——非厄米例外点 × 多体。

要点：作者研究具有纯虚（非厄米）背散射的一维费米子。在动量空间中，二阶例外点把能量为实的 $\mathcal{PT}$ 对称区域与能量为虚的 $\mathcal{PT}$ 破缺窗口分开，自由色散类似快子。无相互作用时，例外点在格林函数中产生指数为 $3/2$ 的普适幂律关联，类似于 Luttinger 液体。相互作用把例外点转入复动量平面，使幂律变成指数衰减，并限制超光速的群速度。玻色化把该模型认定为虚 sine-Gordon 理论，其半经典强相互作用极限证实了指数衰减；非厄米离子型 $t$–$V$ 链上的矩阵乘积态计算也支持这些结果。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 8. Entanglement and quantum synchronization in chiral antiferromagnets
M. Wanic · W. Rudziński · C. Jasiukiewicz 等 · [arXiv:2612.24734](https://arxiv.org/abs/2612.24734) · cond-mat.mes-hall · new

**为何相关：** 用高斯开放系统方法研究手性反铁磁双层与腔模耦合时有限波矢磁振子的纠缠和量子同步，发现 DMI 使关联具有方向选择性——纠缠 × 腔磁振子学。

要点：作者为与量子化共振腔模线性耦合的手性反铁磁双层，建立了磁振子–磁振子和磁振子–光子关联的高斯开放系统描述。与均匀模腔磁振子学不同，他们保留了有限波矢磁振子；由于反演对称破缺和 Dzyaloshinskii–Moriya 相互作用（DMI），这些磁振子的传播是非互易的。解析计算采用范德华反铁磁体参数，合成反铁磁体的微磁模拟则展示了相应的非互易色散。通过求解完整的多模 Langevin 问题并约化协方差矩阵，作者表明 DMI 使关联具有方向选择性，并强烈改变其波矢依赖。对范德华参数组，有限波矢磁振子对保持稳态纠缠的临界温度高于严格的均匀模；均匀模纠缠在有限的低温区间内存活，但更快被热噪声抑制。同步诊断量在对数负性为零的区域仍可观，说明两者依赖协方差矩阵的不同组合，并不意味着残余纠缠。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 9. Bias-Field-Enhanced Rotation Sensing with Solid-State Spins
Yicheng Xiao · Siyu Li · Yifan Shi 等 · [arXiv:2612.24723](https://arxiv.org/abs/2612.24723) · quant-ph · new

**为何相关：** 提出利用固定在金刚石上的偏置场，让 NV 中心中的电子-核自旋本征态对微小机械倾斜极为敏感，从而增强转动传感——量子传感。

要点：固态自旋陀螺仪体积小、在常温条件下长期稳定，但灵敏度受转动诱导相位积累有限的制约。在金刚石氮-空位（NV）中心中，核自旋极化的绝热重取向提供了另一种转动传感方式，但 NV 哈密顿量的磁场响应仍受电子旋磁比限制。作者表明，固定在金刚石上的偏置场仍可产生间距很近的电子-核本征态，其核极化对微小机械倾斜极为敏感。对 500 G 实验室场和 0.5 G 残余场，在相同读出效率下，他们预言灵敏度比超精细增强传感高约 500 倍，比核自旋 Ramsey 传感高 $10^4$ 倍。他们还导出核极化寿命的标度律，该寿命可比电子自旋弛豫时间长两个数量级。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 10. Temporal topology and Dyson anomaly in disordered chiral time-varying media
Thomas F. Allard · Paloma A. Huidobro · [arXiv:2612.24590](https://arxiv.org/abs/2612.24590) · physics.optics（交叉到 cond-mat） · cross

**为何相关：** 研究具有手征对称无序的时变介质，找到 Dyson 零能反常局域化的时间对应，并用双层无序调制实现时间拓扑 Anderson 绝缘体相——时间拓扑。

要点：性质在短于其中传播波周期的时间尺度上被调制的时变介质，会出现静态介质中没有的现象，如时间反射、动量隙以及无序诱导的波放大或时间拓扑局域化，但其中无序与拓扑的相互作用尚未被探索。作者研究具有手征对称无序的时变介质中的波散射，这是无序手征链的时间对应。他们找到 Dyson 零能反常局域化的时间对应，表现为原本被放大的谱中一个可调的透射凹陷。通过双层无序调制，系统进入时间拓扑 Anderson 绝缘体相，从而可以设计无序诱导、受拓扑保护的时间界面态。这些特征的签名在解除手征对称约束后仍然存在。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 11. Trained classically, deployed on 100-qubit processors: quantum generative models for spin-ensemble thermometry
Oleksandr Kyriienko · [arXiv:2612.23165](https://arxiv.org/abs/2612.23165) · quant-ph · new

**为何相关：** 提出可在总变差距离下高效训练的量子生成模型，学习相互作用自旋系综的概率分布，并在最多 102 个超导量子比特上部署以生成样本——量子机器学习 × 自旋系综测温。

要点：作者提出一种量子生成模型，可在总变差距离下高效地学习相互作用自旋系综的概率分布。考虑的是由对应瞬时量子多项式时间（IQP）线路的动力学序列修饰的有效哈密顿量的热态；所有自旋占据数都通过闭式关系高精度地学到，并对完整分布有保证。在最多 102 个超导量子比特上运行线路，约十秒云端运行时间生成 $10^6$ 个样本，恢复全部 102 个占据数的均方根误差在 0.004 以内；从 100 个相互作用量子比特的动力学中还学到 153 个耦合，中位误差为 5%。作者提出，用少量真实分子或自旋系综的测量学习到的模型可以生成更大的合成数据集，并预测未测量的关联和稀有集体事件，应用包括核自旋测温和缺陷表征。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 12. Online Automatic Preconditioning for Physics-Informed Training of Neural Operators
Chang He · Shancong Mou · [arXiv:2612.23320](https://arxiv.org/abs/2612.23320) · math.OC（交叉到 cs.LG） · cross

**为何相关：** 提出与神经算子联合学习的在线自动预条件方法，缓解无标签物理信息训练中残差损失病态条件的问题——物理信息机器学习。

要点：神经算子学习参数化偏微分方程的解映射，训练依赖求解器数据作监督；纯物理信息（无标签）训练则最小化离散化 PDE 的残差，其主要瓶颈之一是该损失的病态条件，此时小残差并不对应小误差。手工设计的预条件器只能针对特定 PDE，且固定预条件器无法跟随随状态变化的条件数。作者提出在线自动预条件方法，让两级预条件器与神经算子联合学习；它不依赖已训练网络对新 PDE 实例的泛化，因此与 PDE 无关，并能适应状态依赖的条件数，而训练循环中不需要迭代求解器。作者在 Helmholtz、非线性扩散、Burgers、Allen–Cahn 和稳态 Navier–Stokes 五个方程上验证：有手工预条件器时，学习到的预条件器表现相当；没有廉价预条件器时，它使无标签训练达到监督训练的精度，在某些 PDE 上甚至超过监督训练。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---
