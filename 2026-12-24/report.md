# 12/24 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Thursday, 24 December 2026** 的公告，对应周三下午（美东周三 14:00 截止）上线的新文。按列表计，新投稿为：cond-mat 146、quant-ph 100、hep-th 52、math-ph 13、cs.LG 131、stat.ML 14；交叉投稿另计：cond-mat 45、quant-ph 19、hep-th 35、math-ph 43、cs.LG 111、stat.ML 18。去掉重复后，新投稿与交叉合计 615 篇。未收替换稿。已对照此前已荐的 737 篇去重，本批无重复。

今天交错磁仍是最密的一条线，纠缠与拓扑、开放系统和 PT 对称也有可看的理论与方法工作。交错磁三篇：高阶四极拓扑接到磁八极矩和自旋选择的角态；d 波交错磁里两套子晶格磁振子的动量传递不平衡，使自旋波驱动的斯格明子发生横向偏转；巡游多轨道体系中铁磁序与轨道交错的交错磁序如何共存或互斥。磁性拓扑另有一篇，给出全部自旋空间群的能带表示和对称性指标。纠缠两篇：一维拓扑绝缘体淬火后，体能带拓扑和初态是绝缘还是金属，会在体纠缠谱里留下零模；对称保护拓扑相的基态携带的是对称保护的真多体纠缠。开放系统一篇用面向未来观测量的张量网络平衡截断，把非马尔可夫开放动力学算到实验尺度。非厄米一篇讨论二维 PT 对称双核阱中玻色–爱因斯坦凝聚和量子液滴的约瑟夫森振荡。Floquet 一篇在激光直写波导阵列里实现霍夫施塔特晶格，并成像两个准能隙中的反向传播拓扑边缘态。量子传感一篇给出顺序读出辅助比特时不丢失参数信息的测量基。量子机器学习一篇在里德堡处理器上比较期望值特征和测量记录的离散傅里叶变换特征，看采样预算如何限制混沌预测。物理信息神经网络一篇用方程残差同时选择特征族、位置和尺度。按兴趣锚点筛了 **12 篇**，其中 11 篇新投稿、1 篇交叉。今天没有直接以神经网络量子态为题的新文。本地 Zotero 电脑这轮不在线，对照了盒子上的库副本和此前缓存的 arXiv 编号：**短名单无同编号，也无同题**。库中交错磁、非厄米、Floquet 和量子传感方向条目很多，例如 *Topological altermagnetic josephson junctions*、*Magnon orbital nernst effect in altermagnets*、*Quantum anomaly, non-hermitian skin effects, and entanglement entropy in open systems*，与今天的交错磁拓扑、开放系统和 Floquet 拓扑边缘态主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **From quadrupole topology to magnetic octupoles in altermagnets** —— 把交错磁和 Benalcazar–Bernevig–Hughes 四极绝缘体接起来，说明边界取向如何选择边缘自旋极化，以及磁八极矩与自旋选择角态的关系。
2. **Dynamical Imprints of Topology and Fermi Points on Bulk Entanglement Spectra** —— 给出淬火后体纠缠谱密度的渐近式，说明跨拓扑相边界的淬火会迫使体纠缠谱无能隙，而金属初态则不论拓扑如何都无能隙。
3. **Spin-wave-driven skyrmions in $d$-wave altermagnets** —— 指出各向异性磁刚度让两套子晶格磁振子的散射截面和衰减长度不同，从而产生普通反铁磁里会抵消的斯格明子横向运动。

---

### 一、交错磁、自旋电子学与磁性拓扑

**1. From quadrupole topology to magnetic octupoles in altermagnets**
- 作者：Lucas L. Lage, Ramon Cardias, Tatiana G. Rappoport
- 链接：[arXiv:2612.38208](https://arxiv.org/abs/2612.38208)（`cond-mat.mes-hall`，新投稿）
- 为何贴合：交错磁与高阶拓扑的结合，关心无净磁化时的自旋选择角态和铰链态。
- 内容要点：作者构造 Benalcazar–Bernevig–Hughes 四极绝缘体的交错磁推广，用来找出控制这些边界态的要素。边界取向选择边缘自旋极化，而边缘拓扑可以在不关闭体能隙的情况下改变。实空间 Resta 计算给出有限的磁八极矩，电荷四极矩则在模 1 意义下为零。把层堆起来后，自旋选择的边界态延伸到铰链和侧面。文中用这一图像定性解释单层 $\mathrm{Mn}_2\mathrm{F}_2$ 的第一性原理结果：不同能量处角自旋图案反转，以及两个自旋扇区互补的四极矩。

**2. Spin-wave-driven skyrmions in $d$-wave altermagnets**
- 作者：Minghao Cong, Nicolai Timon Bechler, Jilei Chen, Haiming Yu, Sai Li, Jan Masell, Weisheng Zhao
- 链接：[arXiv:2612.38471](https://arxiv.org/abs/2612.38471)（`cond-mat.mes-hall`，新投稿）
- 为何贴合：直接讨论 d 波交错磁中自旋波驱动的斯格明子动力学，属于交错磁自旋电子学。
- 内容要点：各向异性磁刚度使两套磁子晶格上的磁振子具有不同的散射截面和衰减长度。由此产生的磁振子线动量传递不平衡，会让斯格明子横向运动；这一偏转在普通反铁磁中会相互抵消。偏转角随到磁振子源的距离线性变化，并可在一个补偿点改变符号。斯格明子速度依赖磁振子流的方向：两个正交方向之间偏转角反号，而补偿点不受影响。作者把这一结果定位为用交错磁斯格明子位置做低功耗自旋电子器件的定量基础。

**3. Nonlinear Competition between Ferromagnetic and Altermagnetic orders in Itinerant Multiorbital Systems**
- 作者：Yu-Li Lee, Yu-Wen Lee
- 链接：[arXiv:2612.39075](https://arxiv.org/abs/2612.39075)（`cond-mat.str-el`，新投稿）
- 为何贴合：讨论巡游多轨道体系里铁磁序与交错磁序的竞争和共存，属于交错磁序的形成条件。
- 内容要点：作者用做到四次项的多分量金兹堡–朗道理论，研究均匀铁磁序和轨道交错的交错磁序之间的非线性竞争。混合四次耦合决定两种序是互相排斥还是形成稳定共存，从而决定相图是双临界还是四临界。磁序参量的矢量性质还允许不同的共存相：非共线磁体，或具有铁磁、亚铁磁特征的共线非补偿磁结构。弱自旋轨道耦合和晶体对称性会进一步改写这种竞争，包括非共线磁体的劈裂，以及对称性允许的铁磁涨落与交错磁涨落混合。作者指出，仅靠二次响应判据，包括基于量子度规磁化率的判据，不足以确定竞争序体系中热力学稳定的磁相。

**4. GMTQC: A unified theory of magnetic band topology in Spin Space Groups**
- 作者：Sheng Zhang, Hongming Weng, Zhong Fang, Zhijun Wang
- 链接：[arXiv:2612.37788](https://arxiv.org/abs/2612.37788)（`cond-mat.mtrl-sci`，新投稿）
- 为何贴合：自旋空间群是描述交错磁等磁有序的对称性框架，这篇给出其中的磁性拓扑分类。
- 内容要点：作者为全部 183,498 个自旋空间群建立完整的能带表示理论和对称性指标，得到 k 小群不可约余表示、相容关系和 1,751,284 个基本能带余表示，称为广义磁性拓扑量子化学。据此可以系统找出磁性体系能带拓扑的全部对称性指标，并识别出 63,998 个具有非平庸指标的自旋空间群。文中给出最高重能带简并，包括十六重的自旋 3/2 狄拉克型激发，以及磁空间群指标看不到、但由自旋空间群指示的稳定拓扑。把框架用到 MAGNDATA 中的磁结构后，作者找出若干填充强制金属、强制半金属和指标指示的拓扑磁体。

### 二、纠缠、开放系统与非厄米动力学

**5. Dynamical Imprints of Topology and Fermi Points on Bulk Entanglement Spectra**
- 作者：Yuta Nakatsu, Shion Yamashika, Ryogo Hara, Shimpei Endo
- 链接：[arXiv:2612.37974](https://arxiv.org/abs/2612.37974)（`cond-mat.stat-mech`，新投稿）
- 为何贴合：把能带拓扑和量子淬火后的体纠缠谱联系起来，超出边界零模所反映的体边对应。
- 内容要点：作者研究一维两能带拓扑绝缘体在量子淬火之后，能带拓扑如何约束体纠缠谱。他们在流体力学极限下导出纠缠谱密度的精确渐近式，给出纠缠增长的、按谱分辨的准粒子图像。对能带绝缘的初态，这一表达式给出零模密度的下界，它正比于拓扑数的变化，因此跨拓扑相边界的淬火会使体谱无能隙。对金属初态，体谱则不论能带拓扑如何都无能隙，原因是纠缠准粒子对从初态费米点继承了占据数不连续。

**6. Symmetry-protected multipartite entanglement detects SPTs**
- 作者：Michele Del Zotto, Abhijit Gadde, Pavel Putrov, Rajath Radhakrishnan
- 链接：[arXiv:2612.37801](https://arxiv.org/abs/2612.37801)（`hep-th`，新投稿；交叉列入凝聚态与量子物理）
- 为何贴合：用对称保护的真多体纠缠刻画对称保护拓扑相，连接纠缠结构和拓扑物态。
- 内容要点：对称保护拓扑相的基态没有长程纠缠，但并不平庸。作者指出它携带的是对称保护的真多体纠缠：在保持整体对称性的前提下，不能由更少的部分拼出来。检测量是带对称性插入与不带插入的 replica 多重不变量之比。对任意有限群 G 的 1+1 维 G-SPT，且基态由单射矩阵乘积态给出时，他们证明这个三体信号再现红外可逆拓扑场论在带平坦 G 丛的曲面上的配分函数，并且有限多个这样的信号就完全确定该相。他们猜想类似结论在所有维度成立。

**7. Tensor-Network Balanced Truncation for Open Quantum Dynamics**
- 作者：Huanhai Zhou, Bo-Rui Jin, Jin-Guo Liu
- 链接：[arXiv:2612.37806](https://arxiv.org/abs/2612.37806)（`quant-ph`，新投稿）
- 为何贴合：面向开放量子系统的长时间、非马尔可夫模拟，属于开放系统的数值方法。
- 内容要点：作者指出，张量网络模拟开放动力学的一个瓶颈是标准截断规则：只按瞬时权重截断，可能丢掉当时很小、但之后会反馈并明显改变观测量的记忆分量。他们提出张量网络平衡截断，按状态对未来系统观测量的影响来保留。相对标准路径积分求解器，计算代价最多降低约 $10^4$ 倍，并把声子耦合超辐射的收敛模拟扩展到 40 个量子点。该方法还完成了对完整 27 位点捕光复合物 2、带显式量子热库的室温二维电子光谱的首次非微扰模拟；不把模型参数拟合到实测光谱，与实验的相关系数为 0.93–0.97。

**8. Josephson dynamics of Bose–Einstein condensates in two-dimensional PT-symmetric dual-core traps**
- 作者：Akbar M. Shermakhmatov, Sherzod R. Otajonov, Fatkhulla Kh. Abdullaev
- 链接：[arXiv:2612.38886](https://arxiv.org/abs/2612.38886)（`cond-mat.quant-gas`，新投稿）
- 为何贴合：二维 PT 对称、增益与损耗平衡的双核阱，属于非厄米冷原子动力学。
- 内容要点：作者研究二维 PT 对称双核阱中两组分玻色–爱因斯坦凝聚的约瑟夫森振荡，并计入超越平均场的效应，对象包括均匀凝聚和量子液滴。对均匀凝聚，他们给出小振幅约瑟夫森频率和临界密度的解析式，并与数值结果比较，找出支持小振幅振荡的参数区。对量子液滴，增大增益–损耗强度可以明显降低振荡频率。扩展 Gross–Pitaevskii 方程的模拟表明，在支持规则振荡的参数区，液滴在所模拟的时间内保持动力学稳定。数值上还有两个隧穿强度临界值，分别对应规则振荡的开始，以及原子在增益核中的动力学局域化。

### 三、Floquet 拓扑、量子传感与物理信息 / 量子机器学习

**9. Realization of a Hofstadter Lattice with Counterpropagating Topological Edge States in Laser-Written Optical Waveguide Arrays**
- 作者：Trideb Shit, Sebabrata Mukherjee
- 链接：[arXiv:2612.39514](https://arxiv.org/abs/2612.39514)（`physics.optics`，交叉列入 `cond-mat.mes-hall`）
- 为何贴合：波导阵列中的 Floquet 霍夫施塔特晶格，并直接观察反向传播的拓扑边缘态。
- 内容要点：作者在飞秒激光直写的正方形波导晶格中实现每个原胞 $\pi/2$ 的均匀合成磁通。圆形弯曲的波导轨迹和周期性折射率调制，通过共振的调制辅助隧穿产生复值耦合，使该晶格成为霍夫施塔特模型的 Floquet 实现。用相位可调的两格点输入态，可以调节两个不同准能隙中反向传播拓扑边缘态的相对激发，并对其传播成像。作者认为这一平台也可用于合成磁通在非线性和非厄米波导阵列中的现象。

**10. Lossless Sequential Readout of Quantum Sensors**
- 作者：Francis J. Headley, Albert Cabot
- 链接：[arXiv:2612.39636](https://arxiv.org/abs/2612.39636)（`quant-ph`，新投稿）
- 为何贴合：讨论量子传感器与辅助比特顺序读出时如何不丢失参数信息，属于量子传感和计量。
- 内容要点：传感器与辅助比特相互作用后，即使最后对传感器做最优测量，顺序测量辅助比特仍可能丢失参数信息。对纯的联合态，这一损失等于测量记录上条件 Berry 联络方差的四倍。要在时刻 T 取出全部参数信息，测量基必须让这一联络保持为常数。对无反馈的相互作用，从 T 向后传播可以预先算出传感器算符，即补偿算符，从而确定每一次不丢失信息的测量基，而不必构造尚未测量的辅助比特。对时间均匀的混合通道，单个定态补偿算符可以统一限制损失，并达到渐近信息速率。作者给出两个计算上高效的自适应协议，在参考参数值处饱和最终灵敏度界限，即全局量子 Fisher 信息，分别对应固定时刻或其渐近增长率，并在失谐驱动量子比特上演示。

**11. Measurement-efficient hybrid quantum-classical reservoir computing on a Rydberg processor**
- 作者：Filip Wudarski, Lorenzo Moro, Evan Philip, Shaheen Acheche, Antonio Sannia, Roberta Zambrini, Antonio A. Gentile, Davide Venturelli
- 链接：[arXiv:2612.39327](https://arxiv.org/abs/2612.39327)（`quant-ph`，新投稿）
- 为何贴合：在里德堡处理器上做混合量子–经典储备池计算，属于量子机器学习，并直接处理硬件测量次数。
- 内容要点：量子储备池常用观测量的精确期望值作特征，但硬件上估计它们需要大量重复测量；在自主预测里，测量误差还会沿反馈回路传播。作者研究特征映射如何决定采样需求，对象是把全局驱动的中性原子寄存器与经典循环记忆耦合起来的混合储备池。在混沌动力学预测基准上，常规期望值特征对有限采样噪声很敏感。他们提出离散傅里叶变换特征，直接从测量记录构造非线性特征，并近似为单原子结果概率的函数。模拟中存在预测时长和测量代价的权衡：精确期望值特征预测更远，但即使用最浅电路，靠采样达到同样效果也过于昂贵；离散傅里叶变换特征预测较短，但每个时间步只需数十到一千次测量。作者在 Pasqal Fresnel 处理器上演示了可行性，用复用在 48 原子阵列上的八原子寄存器完成训练和自主预测。

**12. Right Feature, Right Place: Residual-Driven Construction of Cauchy-Adaptive Physics-Informed Neural Networks**
- 作者：Xin Li, Yunyang Li, Zhihong Jeff Xia
- 链接：[arXiv:2612.38473](https://arxiv.org/abs/2612.38473)（`cs.LG`，新投稿）
- 为何贴合：物理信息神经网络如何按方程残差选择特征，属于物理信息机器学习。
- 内容要点：有限网络规模下，物理信息神经网络必须同时表示共存并演化的不同空间结构。作者提出 Cauchy 自适应物理信息神经网络，用偏微分方程残差从给定的 Cauchy、由 tanh 导出的特征和 Gaussian 字典中，同时选择特征族、位置和尺度。选定的几何被冻结，系数联合重拟合，并在时间区间之间重建基函数，不使用内部解的标签。实验覆盖一维、二维偏微分方程和结构化的 5 维到 100 维径向基准。在 Benjamin–Ono 和 Peregrine 有理波上，相对 $L^2$ 误差低于 $10^{-6}$；二维正弦盖驱动方腔流的矢量速度误差为 0.023%，参数量匹配的物理信息高斯方法为 0.152%。去掉 Cauchy 特征会使有理波误差升高三个数量级以上；在残差引导构造已低于 $10^{-3}$ 的预算下，从完整字典做固定或随机构造，误差仍为 0.47–1.01。
