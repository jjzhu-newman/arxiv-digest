# 12/17 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Thursday, 17 December 2026** 的公告，覆盖美东周三 14:00 至周四 14:00 的投稿；整理时各分类的 new 列表页均已标注为该日期。列表中新投稿为：cond-mat 106、quant-ph 109、hep-th 38、math-ph 14、cs.LG 124、stat.ML 10；交叉为：cond-mat 40、quant-ph 25、hep-th 26、math-ph 39、cs.LG 133、stat.ML 27。本批交叉中没有周三批次已作为新投稿列出的论文。已排除此前已荐的 677 篇，未收替换稿。

本日最贴兴趣的是一篇把非厄米/开放系统、Floquet 和拓扑三条线拧在一起的工作：带退相干的踢 Ising 信道中的体–边对应，偶然边缘模对在例外点处湮灭。神经网络量子态有三篇：Gutzwiller 投影隐费米子行列式态刻画手性自旋液体的纠缠与半子统计，依赖声子的神经回流处理二维电子–声子耦合，以及用单个神经网络量子态把三维电子气的 Wigner 结晶点定在 $r_s^*=100$。交错磁与奇宇称磁性有四篇：门控带边实现的交错磁自旋切换、补偿磁体中可连续转向的自旋超流、相干声子激活的 $p$ 波磁振子劈裂，以及轨道交错磁滑移多铁。非厄米方面另有非厄米 SSH 淬火充电拓扑量子电池中的动力学量子相变；Floquet 方面有编码副统计时间晶体；传感方面有利用多体疤痕与热化反差的量子增强传感；物理信息学习方面有物理信息神经算子作为最优控制代理的残差误差界。按兴趣锚点筛了 **12 篇**，11 篇新投稿、1 篇交叉。本日用户机 Zotero 离线，对照了缓存的 arXiv ID 列表（187）和一份本地库副本的题名：**短名单无同 ID，也无同题**。库中有 *Approximately symmetric neural networks for quantum spin liquids*、*Non-hermitian topological phases and dynamical quantum phase transitions: A generic connection*、*P-wave magnetism in a metal* 和 *Interplay between altermagnetism and superconductivity in two dimensions: Intertwined symmetries and singlet-triplet mixing*，分别与 2612.26948、2612.25930、2612.26543、2612.25809 主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Topology in the Floquet Quantum Ising Channel** —— 带退相干的 Floquet Ising 信道中的体–边对应，偶然边缘模对在例外点处消失而不闭合体能隙——开放系统 × Floquet 拓扑 × 例外点。
2. **Gutzwiller Projected Fermionic Neural Quantum States for Quantum Spin Liquid candidates** —— 新的费米子型神经网络量子态，在三角格子上得到量子化自旋霍尔响应和半子统计——神经网络量子态 × 拓扑序。
3. **All-Electrical Band-Edge-Driven Altermagnetic Spin Switching** —— 导带与价带边自旋织构相反，门控即可反转电流自旋极化而不翻转 Néel 矢量——交错磁 × 全电学自旋电子学。

---

### 1. Topology in the Floquet Quantum Ising Channel
Sanket Chirame · Aditi Mitra · Abhinav Prem · [arXiv:2612.25422](https://arxiv.org/abs/2612.25422) · quant-ph · new

**为何相关：** 在每个门后加退相干的踢 Ising 电路（Floquet 量子 Ising 信道）中建立弛豫动力学的体–边对应，偶然边缘模成对出现、在例外点处湮灭——开放系统 × Floquet 拓扑 × 例外点。

要点：作者引入 Floquet 量子 Ising 信道：每个门之后施加退相干的踢 Ising 电路。信道本身是相互作用的，但单 Majorana 扇区仍可解析处理。在未完全退相干时，幺正电路的体绕数保持不变，而所有边缘模都会随系统弛豫到无特征稳态而衰减，边缘自关联比体内持续更久。与幺正电路不同，信道中锁定在 $0$ 或 $\pi$ 的偶然边缘模对可在平庸相的大片区域内存活；信道的时间反演在单 Majorana 扇区诱导出手性对称，可据此给每个模赋予荷：每个能隙中的净荷由体绕数固定，偶然模对携带相反荷，并在不闭合体能隙的情况下于例外点处消失。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 2. Gutzwiller Projected Fermionic Neural Quantum States for Quantum Spin Liquid candidates
Fabian Döschl · Francesco Conoscenti · Hannah Lange · Juan Carrasquilla · Ashvin Vishwanath · Annabelle Bohrdt 等 · [arXiv:2612.26948](https://arxiv.org/abs/2612.26948) · cond-mat.str-el · new

**为何相关：** 提出 Gutzwiller 投影隐费米子行列式神经网络量子态，用来刻画量子自旋液体的符号结构、纠缠谱和拓扑序——神经网络量子态 × 纠缠 × 拓扑序。

要点：量子自旋液体以长程纠缠、涌现规范结构和拓扑序为特征，仅有低变分能量并不能保证表示正确。作者为自旋 1/2 体系提出 Gutzwiller 投影隐费米子行列式态（G-HFDS）：在可精确对角化的 $J_1$-$J_2$ 方格 Heisenberg 模型上，它以约一半参数达到视觉 Transformer 的变分能量，符号结构学得更准、保真度更高，随机初始化即呈体积律纠缠，并几乎均匀地重现基态纠缠谱；其量子几何张量受采样噪声影响也更小。应用到三角格子 $J_1$-$J_\chi$ 模型的手性自旋液体相，在 $9\times6$ 环面上得到准简并基态并在磁通插入下跟踪，得到量子化自旋霍尔响应；由最小纠缠态得到的半子统计与 Kalmeyer–Laughlin 态一致。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 3. All-Electrical Band-Edge-Driven Altermagnetic Spin Switching
Huanhuan Yang · Xiao Jiang · Lili Xu · Yee Sin Ang 等 · [arXiv:2612.25828](https://arxiv.org/abs/2612.25828) · cond-mat.mtrl-sci · new

**为何相关：** 提出导带与价带边带有相反交错磁自旋织构的“带边驱动自旋切换”，用静电门控即可反转电流自旋极化而无需翻转 Néel 矢量——交错磁 × 全电学自旋电子学。

要点：作者提出带边驱动的自旋切换交错磁：导带边和价带边携带相反的交错磁自旋织构，于是只需静电门控就能切换自旋，而不必反转 Néel 矢量。一个四带轨道杂化模型给出实现这种带边自旋反差的条件，并在 V$_2$Se$_2$O–Cr$_2$Se$_2$O 交错磁范德华超晶格中实现：第一性原理计算表明界面电荷转移重构了带边轨道杂化，产生母体化合物中没有的相反自旋劈裂带边。门控选择性地填充这些带边，从而反转沿给定晶轴电流的自旋极化；作者还展示了由能带与量子几何决定的显著各向异性三阶自旋输运。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 4. Continuously Tunable Spin Supercurrents through Magnetic Symmetry Breaking in Compensated Magnets
Tong Zou · Song-Bo Zhang · Qihang Liu · [arXiv:2612.25809](https://arxiv.org/abs/2612.25809) · cond-mat.supr-con · new

**为何相关：** 破坏连接相反自旋子晶格的对称性（交错磁→补偿亚铁磁），可连续旋转自旋三重态超导中横向自旋超流的方向——交错磁 × 超导自旋电子学。

要点：在交错磁超导体中，连接相反自旋子晶格的对称性把纯横向自旋流的产生限制在特定晶向。作者表明，打破这一对称性（从交错磁演化到补偿亚铁磁）可以连续控制自旋超流的方向。基于自旋空间群分析和自洽计算，他们分类了允许的奇宇称自旋三重态配对通道，发现等自旋与反自旋配对之间的竞争。在等自旋三重态中，磁对称破缺使自旋流补偿方向从晶体对角线连续转动，而横向转换效率的损失只随破缺强度二次增长；纯横向自旋超流在较宽参数范围内存在。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 5. Activating Hidden Odd-Parity Magnons with Coherent Phonons
Xiaonong Shen · Dingkun Shi · Cheng Tang · Wei Ren · [arXiv:2612.26543](https://arxiv.org/abs/2612.26543) · cond-mat.mtrl-sci · new

**为何相关：** 相干极性声子弯折超交换路径、诱导动力学 DM 相互作用，在自旋简并的共线反铁磁中激活随声子位移反转的 $p$ 波磁振子自旋劈裂——奇宇称磁性 × 超快驱动。

要点：作者揭示相干极性声子如何在共线、自旋简并的反铁磁体中激活隐藏的奇宇称磁振子。在自旋–声子模型中，周期性配体运动弯折超交换路径，破坏反演与时间反演的联合对称性，诱导出动力学 Dzyaloshinskii–Moriya 相互作用，产生随声子位移反向的 $p$ 波磁振子自旋劈裂。振荡的自旋织构在没有温度梯度时驱动横向交流自旋流，可作为被激活磁振子的动力学读出；旋转泵浦偏振可重新定向织构并操控电流。第一性原理计算在体材料 K$_2$NiF$_4$ 中找到两个可诱导该奇宇称劈裂的红外声子。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 6. Orbital-Altermagnetic Sliding Multiferroics for Nonvolatile Orbitronics
Jianhua Wang · Shibo Fang · Qiang Li · Yee Sin Ang 等 · [arXiv:2612.25757](https://arxiv.org/abs/2612.25757) · cond-mat.mtrl-sci · new

**为何相关：** 提出“轨道交错磁滑移多铁”：层间滑移铁电翻转动量依赖的轨道极化，在双层 CuCl$_2$ 中反转面内轨道交错磁与相应轨道霍尔电导——交错磁概念 × 轨道电子学。

要点：滑移多铁可以通过低势垒层间滑移驱动的电极化翻转，快速、低能耗、非易失地电控磁性。作者把这一概念推广到轨道交错磁，提出由滑移铁电控制动量依赖轨道极化的轨道交错磁滑移多铁。第一性原理计算在双层 CuCl$_2$ 中演示：铁电翻转反转面内轨道交错磁，而保持面外分量不变；轨道霍尔电导遵循同样规则，面内轨道极化分量变号、面外分量不变。这为基于滑移铁电的非易失轨道电子学存储指出方向。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 7. Simulating Electron-Phonon Coupled Systems with Neural Quantum States
Julian Blasek · Hannah Lange · Tizian Blatz · Annabelle Bohrdt · [arXiv:2612.27158](https://arxiv.org/abs/2612.27158) · cond-mat.str-el · new

**为何相关：** 提出依赖声子占据的神经回流（backflow）神经网络量子态，用于二维强关联电子–声子耦合体系，提取声子媒介的空穴对吸引——神经网络量子态。

要点：要回答晶格振动如何改变 Hubbard 模型中的涌现物理，需要在二维同时处理强电子关联和电子–声子耦合，这对现有数值方法很困难。作者提出基于声子依赖神经回流的神经网络量子态，其轨道同时依赖电子和声子占据数；经精确结果验证，并能学到 Su–Schrieffer–Heeger 耦合环中依赖声子的符号结构。在 $10\times10$ 环面上的双空穴 Hubbard–Holstein 模型中，作者分析空穴–空穴关联，并通过哈密顿量重构得到纯电子有效模型：有限程耦合比局域耦合产生更强、更长程的有效吸引和更紧凑的 $d$ 波对。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 8. Wigner crystallization of the three-dimensional electron gas from neural quantum states
Gabriel Pescia · Sam Azadi · Max Geier · Liang Fu 等 · [arXiv:2612.26837](https://arxiv.org/abs/2612.26837) · cond-mat.str-el · new

**为何相关：** 用单个神经网络量子态求三维库仑电子气基态（最多 226 个电子），把 Wigner 结晶点定在 $r_s^*=100\pm2$——神经网络量子态的标杆应用。

要点：作者用单个神经网络量子态求解三维库仑电子气的基态，规模达 226 个电子，确定其由费米液体到反铁磁 bcc 晶体的 Wigner 结晶发生在 $r_s^* = 100 \pm 2$。结果经有限尺寸分析以及在训练所得波函数上的固定相位扩散蒙特卡洛验证，解决了文献中长期存在的分歧。篇幅短，但对关注神经网络量子态能否给出可信定量相图的读者很有参考价值。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 9. Long-Time Energy Storage in Topological Quantum Batteries across Dynamical Quantum Phase Transitions under Non-Hermitian Charging
Ling-feng Zhang · Wing Chi Yu · [arXiv:2612.25930](https://arxiv.org/abs/2612.25930) · cond-mat.str-el · new

**为何相关：** 用带虚交错化学势的非厄米 SSH 哈密顿量淬火充电拓扑量子电池，发现动力学量子相变边界与平衡拓扑、$\mathcal{PT}$ 破缺边界分离并决定长时储能——非厄米拓扑 × 动力学相变。

要点：作者研究一个厄米 SSH 量子电池，通过淬火到带虚交错化学势的非厄米 SSH 哈密顿量来充电。非厄米性使动力学量子相变（DQPT）的边界与平衡拓扑相变和 $\mathcal{PT}$ 对称破缺边界分离：在部分 $\mathcal{PT}$ 破缺相中，只要临界模保持实能量，DQPT 依然存在，当这些模进入虚能扇区时则消失。长时平均的归一化储能和 Loschmidt 率在这一动力学边界处的参数导数中出现非解析性，且不同于平衡相边界处的特征。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 10. Encoded Parastatistical Time Crystals
Nakshatra Gangopadhay · [arXiv:2612.26142](https://arxiv.org/abs/2612.26142) · quant-ph · new

**为何相关：** 构造耗散 Floquet 体系，让主导粒子布居在具有不同编码交换规则的扇区间循环，提出“编码副统计时间晶体”——Floquet 时间晶体 × 广义交换统计。

要点：受副粒子启发，作者构造耗散 Floquet 体系，使主导布居在具有不同编码交换规则的扇区间循环，称为编码副统计时间晶体。第一个模型给出与交换统计无关的精确平均场相边界；当内部态独立均匀布居时，广义交换可使次谐波振荡首先出现在任意高阶的能量累积量中，例如交换能的均值和方差保持静止而三阶累积量振荡。作者还构造了一个具有双稳平均场动力学的热 Floquet 体系：在相同驱动、弛豫和初始极化下，广义交换维持三倍周期序，而具有相同对交换期望的普通体系弛豫到无序。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 11. Harnessing Thermalization for Quantum-Enhanced Sensing with Many-Body Scars
Xiaoshui Lin · Jiahao Yan · Chong Zu · Chuanwei Zhang · [arXiv:2612.25328](https://arxiv.org/abs/2612.25328) · quant-ph · new

**为何相关：** 利用多体疤痕分支与热化分支之间的相干动力学反差，把热化变成量子增强传感的资源，在 Rydberg 阵列中达到海森堡标度的量子 Fisher 信息——量子传感 × 多体动力学。

要点：热化通常被认为会冲掉计量所需的关联。作者提出一种通用传感协议：局域幺正转动制备疤痕分支与热化分支的平衡、可分离叠加，热化分支中的可观测量必然热化而疤痕分支保持静止，从而在信号编码前把初始微小、局域的分支差异放大为宏观反差。当反差是广延的，这一动力学反差加上保持的分支间相干，使量子 Fisher 信息随系统尺寸二次增长；经相互作用解码后，单格点测量即可获得该增益。在促进型 Rydberg 阵列中的数值模拟显示灵敏度超越标准量子极限，有限尺寸外推表明 $N=100$ 原子时增益约 13.3 dB。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---

### 12. Physics-Informed Neural Operators as Surrogates for Optimal Control: Residual-Based Error Bounds and Adjoint-Corrected Gradients
Oliver Lundqvist · Nuutti Hyvönen · Fabricio Oliveira · [arXiv:2612.26388](https://arxiv.org/abs/2612.26388) · math.OC（交叉到 cs.LG） · cross

**为何相关：** 证明物理信息神经算子的物理残差可界定状态、代价和梯度误差，并提出伴随修正梯度，使其作为最优控制代理模型时有可计算的误差保证——物理信息学习。

要点：最优控制每一步优化都需要一次正向和一次伴随求解；用训练好并冻结的神经算子替代微分方程、通过反向传播求梯度可以省时，但得到的控制未必对真实问题最优，且现有误差界需要真实解算子、无法在优化中评估。作者证明对物理信息神经算子，任意控制下可计算的物理残差能界定状态和代价误差，并在一个敏感度项之外界定梯度误差；为此提出伴随修正梯度：在预测状态处做一次线性伴随求解代替反向传播，无需重训，梯度误差仅受残差约束。在 Duffing 振子、Allen–Cahn、二维半线性椭圆和二维稳态 Navier–Stokes 约束的八个控制问题上，用 DeepONet 和 FNO 验证；在伴随不为零的五个问题中，控制误差比反向传播降低 4.6–35 倍。

*Zotero：实时库本日离线；缓存 ID 与本地库副本题名中无同篇。*

---
