# 12/30 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Wednesday, 30 December 2026** 的常规公告，对应美东周二 12/29 20:00（美西周二 17:00）公开的新稿与交叉列表，未收替换稿。相关分类去重后，新稿加交叉共 537 篇。已对照此前已荐条目去重，没有重复入选。

今天非厄米一侧最清楚的是晶格缺陷上的趋肤效应：空位、间隙等普通缺陷就能让整条谱在周期边界下聚到缺陷附近，并有声学晶格实验。交错磁有两篇：反铁轴的 $g$ 波、$i$ 波交错磁可由电子-电子碰撞产生反对称的自旋霍尔和自旋能斯特响应；层状 d 波交错磁里，怎样区分磁调制和标量调制。开放系统一篇给出非马尔可夫、时间局域主方程在对称群下的结构约束。纠缠一篇只用两点关联来探测费米子混合态纠缠。Floquet 两篇分别讨论准周期 SSH 环里接触诱导暗态与光子辅助输运，以及里德堡原子阵列上用子系综周期驱动改写相互作用图。物理信息学习一篇用单次 softmax 读出替代堆叠交叉注意力，做物理信息算子学习。量子机器学习一篇说明量子平衡传播不必等到稳态。量子传感两篇分别讨论 hBN 中 $V_B^-$ 的自旋相干受电子自旋库限制，以及低探测效率下临界计量增益的饱和。拓扑一篇用双色光场调控 Bi$_2$Se$_3$ 的表面狄拉克态和体拓扑。按兴趣锚点筛了 **12 篇**。本地 Zotero 电脑这轮不在线，对照了盒子上的库副本：**短名单无同编号，也无同题**。库中交错磁、非厄米趋肤效应、Floquet 和物理信息学习方向条目很多，例如 *Topological altermagnetic josephson junctions*、*Quantum anomaly, non-hermitian skin effects, and entanglement entropy in open systems*，与今天的主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Bound states and non-Hermitian skin effects on ordinary lattice defects** —— 理论和声学实验一起说明，普通晶格缺陷可以同时承载拓扑束缚态和非厄米趋肤积累，并出现没有优先方向的对称趋肤效应。
2. **Antisymmetric spin transport in antiferroaxial altermagnets** —— 指出 $g$ 波、$i$ 波反铁轴交错磁允许基平面内纯反对称的线性自旋响应，并由电子-电子碰撞打开自旋霍尔和自旋能斯特效应。
3. **Fermionic mixed-state entanglement from correlations alone** —— 把已经能算、也能测的两点关联矩阵，变成探测相互作用费米子混合态纠缠的实用指标。

---

### 一、非厄米、开放系统与交错磁

**1. Bound states and non-Hermitian skin effects on ordinary lattice defects**
- 作者：Aiden J. Mains, Jiaxin Zhong, Yun Jing, Bitan Roy
- 链接：[arXiv:2612.47185](https://arxiv.org/abs/2612.47185)（`cond-mat.mes-hall`，交叉 `quant-ph`）
- 为何贴合：直接讨论普通晶格缺陷上的非厄米趋肤效应和束缚态，并有声学晶格实验。
- 内容要点：作者考察空位、Schottky 对、替位、间隙和 Frenkel 对五种常见缺陷，发现整条谱可以在周期边界条件下聚到缺陷附近。除了有方向的非对称趋肤效应，还有谱权重围着缺陷积累、却没有优先空间方向的对称趋肤效应。这些积累在没有拓扑束缚态时仍可出现，说明缺陷束缚态和趋肤积累来源不同。可编程非厄米声学晶格上的实验看到了这五种缺陷对应的谱重排和空间局域。

**2. Antisymmetric spin transport in antiferroaxial altermagnets**
- 作者：Hikaru Watanabe
- 链接：[arXiv:2612.46296](https://arxiv.org/abs/2612.46296)（`cond-mat.mes-hall`）
- 为何贴合：交错磁自旋输运，讨论不依赖自旋轨道耦合的自旋流产生。
- 内容要点：d 波交错磁的自旋分裂效应说明，交错磁可以在没有自旋轨道耦合时产生自旋流。作者指出，$g$ 波和 $i$ 波反铁轴交错磁允许基平面内纯反对称的线性自旋响应。这一响应虽被对称性允许，但对任何自旋守恒、且没有自旋轨道耦合和轨道磁性的静态单体哈密顿量都会消失。电子-电子碰撞可以同时打开自旋霍尔和自旋能斯特效应；二维模型在杂质主导的弹道区分别按 $T^2$ 和 $T^3\log(T_0/T)$ 标度。文中还讨论了可供观测的候选材料。

**3. Distinguishing magnetic and scalar modulations in layered d-wave altermagnets**
- 作者：Meysam Bagheri Tagani, Carmine Autieri, Sahar Izadi Vishkayi
- 链接：[arXiv:2612.46282](https://arxiv.org/abs/2612.46282)（`cond-mat.mtrl-sci`）
- 为何贴合：针对层状 d 波交错磁，讨论如何从电子密度调制判断磁性来源。
- 内容要点：在 RbV$_2$Se$_2$O 中，自旋衬度的重复距离是相邻形貌条纹间距的两倍，作者追问这一比例能否认定条纹来自磁性。对独立自旋分量，等强度的纵向自旋场和标量势会在电子密度里给出相同的二次谐波；在基波矢上，两者则交换自旋振幅和电荷振幅。弱场下，若两个自旋布居都有响应，较大的基波振幅可以指出更强的耦合。四带模型里，折叠能带之间的竞争会把诱导密度谐波的极大值从自旋调制的节点移到极值。局域自旋移动本身也能在隧穿谱中产生二次谐波。

**4. Symmetry constraints on non-Markovian master equations**
- 作者：Alessandra Colla, Andrea Smirne
- 链接：[arXiv:2612.45436](https://arxiv.org/abs/2612.45436)（`quant-ph`）
- 为何贴合：开放量子系统的非马尔可夫主方程，讨论对称性如何约束耗散结构。
- 内容要点：作者刻画在对称群下协变的非马尔可夫、时间局域主方程的结构及其微观来源。主方程按惯例分成哈密顿部分和耗散部分后，两部分分别协变，从而约束重整化哈密顿量，以及 Lindblad 算符及其速率。微观上，约化动力学要精确协变，需要系统-环境哈密顿量具有整体对称性，并且环境初态选得合适。若干例子说明，动力学对称性不同，精确时间局域主方程能简化到什么程度，并讨论这对非平衡热力学量的含义。

---

### 二、纠缠、Floquet 与量子机器学习

**5. Fermionic mixed-state entanglement from correlations alone**
- 作者：Ali G. Moghaddam, Saeed H. Abedinpour, Teemu Ojanen
- 链接：[arXiv:2612.45422](https://arxiv.org/abs/2612.45422)（`quant-ph`，交叉 `cond-mat`）
- 为何贴合：面向多体费米子系统的混合态纠缠，只用两点关联来探测。
- 内容要点：对数负度等可计算纠缠度量需要完整的多体密度矩阵，而两点关联可以用标准多体方法计算，也常在量子模拟器上测量。作者给出只依赖关联矩阵的指标，适用于任意费米子态。这些指标按 Rényi 指标分成三族，非负，当且仅当子系统间关联消失时为零，并且不依赖 Fock 基。在合适的指标范围内，它们对非选择性局域轨道测量单调；其中一族还在一般局域高斯通道下不增。一个不可行结果表明，这类指标不可能对选择性局域轨道测量保持单调，因此已达到该框架内最强的单调性。自由和相互作用费米子链的模拟，包括拓扑和强关联情形，用来检验这些指标对混合态纠缠的刻画。

**6. Contact-induced dark states and photon-assisted transport in a driven quasiperiodic Su-Schrieffer-Heeger ring**
- 作者：Aaitijhya Goswami, Malay Kumar Bandyopadhyay
- 链接：[arXiv:2612.45880](https://arxiv.org/abs/2612.45880)（`cond-mat.mes-hall`，交叉 `quant-ph`）
- 为何贴合：用 Floquet 非平衡格林函数处理周期驱动的准周期 SSH 环输运。
- 内容要点：量子导体若通过同时连接多个格点的共享电极模式耦合，相消干涉可以使某些电子态与库脱耦。作者在带 Aubry-André-Harper 势和三格点接触的准周期 SSH 环中，看周期驱动如何改变这种接触诱导的过滤。共享模式接触形成依赖能量的暗态过滤，压低静态电流；周期驱动通过 Floquet 通道之间的光子辅助跃迁部分恢复输运，在中等调制下把偏压电流提高约 2 到 2.5 倍。增强强烈依赖接触几何、驱动频率、偏压和静电势分布。与非关联无序的比较排除了只用局域化来解释。

**7. Hamiltonian engineering on Rydberg atom arrays with sub-ensemble controls**
- 作者：Alessandro Santini, Harold Erbin, Guillaume Villaret, Vittorio Vitale
- 链接：[arXiv:2612.46451](https://arxiv.org/abs/2612.46451)（`quant-ph`，交叉 `cond-mat`）
- 为何贴合：用周期驱动做哈密顿量工程，属于 Floquet 平均哈密顿量方法。
- 内容要点：里德堡原子阵列的原生耦合由原子位置固定。作者只对少数子系综做周期驱动，每个子系综有自己的分段常数拉比频率，不需要逐格点控制。在平均哈密顿量里，每条键的权重等于两端在一个周期内以相同速率转动的时间比例。对方形晶格上的范德瓦尔斯伊辛相互作用，两窗口方案实现受挫的 $J_1$-$J_2$-$J_3$ 自旋模型，受挫比由窗口时长设定。驱动变号和时间对称的窗口顺序可以去掉领头的 Floquet 修正。考虑调制器有限带宽后的波形，以及位置无序和振幅噪声；$4\times4$ 寄存器在滤波脉冲和现有器件噪声参数下的精确模拟支持这一有效描述。

**8. KerONet: Rethinking Cross-Attention for Physics-Informed Operator Learning**
- 作者：Seth Dale, Carolyn Koh, Dinesh Mehta
- 链接：[arXiv:2612.45743](https://arxiv.org/abs/2612.45743)（`cs.LG`）
- 为何贴合：物理信息算子学习，靠近物理信息神经网络这条线。
- 内容要点：物理信息算子学习近来转向堆叠的多头交叉注意力，计算代价明显高于 PI-DeepONet。作者从 DeepONet 的 branch-trunk 分解出发，把双线性读出换成一次 softmax 加权读出：trunk 给出 query，branch 给出一组 key-value，并通过对 simplex-bilinear 形式的约化说明它具有通用逼近性。KerONet 不用迭代注意力、层归一化或显式可学习投影矩阵。在统一超参数优化下，与 PIT、PINTO 和 PI-DeepONet 比较五个一维和二维典型偏微分方程。在全部五个问题和各个参数预算上，KerONet 的精度达到或超过 PIT 和 PINTO，训练快 $1.8$–$7.4$ 倍，种子间标准差低 $2$–$91$ 倍。相对 PI-DeepONet，在依赖输入的局域特征占主导时平均误差低 $2.0$–$12.3$ 倍，在较光滑的算子上精度相当。

**9. Quantum Equilibrium Propagation without Waiting for a Steady State**
- 作者：Shi-Gen Li, Shengjun Wu, Hua-Lei Yin, Zeng-Bing Chen
- 链接：[arXiv:2612.46490](https://arxiv.org/abs/2612.46490)（`quant-ph`）
- 为何贴合：面向量子神经网络训练的量子平衡传播。
- 内容要点：量子平衡传播用一次输出扰动探测完整的训练梯度。作者说明，最大混合系统与基态辅助比特之间的一次相互作用就够了，不必等到稳态。当辅助比特通过一个与系统哈密顿量反对易的固定厄米幺正耦合时，互易性在任意相互作用时间和任意有限轮数之后都精确成立。这一条件甚至允许单轮就具有通用逼近能力。作者认为这可以减轻训练量子神经网络的实验要求。

---

### 三、量子传感与拓扑

**10. Electron spin-bath limited coherence of the $V_B^-$ center in hexagonal boron nitride**
- 作者：Dániel Tibor Pozsár, Adalbert Tibiássy, András Tárkányi, Roland Weiszmüller, Zoltán Tajkov, Vincent Jacques, László Oroszlány, Viktor Ivády
- 链接：[arXiv:2612.46354](https://arxiv.org/abs/2612.46354)（`cond-mat.mtrl-sci`，交叉 `quant-ph`）
- 为何贴合：hBN 中 $V_B^-$ 是纳米尺度量子传感平台，本文分析限制其自旋相干的微观机制。
- 内容要点：作者用团簇关联展开，考察自旋 $1/2$ 电子自旋库、自旋 1 缺陷库以及其他 $V_B^-$ 中心构成的库。相干时间随缺陷浓度、动力学去耦脉冲数和样品厚度服从普适标度，来自稀薄偶极自旋库的标度不变性。稠密 $V_B^-$ 系综特别有害：微波脉冲作用在其中相当一部分中心上，造成动力学去耦和光学极化都去不掉的瞬时扩散。把宿主减薄到约 10 到 20 nm 以下会明显降低顺磁噪声，但对自旋 $1/2$ 库的抑制强于对瞬时扩散的抑制，因此在承载稠密系综的少层薄片中，瞬时扩散占主导。相干衰减的拉伸指数能看出从三维到二维自旋库的过渡，并区分涨落自旋库和准静态相互作用。作者把结果收成相干时间的简单公式，用来解释已报道数值的分散。

**11. Saturation of Critical Metrological Gain at Low Detection Efficiency**
- 作者：Yingjie Fan, Wenkui Ding, Xiaoguang Wang, Y-M. Du
- 链接：[arXiv:2612.46289](https://arxiv.org/abs/2612.46289)（`quant-ph`）
- 为何贴合：驱动-耗散临界点附近的量子传感，讨论探测效率有限时的 Fisher 信息增益。
- 内容要点：临界点附近，驱动-耗散量子传感器弛豫更慢，对小参数变化的响应可以更强，这一增强可以通过连续监测耗散通道中的量子跳跃来读取。探测效率低时，多数跳跃探测不到。作者研究临界点附近的驱动-耗散玻色模式，由连续测量记录的概率分布得到 Fisher 信息积累如何依赖探测效率 $\eta$。只要 $\eta$ 明显高于阈值 $\eta_{\mathrm c}$，Fisher 信息的长时间平均增长率在起初上升后随 $\eta$ 变化很弱，形成一个平台，即使 $\eta\ll 1$ 也保持在完美探测值的有限比例；低有效温度极限下这一比例趋于 1。阈值按 $\eta_{\mathrm c}\sim\tau_{\mathrm c}^{-2}$ 标度，$\tau_{\mathrm c}$ 是临界慢化时间。低探测效率下的连续监测，单位时间得到的 Fisher 信息还可以多于临界点附近采用理想末态测量的优化方案。

**12. Optical control of surface Dirac states and bulk topology in Bi2Se3**
- 作者：Victor Bernal, Oliver Lira, Camilo Granados, Michael Chini, Alexis Chacón
- 链接：[arXiv:2612.47106](https://arxiv.org/abs/2612.47106)（`cond-mat.mes-hall`）
- 为何贴合：用周期光场调控三维拓扑绝缘体的表面态和体拓扑，靠近驱动拓扑。
- 内容要点：由频率为 $\omega$ 和 $2\omega$、反向旋转的圆偏振分量组成的双色场，可以把 Bi$_2$Se$_3$ 从平衡的 $Z_2$ 相驱动到自旋外尔拓扑绝缘体，再进入平庸绝缘体。作者用微扰光-物质框架结合有效体哈密顿量和表面哈密顿量，得到场诱导的电子耦合重整化。被驱动的表面态获得可调质量能隙，并伴随半量子化的表面霍尔电导。这一响应的大小和符号由双色波形的取向、驱动频率和场强控制。体相变由空间反演和时间反演同时破缺驱动；自旋陈数刻画绝缘体拓扑的演化，能带反转标志平庸相出现。该构造对驱动是微扰的，两个颜色都低于体能隙：在 $\hbar\omega=0.14$ eV 时，表面能隙在 1.35 MV/cm 达到 28 meV，体相变发生在 1.45 MV/cm。
