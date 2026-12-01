# 12/1 arXiv 兴趣摘要（工作日）

扫了今天（美西 12/1，周二）新上线的 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。公告页标注 **Tuesday, 1 December 2026**。昨夜零点前后官方 `/new` 仍停在周一 11/30（已由当日摘要覆盖），今早列表已切换到周二完整批次，因此按当日新投稿重新筛选。新投稿：cond-mat 150、quant-ph 145、hep-th 62、math-ph 21、cs.LG 282、stat.ML 20（交叉与替换未计入）。已排除此前已荐的 547 篇。本日主题较集中的有：超冷原子蜂窝光晶格中反常 Floquet–安德森绝缘体的实验指纹，间接光学跃迁的非厄米斜量子几何与位移光电流，后选择混态中与虚能隙闭合对应的对数算符空间纠缠，短周期反铁磁超晶格里的室温 $d$ 波交错磁，以及从非磁原子跃迁路径理解交错磁劈裂强弱。此外还有交错磁条带上的自旋极化 Majorana 通道、非厄米 Kitaev 链中的动力学临界相、用拓扑能隙稳住例外点得到的超高 $Q$ 电路、Liouvillian 衰变谱的 Lieb--Mattis 定理、面向大规模模拟的神经网络量子态库 jVMC 2.0、基于连续变量簇态隐形传态的位移计量，以及量子度规随磁序标度的选择定则。按兴趣锚点筛了 **12 篇**（全部为新投稿；未收交叉或替换稿；跳过假阳性或弱相关如非理想磁流体神经算子、季节天气预报大模型、二维码钓鱼检测或人脸核验上的量子核方法，以及固体力学等工程 PINN；近邻但未再拉长名单的还有交错磁量子点中的自旋选择隧穿、体 $g$ 波交错磁里的斯格明子管模态选择、量子自旋霍尔/超导异质结上可调的 Majorana 角模、非厄米 Lieb 格子中的增强自发辐射、精确对关联试探态的超冷玻色 VMC、Kitaev 等关于可扩展态与拓扑相、用光子纹理探测三阶例外点 Jordan 链、不定因果序的多参数计量、Floquet 准能带中的原子逃逸、hBN 硼空位传感薄膜，以及 fork 张量网络的簇 DMFT 等）。本日用户机 Zotero 离线，仅对缓存的 arXiv ID 列表（187，约 10/30）做只读核对：**短名单无同 ID**；主题近邻未逐条标注。

**建议先翻这三篇：**
1. **Exploring anomalous Floquet-Anderson insulators with ultracold atoms in optical lattices** —— 在驱动蜂窝光晶格中首次给出反常 Floquet–安德森绝缘体的实验指纹：体膨胀随无序非单调，极小处仍与手性边输运共存，且同一装置的 Haldane 相中看不到——Floquet 拓扑 × 无序局域化。
2. **Non-Hermitian Photocurrents and Skew Quantum Geometry** —— 指出间接光学跃迁具有非厄米品格，并引入斜量子几何：圆偏振非厄米位移电流在非磁体系中不消失，从而把散射与本征光电流统一到同一套量子几何——非厄米 × 量子几何光电响应。
3. **Logarithmic Operator-Space Entanglement in Postselected Mixed States** —— 从极大混态出发，仅靠局域测量、反馈、后选择与退相干，就把稳态算符空间纠缠熵做到孤立临界点上的对数律，并与非厄米虚能隙闭合对应——开放系统 × 纠缠 × 非厄米谱。

---

### 1. Exploring anomalous Floquet-Anderson insulators with ultracold atoms in optical lattices
Johannes Arceri · Moritz Hornung · Dizhou Xie · Christoph Braun · Monika Aidelsburger · [arXiv:2611.39385](https://arxiv.org/abs/2611.39385) · cond-mat.quant-gas · new

**为何相关：** 在驱动蜂窝光晶格中首次给出反常 Floquet–安德森绝缘体的实验指纹：体膨胀随无序非单调，极小处仍与手性边输运共存，且同一装置的 Haldane 相中看不到——Floquet 拓扑 × 无序局域化。

要点：静态二维体系中非零陈数与完全安德森局域互斥；反常 Floquet 拓扑绝缘体则允许体态全部局域而手性边模仍在，即 AFAI，但此前尚无实验。作者在周期驱动的 $^{39}\mathrm{K}$ 蜂窝光晶格中，用可调光学斑纹无序，同时成像体波包膨胀与拓扑界面附近的手性输运。以参与长度 $\ell_p$ 刻画云团尺度。在反常 Floquet 区，$\ell_p$ 随无序非单调，于 $\overline{V}_D/h=2.84\,\mathrm{kHz}\approx 0.3\,\omega/(2\pi)$ 处取极小，此处手性边信号仍然清晰；同一格子的 Haldane 区中 $\ell_p$ 则单调下降。dip 衬度与 $s$ 带对宽度反相关，且与两带无序模型预言的体态完全局域尺度相符，从而支持 AFAI 相的存在。强无序端的重新局域与量子化抽运仍待分辨。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 2. Non-Hermitian Photocurrents and Skew Quantum Geometry
Yinning Niu · Xu Yang · Justin C. W. Song · [arXiv:2611.38164](https://arxiv.org/abs/2611.38164) · cond-mat.mes-hall · new

**为何相关：** 指出间接光学跃迁具有非厄米品格，并引入斜量子几何：圆偏振非厄米位移电流在非磁体系中不消失，从而把散射与本征光电流统一到同一套量子几何——非厄米 × 量子几何光电响应。

要点：常规量子几何光电流建立在互易的电偶极直接跃迁上，因而在非磁体系中禁止圆偏振位移电流。作者用多次散射的广义 $T$ 矩阵描述间接跃迁，指出其非厄米品格使正、逆过程的光学度规可以不同，并分解出由干涉 Wilson 圈张量生成的斜量子几何。由此得到对称性恰好相反的非厄米光电流：圆偏振非厄米位移电流在 $\mathcal{T}$ 对称体系中存活，并主导非磁材料中激子的圆光电伽伐尼效应；线偏振非厄米位移电流在 $\mathcal{PT}$ 磁体中存活。斜度规还自然包含过去被当作外禀的弹道电流。对单层 $\mathrm{MoS_2}$ 的无序协助有限动量激子给出具体说明，并与 $3\mathrm{R}$-$\mathrm{MoS_2}$ 中未完全解释的位移电流实验相呼应。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 3. Logarithmic Operator-Space Entanglement in Postselected Mixed States
Yoshihito Kuno · [arXiv:2611.39618](https://arxiv.org/abs/2611.39618) · quant-ph · new

**为何相关：** 从极大混态出发，仅靠局域测量、反馈、后选择与退相干，就把稳态算符空间纠缠熵做到孤立临界点上的对数律，并与非厄米虚能隙闭合对应——开放系统 × 纠缠 × 非厄米谱。

要点：问能否从极大混态出发、不靠相干哈密顿演化，只凭局域测量、反馈、后选择与退相干，就在混态的算符空间纠缠熵（OSEE）中看到对数临界性。作者在一维自旋链的 Choi 空间中构造可解通道，利用局域守恒量把它映射到带有子晶格依赖虚场的非厄米 Ising 模型，并用费米关联矩阵计算 OSEE。固定 $g_A/J=2$，体虚能隙只在孤立点 $g_B/J=0.5$ 于 $k=\pi$ 闭合；稳态 OSEE 在该点呈对数标度，两侧为面积律。非厄米性出现在加倍空间的有效描述里，临界性与虚能隙闭合直接对应。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 4. Emergent room-temperature $d$-wave altermagnetism in antiferromagnetic superlattices
Ersoy Şaşıoğlu · Börge Göbel · Paul R. Reißmann · Ingrid Mertig · Samir Lounis · [arXiv:2611.40938](https://arxiv.org/abs/2611.40938) · cond-mat.mtrl-sci · new

**为何相关：** 用短周期反铁磁超晶格工程出体相 $d$ 波交错磁，非相对论自旋劈裂可达 $261\,\mathrm{meV}$，并预言室温以上有序与 $d$ 波磁振子劈裂——交错磁材料设计。

要点：体相室温 $d$ 波交错磁一直缺少像 MnTe、CrSb 那样稳健的材料。作者提出用短周期人工超晶格，把化学不同的反铁磁组分沿 $[001]$ 堆叠，去掉保护自旋简并的对称，同时保留 $\mathcal{C}_4\mathcal{T}$ 所要求的四度转动。结合对称分析、紧束缚与第一性原理，在 111、122 与 Heusler 族超晶格中识别出空间群 $P4mm$ 的体相 $d$ 波交错磁，非相对论自旋劈裂可达 $261\,\mathrm{meV}$，并预言高于室温的有序温度与特征 $d$ 波磁振子劈裂。超短周期使每个磁层都处于化学不等价环境，是把界面机制做成体效应的关键。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 5. Strong Altermagnetic Spin Splitting and How It Arises from Nonmagnetic Atoms
Jonathan P. Mock · Wells Hero · Colin Lange · Rodrigo Jaeschke-Ubiergo · Jairo Sinova · Artem Abanov · [arXiv:2611.40096](https://arxiv.org/abs/2611.40096) · cond-mat.mes-hall · new

**为何相关：** 构造对称允许却完全自旋简并的最小模型，并给出从晶体结构识别「经由非磁原子的 AMSS 路径」的算法，解释交错磁劈裂强弱从何而来——交错磁 × 跃迁路径。

要点：交错磁对称只允许 AMSS，不决定其强度，同为平面 $d$ 波的材料劈裂可差一个数量级以上。作者先给出一个对称允许却完全自旋简并的最小模型，再打开非磁原子之间或更长程的磁–非磁跃迁，说明真正产生 AMSS 的是那些只通过补偿自旋对称相联系、因而缺乏非磁晶体对称的跃迁路径。他们把路径计数写成紧束缚格林函数幂级数展开的算法，在模型上精确恢复目视路径，并与先前 NiS 等材料的结论一致。配体/非磁原子上的通道往往才是强劈裂的来源。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 6. Spin-Polarized Majorana Modes from Andreev Confinement in an Altermagnetic Strip
Yang-Yang Li · Song-Bo Zhang · [arXiv:2611.40484](https://arxiv.org/abs/2611.40484) · cond-mat.mes-hall · new

**为何相关：** 用有限宽 $d$ 波交错磁条带在邻近超导的 TI 表面上做 Andreev 束缚，得到由 $J\cos(2\theta)$ 调控的拓扑通道与自旋极化 Majorana 端模——交错磁 × 拓扑超导。

要点：在邻近超导的拓扑绝缘体表面上，用有限宽 $d$ 波交错磁条带代替铁磁岛，以避免净磁化。$d$ 波交换在非 $\bar{\Gamma}$ 表面锥（如 $\bar{Y}$）处把粒子与空穴分支沿相反横向动量移动，使亚能隙准粒子能在条带下传播、在条带外被有隙超导区束缚，形成 Andreev 带。带的平凡/拓扑转变在领先阶由 $J\cos(2\theta)$ 控制，端点给出自旋极化的 Majorana 零模。工作把 Andreev 束缚推广到补偿磁序，并把通道拓扑连到交错磁的 $d$ 波花样。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 7. Discovery of a dynamical quantum critical phase in a non-Hermitian system
Jiangrong Wen · Zi-Xiang Hu · Jian-Jun Dong · [arXiv:2611.41476](https://arxiv.org/abs/2611.41476) · quant-ph · new

**为何相关：** 在非厄米 Kitaev 链的淬火中把动力学量子相变从孤立临界点推广为覆盖连续时间区间的临界相，并比较双正交与自归一约定——非厄米动力学相变。

要点：非厄米动力学量子相变此前多表现为孤立临界时刻。作者在带不平衡配对的 $\mathcal{PT}$ 对称 Kitaev 链上，同时分析双正交与自归一约定下的 Fisher 零点与动量分辨 Loschmidt 返回振幅。当连续区间的临界动量使零时刻覆盖连续时间、且 Fisher 零点分支落在复时间虚轴上时，即形成动力学临界相。其出现由初末谱（实或纯虚）与重叠条件共同决定：初态纯虚、末态为实的动量区间自动满足双正交条件，同一淬火在自归一约定下却可以只剩下孤立临界点。动力学临界相并非双正交描述所独有。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 8. Ultrahigh-Q resonances from stabilized exceptional points
Haydar Sahin · Fatih Ozaydin · Zhuo Bin Siu · Shuhan Yang · Md. Saddam Hossain Razo · S. M. Rafi-Ul-Islam · Ramy El-Ganainy · Hyunsoo Yang · Jian Feng Kong · Ronny Thomale · Şahin K. Özdemir · Mansoor B. A. Jalil · Ching Hua Lee · [arXiv:2611.38155](https://arxiv.org/abs/2611.38155) · cond-mat.mes-hall · new

**为何相关：** 用拓扑能隙稳住 PT 格子中央例外点，使增益涨落转向频率而非线宽，室温分立元件电路达到 $Q=3.2\times 10^5$——非厄米拓扑 × 超高 $Q$ 传感。

要点：超高 $Q$ 以往依赖材料纯净或低温。作者把增益格与损耗格按 $\mathcal{PT}$ 对称耦合，利用拓扑能隙中的中央例外点，把增益涨落导向共振频率移动而非线宽展宽。用同一类室温分立 LC 节点对比：无增益 $Q=88$，单节点加增益 $0.78\times 10^3$，PT 二聚体 $1.82\times 10^4$，两个 16 节点 SSH 环构成的拓扑 PT 格子在约 $198.55\,\mathrm{kHz}$ 达到 $Q=3.2\times 10^5$，线宽约 $0.6\,\mathrm{Hz}$。缺能隙的同样几何则没有这一稳健性。超高 $Q$ 由此成为可重构的网络能带性质。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 9. A Lieb--Mattis theorem for Liouvillian decay spectra of isotropic spin jumps
Daoguang Li · Kaixiang Lu · Mingdi Xu · Xiang-Ping Jiang · Lei Pan · [arXiv:2611.41172](https://arxiv.org/abs/2611.41172) · quant-ph · new

**为何相关：** 把 Lieb--Mattis 排序推广到各向同性自旋跳跃的 Liouvillian 衰变谱，把微观噪声关联映射为算符空间交换磁体——开放多体 × 对称性定理。

要点：把封闭系统的 Lieb--Mattis 谱排序推广到开放系统的 Liouvillian 衰变边。跳跃算符是局域自旋的实线性组合，其 Gram 矩阵在算符空间定义交换磁体；守恒张量秩固定自旋长度，连通 Marshall 符号结构在子晶格失衡阈值之上排列衰变边。可分两自旋态可通过局域关联读取层级；自旋 $1/2$ 链上出现 Haldane 结构的衰变模，受挫可在 $\pi$ Berry 相位区内反转单态–三重态衰变次序。微观噪声关联因此可以被设计成保护长寿命通道的算符空间磁体。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 10. jVMC 2.0: A modular and scalable library for neural quantum states
Massimo Solinas · Sven Benjamin Kožić · Wladislaw Krinitsin · Jonas B. Rigo · Noe Salmeron · Markus Schmitt · [arXiv:2611.41541](https://arxiv.org/abs/2611.41541) · quant-ph · new

**为何相关：** 重写面向大规模模拟的神经网络量子态变分蒙特卡洛库 jVMC 2.0：模块化接口、多 GPU 分片与混精度，并示范 $J_1$--$J_2$、量子点电子与 $10\times 10$ 二维淬火——NNQS 基础工具。

要点：jVMC 2.0 从底层按大规模模拟重写这套 JAX 上的神经网络量子态变分蒙特卡洛库。模块包括变分态、采样器、算符、目标函数、步进器、优化器与求解器，新组件只需实现薄接口即可继承多 GPU/多节点分片、批处理与显存管理；SR/MinSR/TDVP 的线性系统用 JAXMg 分布式求解，并支持混精度、连续空间、费米子、对称性投影以及自回归/变压器架构。基准接近线性扩展，示例覆盖阻挫 $J_1$--$J_2$、二维量子点电子，以及大至 $10\times 10$ 的二维横场 Ising 淬火。库以 MIT 许可开源；POVM 开放系统支持等仍在规划中。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 11. Quantum teleportation enhanced optical displacement sensing
Mateusz Kicinski · Clémentine Rouvière · Benjamin Lundgren Larsen · Jonas S. Neergaard-Nielsen · Ulrik L. Andersen · [arXiv:2611.39937](https://arxiv.org/abs/2611.39937) · quant-ph · new

**为何相关：** 用时分复用连续变量簇态实验实现基于隐形传态的光学位移多次通过计量，相对经典极限最大提升 $(13.4\pm 2.2)\%$——量子传感 × 纠缠资源。

要点：用量子隐形传态在连续变量时分复用簇态上实现光学位移的多次通过计量。两台 OPO 产生正交压缩真空（时间箱 $308\,\mathrm{ns}$），经延迟干涉连成一维簇，位移在连续时间模上积累，最多五次传态（$M=6$ 次相互作用）。灵敏度在 $M=2$–$5$ 低于重复单次测量的经典极限 $1/\sqrt{M}$，相对提升在 $M=2$ 时最大，为 $(13.4\pm 2.2)\%$，随后被有限压缩、损耗与相位噪声吃掉，约在 $M=6$ 回到经典线。除 $M=3$ 外数据与模型一致，位移估计保持无偏。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 12. Universal Magnetic Scaling of the Quantum Metric: Implications for the Magneto-Optical Voigt Effect
Yongpan Li · Cheng-Cheng Liu · [arXiv:2611.41494](https://arxiv.org/abs/2611.41494) · cond-mat.mtrl-sci · new

**为何相关：** 给出量子度规随磁序标度的普适选择定则：通常为面内磁序的二次项，三度格子在出平面分量近乎固定时可出现线性项，并由磁光 Voigt 效应的共转/半角反转来区分——量子几何 × 磁光响应。

要点：贝里曲率与磁化同属时间反演奇的轴矢量，可线性耦合；量子度规是时间反演偶的，其磁标度此前不清楚。作者由转动对称与时间反演给出选择定则：在四度、六度格子以及纯面内磁序的三度格子中，面内度规对磁序的领先贡献是二次的；若三度格子的出平面分量大且几乎固定，则可出现与小面内分量成线性的非常规标度。两种标度通过对称光学电导进入磁光 Voigt 效应，并分别表现为与面内磁序共转，以及按转角一半反向转动。紧束缚计算验证两个区，反铁磁双层 $\mathrm{CrI_3}$ 提供线性区的第一性原理实例。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---
