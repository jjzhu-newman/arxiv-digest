# 12/23 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Wednesday, 23 December 2026** 的公告，对应周二下午（美东周二 14:00 截止）上线的新文。按列表计，新投稿为：cond-mat 130、quant-ph 118、hep-th 67、math-ph 21、cs.LG 129、stat.ML 14；交叉投稿另计：cond-mat 63、quant-ph 36、hep-th 23、math-ph 55、cs.LG 118、stat.ML 15。去掉重复后，新投稿与交叉合计 667 篇。未收替换稿。已对照此前已荐的 725 篇去重，本批无重复。

今天交错磁最密，非厄米与神经网络量子态也有可看的理论工作。交错磁四篇：静态晶格局域转动在无自旋轨道耦合时诱导净磁化；拓扑绝缘体–交错磁界面的平面霍尔效应出现反铁磁界面没有的零场偏置与额外谐波；交错磁超导体的三次谐波产生随 $d_{x^2-y^2}$ 与 $d_{xy}$ 交换场对称性而不同；交错磁光子晶体让相反螺旋度的光沿正交方向运河化。自旋电子学另有一篇，用自旋位移矢量和自旋加权 Wilczek–Zee 联络给出规范不变的守恒自旋流，描述本征自旋霍尔效应。非厄米三篇：手性莫尔晶格里双正交纠缠占据谱与线能隙、点能隙的绕数对应；复纵向相互作用驱动磁振子在散射态与束缚态之间转换；PT 对称自旋链的完美态传输有不同于厄米情形的谱条件。神经网络量子态两篇：宽网络懒训练下基态收敛呈训练时间的幂律；自回归网络的失败被拆成“记忆不够”和“学习视界太短”两种。量子机器学习一篇用上下文 Transformer 在哈密顿量未知且逐条变化时预测多体观测量。量子传感一篇在硅中单个 $^{123}\mathrm{Sb}$ 核上实现自旋压缩与磁信号放大。按兴趣锚点筛了 **12 篇**，其中 11 篇新投稿、1 篇交叉。本地 Zotero 电脑这轮不在线，对照了盒子上的库副本和此前缓存的 arXiv 编号：**短名单无同编号，也无同题**。库中有 *Generalized bulk–boundary correspondence in non-hermitian topolectrical circuits* 等非厄米体边对应文献，以及 *Quantum spin hall effect*、*Universal intrinsic spin hall effect*，分别与 2612.36134、2612.37747 主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Generalized bulk-entanglement correspondence in non-Hermitian chiral moiré lattices** —— 把非厄米手性块的绕数对，直接对应到双正交纠缠占据谱中的零模对数，并区分线能隙的面积律与点能隙的对数纠缠。
2. **Nonrelativistic Magnetization from Static Local Rotation in Altermagnets** —— 预言无自旋轨道耦合的交错磁中，静态内部晶格转动可以线性诱导平行于 Néel 矢量的净磁化，且覆盖若干线性压磁被禁戒的情形。
3. **Memory requirements and learning horizons in autoregressive neural quantum states** —— 把自回归神经网络量子态的失败分成表示容量不足与关联传不远两类，并说明跳跃连接可以恢复可学习性。

---

### 一、交错磁、自旋电子学与拓扑响应

**1. Nonrelativistic Magnetization from Static Local Rotation in Altermagnets**
- 作者：Yuuki Ogawa, Satoru Hayami
- 链接：[arXiv:2612.36435](https://arxiv.org/abs/2612.36435)（`cond-mat.mes-hall`，新投稿）
- 为何贴合：直接讨论交错磁在无自旋轨道耦合时的新磁响应，把静态局域晶格转动和净磁化联系起来。
- 内容要点：作者预言，静态内部晶格转动可以在没有自旋轨道耦合的交错磁中诱导净磁化。自旋点群分析指出，起作用的多极矩是自旋电环偶极，这一判据适用于部分 $d$、$g$、$i$ 波交错磁，其中包括线性压磁被禁戒的情形。四方 $g$ 波模型的微观计算表明，磁化随转动线性变化，并平行于 Néel 矢量。这一转动磁力学响应不同于与对称应变的耦合。

**2. Harmonic signatures of altermagnetic bond order in the planar Hall effect at a topological insulator--altermagnet interface**
- 作者：Juhi Singh, Narayan Mohanta
- 链接：[arXiv:2612.36703](https://arxiv.org/abs/2612.36703)（`cond-mat.mes-hall`，新投稿）
- 为何贴合：交错磁与拓扑绝缘体界面的输运指纹，可用来探测交错磁键序。
- 内容要点：作者在半经典玻尔兹曼框架下研究拓扑绝缘体–交错磁界面的平面霍尔效应，原型是 $\mathrm{Bi}_2\mathrm{Se}_3/\mathrm{RuO}_2(001)$ 平板，并用子晶格依赖的界面耦合写紧束缚模型。$B_{2g}$ 键序加上界面处螺旋对称性破缺，会给出有限的零场偏置，以及拓扑绝缘体–反铁磁界面所没有的额外谐波。反铁磁界面支持 $n\equiv 2\,(\mathrm{mod}\,4)$ 的谐波；交错磁界面还允许 $n\equiv 0\,(\mathrm{mod}\,4)$、且在键序反转下为奇的谐波。文中还讨论了 Néel 矢量转动、面内磁场转动和子晶格各向异性的影响，并把平面霍尔效应定位为探测界面交错磁键序的手段。

**3. Symmetry-dependent nonlinear optical response of altermagnetic superconductors**
- 作者：Debamalya Dutta, Sudeep Kumar Ghosh, Abhisek Samanta
- 链接：[arXiv:2612.35673](https://arxiv.org/abs/2612.35673)（`cond-mat.str-el`，新投稿）
- 为何贴合：把交错磁的动量依赖自旋劈裂接到超导凝聚和非线性太赫兹响应上。
- 内容要点：作者研究方格交错磁金属中的自旋单态 $s$ 波超导，交换场分别取 $d_{x^2-y^2}$ 与 $d_{xy}$ 对称性，并结合自洽平衡计算与实时演化。超导态中，当泵浦频率满足 $2\omega_{\mathrm p}\simeq 2\Delta_0$ 时，两种模型的三次谐波产生都增强。有限温度下，增大交换场会压低 $d_{x^2-y^2}$ 模型的能隙，对 $d_{xy}$ 模型则几乎没有影响；这一差别来自半满时主导配对的范霍夫点，那里 $d_{x^2-y^2}$ 交换场最大而 $d_{xy}$ 交换场为零。三阶解析计算表明，共振三次谐波中电荷密度涨落压过 Higgs 模；有限温度下更强的交换场会在 $d_{x^2-y^2}$ 模型中增强 Higgs 贡献、压低电荷密度涨落，而 $d_{xy}$ 模型几乎不变。作者据此提出用太赫兹光谱区分交错磁序的对称性。

**4. Altermagnetic Canalization of Light**
- 作者：Haiyu Meng, Jingming Wang, Huanhuan Yang, Zhengting Wu, Jianfeng Chen, Cheng-Wei Qiu, Yee Sin Ang
- 链接：[arXiv:2612.36268](https://arxiv.org/abs/2612.36268)（`physics.optics`，交叉列入 `cond-mat.mtrl-sci`）
- 为何贴合：把交错磁对称性用到光子晶体的平带与螺旋度分辨导光上。
- 内容要点：运河化用动量空间的能带几何导光，光束不必被限制在波导的实空间结构里。作者指出，交错磁光子晶体中相反螺旋度的光沿两个正交方向运河化，来源是交错磁的陡–平坦带：沿一个方向陡、沿正交方向近乎平坦，而交错磁对称性使相反螺旋度的陡–平坦取向相差 $90^\circ$。对微波频段回旋磁 Lieb 光子晶体的全波模拟同时看到这种能带和运河化。两种螺旋度分别走向各自的一对边缘，交叉条带读出可以提取激发源的横向位置和手性。两路偏置场不平衡时，晶体变成光子亚铁磁，只剩一种螺旋度被运河化。

**5. The Non-Abelian Quantum Geometry of the Intrinsic Spin Hall Effect**
- 作者：Diana Golovanova, Binghai Yan, Tobias Holder
- 链接：[arXiv:2612.37747](https://arxiv.org/abs/2612.37747)（`cond-mat.mes-hall`，新投稿）
- 为何贴合：自旋霍尔效应与自旋流的量子几何表述，贴近自旋电子学和自旋轨道输运。
- 内容要点：传统自旋流定义并不守恒，较新的守恒自旋流表述又往往依赖规范、限于阿贝尔情形，或只在较窄假设下成立。作者从自旋位移矢量出发，得到规范不变的守恒自旋流；这个量子几何量刻画相反自旋在实空间中的分离。一般电导公式通过自旋加权的 Wilczek–Zee 联络显出非阿贝尔结构，在一定条件下可退回先前的阿贝尔表达式。该理论适合第一性原理计算，意在为各类自旋电子学材料的自旋输运提供微观基础。

---

### 二、非厄米系统与纠缠

**6. Generalized bulk-entanglement correspondence in non-Hermitian chiral moiré lattices**
- 作者：Guo-Qing Zhang, Shi-Hai Dong, Dan-Wei Zhang
- 链接：[arXiv:2612.36134](https://arxiv.org/abs/2612.36134)（`quant-ph`，新投稿）
- 为何贴合：非厄米拓扑与纠缠的对应，同时涉及线能隙和点能隙。
- 内容要点：作者研究一维非厄米手性莫尔晶格中，体纠缠如何跟踪退耦手性块的拓扑。破缺厄米性后，手性非对角块带有绕数对 $(W_+, W_-)$，二者之和区分线能隙与点能隙。数值上，双正交纠缠占据谱在 $\mathrm{Re}(\xi)=0.5$ 处的成对零模数满足 $N_{\mathrm{pairs}}=\min(-W_+, W_-)$，对两类能隙都成立。这些纠缠零模在相对的纠缠边界上有稳固的子晶格极化；纠缠熵在线能隙相为面积律饱和，在点能隙相为对数标度。解析论证与多组参数的数值结果一致，把复贝里相位、谱拓扑和纠缠熵放在同一对应里。

**7. Dynamical transitions between scattering and bound states of magnons driven by complex interactions**
- 作者：Kun-Liang Zhang
- 链接：[arXiv:2612.36717](https://arxiv.org/abs/2612.36717)（`cond-mat.mes-hall`，新投稿）
- 为何贴合：非厄米自旋链中的磁振子动力学，属于开放/非厄米多体与磁性激发。
- 内容要点：作者研究带复纵向相互作用的非厄米自旋 $1/2$ XXZ 链中，散射磁振子与束缚磁振子的动力学。相互作用的虚部为正时偏向束缚构型，为负时偏向散射态。数值演化显示，起初分开的磁振子会收缩成紧簇，起初相邻的簇则会因散射分量占优而铺开；四个磁振子和有限 Néel 畴也有同样的选择。强相互作用极限下，作者给出描述相邻磁振子对关联传播的有效哈密顿量。加上纵向磁场梯度后，单个磁振子与紧束缚对有不同的布洛赫周期，二者权重变化会在宽的呼吸图案与紧凑的对运动之间过渡。

**8. Perfect state transfer in $PT$-symmetric spin chains**
- 作者：Maxim Derevyagin, Emily Shteynberg, Adrian deCola, Adam M. Deinhardt, Max Meynig, Andrew Rittenberg
- 链接：[arXiv:2612.36223](https://arxiv.org/abs/2612.36223)（`quant-ph`，新投稿）
- 为何贴合：PT 对称、非厄米自旋链上的完美态传输及其谱条件。
- 内容要点：作者研究一类 PT 对称 XX 型自旋链，其一激发扇区哈密顿量是非厄米三对角矩阵。完美态传输要求谱为实且简单；谱刻画用本征值间隙和相应本征矢的符号给出。与厄米情形不同，相邻谱间隙可以是 $\pi/T$ 的奇数倍或偶数倍，$T$ 为传输时间；满足刻画的谱数据也不总能在给定耦合构型中实现。作者求解相应的逆谱问题，给出存在判据和显式重构公式，并推广 Vinet 与 Zhedanov 的谱手术，构造出若干具有完美态传输的非厄米 PT 对称自旋链。文末例子说明，正则性失败时会出现另一种耦合构型，并在成对格点之间同时传输。

---

### 三、神经网络量子态、量子机器学习与量子传感

**9. Theory of scaling laws for lazy training dynamics of neural quantum states**
- 作者：Tevž Lotrič, S. A. Parameswaran, Akshat Pandey
- 链接：[arXiv:2612.35604](https://arxiv.org/abs/2612.35604)（`cond-mat.dis-nn`，新投稿）
- 为何贴合：神经网络量子态的训练动力学，直接对应神经网络波函数这条兴趣。
- 内容要点：大型神经网络已被用作量子哈密顿量基态的变分拟设，通过对变分能量做梯度下降来优化，但基态性质如何随训练时间被学会，所知仍少。作者在宽网络的“懒训练”设定下，研究可以细致理解训练动力学的问题，并表明网络以训练时间的幂律收敛到基态。这个可解参照被用来勾画神经网络在多种问题上学习量子基态的图像。

**10. Memory requirements and learning horizons in autoregressive neural quantum states**
- 作者：Dongheng Qian, Jing Wang
- 链接：[arXiv:2612.36616](https://arxiv.org/abs/2612.36616)（`quant-ph`，新投稿）
- 为何贴合：分析自回归神经网络量子态何时因记忆不足、何时因训练传不远而失败。
- 内容要点：神经网络量子态失败时，往往分不清是网络太小、表示不了目标态，还是训练找不到已经存在的表示。作者指出，自回归网络的规模下界由割上必须存储的信息决定，这项信息是振幅与相位两部分之和，因此概率均匀的态仍可能因为相位而需要较大记忆。二维簇态和一族宇称约束态的显式循环网络表明这个下界是紧的。可学习性则由信息必须在网络中传递的距离决定：循环网络有一个经验学习视界，超过该距离的关联即使把网络加宽也学不会，相位和概率都如此。二维格子增大后，局域关联会超出视界；加入跳跃连接可以恢复可学习性，此时与下界同阶的记忆就足以学会这两个例子。

**11. Hamiltonian-blind forecasting of quantum many-body observables with an in-context transformer propagator**
- 作者：Alessio Pecilli, Matteo Rosati
- 链接：[arXiv:2612.37092](https://arxiv.org/abs/2612.37092)（`quant-ph`，新投稿）
- 为何贴合：用机器学习预测量子多体动力学，且覆盖哈密顿量未知的情形和未知耗散的开放系统。
- 内容要点：量子多体动力学的机器学习预测器通常在单一哈密顿量上训练和测试，这时从过去到未来观测量的线性映射可以和 Transformer 一样准。作者改看哈密顿量、耦合和相互作用图都未知、并且逐条输入都会变的设定，预测器只看到一小段单比特和两比特期望值作为上下文。他们提出 HaBICoP：置换等变的时空 Transformer 读取上下文，再构造保范的线性生成元来推进学到的潜状态。在未见耦合的十比特随机图横场伊辛模型上，单比特期望的相对误差在 12–42 个时间步内保持低于 50%，而同一上下文识别出的动态模态分解只有 4–5 步。在六个哈密顿量家族上训练的同一个模型，在不被告知家族的情况下都优于动态模态分解，同一架构也能预测耗散率未知的开放系统。闭合系统里，无论线性还是学习模型，两比特关联都只能逐点预测很少几步；作者认为障碍在于从上下文重建隐藏量子态，而不是识别哈密顿量。

**12. Quantum spin squeezing and signal amplification with a single spin qudit**
- 作者：Benjamin Wilhelm, Anders Kringhøj, Martin Nurizzo, Rocky Y. Su, Arjen Vaartjes, Danielle Holmes, Mark R. van Blenkenstein, Xi Yu, Kai-Syang Hsu, Alexander M. Jakob, Fay E. Hudson, Kohei M. Itoh, Andrew S. Dzurak, David N. Jamieson, Andrea Morello
- 链接：[arXiv:2612.35974](https://arxiv.org/abs/2612.35974)（`quant-ph`，新投稿）
- 为何贴合：单粒子自旋压缩与磁信号放大，属于量子传感和计量。
- 内容要点：自旋压缩原本用于产生多体纠缠、使计量精度超过标准量子极限，但在自旋系综中实验上仍然困难。作者在不借助多体相互作用的情况下实现自旋压缩：对硅中单个高自旋 $^{123}\mathrm{Sb}$ 核施加核电共振，实现两轴反向扭曲，该过程被预言可以饱和自旋涨落的海森堡极限。所得压缩态把量子投影噪声降到标准量子极限以下 $6.6(3)\,\mathrm{dB}$。在时间反演协议中使用压缩后，磁信号放大相对标准量子极限最高达到 $6.1(4)\,\mathrm{dB}$。作者据此把高自旋核看作量子增强计量的平台，并指向用单粒子资源做精密传感。
