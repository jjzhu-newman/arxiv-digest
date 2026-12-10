# 12/10 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。公开的 new 列表页标注 **Thursday, 10 December 2026**。按列表分区计，这批新投稿是：cond-mat 88、quant-ph 70、hep-th 25、math-ph 6、cs.LG 125、stat.ML 12（交叉另计：cond-mat 26、quant-ph 21、hep-th 29、math-ph 22、cs.LG 104、stat.ML 21）。已排除此前已荐的 628 篇，未收替换稿。

本日交错磁仍然最密：SSH 型二聚化被用来做出拓扑交错磁振子，并区分哪些边界能只承载一种手性；p 型 $\alpha$-MnTe 里，一阶自旋轨道劈裂解释了锂掺杂为何把 Néel 矢量转到禁止反常霍尔的 $c$ 轴；双层 Ni$_2$I$_4$ 则把层间杂化造成的避免交叉和可调自旋霍尔响应连在一起。非厄米与传感方面，一篇把网络动力学本身当作分布式量子传感的计量资源，另一篇交叉投稿用微波腔把例外点搬到里德堡原子电场计上。神经网络量子态有两篇：基础神经网络量子态算长程伊辛链的保真度磁化率，神经网络变分蒙特卡洛则处理双层摩尔维格纳晶体的电子–空穴不对称。按兴趣锚点筛了 **12 篇**（11 篇新投稿、1 篇交叉）。本日用户机 Zotero 离线，仅对缓存的 arXiv ID 列表（187，约 11/25）做只读核对：**短名单无同 ID**。

**建议先翻这三篇：**
1. **Chirality-selective boundary modes of topological altermagnons in a Su--Schrieffer--Heeger square lattice** —— 在方格交错磁里引入二维 SSH 二聚化，得到拓扑交错磁振子，并指出面对角线的边和角可以只承载一种手性——交错磁 × 拓扑磁振子。
2. **Magnetocrystalline anisotropy and Néel vector reorientation driven by first-order spin-orbit splitting in p-type altermagnetic $\alpha$-MnTe** —— 锂掺杂把 $\alpha$-MnTe 的 Néel 矢量从基面转到 $c$ 轴，根源是价带顶的一阶自旋轨道劈裂，而这正是对称性禁止反常霍尔的取向——交错磁 × 自旋轨道。
3. **Exploiting Network Dynamics for Distributed Quantum Sensing via Cyclic Causal Routing** —— 把节点间传播和路由几何本身当作分布式量子传感的计量资源，循环因果路由在合适的幺正传播下给出传感器数目的指数标度——量子传感 × 网络。

---

### 1. Chirality-selective boundary modes of topological altermagnons in a Su--Schrieffer--Heeger square lattice
Changhyeok Kim · Kyoung-Min Kim · Hee Chul Park · [arXiv:2612.14666](https://arxiv.org/abs/2612.14666) · cond-mat.str-el · new

**为何相关：** 在方格交错磁中用二维 SSH 二聚化实现拓扑交错磁振子，并判断哪些边界对手性是选择性的——交错磁 × 拓扑。

要点：交错磁里的磁振子（altermagnon）具有手性劈裂的能带，因此可以挑选某一手性。若希望拓扑边界模也有这个优点，边界本身必须是手性选择的，即每个能量只承载一种手性。作者在方格交错磁中引入二维 Su–Schrieffer–Heeger 二聚化：二聚化调节 $d$ 波磁振子劈裂的符号和大小；当胞间交换占优且体态有能隙时，进入一个拓扑相，每个手性扇区形成受阻原子极限，并出现隙内边缘模和角模。面对晶格对角线的边和角可以是手性选择的，而沿晶轴的边和角被对称性强迫同时承载两种手性。忽略手性的不变量（例如第二 Stiefel–Whitney 数）看不到这个相，需要手性分辨的不变量来诊断。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 2. Magnetocrystalline anisotropy and Néel vector reorientation driven by first-order spin-orbit splitting in p-type altermagnetic $\alpha$-MnTe
Oleg Rubel · Marine Balanant · Xavier Rocquefelte · [arXiv:2612.15045](https://arxiv.org/abs/2612.15045) · cond-mat.mtrl-sci · new

**为何相关：** 解释锂掺杂为何把交错磁 $\alpha$-MnTe 的 Néel 矢量转到对称性禁止反常霍尔的 $c$ 轴——交错磁 × 自旋轨道。

要点：$\alpha$-MnTe 是有小的自发反常霍尔电导的交错磁，空穴掺杂曾被提议用来增强它。但锂掺杂会把 Néel 矢量从基面转到 $c$ 轴，而在该取向上对称性禁止反常霍尔效应。作者指出，这一重取向来自 $A$ 点价带顶简并的一阶自旋轨道劈裂：Néel 矢量转到 $c$ 轴时，价带边升高 0.25 eV。锰位上的锂作为受主，把费米能刚性移入价带，每个空穴最多把这一取向的能量降低同样的量，因此在几个 $10^{19}\,\mathrm{cm}^{-3}$ 就足以转动 Néel 矢量。对称性论证表明，同一机制下，对带边是由三重或更高阶旋转轴保护的轨道二重态的绝缘补偿共线磁体，掺杂会偏好沿该轴的 Néel 矢量，而那里反常霍尔效应被禁止。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 3. Exploiting Network Dynamics for Distributed Quantum Sensing via Cyclic Causal Routing
Binke Xia · Yuxiang Yang · [arXiv:2612.14806](https://arxiv.org/abs/2612.14806) · quant-ph · new

**为何相关：** 把节点间传播和路由几何本身确立为分布式量子传感的计量资源——量子传感。

要点：分布式量子传感传统上依靠多体纠缠超越经典精度极限，网络动力学（节点间传播和路由几何）则常被忽略或视为有害。作者把网络动力学本身确立为分布式量子传感的计量资源，并指出循环因果路由是激活这一计量能力的关键。在合适的幺正传播下，该协议使可及计量信息随传感器数目达到最优的指数标度。在有噪声的传播下，对有限传感器数目，它仍可在耗散中超过最优的基于纠缠的分布式量子传感基准，在扩散下甚至保留多项式标度优势。这些结果扩大了分布式量子传感可用的计量资源，并为噪声中等规模量子（NISQ）阶段的实用量子传感网络提供一条路径。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 4. Microscopic Origin of Avoided Crossings and Tunable Spin Hall Response in Bilayer Altermagnet Ni2I4
Ajit Singh Jhala · Poorva Singh · [arXiv:2612.14883](https://arxiv.org/abs/2612.14883) · cond-mat.mtrl-sci · new

**为何相关：** 在补偿的 A 型双层交错磁 Ni$_2$I$_4$ 中，把层间杂化造成的避免交叉和可调自旋霍尔响应联系起来——交错磁 × 自旋霍尔。

要点：作者用第一性原理、自旋群对称性分析和对称性约束的多轨道 Slater–Koster 模型，研究双层 Ni$_2$I$_4$ 作为补偿 A 型交错磁。总能计算表明，在所考虑的磁构型中 A 型反铁磁最有利。无自旋轨道耦合时，反幺正自旋群操作 $TC_2(110)$ 强制沿布里渊区 $\Gamma$–M 对角线简并，同时允许沿 $\Gamma$–X 和 $\Gamma$–Y 的非相对论自旋劈裂。在这些自旋劈裂方向上，轨道分辨计算看到 Ni $3d$ 与 I $5p$ 杂化态之间的避免交叉，其来源是层间杂化；交错交换改变轨道成分，使两个自旋通道的能隙不相等。压缩增强这些自旋分辨能隙，增大层间距则抑制它们。计入自旋轨道耦合后，相对论磁对称性禁止净的线性反常霍尔响应，但允许有限的自旋霍尔响应；Wannier 计算表明，降低费米能会强烈增强自旋霍尔电导 $\sigma_{xy}$。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 5. Triplet Pairing in an Altermagnetic Hubbard Model for Ultracold Atoms
Tao Cheng · Wei-Jian Liang · Jian-Jian Miao · Wei-Qiang Chen · [arXiv:2612.14288](https://arxiv.org/abs/2612.14288) · cond-mat.supr-con · new

**为何相关：** 在面向超冷原子的交错磁 Hubbard 模型里，费米面演化使对角键自旋三重态 $p$ 波配对压过单态，并指向拓扑三重态超流——交错磁 × 拓扑配对。

要点：作者在随机相位近似下研究一个为超冷原子提出的交错磁 Hubbard 模型中的配对。在有限参数区间内，对角键自旋三重态 $p$ 波配对优于单态配对。这一竞争由费米面演化支配：当 $\alpha$ 口袋向 Lifshitz 转变收缩时，磁响应的主导波矢在折叠布里渊区中移向 $\Gamma$，小动量交错磁涨落的相对重要性上升；靠近磁不稳定性时，这些涨落有利于三重态配对。领先的三重态通道属于二维 $E_u$ 表示，支持两种拓扑上不同的候选构型：总陈数 $|C_{\mathrm{tot}}|=6$ 的手征态，以及 DIII 类中具有非平凡 $\mathbb{Z}_2$ 不变量 $\nu_{\mathrm{DIII}}=1$ 的螺旋态。结果表明可以用费米面演化来控制配对，并指向超冷原子中的拓扑三重态超流。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 6. Exceptional-Point-Enhanced Rydberg Atomic Electrometer in a Microwave Cavity
Xinbing Chen · Yipeng Xie · Mingwei Lei · Cong Cao · Meng Shi · [arXiv:2612.14235](https://arxiv.org/abs/2612.14235) · physics.atom-ph · cross

**为何相关：** 用微波腔调控例外点，让里德堡原子微波电场计越过线性响应极限——非厄米例外点 × 量子计量。

要点：里德堡原子因巨大偶极矩和自校准能力，是高灵敏微波电场计的有希望平台，但自由空间实现最终受线性响应界限限制。非厄米例外点可以突破这一线性标度，但在自由空间里德堡系统中可调性有限、阈值场较高。作者演示了一个由微波腔控制、工作在例外点附近的里德堡微波电场计。把里德堡系综放进与 $|3\rangle\leftrightarrow|4\rangle$ 跃迁共振的微波腔，会改变局域电磁态密度并重塑环境诱导的跃迁速率，从而在有效哈密顿量中引入可控的耗散差 $\Delta\gamma$。例外点因此从自由空间的 $\gamma_c/2$ 移到 $|\gamma_c-\Delta\gamma|/2$。在例外点附近，谱劈裂按信号场振幅的平方根标度，提高了对弱电场的灵敏度。腔同时增强微波场并把例外点移向更低场强，因此可在明显更低的驱动功率下探测弱微波电场。优化后的腔系统灵敏度为 $17.49\,\mathrm{nV/cm/\sqrt{Hz}}$。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 7. Fidelity susceptibility across the long-range Ising phase diagram from Foundation Neural Quantum States
Ahmedeo Shokry · Alessandro Santini · Guido Giachetti · Filippo Vicentini · [arXiv:2612.15105](https://arxiv.org/abs/2612.15105) · cond-mat.dis-nn · new

**为何相关：** 用对哈密顿量参数可微的基础神经网络量子态，计算长程横场伊辛链相对横场和相互作用指数的保真度磁化率——神经网络量子态。

要点：作者用基础神经网络量子态（Foundation Neural Quantum States）计算长程横场伊辛链的保真度磁化率，分别针对横场 $h$ 和相互作用指数 $\alpha$。$h$ 磁化率在平均场、长程和短程三个区域都符合已知的有限尺寸标度。$\alpha$ 磁化率在长程区域内最大。文中表明，它通过临界线的斜率从 $h$ 响应继承而来：当 $\alpha\gtrsim 3/2$ 时，量子几何张量随系统尺寸增大趋近秩一结构。因此，基态的临界敏感度只取决于到临界线的距离。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 8. Tunable Electron-Hole Asymmetry in a Bilayer Moiré Wigner Crystal
Hongsik Shin · Inkyou Lee · Youngkuk Kim · [arXiv:2612.14797](https://arxiv.org/abs/2612.14797) · cond-mat.str-el · new

**为何相关：** 用神经网络变分蒙特卡洛表明，双层摩尔维格纳晶体在总填充 2/3 也有电子–空穴不对称，且层间隧穿会在两种机制之间切换其来源——神经网络量子态 × 关联电子。

要点：实验已在掺杂的单层摩尔维格纳晶体中看到强电子–空穴不对称，双层对应体系尚未被探讨。作者用神经网络变分蒙特卡洛首先确定：由层间隧穿和库仑排斥设定，双层可宿主层极化与层相干的维格纳晶体以及费米液体。弱隧穿时，层极化晶体对空穴的修饰重于对额外电子的修饰，从而反转单层的不对称；只有空穴拖着一串错位电子，其路径构成 Bethe 晶格，弦模型在其上可精确求解。隧穿较强时两层变得相干，单层那种不对称回来：额外电子失去准粒子权重并抹去电荷序。最后，用每一层空间分辨的量子权重度量被钉扎空穴周围的局域电荷涨落，显示出这根弦，并指向层序的扫描探针特征。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 9. Spiral-phase control of p-wave tunneling magnetoresistance
Zhonglin He · Himanshu Mavani · Evgeny Y. Tsymbal · [arXiv:2612.13917](https://arxiv.org/abs/2612.13917) · cond-mat.mes-hall · new

**为何相关：** 在螺旋 p 波磁隧道结中，相对螺旋相位可以连续调节电导，甚至反转隧穿磁电阻的符号——p 波磁性 × 自旋电子学。

要点：p 波磁体是补偿磁体，即使没有自旋轨道耦合，其电子能带也有在动量反演下为奇的自旋劈裂。在以螺旋 p 波电极构成的磁隧道结里，反转其中一个电极的手性会改变电导，产生隧穿磁电阻。作者预言，在两电极手性固定且相同的情况下，相对螺旋相位 $\varphi$ 可以连续调节电导，并能使隧穿磁电阻变号。改变 $\varphi$ 会转动每个磁亚晶格上电流的自旋极化，同时保持每个动量上的净自旋极化。弱隧穿极限下，相同手性电极的电导随 $\cos\varphi$ 变化，相反手性则与相位无关，因此 p 波隧穿磁电阻对 $\varphi$ 呈余弦依赖。对 MnAu$_2$/h-BN/MnAu$_2$ 的第一性原理计算预言：$\varphi$ 从 0 变到 $\pi$ 时，费米能处的隧穿磁电阻从 $221\%$ 变为 $50.9\%$；在费米能以上 0.16 eV 处，则从 $+305\%$ 反转为 $-16.3\%$。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 10. Sympathetic Cooling at an Exceptional Point
Duanyang Wang · Lu Qi · Kenneth R. Brown · [arXiv:2612.15413](https://arxiv.org/abs/2612.15413) · quant-ph · new

**为何相关：** 在离子–分子晶体中跨越二阶例外点，检验使渐近冷却速率最大的阻尼就位于该点——非厄米例外点 × 开放系统。

要点：与一个有阻尼的辅助模相干耦合，是冷却和重置振子的常用路径，但过大的耗散会压制带走激发的交换。在共振两模模型中，使渐近冷却速率最大的阻尼位于二阶例外点 $\kappa=4G$，其中 $G$ 是角耦合速率，$\kappa$ 是辅助模的能量阻尼速率。作者用 Ca$^+$–CaOH$^+$ 晶体中的单声子注入检验这一预言：把分子主导的径向模耦合到持续激光冷却的轴向模。独立控制交换和阻尼，使他们能把系统调过例外点。时域布居测量支持从振荡交换到过阻尼弛豫的过渡、推断衰减速率的劈裂，以及归一化冷却速率在例外点附近的转折。实验把例外点动力学和量子运动冷却、以及耗散振子重置问题连起来。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 11. Listen to the vacuum: quantum fluids as laboratories for quantum field entanglement
Adrià Delhom · Álvaro Parra-López · Patricia Ribes-Metidieri · Ivan Agullo · [arXiv:2612.15457](https://arxiv.org/abs/2612.15457) · cond-mat.quant-gas · new

**为何相关：** 提出在原子玻色–爱因斯坦凝聚和光的量子流体中测量局域场模之间真空纠缠的协议——纠缠 × 量子关联。

要点：量子场论预言，真空中任意两个不相交空间区域都是纠缠的，无论相隔多远；这一结构尚未被实验检验。作者提出协议，在原子玻色–爱因斯坦凝聚和光的量子流体中测量局域场模之间的纠缠，这些体系的长波长声学激发实现了一个量子场。协议结合已有的高斯层析（重建该声学场的状态）和关于哪些局域模纠缠的近期理论结果，并在三个近期实验所用的平台上评估，计入热噪声和有限测量精度。在一维和二维原子凝聚中，限制因素是温度而不是测量精度。由许多局域模组成的子系统分别在 5.4 nK 和 6.8 nK 以下保持纠缠；用高斯误差模型，其纠缠可在三倍标准差上被探测到的温度上限分别为 4.8 nK 和 5.6 nK，比运行温度低两到三倍。两个阈值温度都是 $\hbar c_s/k_B R$ 的量级，模越小信号越强。一维中约 $1\,\mu\mathrm{m}$ 的成像分辨率可把探测阈值提到 12 nK，接近实验运行的 14 nK。在驱动–耗散极化激元流体中，稳态不是热态，要求落在精度上：忽略激子库和晶格声子、并在同一误差模型内，当重建二阶矩的相对误差低于 13% 时，纠缠可在三倍标准差上被探测。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 12. Bridging Representation and Optimization in Physics-Informed Neural Networks via Spectrum-Aware Feasible Manifold Learning
Xinyi Zhang · Yuange Liu · Lincen Yang · Tianrui Hui · Yimin Liu · Qi Zang · Nan Pu · Wenjing Li · Zhun Zhong · [arXiv:2612.14753](https://arxiv.org/abs/2612.14753) · cs.LG · new

**为何相关：** 针对物理信息神经网络在多尺度振荡解上的表示–优化失配，提出频谱感知的可行流形学习框架——PINN。

要点：物理信息神经网络在求解偏微分方程上进展明显，但在反应–扩散和波主导等具有复杂多尺度振荡结构的问题上仍然受限。已有方法主要增强网络捕捉多尺度频率成分的能力；然而在软约束训练下，更强的表示能力并不必然变成更高的预测精度，甚至可能变差。作者把这一缺陷归于表示–优化失配，来源有二：频谱信息整合有限，以及严重的优化冲突。为此提出即插即用的频谱感知可行流形学习（SFML），把与主干解耦的频谱路由器（BSR）和可行流形重参数化（FMR）结合起来。BSR 引入独立的门控路由通路，在不改动原求解器的情况下学习任务自适应的多尺度频谱信号；FMR 把经 BSR 增强的预测嵌入可学习的可行流形，通过重参数化在构造上满足给定条件。两者一起提高频谱表达力并减轻优化冲突。在八个代表性偏微分方程基准上，SFML 普遍提高精度；在一维波动基准上，它把 KAN 的相对平均绝对误差从 $0.0437$ 降到 $0.0026$，误差减少 $94.1\%$。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*
