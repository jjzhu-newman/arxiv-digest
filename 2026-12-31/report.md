# 12/31 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Thursday, 31 December 2026** 的常规公告，对应美东周三 12/30 20:00（美西周三 17:00）公开的新稿与交叉列表，未收替换稿。相关分类去重后，新稿加交叉共 608 篇。已对照此前已荐条目去重，没有重复入选。

今天非厄米一侧有两篇比较清楚：有损耗自由费米子里，虚狄拉克点合并湮灭时，稳态纠缠的对数系数会突然掉到零；耗散 Jaynes–Cummings 模型里，量子跳跃本身可以在相邻激发数扇区之间造出刘维尔例外点。交错磁有四篇：超自旋守恒给出不依赖守恒自旋分量的量子超自旋霍尔绝缘体；金属近室温候选材料 MnPtAl 出现由奈尔序主导的大反常霍尔效应；矿物古巴矿 CuFe$_2$S$_3$ 被提出为室温有序的 d 波交错磁候选；低对称反铁磁里，场型和阻尼型自旋力矩如何决定电流极性控制的奈尔矢量翻转，并以交错磁 CrSb 薄膜作核对。开放系统一篇用表示论把强对称 Lindblad 动力学约化到重数空间，给出稳态流形和谱。纠缠一篇用星形网络中心的单个非相干泵，自主制备并稳定长程多体纠缠。Floquet 一篇讨论 Haldane 型材料在离共振圆偏振光下，零朗道能级谱不对称如何进入磁场反对称的熵和热容。神经网络量子态一篇用参数化量子退火改善横场伊辛模型基态的优化。物理信息神经网络一篇用辅助网络学习双曲守恒律残差的逐方程权重，减轻激波附近被抹平的问题。量子传感一篇在超导量子比特阵列上用全局回波逆转量子 scrambling，重建二维磁场。拓扑物态与 AI 交叉的一篇把大语言模型代理和规则校验、数值计算结合起来，探索拓扑序的范畴构造和晶格实现。按兴趣锚点筛了 **13 篇**。本地 Zotero 电脑这轮不在线，对照了盒子上的库副本：**短名单无同编号，也无同题**。库中交错磁、非厄米例外点、Floquet 和神经网络量子态方向条目很多，例如 *Topological altermagnetic josephson junctions*、*Quantum exceptional points of non-hermitian hamiltonians and liouvillians: The effects of quantum jumps*、*Neural-network quantum states for many-body physics*，与今天的主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Entanglement crossover at the merging of imaginary Dirac points** —— 把虚狄拉克点的合并湮灭，直接连到有损耗自由费米子稳态纠缠中对数系数突然降到零。
2. **Quantum hyperspin Hall insulator** —— 用超自旋代替会被自旋轨道耦合破坏的守恒自旋分量，给出交错磁里的量子超自旋霍尔相。
3. **Néel-Order-Driven Large Anomalous Hall Effect in a Metallic Near-Room-Temperature Altermagnet** —— 在近室温金属交错磁候选 MnPtAl 中看到由奈尔序主导、零场霍尔电导约 −44 S/cm 的自发反常霍尔效应。

---

### 一、非厄米、开放系统与交错磁

**1. Entanglement crossover at the merging of imaginary Dirac points**
- 作者：Francisco Salvado-Dias, Federico Roccati
- 链接：[arXiv:2612.47236](https://arxiv.org/abs/2612.47236)（`quant-ph`，交叉 `cond-mat.mes-hall`）
- 为何贴合：非厄米损耗与纠缠交叉，虚狄拉克点决定稳态纠缠的对数增长。
- 内容要点：有损耗的自由费米子在后选择没有量子跳跃时，可以到达纠缠随子系统尺寸对数增长的稳态。这个对数来自虚狄拉克点，即两条能带只有衰减率相交的地方。在锯齿链上，两个这样的点合并并湮灭时，对数的系数突然降到零。有限子系统的熵是其尺寸乘以两点动量间距的交叉函数，由被交换布洛赫态的重叠决定。作者从正弦核推出这一函数，并用数值计算核对。

**2. Jump-induced quantum exceptional points in the dissipative Jaynes-Cummings model**
- 作者：Aritra Ghosh, Adam Miranowicz
- 链接：[arXiv:2612.48929](https://arxiv.org/abs/2612.48929)（`quant-ph`，交叉 `cond-mat.mes-hall`）
- 为何贴合：开放系统里的量子例外点，区分无跳跃非厄米哈密顿量和完整刘维尔演化。
- 内容要点：作者同时考察耗散 Jaynes–Cummings 模型中，条件无跳跃演化的有效非厄米哈密顿量，以及无条件演化的刘维尔量。他们指出一类只由量子跳跃产生的跨扇区刘维尔例外点。在马尔可夫 Lindblad 描述下，这些点出现在量子跳跃把相邻激发数扇区中简并的衰减模耦合起来的时候。共振时，从无跳跃哈密顿量例外点继承来的刘维尔例外点，标志同一激发扇区内从过阻尼到振荡交换的转变；纯粹由跳跃引起的跨扇区例外点则落在过阻尼区，并不伴随振荡出现。后者在参与扇区的无跳跃动力学里没有对应，也不需要后选择，因此是量子跳跃的直接信号。

**3. Quantum hyperspin Hall insulator**
- 作者：Yang Liu, Cong Yang, Shihao Zhang
- 链接：[arXiv:2612.47876](https://arxiv.org/abs/2612.47876)（`cond-mat.mes-hall`）
- 为何贴合：交错磁拓扑，用超自旋避开自旋轨道耦合对守恒自旋的破坏。
- 内容要点：交错磁是净磁化消失、但能带仍有自旋劈裂的补偿磁体。已提出的拓扑相依赖一个守恒自旋分量，而自旋轨道耦合会破坏它。在超自旋交错磁中，守恒量改成两个磁性子系统自旋算符的直和，即超自旋；它像自旋一样标记能带，而物理自旋可以进动，并不量子化。四带哈密顿量对任意跃迁都分成两个由超自旋投影标记的二能级块。每个块的贝里曲率可由一个单位矢量闭式给出，平方为 −1 的反幺正操作迫使两块携带相反的陈数，并保护一个 $\mathbb{Z}_2$ 不变量。电荷霍尔电导是两个陈数之和，恒为零；两者之差即超自旋陈数，使磁矩流量子化，并在保持该对称性的边界上给出电导为 $2e^2/h$ 的螺旋边缘态。最小方格模型的相边界可以闭式得到。机制只要求具有守恒超自旋的共面非共线磁体，因此可落到较广的一类补偿磁体上。

**4. Néel-Order-Driven Large Anomalous Hall Effect in a Metallic Near-Room-Temperature Altermagnet**
- 作者：Banik Rai, Nayana Devaraj, Sandip Kumar Kuila, Sourav Kanthal, Matthias Gutmann, Khokan Bhattacharya, Jhuma Sannigrahi, Mayukh Majumder, Partha Pratim Jana, Chandra Shekhar, Claudia Felser, Awadhesh Narayan, Nitesh Kumar
- 链接：[arXiv:2612.48028](https://arxiv.org/abs/2612.48028)（`cond-mat.mtrl-sci`）
- 为何贴合：金属近室温交错磁的反常霍尔效应，属于交错磁自旋电子学实验。
- 内容要点：交错磁可以在没有铁磁体那种大杂散场的情况下产生自发霍尔响应，但块体金属交错磁里可观的反常霍尔效应此前仍缺少实验实现。作者在近室温有序的金属交错磁候选材料 MnPtAl 中看到大的自发反常霍尔效应。结合磁输运、磁化、单晶中子衍射和第一性原理计算，他们确定磁结构为 Cm'c'm，允许面外反常霍尔响应。霍尔信号有回滞翻转，并且在净磁化消失时仍然存在，说明贡献超出通常由磁化驱动的霍尔输运。2 K 时零场霍尔电导达到 −44 S/cm，比半导体交错磁 α-MnTe 和 FeS 的报道值大两到三个数量级。分解表明，自发霍尔信号主要由与奈尔序相关的贡献主导，并被方向相反的磁化相关贡献部分抵消。低温下反常霍尔电导几乎不随纵向电导变化，指向以本征机制为主，与第一性原理给出的、随奈尔序反号的贝里曲率霍尔电导量级相符。

**5. Cubanite CuFe$_2$S$_3$: An earth-abundant altermagnet candidate with magnetic order at room temperature**
- 作者：Tomas Rojas, Ruhi Thorat
- 链接：[arXiv:2612.47669](https://arxiv.org/abs/2612.47669)（`cond-mat.mtrl-sci`，交叉 `cond-mat.str-el`）
- 为何贴合：室温有序的 d 波交错磁候选材料，讨论对称性决定的自旋劈裂。
- 内容要点：交错磁在没有自旋轨道耦合时净磁化为零，但电子能带仍按自旋劈裂。作者用对称性分析和密度泛函计算说明，由丰产元素组成、室温反铁磁有序的矿物古巴矿 CuFe$_2$S$_3$，是带隙的 d 波交错磁候选。Fe 原子形成自旋平行的对；自旋向上和向下的对由镜面和滑移面联系，而不是由反演或平移联系。因此劈裂对 $k_a$ 和 $k_b$ 是奇的，并在 $k_a=0$、$k_b=0$ 以及垂直于 $a$、$b$ 的布里渊区面上消失。一条已发表的能带路径完全落在这些面上，这解释了为何其中的能带曾被描述为自旋简并。在实测结构、PBE+$U$ 下，沿作者所选路径的劈裂在距带边 1 eV 以内达到 190 meV；这一最大值随 Hubbard $U$ 在 128 到 249 meV 之间变化，同一 k 点上 HSE06 给出 165 meV。实测结构中，LDA+$U$ 计算的自旋轨道耦合使最大劈裂变化不到 10 meV，并在经过 $\Gamma$ 的节点面上解除简并，但沿奈尔矢量的自旋分量仍然为零。自旋倾向 $a$ 轴，沿 $b$ 出现弱净磁矩，与中子衍射一致，只是计算值偏大。

**6. Competing spin torques and current-polarity-controlled deterministic switching of antiferromagnets**
- 作者：Yizhuo Song, Jiahao Shentu, Chen Wang, Qing Zhang, Jia Zhang
- 链接：[arXiv:2612.48491](https://arxiv.org/abs/2612.48491)（`cond-mat.mtrl-sci`）
- 为何贴合：反铁磁和交错磁自旋电子学中的电流诱导奈尔矢量翻转。
- 内容要点：净磁矩为零、自旋动力学很快的反铁磁适合自旋电子学。低对称反铁磁还可能有自力矩和有限的 Dzyaloshinskii–Moriya 相互作用，便于电写入反铁磁序，但电流诱导奈尔矢量翻转的图像仍不清楚。作者对两子晶格反铁磁建立理论，区分依赖电流极性的场型翻转和阻尼型翻转。场型翻转中，交错场与奈尔矢量线性耦合以越过各向异性势垒，而 DMI 把均匀场变成有效交错场。阻尼型翻转中，反阻尼型机制与 Gilbert 阻尼竞争，并有 DMI 介导的反阻尼型机制作为补充。他们给出统一的选择判据和闭式翻转阈值，并用交错磁 CrSb 薄膜的第一性原理计算和随机自旋动力学模拟核对。与理论一致，CrSb(11-20) 可通过直接的和 DMI 介导的场型机制出现电流极性依赖的翻转；阻尼型力矩足够强时，也可通过直接的反阻尼型机制翻转。选择判据是必要而非充分的。当场型和阻尼型力矩倾向相反的状态时，除非磁参数或电流方向使其中一种力矩占优，终态可能变成随机的。

**7. Open quantum systems with strong symmetries: Multiplicity-space reduction of steady states and spectra**
- 作者：Fei Liu, Jiahao Zhou, Jiayin Gu
- 链接：[arXiv:2612.47812](https://arxiv.org/abs/2612.47812)（`cond-mat.stat-mech`，交叉 `quant-ph`）
- 为何贴合：具有强对称性的开放量子系统，讨论稳态简并和刘维尔谱。
- 内容要点：作者用群表示论，对具有强对称性的开放量子系统给出 Lindblad 动力学的精确重数空间约化，并包括非阿贝尔对称群。算符空间被分解成块，完整刘维尔量约化为作用在各对不可约表示所对应重数空间算符块上的较小刘维尔量。这一约化给出完整的稳态流形和密度矩阵，以及稳态简并度公式，并说明先前由群论得到的稳态简并下界何时不被饱和：额外简并或者来自维数大于一的对角约化刘维尔量的核，从而产生额外稳态和扇区内相干；或者来自扇区间零模，从而产生持续的扇区间相干。同一块结构还可以由约化刘维尔量拼出刘维尔谱，而不必直接对角化完整刘维尔量。文中用一个具有强 $\mathbb{Z}_2$ 对称性、可精确求解的两量子比特模型，以及具有非阿贝尔置换对称性的全连接开放量子自旋模型作说明。

---

### 二、纠缠、Floquet 与神经网络量子态

**8. Stable long-range multipartite entanglement from a single local pump**
- 作者：Revathy B. S, Nigel R. Cooper, Shovan Dutta
- 链接：[arXiv:2612.48238](https://arxiv.org/abs/2612.48238)（`quant-ph`，交叉 `cond-mat.quant-gas`）
- 为何贴合：用局域耗散泵自主制备并稳定长程多体纠缠。
- 内容要点：作者说明，对称星形量子比特网络只需在中心加一个非相干泵，就能自主制备并稳定一大类长程多体纠缠态。其中包括 Bell 对组成的彩虹态、W 态，以及键维可调、具有非局域弦序和对称保护拓扑的矩阵乘积态，例如 AKLT 态。构造对星的腿数和每条腿上的格点数都成立。核心机制用自由费米子动力学，把量子信息非局域地编码进无退相干子空间，并且对某些费米子相互作用仍然成立。星形几何允许借助中心的一个或少数辅助量子比特，在局域上模拟这种费米子物理。改变辅助比特的初态和腿数，可以控制稳态。作者还讨论通过调制两体相互作用来实现辅助比特介导耦合的方案，使稳态能在实验可及的时间尺度上制备出来。

**9. Floquet-Controlled Topological Magnetothermodynamics in Haldane Model Materials: Role of Zeroth Landau Levels and Spectral Asymmetry**
- 作者：Muzamil Shah
- 链接：[arXiv:2612.48409](https://arxiv.org/abs/2612.48409)（`cond-mat.mes-hall`）
- 为何贴合：Floquet 驱动下的 Haldane 拓扑材料，讨论光重整化的拓扑磁热力学。
- 内容要点：作者研究垂直磁场和离共振圆偏振光共同作用下，Haldane 型材料的电子磁热力学。在有效平衡表述中，固定化学势时磁场反对称的熵和热容，完全来自零朗道能级的谱不对称。零场狄拉克色散和更高朗道谱相同的平庸绝缘体与陈绝缘体，在能隙中心、固定化学势时热响应相同；有限掺杂才会在陈相中露出反对称的熵轮廓。在能级可分辨的极限下，其极值幅度接近每个磁通量子 $k_B\ln 2$。作者导出与光重整化 Haldane 质量成正比的熵一阶矩求和规则，并在低温绝缘极限回到陈数密度响应。固定过剩密度时，磁场反向会使化学势重新调整，从而在电中性处恢复熵的相等。在硅烯中，交错势、本征自旋轨道耦合和 Floquet 质量共同作用，使各母体拓扑相出现不同的自旋–谷热贡献。对 MoS$_2$ 和 WS$_2$，只含价带的自旋轨道模型在能级可分辨极限下给出导带与上价带熵峰的二倍比，且没有陈相变。独立的零场晶格 Floquet 计算支持光学陈数切换。这些结果把磁场反对称热力学确立为狄拉克谱不对称的诊断，而不是量子化拓扑响应本身，适用范围是弱场、且离共振驱动可视为有效热化的情形。

**10. Parameterized quantum annealing strategy for many-body neural network quantum states**
- 作者：Cunyuan Jiang, Peng Xu, Shilei Su
- 链接：[arXiv:2612.48004](https://arxiv.org/abs/2612.48004)（`cond-mat.dis-nn`）
- 为何贴合：神经网络量子态的优化，用参数化量子退火降低基态能量误差。
- 内容要点：神经网络表示对希尔伯特空间随系统尺寸指数增长的多体量子态有很强的表达能力，但网络参数如何有效优化仍是应用中的问题。作者表明，一维横场伊辛模型在弱场区的基态神经网络表示，可以从随机初始化出发，用参数化量子退火策略来优化：在相继的优化轮次之间降低量子涨落项的强度。对 $N=100$ 个自旋的模型，在 $h=0.1$ 时，这一策略把相对能量误差降低了约三个数量级，对照是同一网络结构下的直接优化。结果说明，参数化量子退火可以作为改进神经网络量子态优化的一种办法。

---

### 三、物理信息学习、量子传感与拓扑物态

**11. BLEND-PINN: Bi-network Learning of Equation-wise Residual Weights for Hyperbolic Conservation and Balance Laws**
- 作者：Anju Bedwal, Naga Raju Gande, Alexander Heinlein
- 链接：[arXiv:2612.47922](https://arxiv.org/abs/2612.47922)（`physics.flu-dyn`，交叉 `cs.LG`、`math-ph`）
- 为何贴合：物理信息神经网络，针对双曲守恒律在间断处的残差加权。
- 内容要点：物理信息神经网络用光滑函数表示解，并逐点惩罚强形式残差，而双曲守恒律和平衡律的解可以不连续，只在弱意义下满足方程。在激波和接触间断附近均匀地逐点强制方程，可能把预测解抹得过平。作者提出 BLEND-PINN：一个解网络近似物理状态，一个辅助网络学习有界的、逐方程的残差权重。辅助网络只接收由预测解得到的、已分离且归一化的描述量，即空间梯度、局域状态变化和流动压缩；既不用预先给定的权重函数，也不把残差本身作为输入。正的权重下限和归一化损失使每个方程在整个区域保持有效，同时在描述量较大处放松强制。方法在一维和二维浅水、Burgers 和 Euler 问题上检验，包含激波、接触间断、稀疏波、源项和高频振荡，其中包括 Woodward–Colella 相互作用爆炸波。在溃坝和 Shu–Osher 问题上的消融，比较了学习权重与单位权重，并考察各描述量的贡献。

**12. Imaging two-dimensional magnetic fields by reversing quantum scrambling**
- 作者：Changhao Li, Eliott Rosenberg, Ryan Byrne, Adrian Tan, William J. Zeng, Pedram Roushan
- 链接：[arXiv:2612.48410](https://arxiv.org/abs/2612.48410)（`quant-ph`，交叉 `cond-mat.stat-mech`）
- 为何贴合：量子传感，用时间反演从多体 scrambling 中取回空间磁场信息。
- 内容要点：量子传感里，逆转幺正动力学可以取回被搅乱的信息并提高灵敏度，但稠密阵列上的空间成像有一对矛盾：演化更长会提高精度，相互作用却把局域信号扩散到不断变大的非局域区域。作者在超导量子比特网格上实现全局回波，并且不抑制相互作用。局域回波把可取回的信息限制在与系统尺寸无关的上界内；全局回波则使均匀场的量子 Fisher 信息随时间平方、随量子比特数线性增长，达到非相互作用极限的约 90%。为说明传感用途，他们在 49 量子比特阵列上重建了若干磁场图案。结果表明，受控的时间反演可以把混沌的多体 scrambling 变成高分辨空间传感的主动方案。

**13. Agentic exploration of topological quantum matter**
- 作者：Qicheng Tang, Liangdong Hu, Naixu Guo, Wei Zhu, Jiaqi Cai
- 链接：[arXiv:2612.49146](https://arxiv.org/abs/2612.49146)（`cond-mat.str-el`，交叉 `math-ph`、`quant-ph`）
- 为何贴合：拓扑量子物态与 AI 代理探索的交叉，用语言模型代理辅助范畴和晶格模型的构造。
- 内容要点：拓扑量子物态中的任意子具有分数统计，与拓扑量子计算有关。任意子的融合和编织在数学上由张量范畴描述，并可以在微观晶格模型中检验。系统构造这类范畴，以及找出实现目标拓扑序的微观相互作用，仍然困难。作者把大语言模型代理与基于规则的校验和数值研究结合起来，引导方法发展和候选构造。在范畴研究中，他们解决一个开放的范畴化问题，并导出相应的拓扑序；其中每个非阿贝尔任意子类型都支持用编织实现普适量子计算的 qutrit 编码。在晶格研究中，他们处理用短程自旋相互作用实现纯手征 Fibonacci 拓扑序的长期问题，并指出一个双层自旋模型中的候选实现，有有限尺寸数值证据支持。文章把代理式探索作为推进拓扑量子物态发现、并处理开放式科学问题的一种框架。
