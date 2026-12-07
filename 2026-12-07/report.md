# 12/7 arXiv 兴趣摘要（工作日）

扫了今晚新上线的 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。公告页标注 **Monday, 7 December 2026**，是常规周一批次（约周四 14:00–周一 14:00 ET 的投稿，周日 20:00 ET 公布）。新投稿：cond-mat 111、quant-ph 77、hep-th 40、math-ph 7、cs.LG 128、stat.ML 10（交叉与替换未计入）。已排除此前已荐的 595 篇。本日非厄米方向相当集中：虚矢量势给出量子度规的 Středa 型关系；周期驱动加周期耗散下，例外点在 ARPES 中并不等于峰的合并；非线性自洽让两模系统也能做非阿贝尔谱辫；互易非厄米电路把自旋扇区路由到不同角落；周期边界下非厄米 $\mathbb{Z}_N$ 钟链的自对偶点落在扩展临界相内；还有对称性决定的非厄米狄拉克锥压扁、混态提升 Berry 相位，以及两体损失的 Lindblad 阶梯重整。交错磁方面，单层钙钛矿的八面体转动与倾斜被用来分别实现 g 波与 d 波，并可用应变在二者之间切换。神经网络波函数有一篇用神经网络量子态计算 1+1 维标量格点场论的低能谱与实时演化；传感与拓扑则分别有不包围读出端口的损耗补偿腔，以及在量子处理器上做门基 Majorana 编织并讨论拓扑 transmon 实现。按兴趣锚点筛了 **12 篇**（11 篇新投稿、1 篇交叉稿；未收替换稿；跳过假阳性或弱相关如量子生物技术综述、阻抗谱 DRT 的物理信息网络、FeNAND 保留特性的神经算子、弱可压欧拉方程的 AP-PINN、海洋涡旋预报、宇宙学 Parke–Taylor 的关键词误伤、磁电天线中的钉扎、主动颗粒的空间玻璃时间晶体、用大模型改写 ADAPT-VQE，以及霍金辐射里的 exceptional 角通道等；近邻但未再拉长名单的还有占据选择输运制备明亮非经典稳态、双量子比特拍频复活传感、量子自旋霍尔约瑟夫森结的 $4\pi$ 微波谱、Lifshitz 点附近的 Majorana 局域化、螺旋链中的轨道 Rashba–Edelstein、用增益预报混合量子 PINN 在真机上的失效、QSGW 下的本征反常霍尔/能斯特，以及腔磁振子压缩等）。本日用户机 Zotero 离线，仅对缓存的 arXiv ID 列表（187，约 11/25）做只读核对：**短名单无同 ID**；主题近邻未逐条标注。

**建议先翻这三篇：**
1. **Quantum geometry from non-Hermitian gauge fields: A Středa-type relation for the quantum metric** —— 把虚矢量势（非互易跳跃）当作非厄米规范场，给出量子度规的 Středa 型关系，用密度的静态响应来读出多体量子几何——非厄米规范场 × 量子几何。
2. **Periodic Driving with Periodic Dissipation: Signatures of Floquet Exceptional Points in ARPES Spectra** —— 给出周期驱动且与周期耗散耦合的两带系统的精确周期稳态格林函数，并指出例外点在 ARPES 谱中的判据并不等于峰的合并——Floquet 例外点 × 光电子谱。
3. **Structural Control of Altermagnetic Wave Symmetry in Two-Dimensional Perovskites** —— 给出单层钙钛矿中八面体转动与倾斜如何分别支持 g 波与 d 波交错磁，并用应变实现相变——交错磁 × 二维钙钛矿结构调控。

---

### 1. Quantum geometry from non-Hermitian gauge fields: A Středa-type relation for the quantum metric
Nathan Goldman · Baptiste Bermond · [arXiv:2612.07854](https://arxiv.org/abs/2612.07854) · cond-mat.mes-hall · new

**为何相关：** 把虚矢量势（非互易跳跃）当作非厄米规范场，给出量子度规的 Středa 型关系，用密度对虚规范场的静态响应来读出多体量子几何——非厄米规范场 × 量子几何。

要点：普通 Středa 公式用密度对磁场的响应读出陈数；这里证明量子度规作为 Berry 曲率的对称对应物，可由虚矢量势 $\boldsymbol{\kappa}$（可通过非互易跳跃实现）以类似方式读出：局域密度响应为 $\delta n=-2\bar g_{ab}\,\partial_a\kappa^b$。这与极化对均匀虚规范场的响应 $\partial P^a/\partial\kappa^b=2\bar g_{ab}$ 一致，并与实规范场一起构成量子几何张量反对称/对称部分的统一线性响应框架；关系对相互作用系统精确成立，并连接到频率积分的光学电导。无旋虚规范场不改变能谱，其效应只体现在非厄米哈密顿量的右基态中，而该态可通过绝热打开规范场来制备。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 2. Periodic Driving with Periodic Dissipation: Signatures of Floquet Exceptional Points in ARPES Spectra
Zhenlin Zhang · Enrico Perfetto · Gianluca Stefanucci · [arXiv:2612.07196](https://arxiv.org/abs/2612.07196) · cond-mat.mtrl-sci · new

**为何相关：** 给出周期驱动且与周期耗散耦合的两带系统的精确周期稳态格林函数，并指出例外点在 ARPES 谱中的判据并不等于峰的合并——Floquet 例外点 × 光电子谱。

要点：作者对驱动两带系统耦合到独立及相位相干 Lindblad 库，导出推迟与 lesser 格林函数的精确周期稳态解。例外点处复极点与本征矢量合并，但总谱函数的导带仍可以保持双峰。光电子谱探测的是占据谱权重，还依赖于电子布居。在固定总展宽下改变注入与移除速率，非厄米生成元、例外点乃至总谱函数都可以保持不变，而占据导带谱却可以在同一例外动量处由单峰变为双峰，且该动量处的总占据不变。因此仅靠峰的数目或劈裂并不能可靠地指认例外点，需要结合动量与能带分辨的线形、线宽和占据效应。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 3. Structural Control of Altermagnetic Wave Symmetry in Two-Dimensional Perovskites
Ke Ji · Yu Xie · Xiaofan Shen · Junting Zhang · Milorad V. Milošević · [arXiv:2612.07963](https://arxiv.org/abs/2612.07963) · cond-mat.mtrl-sci · new

**为何相关：** 给出单层钙钛矿中八面体转动与倾斜如何分别支持 g 波与 d 波交错磁，并用应变在候选氧化物/氟化物中实现相变——交错磁 × 二维钙钛矿结构调控。

要点：交错磁把补偿磁化与动量依赖的自旋劈裂结合在一起。作者建立对称性规则：单层钙钛矿中，八面体转动支持 g 波交错磁，转动再耦合倾斜则可产生 d 波序。第一性原理计算在候选氧化物与氟化物中验证了这一规则，并预言应变驱动的相变：双轴应变可使 $\mathrm{Ca}_2\mathrm{MnO}_4$ 在 g 波与 d 波之间切换，更大的拉伸应变则偏向条纹反铁磁与铁磁。对所考虑的多层堆叠与磁构型，文中还给出交错磁劈裂得以保持的条件，从而把晶格畸变对称性确立为调控二维交错磁自旋劈裂的设计原则。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 4. Nonlinearity Enables Non-Abelian Spectral Braids in Non-Hermitian Two-Mode Systems
Jan Wingenbach · Mariusz Drong · Niels Konrad Hentschel · Nils C. Gerhardt · Stefan Schumacher · [arXiv:2612.07586](https://arxiv.org/abs/2612.07586) · cond-mat.other · new

**为何相关：** 证明非线性自洽可以让两模非厄米系统实现原本至少需要三根复本征值链的非阿贝尔谱辫——非厄米谱拓扑 × 非线性。

要点：非阿贝尔谱辫通常要求至少三条复本征值链，因此线性两模系统无法实现。作者表明，非线性自洽可以突破这一限制：两分量系统的四个定态谱分支能够支持不对易的纯辫操作，且净分支置换为零；机制依赖于不同非线性定态之间孤立的谱重合。此外，分支置换操作可以把谱缠绕在定态分支之间改道，在恢复原分支配置的同时扩大可及的纯辫子群。这些机制先在最小两模模型中确立，并在自旋极化激光模型中演示了非阿贝尔纯辫。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 5. Spin-position locking in a reciprocal non-Hermitian system
Shashwat Chakraborty · Samuel Panjwani · Yoonseok Hwang · Gaurav Bahl · Taylor L. Hughes · [arXiv:2612.06422](https://arxiv.org/abs/2612.06422) · cond-mat.mes-hall · new

**为何相关：** 在互易非厄米体系中用非厄米趋肤效应把对易自旋扇区路由到不同角落，实验上在拓扑电路中实现自旋–位置锁定——非厄米趋肤效应 × 自旋路由。

要点：厄米体系里对自旋、谷等内部自由度的操控通常靠能带设计或外场。这里证明互易非厄米系统可以把不同内部扇区映射到空间可分辨的输出。作者在实现对易自旋 Rashba（CSR）模型的拓扑电路中实验观察到这一效应：机制来自厄米 CSR 模型的电荷–自旋混合反常，局域的类电荷驱动激发对易自旋扇区，再由非厄米趋肤效应把它们路由到不同角落，形成自旋扇区与局域角落一一对应的自旋–位置锁定。文中还把 CSR 模型推广到任意多个相互对易、可独立指定路由方向的内部自由度，作为互易非厄米解复用器的设计原则，并示范了用无源电路做模式识别。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 6. Non-Hermitian phase transition and critical phenomena in the $\mathbb{Z}_N$ chain
Dongchang Liu · Murray Batchelor · [arXiv:2612.07636](https://arxiv.org/abs/2612.07636) · cond-mat.stat-mech · new

**为何相关：** 刻画非厄米 $\mathbb{Z}_N$ 钟模型在周期边界下的相变与临界现象，自对偶点落在扩展临界相内，临界行为与厄米链不同——非厄米临界性 × 纠缠。

要点：作者在周期边界下计算基态能、能隙、保真度敏感度、序参与纠缠熵，系统刻画 $N=3,4$ 的相变。自对偶点位于分隔 $\mathbb{Z}_N$ 有序与无序相的扩展临界相内部，这与开放链及厄米钟模型中自对偶点即转变点不同；奇数 $N$ 时负耦合轴上还有第二个临界相。两个临界相中能隙按 $1/L$ 闭合，带电激发的虚部能量与系统尺寸无关，关联代数衰减且指数连续可调，有效中心荷 $c\approx 1$。转变指数与 $z=1/2$、$\nu=1$、$\alpha=1/2$ 相符，整体更接近把空间与虚时对调的 Pokrovsky–Talapov 转变，而与厄米钟链的临界行为不同。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 7. A symmetry-based principle for non-Hermitian Dirac cone flattening
Juan Pablo Esparza · Vladimir Juričić · [arXiv:2612.07977](https://arxiv.org/abs/2612.07977) · cond-mat.mes-hall · new

**为何相关：** 给出非厄米狄拉克锥压扁（速度为零）的对称性判据与调参计数，相当于损耗/非互易平台上的“魔角”条件——非厄米狄拉克锥 × 平带。

要点：厄米体系中把狄拉克锥速度调到零所需的参数个数由对称性决定；损耗与非互易平台同样需要这样的计数。作者证明：能带以独立本征态相交的非厄米狄拉克锥，当且仅当线性哈密顿量在每个动量方向上都幂零时才会被压扁，从而速度可以消失而线性跳跃项仍然有限。对称性决定调参条件数目：反向跳跃须独立于正向跳跃，或以允许两步返回振幅相消的方式与之关联；若像厄米性那样保持返回振幅为正，则速度矩阵必须为零。在子晶格对称与实跳跃块下，每个子晶格有 $2s$ 个轨道、跳跃方向独立时，压扁只需 $2s$ 个实条件而非 $4s^2$；CI 类的辛转置关系还会把两者再减半。文中还讨论了二次跳跃下的残余色散，并提议用可调非互易跳跃的蜂窝格子（如有源电路）来检验。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 8. Neural Quantum States for Scalar Lattice Field Theories
Daniel Knüttel · Christoph Lehner · Simon Pfahler · Tilo Wettig · [arXiv:2612.07905](https://arxiv.org/abs/2612.07905) · hep-lat · cross

**为何相关：** 用神经网络量子态在哈密顿量表述下处理 $1+1$ 维标量格点场论的低能谱与实时演化，绕开欧氏路径积分的符号问题——神经网络量子态 × 格点场论。

要点：欧氏路径积分在实时演化与有限重子密度下会遇到符号问题，哈密顿量加上神经网络量子态提供了一条出路。作者对 $1+1$ 维实标量格点场论在无、弱与强自相互作用下，先把若干神经网络量子态张成的子空间做虚时演化，得到低能谱，系统误差有界，并与精确结果及欧氏路径积分一致。再把最低两个本征态的叠加做实时演化，用以检验变分量子动力学的后验误差界：界限成立，但因残差矢量与累积误差大致正交，大约高估了一个数量级。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 9. The Lifted Berry Phase for Paths of Density Matrices
J. Gómez · A. F. Reyes-Lega · L. Sequera · S. Tabban · [arXiv:2612.07263](https://arxiv.org/abs/2612.07263) · quant-ph · new

**为何相关：** 为密度矩阵闭合路径定义“提升的 Berry 相位”，把混态几何相位与纯态 Berry 相位放在同一几何框架中，并保证零温极限良好——开放/混态几何相位 × 拓扑。

要点：纯态演化的几何结构已清楚，有限温度与开放系统中的混态推广仍有争议。作者对密度矩阵的闭合路径，在扩大的希尔伯特空间上构造相应的投影族，由其诱导的 Berry 联络的和乐定义提升的 Berry 相位。它在自旋 $1/2$ 处磁场等简单情形与 Uhlmann 相位重合，但一般并不相同。与 Uhlmann 构造不同，混态路径可以在同一几何框架内连续形变到纯态路径，从而提升投影有良好定义的零温极限；对具有非简并、带隙基态的哈密顿量光滑圈，极限路径的和乐把基态 Berry 因子作为本征值之一。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 10. Ladder Resummations and Time-Linear Green's Functions for Two-Body Loss and Gain in Open Quantum Systems
Thomas Blommel · Vojtech Vlcek · [arXiv:2612.06643](https://arxiv.org/abs/2612.06643) · cond-mat.str-el · new

**为何相关：** 在 Keldysh 围道上对开放系统中的两体损失与增益做阶梯重整，并给出随时间线性标度的运动方程与谱函数——开放量子多体 × Lindblad 微扰。

要点：两体损失与增益会在开放系统中产生强关联，从量子芝诺区的超冷气体到耗散杂质。作者在 Keldysh 围道的图解 Lindblad 微扰论中重整两体损失/增益顶点：TPPX 重整反复的粒子–粒子散射，修正的 $GW$ 重整粒子–空穴链，二者结合的动力学屏蔽阶梯（DSL）通过忽略连通的三粒子关联来封闭约化密度矩阵层级。三种方案都导出传播时间线性标度的运动方程，并给出动力学过程与稳态中的谱函数与推迟自能。以带位上对损失的自旋 $1/2$ 费米子、$2\times 2$ 格子以及耦合到非马尔可夫库的杂质为基准，DSL 在单格点上精确且守恒总自旋，并能复现损失的量子芝诺交叉与杂质自能的频率依赖。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 11. Loss-Compensated Cavities for Quantum-Limited Precision Measurement: Linewidth Narrowing and Sensitivity Analysis
Zhouning Liu · Liang Zhang · [arXiv:2612.07838](https://arxiv.org/abs/2612.07838) · quant-ph · new

**为何相关：** 分析不包围读出端口的损耗补偿环，使腔的有效阻尼变窄，并在计入补偿噪声后仍提高色散弱信号的量子极限灵敏度——量子精密测量 × 损耗工程。

要点：谐振腔线宽通常由器件损耗 $\kappa$ 固定；既有增益–损耗方案往往把增益加在最终被读出的场上，噪声与信号一同放大，窄线是否真能分辨得更好并不清楚。这里的损耗补偿环作用在没有主动驱动的端口上，并不包围读出端口。输入–输出分析表明有效阻尼可以被充分压低；对色散耦合弱信号的量子费希尔信息给出 Cramér–Rao 界，即使计入补偿电路带来的额外噪声，灵敏度仍可提高，多数情形下可超过一个数量级，并得到等效的有效耗散临界点。该方案不仅适用于微波腔，也可用于磁振子、力学振子、声学与光学腔等平台。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 12. Gate-based Majorana braiding: Quantum simulation and top-transmon proposal
Stefan Schmitz · Kevin Lively · Maike Drieb-Schön · Tim Bode · Benedikt Fauseweh · Dmitry Bagrets · [arXiv:2612.07481](https://arxiv.org/abs/2612.07481) · quant-ph · new

**为何相关：** 在超导量子处理器上用 Trotter 化数字模拟 T 结型 Majorana 编织，并讨论在拓扑 Majorana–transmon 架构上实现的可行性——Majorana 编织 × 数字量子模拟。

要点：要明确指认 Majorana 零模的非阿贝尔统计，通常需要编织协议。作者把一种基于 T 结耦合的协议做 Trotter 化，在 ibm_fez 上做数字量子模拟：理想情况下只需很少的 Trotter 步即可复现编织；实验中虚拟 Majorana 态缺乏拓扑保护，但误差缓解可以把保真度拉回接近理论预言。该基于门的协议提供了有别于绝热或测量方案的非绝热路径。作者进一步讨论如何在利用磁通控制 Majorana 耦合的拓扑 Majorana–transmon 架构上实现，并按近期候选拓扑纳米线与强磁场下可工作的 transmon 进展调整布局；估算表明在现实条件下观察编织统计是可行的。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*
