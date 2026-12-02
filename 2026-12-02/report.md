# 12/2 arXiv 兴趣摘要（工作日）

扫了今晚新上线的 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。公告页标注 **Wednesday, 2 December 2026**，是常规周三批次（约周一 14:00–周二 14:00 ET 的投稿，周二 20:00 ET 公布）。新投稿：cond-mat 106、quant-ph 101、hep-th 47、math-ph 13、cs.LG 189、stat.ML 14（交叉与替换未计入）。已排除此前已荐的 559 篇。本日主题较集中的有：用光开关、压电读出的反常霍尔效应来诊断二维 $d$ 波交错磁，圆偏振光驱动下非传统磁体的自旋空间群分类，以及能隙闭合处例外点临界性超出单个中心荷的场论结构。此外还有原子间自旋轨道耦合如何改写 Floquet 自旋劈裂与拓扑转变路径、反交错磁中磁振子媒介的节点拓扑超导、手性极性二维卤化物里的 $d$ 波交错磁与磁手性劈裂、非局域关联如何破坏交错磁序、用神经网络量子态认证反绝热驱动、混态拓扑不变量、开放系统局域纯化密度算符的规范优化压缩、多体计量的统一框架，以及借助非厄米解析延拓刻画的半整数非阿贝尔拓扑绝缘体。按兴趣锚点筛了 **12 篇**（全部为新投稿；未收交叉或替换稿；跳过假阳性或弱相关如粘性流体 PDE 的 Dyson–Carleman 电路、量子处理器数字孪生、高分子缠结长度、空腔流或 Allen–Cahn 等工程 PINN，以及纳米 SQUID 针尖器件工艺；近邻但未再拉长名单的还有监测量子多体中测量记录的流体力学、用资源计数把表观超海森堡标度收回到海森堡极限、笼目格子理想陈带的对称性唯一性、阻挫蜂窝磁体上的自发陈绝缘体，以及马尔可夫开放系统生成元的识别等）。本日用户机 Zotero 离线，仅对缓存的 arXiv ID 列表（187，约 10/30）做只读核对：**短名单无同 ID**；主题近邻未逐条标注。

**建议先翻这三篇：**
1. **Optopiezo-anomalous Hall effect: Diagnosing altermagnets** —— 提出光开关、压电读出的反常霍尔指纹（OPAHE）：二维 $d$ 波交错磁与共线反铁磁在无净磁化、Néel 矢量垂直平面时都没有普通反常霍尔，这一响应却可以把二者分开——交错磁 × 光电/应变输运诊断。
2. **Symmetry Theory of Floquet Unconventional Magnets** —— 建立圆偏振光改写自旋空间群的系统框架，把受驱共线反铁磁分成四类，并在 $i$ 波交错磁中给出螺旋性可控的谷与费米面重构——Floquet × 非传统磁对称。
3. **Exceptional-point criticality beyond the central charge: Logarithmic, Galilean, and Schrödinger field theories** —— 讨论能隙闭合处带例外点的自由费米链，说明单个中心荷不够用，并把对数关联、纠缠熵系数与 Jordan 块结构对应起来——非厄米例外点 × 纠缠/临界场论。

---

### 1. Optopiezo-anomalous Hall effect: Diagnosing altermagnets
Mohsen Yarmohammadi · James K. Freericks · Jairo Sinova · [arXiv:2612.02414](https://arxiv.org/abs/2612.02414) · cond-mat.mtrl-sci · new

**为何相关：** 提出光开关、压电读出的反常霍尔指纹（OPAHE），用来把二维 $d$ 波交错磁与共线反铁磁区分开——交错磁 × 光电/应变输运诊断。

要点：二维 $d$ 波交错磁与共线反铁磁都无净磁化；Néel 矢量垂直平面时也没有普通反常霍尔，单靠输运不好分辨。作者提出 optopiezo-anomalous Hall effect：在 Rashba 薄膜中用相位锁定的 $\omega$ 与 $2\omega$ 光泵浦，剪切应变会改变通电样品的霍尔电压。连续模型在 $1/\omega$ 领头阶下，双频光只在 $d$ 波交错磁中打开 OPAHE，反铁磁中仍为零；平面 $g$ 波、$i$ 波交错磁则单束光就够。精确格子模型中，单束相对晶轴倾斜的线偏光已足以让交错磁出现 OPAHE，而反铁磁响应精确为零；双频下反铁磁响应有限，但大约小一个光子能量与带宽之比。该信号对电流线性，并锁定于应变与光泵，不同于 Berry 曲率偶极的非线性霍尔。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 2. Symmetry Theory of Floquet Unconventional Magnets
Jiayu David Cao · Yuntian Liu · Igor Zutic · [arXiv:2612.01188](https://arxiv.org/abs/2612.01188) · cond-mat.mes-hall · new

**为何相关：** 建立圆偏振光驱动下自旋空间群被改写的系统框架，把 Floquet 工程做成一类新的非传统磁体——Floquet × 交错磁/非传统磁对称。

要点：非传统磁体的输运与磁电响应受自旋空间群约束，周期驱动可以改写这些约束。作者给出圆偏振光引起对称性破缺的 SSG 分类，把受驱共线反铁磁分成四类，并据此约束自旋–动量锁定与反常霍尔。在 $i$ 波交错磁中，螺旋性可控制谷劈裂，并选择性地重塑自旋分辨费米面，从而光学操控谷自由度。还发现一种电极化随 Néel 矢量反转的磁电耦合，使电极化与反铁磁序一一对应。这些对称性预言由模型哈密顿计算支持。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 3. Exceptional-point criticality beyond the central charge: Logarithmic, Galilean, and Schrödinger field theories
Ipsita Mandal · [arXiv:2612.00922](https://arxiv.org/abs/2612.00922) · hep-th · new

**为何相关：** 讨论能隙闭合处带例外点的自由费米链，说明单个中心荷不够用，并把纠缠熵、对数关联与 Jordan 块结构对应起来——非厄米例外点 × 纠缠/临界场论。

要点：分数幂色散是带 Jordan 块的局域多带模型的单带残余，因而对自由理论严格。动力学指数由 Puiseux 指数决定，Jordan 结构决定是否出现对数关联。线性色散给出相对论型对数理论（最简情形是带复速度的辛费米子），其两个 Virasoro 代数收缩到快度为零的 Galilean 共形代数；平方根色散具有把位置当作时间的 Schrödinger 对称，更高阶则往往只剩尺度不变性，这两类都没有 Virasoro 代数。纠缠熵依赖于无界关联矩阵的正则化，其对数系数由例外点两侧填充子空间的主夹角决定；环上 Casimir 能给出替代中心荷的普适复振幅。非解析色散带来关联的非局域与单边性，对数与维度阶梯则来自 Jordan 结构。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 4. Interatomic Spin-Orbit Coupling Controls Floquet Spin Splitting and Multiple Topological Transitions
Runhan Li · Ying Dai · Chengwang Niu · Maia G. Vergniory · [arXiv:2612.00705](https://arxiv.org/abs/2612.00705) · cond-mat.mes-hall · new

**为何相关：** 指出原子间自旋轨道耦合在平衡态往往次要，却能在圆偏振驱动下主导 Floquet 自旋劈裂并改写拓扑转变路径——Floquet × 自旋轨道 × 拓扑。

要点：用扩展 Slater–Koster 形式为翘曲蜂窝单层同时纳入在位与原子间自旋轨道耦合。圆偏振光下，高阶拓扑绝缘体可依次进入 $|C|=1$ 与 $|C|=2$ 的陈绝缘体，而量子自旋霍尔绝缘体则直接进入 $|C|=2$。在位 SOC 主要决定平衡拓扑；原子间 SOC 能显著增强光致自旋劈裂并改变路径。对称性约束的 Floquet $k\cdot p$ 显示：在弱 SOC、$1/\Omega$ 领头阶下，仅在位 SOC 的自旋劈裂出现在二次，原子间 SOC 在一次就已出现。Bi 与 SbBi 单层的第一性原理计算再现了这两条路径。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 5. Enhancement of magnon-mediated nodal topological superconductivity in antialtermagnets
Kristian Mæland · Björn Trauzettel · [arXiv:2612.00165](https://arxiv.org/abs/2612.00165) · cond-mat.supr-con · new

**为何相关：** 在反交错磁（奇宇称波磁体）中讨论磁振子媒介的本征超导，得到节点 $d$ 波配对与边缘 Majorana 平带——补偿磁序 × 拓扑超导。

要点：奇宇称波磁体有非简并的自旋劈裂能带，非相对论劈裂大，意味着强电子–磁振子耦合。非共线基态使自旋不再是好量子数，配对出现单态–三重态混合。费米面穿过第一布里渊区边界时可出现无自旋费米子，临界温度因而增强。小动量转移的有效相互作用是排斥的，给出时间反演对称的节点 $d$ 波配对。二维方格子上的共面磁序实现反交错磁；保留子晶格自由度后，子晶格间配对使能隙函数反周期，节点拓扑非平庸，边缘出现 Majorana 平带。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 6. Chiral polar d-wave altermagnets with magnetochiral spin splitting in two-dimensional hybrid metal halides
Palanichamy Gayathri · Biplab Sanyal · Jonas Fransson · [arXiv:2612.01564](https://arxiv.org/abs/2612.01564) · cond-mat.mtrl-sci · new

**为何相关：** 预言一族同时具有手性、极性与 $d$ 波交错磁的二维杂化金属卤化物，并给出由对映体选择的磁手性自旋劈裂——交错磁材料设计。

要点：由手性极性层状钙钛矿（空间群 $P2_1$）衍生的二维杂化金属卤化物中，层内两个金属离子只被 $2_1$ 螺旋轴相联系，因而层内 Néel 序是 $d$ 波交错磁。对 Mn、Fe、Co、Ni 的溴/氯化物，这是七种共线序中的基态，层间耦合可忽略；Cu 化合物则为铁磁。交换起源的自旋劈裂在 Mn 溴化物中可达 $62\,\mathrm{meV}$。自旋轨道耦合再叠加由各金属 Néel 矢量决定方向的非互易能带移动。晶体手性控制劈裂：两个对映体在每个面内波矢处的交错磁劈裂相反，加上自旋轨道耦合后，自旋纹理或非互易移动也对映相反，即磁手性效应。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 7. From symmetry-preserving spin fluctuations to altermagnetism-breaking magnetic order
Evgeny A. Stepanov · [arXiv:2612.01456](https://arxiv.org/abs/2612.01456) · cond-mat.str-el · new

**为何相关：** 表明非局域关联可以在不破坏对称性的涨落阶段之后，最终给出与交错磁不相容的磁有序——交错磁 × 强关联。

要点：库仑相互作用本身保持自旋群对称，通常只期望关联重整交错磁而非摧毁它。作者在实现相互作用驱动交错磁的最小两轨道 Hubbard 模型中，发现沿正交晶向、波矢依赖轨道的强非公度磁涨落：它们在顺磁相强烈重塑谱函数，但仍保持交错磁对称。降温后涨落驱动自旋密度波不稳定性，轨道间局域自旋关联由弱反铁磁翻转为强铁磁，这种平行排列与交错磁所依赖的轨道间自旋补偿不相容。即使没有通常偏向平行自旋的 Hund 耦合，非局域关联本身也可以促成这一竞争序。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 8. Hybrid Remez-Chebyshev FFNN-VMC framework for adiabatic gauge potentials
Yichi Zhang · Xu Zhao · Xinbo Li · Haozhe Wang · Min Feng · Ruyue Guo · Ximo Wang · [arXiv:2612.01471](https://arxiv.org/abs/2612.01471) · quant-ph · new

**为何相关：** 把加权 Remez–Chebyshev 滤波与神经网络量子态、变分蒙特卡洛结合起来，为有限时间反绝热制备提供可认证的误差界——神经网络波函数 × 绝热控制。

要点：有限时间反绝热制备需要同时控制近似、初态与传播误差。作者给出连续时间泄漏与充分阶界限，并在有限尺寸上把加权 Remez 滤波与解析截断区分开。对指定的开铁磁 Ising 路径（带正纵向场），他们证明切键族全程有一致能隙，并在解析 Chebyshev 驱动、精确基态初态与固定时长下给出与链长无关的末态局域迹距离界。用演化的矩阵乘积态加固定宽度神经修正的认证构造，在所述资源日程下给出依概率的局域收敛，键维可调。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 9. A Mixed-state Topological Invariant
Timothy H. Hsieh · Isaac H. Kim · Shengqi Sang · Zijian Song · [arXiv:2612.00971](https://arxiv.org/abs/2612.00971) · quant-ph · new

**为何相关：** 为部分混态物相引入一个拓扑不变量，并证明它在对输入态局域可逆的常深度量子通道下不变——开放/混态 × 拓扑。

要点：纯态拓扑相的不变量不能直接搬到混态。作者构造一个可刻画某些混态物相的拓扑不变量，证明它在对输入态局域可逆的常深度量子通道下保持不变，并说明局域可逆也是该量不变的必要条件。公开摘要较短，细节需看正文，但这正是把拓扑诊断从纯态推进到开放系统混态的一步。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 10. Gauged optimization of locally purified density operators
Yilun Yang · Runze Chi · Hao-En Li · Lin Lin · [arXiv:2612.01220](https://arxiv.org/abs/2612.01220) · quant-ph · new

**为何相关：** 提出 GOLDEN，通过联合优化局域纯化与辅助规范来压缩混态表示，用于开放系统的经典模拟——开放系统 × 张量网络/纯化。

要点：模拟开放系统需要压缩混态，又要保持正定。局域纯化密度算符（LPDO）引入辅助自由度以保持正定性，但压缩必须迁就这一结构。GOLDEN 联合优化纯化及其辅助规范。在含噪量子线路与耗散冷却中，它优于已有 LPDO 压缩和直接矩阵乘积算符演化，且在较小辅助维数下全程保持正定。据此可以显式模拟非可积链中制备 Gibbs 态的系统–浴动力学，为实验提供经典基准。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 11. Universal Theoretical Framework for Quantum Many-body Metrology: Entanglement, Non-linearity, Criticality and Dynamics
Wenkui Ding · [arXiv:2612.01163](https://arxiv.org/abs/2612.01163) · quant-ph · new

**为何相关：** 给出多体量子计量的统一框架，把纠缠制备、非线性、临界性与动力学传感方案放到同一组不等式下——量子传感 × 多体纠缠。

要点：通过分析由参数依赖哈密顿量支配的动力学传感，把调用不同量子资源的协议联系起来。一组严格不等式把一般动力学传感连到两步 Ramsey 干涉（由非线性哈密顿量制备纠缠探针），并揭示突然淬火传感与基态重叠方案的内在联系。一个 no-go 定理给出非线性哈密顿量在动力学协议中产生量子增强灵敏度的精确条件。最后把理论用到量子相变体系，重新审视基于临界性的计量，并厘清临界性在量子优势中的角色。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 12. Half-integer non-Abelian topological insulators
Hanchao Wu · Huisheng Xu · Luqi Yuan · Liang Jin · [arXiv:2612.01899](https://arxiv.org/abs/2612.01899) · cond-mat.mes-hall · new

**为何相关：** 在缺少反演等对称时引入半整数非阿贝尔拓扑相，并用非厄米解析延拓说明其几何起源与能隙分辨的体边对应——非厄米方法 × 非阿贝尔拓扑。

要点：有反演或相关组合对称时，整数非阿贝尔拓扑已经比较清楚；没有这些对称时，缠结能带的几何相位往往不量子化，进展受限。作者把一个哈密顿量与其反演对应体放到同等地位，发现对应能带的几何相位满足量子化和规则，联合描述给出整数值拓扑，而单独一个哈密顿量可以呈现与未配对边态相联系的半整数拓扑。通过非厄米解析延拓揭示半整数拓扑的几何起源，并建立按能隙预言边态数目的体边对应。在可调多带格子模型中展示边态局域切换、依赖排列的界面现象，以及时间界面散射作为转变信号。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*
