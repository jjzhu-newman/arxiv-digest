# 12/15 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Tuesday, 15 December 2026** 的公告，覆盖美东周一 14:00 至周二 14:00 的投稿；截至整理时，arXiv 公开的 new 列表页仍停留在周一 12/14 的标注，因此本日按已公开的论文记录归入周二批次。按主分类计，这批新投稿是：cond-mat 203、quant-ph 143、hep-th 67、math-ph 21、cs.LG 289、stat.ML 31（交叉另计：cond-mat 77、quant-ph 77、hep-th 43、math-ph 90、cs.LG 229、stat.ML 32）。已排除此前已荐的 665 篇，未收替换稿。

本日交错磁与 Floquet 的交叉最突出：两篇分别在交错磁镜面陈绝缘体和交错磁 Lieb 晶格上用周期驱动调控陈拓扑或自旋霍尔/反常霍尔相。交错磁另有一篇用核-磁干涉做体探测的实验，以及一篇把交错磁的次序层级对应到电荷序和配对序的理论。神经网络量子态方面，一篇把共振价键态推广为带回流变换的神经网络拟设，在受挫自旋模型上刷新变分能量。非厄米方面有反馈调控例外点、趋肤效应与多体 magic、趋肤效应增强短线超导相位刚性。另有一篇物理信息机器学习用于自旋电子学的综述，以及一篇用针尖腔增强 NV 色心量子传感的实验。按兴趣锚点筛了 **12 篇**，11 篇新投稿、1 篇交叉。本日用户机 Zotero 离线，对照了缓存的 arXiv ID 列表（187）和一份本地库副本的题名：**短名单无同 ID，也无同题**。库中有 *Quasiparticle interference in altermagnets* 和 *Physics-informed machine learning: A survey on problems, methods and applications*，分别与 2612.21177、2612.21899 主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Floquet engineering of Chern topology in altermagnetic mirror Chern insulators** —— 离共振光按镜面扇区重新分配交错磁体的陈拓扑，陈数符号由光的螺旋度决定——Floquet × 交错磁 × 拓扑。
2. **Neural-Network Backflow Resonating Valence Bond States for Frustrated Quantum Spin Systems** —— 带回流变换的共振价键神经网络态，在 Kitaev 模型和 $J_1$–$J_2$ 模型上改进变分结果——神经网络量子态。
3. **Reading out topology from an infinitely hot chain** —— 在量子处理器上从无限高温链读出 SSH 拓扑和反常 Floquet 相——Floquet × 拓扑。

---

### 1. Floquet engineering of Chern topology in altermagnetic mirror Chern insulators
Mohammad Shafiei · Hosein Cheraghchi · Milorad V. Milošević · [arXiv:2612.22071](https://arxiv.org/abs/2612.22071) · cond-mat.mes-hall · new

**为何相关：** 用离共振光在二维交错磁镜面陈绝缘体里按镜面扇区调控陈拓扑，光的偏振、频率和振幅都能控制——Floquet × 交错磁 × 拓扑。

要点：作者以单层 Tc$_2$Cl$_2$O 为代表体系，研究高频离共振驱动下的 Floquet 拓扑。他们找到两种关隙机制：一种是偏振依赖的有效自旋轨道耦合反转，使源于外尔点的谷发生拓扑质量反转；另一种是重整化质量的塌缩，使这些谷合并后再打开能隙。驱动破坏了迫使两个镜面扇区陈数相反的对称性，因此两个扇区的 Floquet 重整化不同，可以各自发生转变，同时仍保持扇区之间解耦。随着驱动振幅增大，系统依次进入总陈数和镜面陈数不同的 Floquet 相，诱导陈数的符号由入射光的螺旋度决定。这些拓扑转变伴随横向霍尔响应的特征性变化。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 2. Enhanced spin-polarized photocurrent and topological phase transitions in a Floquet altermagnetic Lieb lattice
Wentao Qiu · R. Shen · [arXiv:2612.19688](https://arxiv.org/abs/2612.19688) · cond-mat.mes-hall · new

**为何相关：** 在 $d$ 波交错磁 Lieb 晶格上用 Floquet 光诱导量子自旋霍尔和量子反常霍尔相，并让自旋极化光电流在相变边界附近增强——Floquet × 交错磁。

要点：作者研究高频 Floquet 驱动下 $d$ 波四带交错磁 Lieb 晶格的拓扑相变，发现 Floquet 光可以诱导量子自旋霍尔相和量子反常霍尔相。再加一束低频光时，会出现自旋极化的三阶光电流。当 Floquet 驱动振幅接近拓扑相变边界时，这一光电流显著增强。结果给出了一种全光手段，用来控制交错磁体的拓扑相和光电流的自旋极化。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 3. Neural-Network Backflow Resonating Valence Bond States for Frustrated Quantum Spin Systems
Luciano Loris Viteritti · Alessandro Sinibaldi · Riccardo Rende · [arXiv:2612.20042](https://arxiv.org/abs/2612.20042) · cond-mat.str-el · new

**为何相关：** 把共振价键态推广为带学习型回流变换的神经网络量子态，在 Kitaev 蜂窝模型和 $J_1$–$J_2$ 模型上取得更好的变分能量——神经网络量子态。

要点：作者提出一类新的神经网络量子态，通过对配对矩阵做学习到的回流变换，推广作为量子自旋液体标准描述的共振价键（RVB）态。传统神经网络量子态把每个自旋构型直接映射到振幅，而在 Kitaev 蜂窝模型（承载量子自旋液体）和旋转团簇模型（长程条件关联使优化困难）上通常失败；新拟设在这两个模型上都达到精确基态。这种构造还可以把物理上有动机的 RVB 态作为回流配对矩阵的平均场偏置，引导优化走向预期的相。以 $\mathbb{Z}_2$ 狄拉克自旋液体为偏置时，在 $10\times10$ 方格 $J_1$–$J_2$ 海森堡模型 $J_2/J_1=0.5$ 处得到新的最优变分能量。该方法可推广到 Kitaev–海森堡模型等其他强关联自旋体系，加上只排除双占据的投影后，也可用于掺杂莫特绝缘体。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 4. Reading out topology from an infinitely hot chain
Cătălin Paşcu Moca · Bogdan Ostahie · Balázs Dóra · [arXiv:2612.21826](https://arxiv.org/abs/2612.21826) · quant-ph · new

**为何相关：** 证明无限高温 SSH 链上一次局域测量就能读出拓扑，并在 16 比特 IBM 处理器上用 Floquet 线路观测到，包括反常 Floquet 相——Floquet × 拓扑。

要点：无限温度下多体系统不再保留基态的拓扑签名。作者表明，一次局域测量就能把拓扑带回来：在无限热的 Su–Schrieffer–Heeger 链上，某个格点发现的粒子在随后的运动中携带绕数；对自由费米子，其手征位移平均恰好等于绕数的一半，而从链端注入的粒子只在拓扑相中束缚在边缘。加入最近邻相互作用后，张量网络模拟显示体信号在 $V\approx 2J$ 以内仍然相当稳健，只是不再量子化；弱耦合下边缘记忆能保持较长时间。作者把该方案实现为由两比特门组成的 Floquet 线路，从随机比特串初始化，不需要态制备，并在 16 比特 IBM 量子处理器上观测到 SSH 拓扑的体和边缘签名，有无相互作用均如此。增大 Floquet 时间步长后，线路进入同时支持零和 $\pi$ 准能边缘模的反常 Floquet 相；对两种门层顺序分别测手征位移，可以分辨两个准能隙的绕数，从而在实验上区分没有静态对应的相。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 5. Nuclear-Magnetic Interference Identifies Altermagnets and Electronic Band Symmetry
Sijie Xu · Xizhi Fu · Yuan Fang 等 · [arXiv:2612.21177](https://arxiv.org/abs/2612.21177) · cond-mat.mtrl-sci · new

**为何相关：** 提出用核-磁干涉作为普适的体探针来识别交错磁，并确定其自旋劈裂的对称性——交错磁（实验）。

要点：识别交错磁过去依赖具体材料的签名，自旋劈裂的对称性主要靠探测近表面电子态的光电子能谱来分辨。作者提出核-磁干涉（NMI），即核结构因子与磁结构因子之间的相对相位，作为识别交错磁并确定其自旋劈裂对称性的通用体探针。在畴工程的交错磁 $\alpha$-MnTe 单晶（单畴比例 95–97%）上，球面中子极化分析给出完整的复 NMI，结果为纯实数；对平移或反演与时间反演组合对称的常规反铁磁，这一相位是被禁止的。对 125 个布拉格反射做半极化中子衍射，绘制出三维的投影 NMI。由于 NMI 和非相对论自旋劈裂服从相同的子晶格交换对称性，该图的节面包含电子能带所有由对称性强制的自旋简并面；计算在另外四种金属和绝缘交错磁体上确认了这一对应。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 6. Physics-Informed Machine Learning in Spintronics: From Modeling and Inverse Problems to Neuromorphic and Autonomous Systems
Fengjun Zhuo · Zhenyu Dai · Mengchao Jiang · Aurelien Manchon · Hongxin Yang · Zhenxiang Cheng · [arXiv:2612.21899](https://arxiv.org/abs/2612.21899) · cond-mat.mes-hall · new

**为何相关：** 综述物理信息神经网络和科学机器学习如何进入自旋电子学的建模、逆问题和神经形态器件——PINN × 自旋电子学。

要点：这篇专题综述讨论物理信息神经网络（PINN）和科学机器学习（SciML）与自旋电子学研究的结合。文中介绍了可微分微磁学的进展（包括 NeuralMAG），以及 DeepH-pack 等几何深度学习基础模型；这些方法可用于高效发现磁性材料，并从实验成像中估计哈密顿量参数。在器件工程方面，综述讨论了物理约束优化驱动的逆设计，例如磁振子逻辑门和基于斯格明子的存储器件。它还讨论了把自旋电子器件作为神经形态硬件平台，实现物理神经网络和 NeuroPDE 等随机求解器。最后梳理了谱偏差、刚性动力学等挑战，以及自主实验室和量子物理信息学习等方向。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 7. From Altermagnetic Multipoles to Charge and Pairing Order
Ludovica Zullo · Kirill Parshukov · Andreas P. Schnyder · Giorgio Sangiovanni · Lorenzo Del Re · [arXiv:2612.22615](https://arxiv.org/abs/2612.22615) · cond-mat.str-el · new

**为何相关：** 通过 Shiba 变换说明交错磁的次序参量层级可以对应到电荷序和配对序——交错磁 × 强关联。

要点：交错磁具有主 Néel 序和具有不同空间对称性的次级磁序的层级。作者追问这种非常规结构是否也出现在其他自发破缺相中。他们对一个次级磁序具有 $d$ 波对称性的二维 Hubbard 模型做 Shiba 变换，得到的结果取决于 Néel 矢量取向：要么是均匀 $s$ 波配对伴随交错的 $d$ 波分量，要么是带有次级电荷多极的电荷密度波序。对称性分析确立了这些对应关系，并说明狄拉克交叉和自旋轨道诱导的拓扑能隙如何延续到对偶谱中。作者认为，这种与交错磁的对称性联系为寻找具有电荷序和配对序层级的材料提供了新途径。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 8. Feedback control of exceptional points and topological phases
R. D. McKenzie · R. L. Stamps · [arXiv:2612.19278](https://arxiv.org/abs/2612.19278) · cond-mat.mtrl-sci · new

**为何相关：** 用带时延的相干反馈回路，在任意系统参数下都能把光子系统调到例外点，并借此区分拓扑相——非厄米 × 开放系统。

要点：例外点是非厄米系统特有的本征态合并的谱简并，但把系统调到例外点通常需要精确控制参数。作者考虑一个与辅助玻色模耦合的光子谐振腔，证明时间延迟相干反馈回路中的增益和相移可以使任意给定的系统参数都出现例外点。他们还表明，这些例外点分隔系统的不同拓扑相，这些相可以由本征值曲面作几何刻画。这为刻画带时延反馈的玻色系统中的拓扑相提供了一般框架。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 9. Many-body magic and the non-Hermitian skin effect in Hatano-Nelson chains
Dongchang Liu · Hui Li · Murray Batchelor · [arXiv:2612.22390](https://arxiv.org/abs/2612.22390) · cond-mat.stat-mech · new

**为何相关：** 给出多体非稳定子性（magic）的上界，并分析它与 Hatano–Nelson 链非厄米趋肤效应的共存——非厄米趋肤效应 × 多体量子关联。

要点：作者推导了纯态稳定子 Rényi 熵的上界，该上界用格点占据数涨落表示：要有广延的 magic，这些涨落必须分布在有限比例的格点上。在半满 Hatano–Nelson 链中，如果边界堆积使几乎所有格点接近全空或全满，magic 密度就趋于零。对干净的开链，他们把这个上界与对应厄米态的空位形成概率联系起来，并证明在任意固定的非零均匀跳跃不对称下，典型多体本征态的 magic 是次广延的。中等不对称时基态在整个体内仍保留涨落，数值结果支持广延 magic。Néel 初态淬火后，数值上出现由无序驱动的、从次广延到广延 magic 的转变；估计的转变点与由粒子数不平衡推断的一致，且处于单粒子趋肤模仍然存在的区域。强无序下，广延 magic 与面积律纠缠共存。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 10. Phase-rigid superconductivity in short nanowires due to non-Hermitian skin effect
Arnob Kumar Ghosh · Annica M. Black-Schaffer · [arXiv:2612.20882](https://arxiv.org/abs/2612.20882) · cond-mat.mes-hall · new

**为何相关：** 利用临界非厄米趋肤效应，让短纳米线在很弱的近邻诱导配对下也保持超导相位刚性——非厄米趋肤效应 × 超导。

要点：作者考虑一根与常规 $s$ 波超导体近邻耦合的一维非厄米纳米线，诱导配对为 $\Delta$。电子和空穴分别堆积在两端，临界非厄米趋肤效应显著放大了线中的诱导超导性质。超过一个随线长指数小的交叉尺度后，出现保护超导态的大点能隙，以及保证超导相干的强体相位刚性。因此，这根纳米线承载的约瑟夫森电流远大于同样长度和诱导配对的厄米纳米线。非厄米性用一个只随 $1/\Delta$ 对数增长的交叉长度 $N_c$，取代了厄米纳米线中限制相位刚性的相干长度 $\xi\propto 1/\Delta$；在弱配对下，达到相位刚性超导所需的长度因此缩短若干数量级。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 11. Coexisting piezo-Hall and electro-Hall effects in a two-dimensional A-type tetragonal altermagnetic metal
San-Dong Guo · Ping Li · [arXiv:2612.19964](https://arxiv.org/abs/2612.19964) · cond-mat.mtrl-sci · new

**为何相关：** 指出二维 A 型四方交错磁金属中压致霍尔效应和电致霍尔效应可以共存，并给出共同的对称性机制——交错磁 × 反常霍尔。

要点：作者表明，当单轴应变或面外电场解除由对称性强制的 Berry 曲率抵消时，二维 A 型四方交错磁金属中可以同时出现压致霍尔和电致霍尔效应。紧束缚模型在统一框架下描述这两种扰动，它们的领头阶效应都通过同一个层奇宇称势进入。这个势使反平行磁层之间产生能量差，可以在半满时保持精确自旋补偿的同时给出有限的反常霍尔电导。第一性原理计算指出单层 $\mathrm{Cr_2O}$ 是两种效应的材料实现。在固定磁畴内，把压缩轴在 $x$ 与 $y$ 之间切换，或反转电场，都会反转反常霍尔电导的符号。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 12. Tip-enhanced optically detected magnetic resonance (TODMR) overcomes the brightness-contrast trade-off
Taeyoung Moon · Kijeong Park · Hyeongwoo Lee · Hyeonmin Oh · Jeonguk Park · Kyoung-Duck Park · [arXiv:2612.21566](https://arxiv.org/abs/2612.21566) · physics.optics（交叉到 quant-ph） · cross

**为何相关：** 用等离激元针尖腔同时提高金刚石 NV 色心的亮度和 ODMR 对比度，改善磁场灵敏度——量子传感。

要点：增强光激发能让金刚石 NV 色心更亮，但也可能压低灵敏量子传感所依赖的光探测磁共振（ODMR）对比度。作者展示等离激元针尖腔可以通过针尖增强 ODMR（TODMR）克服这一亮度-对比度权衡。他们分别量化了约 65 倍的激发增强和 3.7 倍的辐射衰减率增强，从而区分光泵浦和 Purcell 增强发射在自旋读出中的不同作用。速率方程分析表明，Purcell 加速的光学循环缓解了泵浦引起的对比度抑制，使荧光亮度和 ODMR 对比度可以同时提高。与没有针尖腔的同一批 NV 色心相比，TODMR 的 ODMR 对比度提高 2.2 倍，磁场灵敏度提高约 2 倍。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---
