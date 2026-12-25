# 12/25 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Friday, 25 December 2026** 的公告，对应周四下午（美东周四 14:00 截止）上线的新文。按列表计，新投稿为：cond-mat 96、quant-ph 87、hep-th 49、math-ph 8、cs.LG 97、stat.ML 10；交叉投稿另计：cond-mat 31、quant-ph 21、hep-th 31、math-ph 38、cs.LG 80、stat.ML 11。去掉重复后，新投稿与交叉合计 487 篇。未收替换稿。已对照此前已荐的 749 篇去重，本批无重复。

今天交错磁仍然最密，另有一篇把 PT 对称反铁磁里的隐藏 d 波自旋极化接到取向选择的螺旋边缘态。交错磁四篇：d 波交错磁的畴壁普遍带有净磁矩；V$_{1/3}$NbS$_2$ 中局域对称性降低会改写克尔响应，甚至反转衬度；交错磁费米液体里，节点附近的磁振子阻尼按分数幂次衰减；α-MnTe 的偏振拉曼看到磁振子、磁振子–声子耦合和弱的手性分量。开放系统一篇用赝模嵌入，把非马尔可夫动力学放到量子线路上且不做后选择。Floquet 一篇在驱动原子碰撞的物质波干涉里看到分形结构，并把它当作非厄米 Floquet 体系的实验平台。纠缠与拓扑三篇：理想陈带中分数量子陈绝缘体的精确矩阵乘积态，以及非均匀量子几何对轨道纠缠谱的影响；连续对称破缺基态的量子 Fisher 信息下界，直接联系 Goldstone 模色散；用神经网络从随机测量的部分转置矩预测纠缠。量子传感两篇：里德堡微波传感器面向开放场雷达接收，用迁移学习做去噪；同位素纯化 4H-SiC 中 V$_2$ 硅空位的室温多光子光探测磁共振，双量子读出使灵敏度至少提高 32%。按兴趣锚点筛了 **12 篇**，其中 10 篇新投稿、2 篇交叉。今天没有直接以物理信息神经网络或神经网络量子态为题、且足够贴合的新文。本地 Zotero 电脑这轮不在线，对照了盒子上的库副本和此前缓存的 arXiv 编号：**短名单无同编号，也无同题**。库中交错磁、非厄米、分数陈绝缘体和量子 Fisher 信息方向条目很多，例如 *Topological altermagnetic josephson junctions*、*Quantum anomaly, non-hermitian skin effects, and entanglement entropy in open systems*、*Floquet fractional chern insulators*、*Entanglement detection via quantum fisher information*，与今天的交错磁、开放系统、分数量子陈绝缘体和纠缠见证主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Ubiquitous domain-wall magnetization in altermagnets** —— 说明 d 波交错磁的畴壁会局域破坏补偿对称性，并按壁的取向给出非相对论或相对论起源的净磁矩。
2. **Symmetry lowering controls the Kerr response in altermagnetic V$_{1/3}$NbS$_2$** —— 实验上看到结构不均匀使交错磁的磁光响应空间变化，局部甚至出现相反的克尔衬度。
3. **Orientation-selective helical edge states in a $\mathcal{PT}$-symmetric antiferromagnet with hidden $d$-wave spin polarization** —— 在 PT 对称反铁磁双层中，隐藏 d 波自旋极化使螺旋边缘态只在一个边界取向上保持无能隙，转动面内奈尔矢量可以切换优先输运方向。

---

### 一、交错磁与自旋电子学

**1. Ubiquitous domain-wall magnetization in altermagnets**
- 作者：Jannik Gondolf, Mercè Roig, Andreas Kreisel, Daniel F. Agterberg, Brian M. Andersen
- 链接：[arXiv:2612.41159](https://arxiv.org/abs/2612.41159)（`cond-mat.str-el`，新投稿）
- 为何贴合：直接讨论交错磁畴壁上的净磁矩，关系到如何探测和控制交错磁畴。
- 内容要点：交错磁的补偿由把两套磁子晶格互换的晶体对称性保护，畴壁会局域破坏这一对称性。作者结合自洽微观计算和无拟合参数的金兹堡–朗道理论，指出 d 波交错磁的畴壁普遍带有净磁矩。在 (100) 壁上，与奈尔矢量梯度的非相对论耦合给出位于其转动平面内的磁矩。在 (110) 壁上这一耦合因对称性消失，磁矩改为垂直于该平面，并且来自相对论效应。自旋轨道耦合允许的准对称性禁止均匀态出现这种磁矩，但在壁上，它由与转动奈尔矢量的 p 波型序的耦合产生。

**2. Symmetry lowering controls the Kerr response in altermagnetic V$_{1/3}$NbS$_2$**
- 作者：Shannon S. Fender, Dingbin Huang, Matthias D. Frontzek, Joseph Orenstein, D. Kwabena Bediako, James G. Analytis, Ariana Ray
- 链接：[arXiv:2612.40288](https://arxiv.org/abs/2612.40288)（`cond-mat.str-el`，新投稿）
- 为何贴合：交错磁的磁光响应如何被局域对称性调控，属于交错磁自旋电子学和拓扑响应。
- 内容要点：交错磁中许多由贝里曲率支配的响应，来自几乎互相补偿的对称性相关贡献，因此局域对称环境的小变化就能明显改变其大小，甚至反号。作者在 V$_{1/3}$NbS$_2$ 中表明，局域对称性破缺会改写交错磁电子结构，产生空间变化的磁光响应，其中包括克尔衬度相反的区域。结构不均匀因此成为调控交错磁行为的主动自由度，而不必改变底层磁序。

**3. Fractional-power magnon damping in altermagnetic Fermi liquids**
- 作者：Kosuke Nogaki
- 链接：[arXiv:2612.40403](https://arxiv.org/abs/2612.40403)（`cond-mat.str-el`，新投稿）
- 为何贴合：交错磁费米液体中的磁振子阻尼，属于交错磁自旋动力学。
- 内容要点：在交错磁费米液体的费米面上，自旋劈裂在与节点面的交点处消失，附近的南部–戈德斯通磁振子会衰变成自旋翻转的粒子–空穴对。若费米面有 $\ell$ 重的点节点且 $\ell>2$，波数 $q$ 处的磁振子线宽按分数幂 $q^{1+2/\ell}$ 变化。作者给出观察这一分数幂律的条件，并对 CrSb 做第一性原理估计：更大的、承载点节点的费米口袋，以及更少的离轴节点面交叉，有利于实验观察。

**4. Spin waves, spin-lattice coupling and chirality in altermagnetic MnTe**
- 作者：Garima, Thomas P. Devereaux, Rudi Hackl, Daniel Jost, Sonia Deswal, Myrsini Kaitatzi, Eder G. Lomeli, Klára Uhlířová, Helena Reichlová, Jochen Geck, Bernd Büchner, Thomas U. Böhm
- 链接：[arXiv:2612.40724](https://arxiv.org/abs/2612.40724)（`cond-mat.str-el`，新投稿）
- 为何贴合：用偏振拉曼直接看交错磁 MnTe 的自旋波、自旋–晶格耦合和手性激发。
- 内容要点：作者在 15 到 330 K 对交错磁 α-MnTe 做偏振分辨拉曼散射。在 $T_{\mathrm N}=307$ K 以下的奈尔态中，观察到磁振子以及耦合的磁振子–声子激发。双磁振子激发可以用自旋波理论解释。叠加在双磁振子响应上的弱反对称 $A_{2g}$ 分量指示手性激发。动量相反的磁振子与声子耦合，在 $T_{\mathrm N}$ 以下激活另一支激发，作者把它解释为晶格振动调制的单离子各向异性。

### 二、PT 对称拓扑、Floquet 与开放系统

**5. Orientation-selective helical edge states in a $\mathcal{PT}$-symmetric antiferromagnet with hidden $d$-wave spin polarization**
- 作者：Lizhou Liu, Cheng-Ming Miao, Ying-Tao Zhang, Qing-Feng Sun
- 链接：[arXiv:2612.40303](https://arxiv.org/abs/2612.40303)（`cond-mat.mes-hall`，新投稿）
- 为何贴合：PT 对称反铁磁中的隐藏 d 波自旋极化与取向选择的螺旋边缘态，靠近非厄米/PT 对称和交错磁式自旋极化拓扑。
- 内容要点：作者构造由两层狄拉克半金属组成的 PT 对称反铁磁双层，两层带有相反的层依赖交错交换场，并具有隐藏的 d 波自旋极化。层间耦合打开体隙，使体系进入量子自旋霍尔相。面内 d 波交错交换场随后重构对称性扇区的拓扑，并重新分配动量空间中的贝里曲率，使正交边界上的投影不再等价。因此无能隙螺旋边缘态只在一个边界取向上保留。转动面内奈尔矢量会切换优先输运方向，从而提供可重构的螺旋边缘输运。

**6. Fractal geometries of matter-wave interference in driven atomic collisions**
- 作者：Yuqi Liu, Tongkang Wang, Zeyuan Wang, Wenlan Chen, Zhendong zhang, Jiazhong Hu
- 链接：[arXiv:2612.40307](https://arxiv.org/abs/2612.40307)（`physics.atom-ph`，交叉列入 `cond-mat.quant-gas`）
- 为何贴合：周期驱动把干涉零点和 Floquet 共振组织成分形，并被作者定位为研究非厄米 Floquet 体系的平台。
- 内容要点：量子体系中的分形通常来自复杂空间结构、准周期性或临界性。作者表明，简单的正弦调制可以通过量子干涉产生两种分形几何。周期驱动把干涉零点和 Floquet 共振组织成盒计数维数为 3/2 的层级，其交叉形成维数为 4/3 的嵌套分形集。他们用强度调制激光或调制磁场下铯玻色–爱因斯坦凝聚的损耗谱，实验映射这一分形网络并分辨分支交叉。

**7. A Quantum Algorithm for Non-Markovian Open-System Dynamics via Pseudomode Embedding**
- 作者：Wencheng Zhao, Jiajun Ren, Wei-Hai Fang
- 链接：[arXiv:2612.40480](https://arxiv.org/abs/2612.40480)（`physics.chem-ph`，交叉列入 `quant-ph`）
- 为何贴合：面向非马尔可夫开放量子动力学的模拟方法，属于开放系统。
- 内容要点：作者把赝模嵌入与 Stinespring 扩张结合起来。环境由一组耦合的阻尼振子表示，其参数被优化以再现热库关联函数。扩大后体系的林德布拉德动力学随后在不做后选择的情况下传播。在自旋–玻色模型和吡嗪圆锥交叉附近的非绝热动力学上，结果分别与解析解和时间依赖矩阵乘积态相符。对固定的系统算符和固定的环境通道数，量子比特数和扩张生成元中的泡利弦数目随赝模数和局域福克维数至多多项式增长。不做后选择，使得在给定时刻把观测量估计到规定统计精度所需的样本数，与传播步数无关。

### 三、纠缠、量子关联与拓扑

**8. Exact matrix product states for fractional Chern insulators in ideal bands**
- 作者：Carolina Paiva, Andreas Feuerpfeil, Benoit Estienne, Raquel Queiroz, Ronny Thomale, Roni Ilan, Nicolas Regnault, Valentin Crépel
- 链接：[arXiv:2612.39802](https://arxiv.org/abs/2612.39802)（`cond-mat.str-el`，新投稿）
- 为何贴合：理想陈带中分数量子陈绝缘体的精确矩阵乘积态，并讨论量子几何如何影响轨道纠缠谱。
- 内容要点：作者为陈数为 1 的理想陈带中、分数量子陈绝缘体的共形场论模型态导出精确矩阵乘积态。理想带的全纯结构使这一构造可以在混合万尼尔基中完成。把编码朗道能级与混合万尼尔轨道之间非幺正变换的凯勒势吸收到共形场论关联函数的测度中，得到环面和无限圆柱上的精确表示。以 Laughlin 态为例，他们考察非均匀量子几何如何影响轨道纠缠谱、纠缠熵和关联长度。轨道纠缠谱在一级近似下是最低朗道能级谱的折叠；大的凯勒调制只重组较高的纠缠能级，而保留低能结构。

**9. Continuous Symmetry Breaking and Multi-partite Entanglement Witness**
- 作者：Fang Xie, Yuan Fang, Michael Arshawsky, Nicolas Pardave, Xiangyi Meng, Cameron Cogburn, Qimiao Si
- 链接：[arXiv:2612.41417](https://arxiv.org/abs/2612.41417)（`cond-mat.str-el`，新投稿）
- 为何贴合：用量子 Fisher 信息作为多体纠缠见证，并把它和连续对称破缺的低能激发联系起来。
- 内容要点：作者研究自发破缺连续对称性的基态中量子 Fisher 信息的性质，导出其严格下界，并直接联系 Goldstone 模的色散。这一非微扰下界可以指导有限尺寸团簇上的数值计算，示例是分别定义在正方晶格和一维梳状晶格上的两个反铁磁海森堡模型。结果给出寻找使归一化量子 Fisher 信息最大的局域观测量的系统办法。他们还研究团簇近藤模型，看自旋与费米自由度的竞争相互作用如何影响量子 Fisher 信息。

**10. Neural Network Prediction of Quantum Entanglement from Randomized Measurement Statistics**
- 作者：Shruti Aggarwal, R. K. Agrawal, S. Indu
- 链接：[arXiv:2612.40655](https://arxiv.org/abs/2612.40655)（`quant-ph`，新投稿）
- 为何贴合：用神经网络从随机测量统计预测纠缠，交叉了量子机器学习与纠缠量化。
- 内容要点：一般混合态的纠缠测量通常需要重构式量子层析，测量次数随系统指数增长。作者提出机器学习辅助方案，只用随子系统尺寸线性增长的测量次数，在不预先知道状态或其谱的情况下，量化任意子系统之间的纠缠。随机测量给出部分转置矩等量；神经网络学习这些实验可及的矩与基于 concurrence 的纠缠度量之间的非线性映射，从而不必做完整态重构。部分转置矩足以预测两体以及真正的多体 concurrence，并且在已知的基于矩的探测判据失效的区域仍能量化纠缠。

### 四、量子传感与雷达

**11. Transfer-learning-enhanced denoising for open-field interference suppression with Rydberg sensors**
- 作者：Zongkai Liu, Huizhen Wang, Qiming Ren, Yanjie Tong, Yijie Zhang, Ruohao Zhi, Jiayi Yang, Shuaiyang Zhang, Yongxin Lv, Geng Wang, Runze Liu, Xinyi Jiang, Wenguang Yang, Junyao Xie, Hao Zhang, Liantuan Xiao, Suotang Jia, Lijie Zhang
- 链接：[arXiv:2612.40336](https://arxiv.org/abs/2612.40336)（`quant-ph`，新投稿）
- 为何贴合：里德堡原子微波传感器用于宽带雷达接收，并用迁移学习抑制开放场干扰，直接对应量子传感/雷达。
- 内容要点：开放场干扰会降低里德堡原子微波传感器的谱质量和测量可靠性。作者提出迁移学习增强的自监督去噪框架，用源域预训练和分层冻结的微调，在训练数据有限时抑制噪声、多径杂波和宽带干扰。在小数据集训练的双音场景中，该方法超过小波滤波、卡尔曼滤波和一万次平均。对调频连续波雷达去噪，迁移学习的表现随训练样本数单调提高，800 个样本的模型优于一万次平均的基准。对多径畸变信号，平均信噪比从 $7.84\pm1.77$ dB 提高到 $11.30\pm0.56$ dB。

**12. Room Temperature Multiphoton Optically Detected Magnetic Resonance and Double Quantum Enhanced Sensing with V$_{\rm 2}$ Silicon Vacancies in Isotopically Purified 4H-SiC**
- 作者：David A. Fehr, Samuel G. Carter, Rachael L. Myers-Ward, Andrew P. Purdy, Michael E. Flatté
- 链接：[arXiv:2612.40019](https://arxiv.org/abs/2612.40019)（`cond-mat.mes-hall`，新投稿）
- 为何贴合：碳化硅硅空位是固态量子传感平台，这篇给出室温多光子磁共振和双量子灵敏度增强。
- 内容要点：作者报告同位素纯化 4H-SiC 中 V$_2$ 硅空位的室温光探测磁共振测量与模拟，识别并解释多光子、多量子自旋跃迁，以及与射频驱动频率无关的谱线和谱线反交叉的频率、强度、功率依赖、线型和射频偏振选择定则。他们用超出旋转波近似的 Floquet–Schrieffer–Wolff 变换刻画这些特征，解析得到多光子有效哈密顿量、拉比频率、交流斯塔克移位，以及射频驱动修正后的磁场和电场响应。在不均匀噪声、射频功率和双量子灵敏度增强之间，室温下测得双量子灵敏度至少提高 32%。
