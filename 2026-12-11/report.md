# 12/11 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。公开的 new 列表页标注 **Friday, 11 December 2026**。按列表分区计，这批新投稿是：cond-mat 95、quant-ph 90、hep-th 47、math-ph 14、cs.LG 116、stat.ML 11（交叉另计：cond-mat 35、quant-ph 31、hep-th 28、math-ph 25、cs.LG 119、stat.ML 19）。已排除此前已荐的 640 篇，未收替换稿。

本日交错磁仍是最密的一条线：块型反铁磁 K$_3$Fe$_2$Se$_4$ 在共线极限下同时给出交错磁和由自旋分辨 Zak 相刻画的拓扑，并出现自旋极化边缘态；静电超晶格把 $d$ 波动量空间自旋劈裂变成介观实空间图案，便于自旋极化扫描隧道谱识别；Janus Cr$_2$XYO 单层则用一条单轴应变同时打开五种压电/压磁响应。非厄米方面，重复 Gutzwiller 投影的 Floquet 线路给出含例外点的非幺正多体动力学，幺正费米线路可以编程实现非厄米趋肤弛豫，超导处理器上还绕三阶例外点做了本征值编织。神经网络量子态有一篇把 Pauli 传播和基态 NQS 拆开，用来算二维量子磁体的实时关联和激发谱。按兴趣锚点筛了 **12 篇**，全部是新投稿。本日用户机 Zotero 离线，对照了缓存的 arXiv ID 列表（187）和一份本地库副本的题名：**短名单无同 ID，也无同题**。2612.16927 与库中 *Topological eigenvalue braiding and quantum state transfer near a third-order exceptional point* 同属三阶例外点编织，但不是同一篇。

**建议先翻这三篇：**
1. **Topological altermagnetism in K$_3$Fe$_2$Se$_4$** —— 块型共线反铁磁里同时出现交错磁和自旋分辨的非平庸拓扑，边缘态是自旋极化的——交错磁 × 拓扑。
2. **Quantum dynamics of repeated Gutzwiller projection** —— 用每个周期后的 Gutzwiller 投影代替能量惩罚来施加单占据约束，非幺正动力学里出现例外点，并挑出 Dicke 态——Floquet × 非厄米 × 多体。
3. **Sampling Pauli-Propagated Operators with Neural Quantum States: Real-Time Correlations and Excitation Spectra of 2D Quantum Magnets** —— 只演化算符、不演化神经网络波函数，从而避开 NQS 实时演化的误差积累——神经网络量子态。

---

### 1. Topological altermagnetism in K$_3$Fe$_2$Se$_4$
Takahiro Misawa · Kota Ido · Takashi Koretsune · [arXiv:2612.16170](https://arxiv.org/abs/2612.16170) · cond-mat.mtrl-sci · new

**为何相关：** 在块型反铁磁的共线极限下，让交错磁与自旋分辨的非平庸带拓扑共存——交错磁 × 拓扑。

要点：交错磁被定义为不依赖自旋轨道耦合的动量依赖自旋劈裂，而拓扑绝缘体通常依赖自旋轨道耦合，两者看起来不易共存。作者用第一性原理表明，块型反铁磁 K$_3$Fe$_2$Se$_4$ 在共线极限下既是交错磁，又具有由量子化自旋分辨 Zak 相刻画的非平庸拓扑。关键是块型反铁磁序诱导出一条自旋极化的 Su–Schrieffer–Heeger 链。链在长 Fe–Fe 键处被切断时，出现自旋极化边缘态。实验上观察到的倾斜几乎不改变自旋劈裂和边缘态。共线块型序因此被提出作为拓扑与交错磁共存的一条路径。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 2. Quantum dynamics of repeated Gutzwiller projection
Rui Wang · Elio J. König · Wen-Han Kao · [arXiv:2612.17337](https://arxiv.org/abs/2612.17337) · cond-mat.str-el · new

**为何相关：** 把强关联里的单占据约束改成每个 Floquet 周期后的投影，得到带例外点的非幺正多体动力学——Floquet × 非厄米 × 纠缠。

要点：强关联电子中的局域占据约束通常由相互作用在能量上施加。作者构造自旋费米子的 Floquet 线路，在每一段砖墙跳跃之后把态投影到单占据子空间。由此得到的非幺正动力学把单态过滤和自旋交换耦合起来，在每个守恒磁化扇区里选出 Dicke 态作为唯一不衰减的态。单磁振子谱的精确解给出随模式而变的例外点，它们分开纯弛豫模式和阻尼振荡模式。全局 SU(2) 对称性把这些精确模式延伸到各个磁化扇区；在两个幺正极限附近，解析论证指出后代多重态中最慢的非定态模式。多体数值进一步用 Dicke 保真度、自旋关联和纠缠熵刻画从扩散弛豫到阻尼振荡的过渡。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 3. Sampling Pauli-Propagated Operators with Neural Quantum States: Real-Time Correlations and Excitation Spectra of 2D Quantum Magnets
Arnab Bachhar · Tushar Kumar Jain · Raghav G. Jha · Alexander F. Kemper · Nicholas J. Mayhall · [arXiv:2612.17286](https://arxiv.org/abs/2612.17286) · quant-ph · new

**为何相关：** 用 Pauli 传播演化自旋算符、用神经网络量子态只表示基态，计算二维量子磁体的实时关联和激发谱——神经网络量子态。

要点：中子散射所测的量子磁体激发谱来自基态自旋的实时关联。二维情形既要准确的关联基态，又要时间演化：量子蒙特卡洛对阻挫磁体有符号问题且只给虚时数据，矩阵乘积态受横向纠缠限制，神经网络量子态能描述阻挫基态，但实时演化会积累误差。作者提出 PP-NQS：为量子线路模拟发展的 Pauli 传播负责演化自旋算符，神经网络量子态表示基态且从不被演化。两者由只需振幅比的蒙特卡洛平均连接。翻转相同自旋的 Pauli 弦共用一个振幅比，网络按弦组而不是按弦求值。对精确算符，该估计量的单样本方差在所有时刻都不超过 1。由于 NQS 严格平移不变，一次传播的算符给出全部动量。在无符号问题的模型上（临界横场伊辛模型做到 900 个自旋），结果跟随已发表的量子蒙特卡洛和神经网络结果，包括方格海森堡晶格布里渊区边界百分之几的凹陷。对 $J_2/J_1=0.5$ 的阻挫 $J_1$–$J_2$ 模型，它跟随 6×6 晶格的精确实时信号，并在精确对角化和量子蒙特卡洛够不到的 10×10 晶格上恢复 M 点已知能隙。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 4. Altermagnetic Superlattice: Imaging Real-Space Spin Signatures
Xing-Yao Guo · Xizhi Fu · Jin-Xin Hu · [arXiv:2612.16822](https://arxiv.org/abs/2612.16822) · cond-mat.mes-hall · new

**为何相关：** 用静电超晶格把交错磁的动量依赖自旋劈裂变成可用自旋极化扫描隧道谱看到的实空间图案——交错磁。

要点：交错磁以动量依赖的自旋劈裂为特征，但在二维材料里识别其实空间签名仍然困难。作者表明，给交错磁加上静电超晶格势，可以把这种劈裂转换成介观的实空间指纹。对 $d$ 波交错磁，自旋极化局域态密度在每个超胞内呈现特征性的 $d$ 波空间图案。这一介观图案提供了一条用自旋极化扫描隧道显微镜识别交错磁序的路径，而不必分辨原子尺度的磁性子晶格。除平衡自旋签名外，空间均匀的光照还能在交错磁超晶格中诱导局域自旋光电流。随光偏振不同，这些自旋光电流形成不同的空间纹理，其中包括纳米尺度的涡旋。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 5. Symmetry-driven Multipiezo Effect with Five Coexisting Responses in Janus Cr2XYO Altermagnets
Kai Cheng · Liuzhen He · Sandong Guo · Yan Su · Xue Jiang · Jijun Zhao · [arXiv:2612.16484](https://arxiv.org/abs/2612.16484) · cond-mat.mtrl-sci · new

**为何相关：** 在保持 Néel 序和非相对论自旋劈裂的 Janus 交错磁单层里，一条单轴应变同时驱动五种响应——交错磁 × 自旋电子学。

要点：第一性原理计算表明，Janus Cr$_2$XYO（X/Y = S, Se, Te）单层在热、动力学和力学上都稳定，并保留 Néel 反铁磁序与非相对论自旋劈裂。同一条单轴应变同时支配压谷、压磁、压电、压磁光和压霍尔五种响应。P4'm'm 磁空间群的 $C_{4z}T$ 对称性使 X、Y 谷简并，单轴应变破坏该对称性，在 Cr$_2$STeO 中产生最高 272 meV 的谷极化。空穴掺杂下，同一应变把净磁化饱和在每原胞 0.02 $\mu_B$（Cr$_2$SeTeO），饱和效率由价带自旋劈裂（767 meV）支配，而不只由谷极化决定。Janus 结构破坏面外镜面和空间反演，给出面外极化。零应变时对角镜面和 $C_{4z}T$ 同时禁止磁光和反常霍尔通道；单轴应变把磁群降到 Pm'm'2 并打开这两个通道，极向克尔旋转为 44.9–63.6 mdeg，反常霍尔电导为 151–302 S cm$^{-1}$。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 6. Generalized quantum geometric rectifier with auxiliary fields
Timsy T. Lin · Zhi-Chun Ouyang · Jin-Xin Hu · K. T. Law · [arXiv:2612.16304](https://arxiv.org/abs/2612.16304) · cond-mat.mes-hall · new

**为何相关：** 把量子几何推广到辅助场参数空间，并用整流信号区分不同的交错磁序——交错磁 × 量子几何。

要点：量子几何刻画电流对电场和光场的响应。作者通过定义广义量子几何，扩展常规的量子几何参数空间，使输运信号能够对应更丰富的物理量。具体地，他们用整流来刻画不同交错磁序的指纹。第一性原理计算表明，适当选择的整流构造也能揭示晶体对称性。文中还讨论了基于广义量子几何的整流，如何在对称性保护的外尔半金属中识别磁对称性，并评估自旋和轨道磁化的贡献。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 7. Braiding eigenvalues around a third-order exceptional point on superconducting quantum computers
Karol Bartkiewicz · Adam Miranowicz · Andrzej Gnatowski · Krzysztof Święcicki · Jarosław Rudy · [arXiv:2612.16927](https://arxiv.org/abs/2612.16927) · quant-ph · new

**为何相关：** 在门模型超导处理器上实现绕三阶例外点的本征值编织——非厄米拓扑。

要点：例外点是非厄米系统中本征值和本征矢同时并合的简并。绕例外点一周会置换本征值，置换方式只由回路的拓扑决定。这类编织此前多在专门器件上测量。门模型处理器既没有原生的非互易耦合，也没有可控损耗，因此很难实现。作者让模式与辅助比特相互作用，并在线路中途重置辅助比特，从而把两者都编程进去。他们实现了三个玻色模式的非互易环，并在两台超导处理器上扫过反馈链的相位、绕三阶例外点一周：五比特 IQM Spark（Odra）和 156 比特 IBM Heron。实验结果与噪声模型的预言一致。编织并不总是存活：线路相对相干时间过长时会消失；步长过短时，重构会放大噪声直至淹没信号。

*Zotero：实时库本日离线；无同 ID、无同题。库中有相近条目 *Topological eigenvalue braiding and quantum state transfer near a third-order exceptional point*，主题同属三阶例外点编织，不是同一篇。*

---

### 8. Programmable non-Hermitian relaxation in unitary circuits
M. Buchhold · [arXiv:2612.15682](https://arxiv.org/abs/2612.15682) · quant-ph · new

**为何相关：** 在没有粒子损失和后选择的幺正费米线路里，编程实现非厄米能带论中的趋肤弛豫——非厄米拓扑。

要点：作者构造费米子幺正线路，使物理关联出现可编程的非厄米弛豫。相干跳跃与随机符号的相位门结合后，在任意填充下得到两点相干的精确闭合扇区。局域幺正门可以实现这些相干的任意实目标传播子，只差一个均匀衰减因子，且不需要粒子损失或后选择。文中给出非厄米 SSH 链、耦合 Hatano–Nelson 梯子，以及具有几何依赖趋肤效应和二阶趋肤效应的二维模型的显式门构造。最近邻链上，随机符号平均使两格点轨道退相干，再与相干跳跃结合，使相干传播变成非互易的。改变轨道混合的符号会反转点隙绕数并切换局域化边缘；内部某个键上的符号改变则把相干模式局域在那里。当轨道中两个格点权重相等时，同一线路可以在非零动量保护一个运动的暗模式。该模式附近的慢散射使流弛豫正比于 $t^{-1/2}$，密度二阶矩以 $t^{3/2}$ 超扩散增长。开放链上，最近邻费米门直接对应局域比特门，因而可以在量子处理器上实现。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 9. Spin-Selective Floquet Topology and Anomalous Transverse Transport in Bicircularly Driven Honeycomb Antiferromagnets
Mudasir Shah · Laiba Saifullah · Muzamil Shah · [arXiv:2612.16147](https://arxiv.org/abs/2612.16147) · cond-mat.mes-hall · new

**为何相关：** 用反向旋转的双色圆偏振光，在补偿蜂窝反铁磁里选择性地翻转两个自旋扇区的 Floquet 拓扑——Floquet × 拓扑。

要点：作者研究补偿蜂窝反铁磁在反向旋转双色圆偏振光照射下的自旋选择 Floquet 拓扑和反常横向响应。二次谐波的相对相位和振幅重塑 Floquet 质量，使两个交错交换的自旋扇区经历不同的能带反转。精确的单周期演化给出 $C=0,1,2$ 的陈数相，其中包括两个 $C=1$ 态，其手性边界通道分别由相反的守恒自旋扇区承载。谷隙转变、全布里渊区条带谱和准能隙绕数计算一致地刻画这些拓扑扇区。作者还计算了光修饰有效能带的反常霍尔、能斯特和热霍尔响应核。它们的自旋和谷依赖表明，光学控制如何重新分配 Berry 曲率，使总陈数相同的构型在有限掺杂下仍可有不同响应。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 10. Proposal of a Topological Space-Time Crystal in the Honeycomb Lattice Fermion System Driven by Surface Acoustic Waves
Naoki Itsui · Masafumi Udagawa · Takashi Oka · [arXiv:2612.16299](https://arxiv.org/abs/2612.16299) · cond-mat.mes-hall · new

**为何相关：** 用表面声波驱动蜂窝晶格费米子，得到可以进入反常 Floquet 相的拓扑时空晶体——Floquet × 拓扑。

要点：多数周期驱动研究采用空间均匀驱动；传播波则分别破坏空间和时间平移，同时保留组合的时空平移，从而实现时空晶体。作者研究蜂窝晶格上的无相互作用费米子，其最近邻跳跃由表面声波的应变场调制，动机来自石墨烯和 Kitaev 量子自旋液体。用时空晶体的广义 Floquet–Bloch 理论，计算体态和边缘准能谱随声波偏振、波矢、振幅和频率的变化。圆偏振表面声波打开狄拉克点能隙，线偏振则保持无能隙。当声波频率与带宽可比时，系统进入反常 Floquet 相：手性边缘模同时穿过零准能隙和 $\pi$ 准能隙，而所有体 Floquet 带的陈数都为零。van Vleck 展开把能隙追溯到有效的 Haldane 型次近邻跳跃。作者还讨论了对石墨烯和 Kitaev 自旋液体的应用，并指出可以在 $\alpha$-RuCl$_3$ 中打开由表面声波诱导的马约拉纳能隙。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。库中有 *Space-time crystal and space-time group*，讨论时空晶体与时空群，不是同一篇。*

---

### 11. A simple route to Heisenberg-limited sensing beyond weak static signals
Anjun Chu · Martin Koppenhöfer · Aashish A. Clerk · [arXiv:2612.16230](https://arxiv.org/abs/2612.16230) · quant-ph · new

**为何相关：** 把耗散自旋压缩从态制备手段变成连续传感资源，覆盖大动态范围和宽带时变信号——量子传感。

要点：自旋压缩是量子增强计量的重要资源，但它对小的静态信号的高灵敏度，通常被认为与大动态范围或真正宽带的时变信号不相容。作者提出连续传感协议，扩展基于腔的耗散自旋压缩。不同于把压缩态制备和信号询问分开的通常做法，信号采集和耗散压缩同时进行。信息通过对出射光的简单零差连续监测提取。对准静态信号，该方案产生一族依赖参数的自旋压缩稳态，从而在扩展的动态范围内实现量子增强估计，灵敏度接近经 $\pi$ 修正的海森堡极限。对弱的时变信号，同一框架为波形估计提供具有海森堡标度的宽带量子增强灵敏度。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 12. Quantum metrology with time-reversed interactions in Rydberg atom arrays
Qian Liang · Chenxi Huang · Mingsheng Tian · Ruiyu Li · Ethan Springhorn · Matthew A. Krebs · Bryce Gadway · [arXiv:2612.16934](https://arxiv.org/abs/2612.16934) · cond-mat.quant-gas · new

**为何相关：** 在里德堡原子阵列中实现多体动力学的时间反演，从而读出编码在自旋关联里的额外信号——量子传感 × 量子关联。

要点：多体动力学可以产生量子纠缠，但由此产生的复杂关联使这一资源难以有效用于量子技术。作者在可编程的偶极相互作用里德堡原子阵列中，通过在两种交换相互作用相反的自旋编码之间相干切换，实现多体动力学的时间反演。作为计量应用，在测量前反转动力学，可以读取编码在自旋关联中的额外信号信息。通过同时刻画信号响应及其涨落，他们展示了增强的计量灵敏度，以及对实验缺陷更低的敏感性。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*
