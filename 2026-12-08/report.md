# 12/8 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。公开的 new 列表页仍标注 **Monday, 7 December 2026**，而且页面缓存偏旧；同一时段的元数据日期戳已经是 **2026-12-08**，并出现一批编号高于周一清单上限（2612.07984）的论文。本日按这批 **Tuesday, 8 December 2026** 条目筛选，不重复周一已荐内容。按主分类计，这批新投稿大约是：cond-mat 168、quant-ph 118、hep-th 33、math-ph 21、cs.LG 304、stat.ML 27（交叉另计：cond-mat 42、quant-ph 39、hep-th 39、math-ph 65、cs.LG 257、stat.ML 46）。已排除此前已荐的 607 篇。

本日交错磁与 Floquet 都比较醒目：三维向列型交错磁的拓扑缺陷被完整分类；交错磁–超导杂化里，Néel 矢量取向可以改写 Majorana 边缘模的手性与零能交叉数目；还有一篇追问交错磁的自旋劈裂是否真的不同于铁磁。Floquet 方面，驱动 Kerr 谐振器环把光子数相干地映射到位置，另一篇用光移位和锯齿调制直接整形 Floquet 能带。非厄米与传感则有：同一非厄米哈密顿量的不同扩张如何限制传感精度；单子格在位势诱发的临界趋肤效应；以及腔拉曼传感里，光子计数比被动例外点结构更能碰到量子极限。神经网络量子态有一篇用准粒子拟设算大尺寸二维体系的谱函数。按兴趣锚点筛了 **12 篇**（11 篇新投稿、1 篇交叉；未收替换稿）。本日用户机 Zotero 离线，仅对缓存的 arXiv ID 列表（187，约 11/25）做只读核对：**短名单无同 ID**。

**建议先翻这三篇：**
1. **Coherent Floquet Sorting of Fock States** —— 周期驱动的 Kerr 谐振器环把单光子、束缚光子对和三光子分别送到不同格点，实现无辅助比特的 Fock 态分拣——Floquet × 相互作用玻色子。
2. **Topological defects in altermagnets in three dimensions** —— 在三维连续向列型交错磁的朗道理论里，完整分类畴壁、涡旋、单极以及斯格明子、霍普夫子等拓扑缺陷——交错磁 × 拓扑缺陷。
3. **Néel-vector control of Majorana edge modes and transport in altermagnet-superconductor hybrids** —— 转动 Néel 矢量可反转一条零动量 Majorana 边缘模的手性，并把条带上的零能交叉从两个变成四个，体陈数不变——交错磁 × Majorana。

---

### 1. Coherent Floquet Sorting of Fock States
Borhan Ahmadi · Lei Du · Shabir Barzanjeh · [arXiv:2612.09319](https://arxiv.org/abs/2612.09319) · quant-ph · new

**为何相关：** 利用周期驱动只交换整数能量子、而束缚团簇的格点间能量变化随粒子数标度，把不同光子数扇区接到不同的有效输运网络上——Floquet × 相互作用玻色子。

要点：强相互作用玻色子以束缚团簇形式隧穿。作者在驱动的 Kerr 谐振器环上，把两条键相对驱动量子错开半个量子，使束缚对共振，而单光子和三光子不共振。从同一格点出发，单光子到第二格点，束缚对由可调合成磁通送到第三格点，三光子保持局域；三者到达目标的概率都高于 0.95，而单输入被动线性网络至多 0.131。无耗散时，不超过三光子的任意叠加映射保真度高于 0.95；计入典型超导电路耗散后平均保真度 0.88。分拣之后可在局域寻址各 Fock 分量，用于 0–3 光子的单次读出、近似的粒子数选择相位门，以及不同格点之间的纠缠。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 2. Topological defects in altermagnets in three dimensions
Ishaan U. Patel · Jeffrey C. Y. Teo · [arXiv:2612.08362](https://arxiv.org/abs/2612.08362) · cond-mat.str-el · new

**为何相关：** 对三维连续向列型交错磁做拓扑缺陷分类，覆盖自旋三重、四极与八极序——交错磁 × 拓扑缺陷。

要点：这类非常规磁序保持空间平移与反演，但破坏旋转与时间反演，在微扰极限下净自旋磁化为零。作者列出各有序相及其旋转稳定子群，并分类所有不能被连续消除的空间拓扑缺陷：畴壁、涡旋、单极，以及周期通量循环、斯格明子和霍普夫子纹理。文中解析并数值讨论了部分缺陷与纹理的能量稳定性，得到四极与八极交错磁中被束缚的自旋流涡旋的稳定解；若在朗道能量中加入特定拓扑项，则预言周期斯格明子与霍普夫子晶格。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 3. Néel-vector control of Majorana edge modes and transport in altermagnet-superconductor hybrids
Dawid Bugajewski · Tomasz Dietl · Jakub Tworzydło · [arXiv:2612.11006](https://arxiv.org/abs/2612.11006) · cond-mat.mes-hall · new

**为何相关：** 在二维 d 波交错磁–超导杂化中，把 Néel 矢量当作 Majorana 边缘模的调控参量，并给出输运签名——交错磁 × Majorana × 自旋轨道。

要点：交错磁兼有自旋劈裂能带与零净磁化，因而有望在不加外磁场时实现 Majorana 边缘模。作者考虑带各向异性跳跃、Rashba 自旋轨道耦合和近邻诱导 s 波超导的二维 d 波交错磁。转动 Néel 矢量可以反转一条零动量 Majorana 边缘模的手性，并在有限动量产生额外一对粒子–空穴相关的零能交叉；条带上的零能边缘交叉由两个变为四个，而体仍有隙、陈数不变。弹道热导与电导中有相应迹象：一通道与两通道热导尺度之间的过渡、强方向性电响应，以及随 Néel 矢量取向的 Fabry–Pérot 型振荡。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 4. Implementation freedom in non-Hermitian quantum sensing
Yuan Liu · Ke-Mi Xu · Hong-Bo Sun · Linhan Lin · [arXiv:2612.08931](https://arxiv.org/abs/2612.08931) · quant-ph · new

**为何相关：** 指出非厄米量子传感器并不由哈密顿量单独决定，不同扩张（更大厄米系统上的幺正演化再加后选择）会改变成功概率，从而限制可达精度——非厄米 × 量子传感。

要点：同一非厄米哈密顿量可以有不同扩张，后选择态不变，但成功概率不同。对赝厄米量子比特传感，若同时记录后选择支与丢弃支，总经典费希尔信息满足下界，其中额外一项来自依赖参数的成功概率。若只记录后选择事件，条件费希尔信息有上界，由最大成功概率、一个度规因子以及相应厄米演化的量子费希尔信息给出。因此“如何实现”本身成为非厄米量子传感里可设计的参数。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 5. Large scale spectroscopy of quantum matter with quasiparticle neural quantum states
Niccolò Baldelli · Filippo Vicentini · [arXiv:2612.08449](https://arxiv.org/abs/2612.08449) · cond-mat.str-el · new

**为何相关：** 为准粒子激发构造神经网络量子态拟设，从而计算大尺寸二维体系的谱函数——神经网络量子态 × 量子多体谱学。

要点：基态用 Vision Transformer 加 String Bond State 头表示。作者把哈密顿量投影到基态头部单个张量的切空间，由一个线性本征问题得到局域激发的能量与谱权重。方法在正方格子海森堡模型上验证到 $48\times 48$ 格点的动力学结构因子；三角格子算到 $N=1728$ 个自旋，并认为 $Y_1$ 点的磁振子位于连续谱边缘之上，提示其会衰变。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 6. Optimizing Topological Mode Transfer in NV Centers with Exceptional Points
Shaked Oz · Adi Pick · [arXiv:2612.10719](https://arxiv.org/abs/2612.10719) · quant-ph · new

**为何相关：** 讨论在氮–空位中心上实现围绕例外点的拓扑模式转移，并用捷径绝热与量子最优控制提高保真度——例外点 × 开放量子系统。

要点：例外点是瞬时本征谱的分支点，动态绕行可导致本征态交换或回到初态，取决于初态与绕行手性，作者称之为拓扑模式转移。Lindblad 系统里，绝热跟踪与例外点附近的相干损失互相牵制。文中先说明孤立例外点的形成机制，并指出它不限于 NV、也适用于三能级 Lindblad 系统。随后给出两条高保真路径：用无跃迁驱动得到解析捷径，并讨论协议时长与功率；以及用最优控制搜索脉冲，通过代价函数权重在保真度与鲁棒性之间折中。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 7. On-site potential induced non-Hermitian criticality and skin mode modulation
Li Wang · Xiuxiu Wang · Shu Chen · [arXiv:2612.10585](https://arxiv.org/abs/2612.10585) · quant-ph · new

**为何相关：** 证明任意弱的、只加在一个子格上的均匀在位势，也能诱发临界非厄米趋肤效应，并在有限尺寸里把趋肤模调到无标度局域或扩展态——非厄米趋肤效应。

要点：临界非厄米趋肤效应表现为热力学极限下本征能量的突变，以及有限尺寸中的无标度局域，通常由两个趋肤局域长度不同的子系统耦合触发。这里的梯子由两条相同的互易链加非厄米链间耦合构成。热力学极限下，开边界谱从无在位势时的线状突变为有在位势时的环状。有限尺寸下，弱在位势使开边界谱与广义布里渊区明显依赖尺寸；作者给出临界尺寸 $L_c$ 的解析式，并用平均逆参与比验证：只有系统尺寸超过 $L_c$ 才出现无标度局域。连续改变在位势，还可把有限尺寸趋肤模调到无标度局域态和扩展态。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 8. Topologically protected bulk-boundary entanglement: Monitored edge of a Chern insulator
Haoyu Guo · Chao-Ming Jian · Matthew S. Foster · [arXiv:2612.08193](https://arxiv.org/abs/2612.08193) · cond-mat.mes-hall · new

**为何相关：** 在二维自由费米子陈绝缘体的边界做密度监测，发现任意弱监测就会使拓扑相中的体–边纠缠相对基态发生跃变——纠缠 × 拓扑边缘。

要点：跃变来自测量诱导的边缘态分布函数的搅乱。快速监测会冻结晶体最外层，物理边缘模则在下一层重新形成。对外层监测更强时，有效边缘模反而被更弱地监测，因此在高测量极限下，若边界层包含最外两行，仍出现同样的体–边纠缠跃变。计算用到精确边界格林函数、有效非线性 sigma 模型，以及对被监测费米子的微观数值。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 9. Geometric engineering of Floquet bands in driven systems
Giuseppe Bevilacqua · Michele Burrello · Sandro Wimberger · Luca Lepori · [arXiv:2612.10562](https://arxiv.org/abs/2612.10562) · quant-ph · new

**为何相关：** 在双频驱动的二能级系统中，用缓慢调制的光移位加锯齿调制直接控制 Floquet 能带形状，而不依赖拓扑不变量——Floquet × 能带几何。

要点：两个驱动频率下的拓扑 Floquet 能带会在两个驱动之间产生量子化能量泵浦，但两带等占据时（加热或制备不完美时常见）泵浦抵消。作者在光学拉曼 Λ 方案中，让同等作用于两个原子能级的缓慢光移位破坏有效粒子–空穴对称；再配合通过快速复位可控地破坏绝热性的锯齿调制，使与较慢驱动的能量交换由调制幅度连续设定。文中在快驱动的绝热区内和区外、对纯态与混态初始条件给出刻画。两带等占据（无穷温度密度矩阵）时，锯齿斜坡期间交换的能量在复位时归还；其他初态则每个周期有净的、依赖状态的能量交换，并给出闭合表达式。方案面向超冷原子或囚禁离子的简单光学设置，不引入实空间晶格。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 10. Is the Spin Splitting in Altermagnets Really Different from That in Ferromagnets?
Joo Yull Rhee · [arXiv:2612.09988](https://arxiv.org/abs/2612.09988) · cond-mat.str-el · new

**为何相关：** 用子格极化区分两种“自旋劈裂”，认为交错磁动量依赖劈裂并不是一种新的自旋劈裂，其大小可由非磁计算预期——交错磁。

要点：交错磁净磁矩为零，但能带有动量依赖的自旋劈裂，通常被理解成自旋简并的解除。作者在 $\mathrm{KRu_4O_8}$、$\mathrm{RuO_2}$、$\mathrm{MnF_2}$ 和 $\mathrm{MnTe}$ 中发现，同一动量上的自旋向上与向下态来自不同磁性子格。真正的自旋劈裂只是同一格点上的交换劈裂，它随局域磁矩线性增长，形式与铁磁相同。交错磁劈裂则是两个子格能带之间的能量差；这个差在非磁相里已经存在，由两个子格环境的各向异性设定。交换只是给两条能带贴上相反的自旋标签，劈裂并不随交换超出该各向异性而继续增大。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 11. Photon counting sets the visible-port quantum limit of spontaneous cavity Raman sensing
Carolle Tchodimou · Jean-Pierre Tchapet Njafa · Serge Guy Nana Engo · [arXiv:2612.09060](https://arxiv.org/abs/2612.09060) · quant-ph · new

**为何相关：** 在相同资源下比较被动例外点、非互易级联与中红外辅助通道，结论是它们并不比优化后的厄米腔给出更高的费希尔信息；真正拉开差距的是是否做光子计数——量子传感 × 例外点。

要点：作者在线性化高斯模型中，对等离子体纳米间隙里的联苯-4-硫醇分子估计振动频率移动，并匹配光学输出、探测效率与单声子占据上限。从弱到强光力耦合，被动例外点、非互易级联和未泵浦中红外结构都没有超过优化厄米腔的费希尔信息，只在退耦的厄米极限达到参考界。对带独立热库和均匀分子阻尼的被动线性网络，被动耦合构成凸的洛伦兹混合，被单系综可见端口极限界定。测量统计决定弱耦合灵敏度：零差与外差正交读出会有随耦合四次方标度的本振真空噪声惩罚；频率分辨的斯托克斯与反斯托克斯光子计数则去掉真空噪声，恢复二次标度，费希尔信息提高近五个数量级（$8.3\times 10^4$），在 60 nW 腔内功率、1 s 内分辨 $2.6\times 10^{-3}\,\mathrm{cm}^{-1}$ 的移动。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 12. Adaptive Physics-Informed Neural Networks
Assaf Zimand · Shai Dekel · [arXiv:2612.08615](https://arxiv.org/abs/2612.08615) · math.NA · cross

**为何相关：** 在训练过程中按解的局部复杂度自适应分配网络容量，而不是事先固定 PINN 结构——物理信息神经网络。

要点：标准 PINN 通常事先选定固定结构，只优化权重；当目标解在时空区域上的复杂度变化很大时，这种结构可能低效。作者借鉴自适应区域分解，并以非线性逼近理论为依据，在训练中调整网络结构。在 Burgers、非线性薛定谔、Allen–Cahn、KdV 和 Kuramoto–Sivashinsky 方程上，该方法得到更省参数的模型，精度与标准固定结构 PINN 相当或更好。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*
