# 12/29 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是圣诞假期顺延的公告：周五 12/25 不发公告，美东周四 12/24 14:00 至周一 12/28 14:00 之间的稿件，按计划在美东周一 12/28 20:00（美西周一 17:00）公开。这些论文现在已经可以按编号打开，开放元数据的更新日期是 12/29；分类的 new 列表页仍停在 **Friday, 25 December 2026**，所以本轮按公开元数据里、编号晚于周五那一批、且不在周五列表中的新稿来筛，未收替换稿。相关分类合计约 984 篇（含交叉；cs.LG 占比最大）。已对照此前已荐条目去重。

假期积压让交错磁仍然最密：Fe$_{1/4}$NbSe$_2$ 的插层实验看到 g 波交错磁和有效笼目调制；绝缘体 CsCr$_2$S$_2$O 被预言有很大的手性磁振子劈裂和交换驱动的热自旋输运；计算预言方形晶格 $M$F$_4$ 单层是本征 d 波交错磁；另有 d 波交错磁量子点的全电学自旋弛豫，以及易面 d 波交错磁涡旋的对偶电动力学。机器学习一侧，DeePTB-Spin 按磁对称性层级学习等变哈密顿量，并算到交错磁 MnTe 的大尺度织构。非厄米与开放系统方面：反射增益解释一维广义布里渊区在趋向二维时为何失效；非厄米格林函数有了双正交表述；例外点上的频闪传感在后选择后给出随时间四次方增长的量子 Fisher 信息。Floquet 两篇分别用时空对称性造出受保护的赝自旋，以及用 SSH 链的零模和 π 模做交流频率传感。物理信息神经网络一篇讨论拟牛顿阶段的配点设计。拓扑一篇预言磁性掺杂 HgTe 量子阱可出现高达 $C=5$ 的量子反常霍尔相。按兴趣锚点筛了 **13 篇**。本地 Zotero 电脑这轮不在线，对照了盒子上的库副本：**短名单无同编号，也无同题**。库中交错磁磁振子、二维交错磁、广义布里渊区、例外点传感和物理信息神经网络方向条目很多，例如 *Chiral magnons in altermagnetic RuO$_2$*、*Non-hermitian bulk-boundary correspondence and auxiliary generalized brillouin zone theory*、*Exceptional-point sensors offer no fundamental signal-to-noise ratio enhancement*，与今天的主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Intercalant-Induced Altermagnetism and Kagome Modulation in Transition Metal Dichalcogenide Fe$_{1/4}$NbSe$_2$** —— 实验加理论确认插层有序超晶格带来有效笼目调制，并给出 g 波交错磁的动量依赖自旋劈裂。
2. **Large chiral magnon splitting and exchange-driven thermal spin transport in the insulating altermagnet CsCr$_2$S$_2$O** —— 预言无需自旋轨道耦合的大手性磁振子劈裂，以及随温度梯度方向在自旋能斯特和自旋塞贝克之间切换的热输运。
3. **Reflection Gain and the Breakdown of the One-Dimensional Generalized Brillouin Zone** —— 把一维广义布里渊区在二维条带中的失效归结为端点反射增益，并给出有限尺寸修正。

---

### 一、交错磁与自旋电子学

**1. Intercalant-Induced Altermagnetism and Kagome Modulation in Transition Metal Dichalcogenide Fe$_{1/4}$NbSe$_2$**
- 作者：Avinash Sah, Bingjun Shi, Cheng Zhang, Manoj Gadtoula 等
- 链接：[arXiv:2612.44015](https://arxiv.org/abs/2612.44015)（`cond-mat.mtrl-sci`）
- 为何贴合：实验与理论一起讨论插层诱导的交错磁，并连到笼目晶格重构。
- 内容要点：磁性插层让层状过渡金属二硫族化合物同时改写晶格、电子态和磁序。结构表征表明插层形成高度有序的超晶格，把 Nb 和 Se 子晶格重构成有效笼目网络；偏压依赖的扫描隧道显微图像看到这一调制，电子结构中的弱色散能带也支持它。磁性、输运和单晶中子衍射给出 145 K 以下的 A 型反铁磁序。密度泛函理论支持该基态，并得到 g 波交错磁特有的动量依赖自旋劈裂；光电子能谱的色散与计算定性一致。

**2. Large chiral magnon splitting and exchange-driven thermal spin transport in the insulating altermagnet CsCr$_2$S$_2$O**
- 作者：Nafise Rezaei, Alireza Qaiumzadeh, Artem R. Oganov, Mojtaba Alaei
- 链接：[arXiv:2612.42638](https://arxiv.org/abs/2612.42638)（`cond-mat.mtrl-sci`）
- 为何贴合：绝缘 d 波交错磁中的手性磁振子和热自旋输运，直接属于交错磁自旋电子学。
- 内容要点：作者用 DFT+$U$、线性自旋波理论和玻尔兹曼输运，预言正交相 CsCr$_2$S$_2$O 有大手性磁振子劈裂，以及零场、交换驱动的热磁振子自旋输运。直线 Cr–O–Cr 桥给出反铁磁交换，弯折的 Cr–S–Cr 桥给出大小接近的铁磁交换，二者使相反手性的磁振子在没有自旋轨道耦合时劈裂。劈裂约 30 meV，大约是 MnTe 和赤铁矿测量值的十倍。温度梯度沿任一面内晶轴时，交换驱动的磁振子自旋流是纯横向的耗散自旋能斯特响应；沿两轴角平分线时则是纯纵向的自旋塞贝克响应。100 K 时，在假定磁振子寿命 10 ps 的条件下，最大纵向系数约为每层 1.8 meV/K。

**3. Intrinsic d-wave altermagnetism in predicted square-lattice MF$_4$ (M = V, Cr, Fe) monolayers**
- 作者：Feilong Wang, Guowen Jiang, Hong-Gang Luo, Jize Zhao, Fawei Zheng
- 链接：[arXiv:2612.42280](https://arxiv.org/abs/2612.42280)（`cond-mat.mtrl-sci`）
- 为何贴合：寻找本征二维交错磁单层，关系到器件小型化。
- 内容要点：本征交错磁单层目前仍然很少。作者用 CALYPSO 结构搜索、对称性分析和第一性原理计算，预言此前未报道的二维四方氟化物、稳定的方形晶格 $M$F$_4$（$M$ = V, Cr, Fe）单层，并认定它们是一类新的本征 d 波交错磁。伊辛型 CrF$_4$ 的非相对论自旋劈裂达到 103.8 meV，面外磁各向异性能约 0.54 meV/单胞。

**4. All-electrical spin relaxation in d-wave altermagnet quantum dot**
- 作者：G. S. Diniz, E. Vernek
- 链接：[arXiv:2612.42135](https://arxiv.org/abs/2612.42135)（`cond-mat.mes-hall`）
- 为何贴合：在交错磁量子点里用栅压而不是外磁场控制自旋弛豫。
- 内容要点：作者在 Lieb 晶格上的 d 波交错磁中，考虑栅极定义的量子点。沿 x、y 方向约束长度不同时，椭圆量子点破坏 $C_{4z}\mathcal{T}$ 对称性，使特定取向下的能量双重态出现自旋劈裂。针对基态双重态，他们计算了形变势和键长变化引起的自旋弛豫速率，表明可以通过栅极约束和量子点取向来调节弛豫，而不需要外磁场。

**5. Dual electrodynamics of altermagnetic vortices**
- 作者：Ji Zou
- 链接：[arXiv:2612.44871](https://arxiv.org/abs/2612.44871)（`cond-mat.mes-hall`）
- 为何贴合：讨论二维易面 d 波交错磁中涡旋的电磁对偶，连接自旋流与拓扑缺陷。
- 内容要点：静止涡旋被映射为附带磁通四极矩的电荷：奈尔矢量的绕数对应偶电场荷，净自旋的面外分量对应偶磁通。自旋流对应电场，无能隙自旋波对应光子。交错磁特征进入对偶介质的非线性本构关系，表现为磁电耦合；涡旋的平衡自旋流使净自旋与交错自旋的这一耦合在线性响应中就能出现。垂直于易面的磁场会诱导奈尔矢量的四极倾斜，并随离核距离按 $1/r^2$ 衰减。

**6. Learning compact equivariant Hamiltonians for large-scale electronic structure across the magnetic symmetry hierarchy**
- 作者：Tao Xia, Jijie Zou, Qiangqiang Gu
- 链接：[arXiv:2612.41862](https://arxiv.org/abs/2612.41862)（`cond-mat.mtrl-sci`）
- 为何贴合：用等变神经网络学习磁性哈密顿量，并明确针对无自旋轨道耦合时交错磁所需的独立自旋旋转对称性。
- 内容要点：只约束自旋–晶格联合旋转的神经哈密顿量，在没有自旋轨道耦合时并不能保证独立的自旋旋转等变性。DeePTB-Spin 的非相对论分支施加空间与自旋旋转的独立等变，可切换的自旋轨道修正则退回到联合旋转子群。紧凑价基压缩了谱宽并改善重叠矩阵的条件数。模型只在小的自旋约束密度泛函原胞上训练，在千原子基准上达到毫电子伏精度，并使线性标度谱计算加速一到两个数量级以上。应用包括强自旋轨道耦合 CrI$_3$ 的热自旋–晶格谱、相对论扭转 CrSBr，以及交错磁 MnTe 中跨过节点简并、百纳米畴壁和百万原子磁涡旋时对独立自旋对称性的保持。

---

### 二、非厄米、开放系统与量子传感

**7. Reflection Gain and the Breakdown of the One-Dimensional Generalized Brillouin Zone**
- 作者：Zeqi Xu, Jiangping Hu, Zhesen Yang
- 链接：[arXiv:2612.43304](https://arxiv.org/abs/2612.43304)（`cond-mat.mes-hall`）
- 为何贴合：直接处理非厄米趋肤效应所依赖的广义布里渊区，以及它从一维到二维的失效。
- 内容要点：广义布里渊区描述一维非厄米系统，但在二维失效。作者对任意尺寸的条带导出精确的驻波规则，并把这一失效追溯到反射增益：端部可以放大它反射的波。领头阶上，该增益修正有限尺寸下的广义布里渊区，给出准确的能谱和波函数。条带变宽、趋向二维时，增益会引入更多体波；规则系统地加入这些波，并预言一个可随宽度平方增长的交叉长度。

**8. A Biorthogonal Formalism for Non-Hermitian Green's Functions: Analytic Continuation and Impurity Perturbation**
- 作者：Yongxu Fu
- 链接：[arXiv:2612.44464](https://arxiv.org/abs/2612.44464)（`quant-ph`，交叉 `cond-mat.other`）
- 为何贴合：为非厄米系统的格林函数建立双正交表述。
- 内容要点：非厄米系统有双正交本征态和复能谱，格林函数需要超出厄米框架的改写。作者给出松原、推迟和超前格林函数的双正交形式及其谱表示，并以 Hatano–Nelson 模型为例，构造从松原函数到推迟（超前）函数的有效解析延拓。单点杂质破坏平移对称后，局域态密度要用广义推迟（超前）格林函数计算。双正交推广去掉了厄米情形下局域态密度与单粒子本征态空间分布之间的对应。

**9. Quantum Stroboscopic Sensing with Postselection at an Exceptional Point**
- 作者：Banashree Baishya, Sangkha Borah, Bijita Sarma
- 链接：[arXiv:2612.44482](https://arxiv.org/abs/2612.44482)（`quant-ph`）
- 为何贴合：把例外点的 Jordan 结构接到量子传感和量子 Fisher 信息。
- 内容要点：例外点有发散的谱响应，但它对量子传感意味着什么仍不清楚。作者证明有限量子线路对微扰的响应是解析的，尽管本征值劈裂本身非解析。在频闪传感中引入相干参考后，后选择的量子 Fisher 信息随询问时间呈四次方增长，而幺正传感器是二次方。他们还给出有限时间交叉，用来协调发散的谱响应与有界的动力学响应，并给出后选择带来的精度限制。

---

### 三、Floquet、物理信息学习与拓扑

**10. Floquet-Engineered Pseudo-Spins Protected by Space-Time Symmetries**
- 作者：Foster Sabatino, Franco Nori, Alexander B. Khanikaev
- 链接：[arXiv:2612.43773](https://arxiv.org/abs/2612.43773)（`cond-mat.mtrl-sci`，交叉 `quant-ph`）
- 为何贴合：用 Floquet 工程构造受对称性保护的赝自旋，靠近驱动拓扑和量子信息编码。
- 内容要点：合成赝自旋这类二值自由度可以支持拓扑现象，或用于编码量子信息。作者提出用 Floquet 调制在一维晶格中产生合成时空对称性，并让它充当赝自旋的生成元。文中给出广义一维紧束缚模型里这种赝自旋 Floquet 工程的解析理论。

**11. AC frequencies Sensing with Floquet Zero and π Modes**
- 作者：Hai-Tao Ding, Leong-Chuan Kwek
- 链接：[arXiv:2612.44295](https://arxiv.org/abs/2612.44295)（`quant-ph`）
- 为何贴合：把 Floquet 零模和 π 模用于交流频率传感。
- 内容要点：周期驱动系统感知交流场时，信号的正、负频分量可以驱动同一跃迁并发生干涉。以驱动 SSH 链的零模和 π 模为例，作者说明这种干涉如何控制单个边界格点上的频率传感精度。在胞内交换处，相位旋转对称性保护准能量间距 $\pi/T$，使其不受每个原胞内相等的任意静电势影响。弱的胞内势差可以把共振劈裂成以信号频率为中心的对称双重峰。

**12. Sobol-leverage collocation sets for the quasi-Newton phase of physics-informed neural network training**
- 作者：Kevin von Bargen
- 链接：[arXiv:2612.44597](https://arxiv.org/abs/2612.44597)（`cs.LG`）
- 为何贴合：直接改进物理信息神经网络训练中拟牛顿阶段的配点。
- 内容要点：物理信息神经网络在配点上离散残差，两阶段训练会在预训练之后接拟牛顿阶段。已有流程要么固定配点却不挑选，要么均匀重采样或按残差规则采样。作者提出 Sobol-leverage 设计（SLED）：根据预训练参数构造一套配点，并在拟牛顿阶段保持固定。配点由打乱的 Sobol 点输运得到，目标密度是均匀密度与残差雅可比行的归一化 Christoffel 函数的混合。

**13. High Chern numbers from gapped nodal loops in magnetic semiconductor quantum wells**
- 作者：Tomasz Dietl, Cezary Śliwa, Ignacy W. Chrzanowski
- 链接：[arXiv:2612.44682](https://arxiv.org/abs/2612.44682)（`cond-mat.mes-hall`，交叉 `cond-mat.dis-nn`）
- 为何贴合：磁性半导体量子阱中的高陈数量子反常霍尔相，属于拓扑物态。
- 内容要点：作者预言磁性掺杂 HgTe 量子阱中陈数最高可达 $C=5$ 的量子反常霍尔相。推广 BHZ 模型后，轻、重空穴之间的动量依赖耦合在节点环上打开能隙，使陈数额外贡献大小为 2。八带包络函数和紧束缚计算给出 Cr、Mn 掺杂 HgTe 量子阱随阱宽、磁离子浓度和自旋极化变化的拓扑相，包括 $C=0,1,3,5$。其中 $C=3$ 相较稳健。
