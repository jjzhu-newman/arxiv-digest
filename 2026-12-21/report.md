# 12/21 arXiv 兴趣摘要（工作日）

扫了 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。这一批是 **Monday, 21 December 2026** 的公告，覆盖美东周五 14:00 至周一 14:00 的投稿；整理时各分类的 new 列表页均已标注为该日期。列表中新投稿为：cond-mat 106、quant-ph 88、hep-th 35、math-ph 11、cs.LG 143、stat.ML 10；交叉为：cond-mat 45、quant-ph 34、hep-th 30、math-ph 32、cs.LG 121、stat.ML 19。已对照此前已荐的 701 篇去重（本批无重复），未收替换稿。

今天交错磁/自旋电子学、非厄米/开放系统与 Floquet/量子传感三条线都很饱满。交错磁与拓扑自旋方向有四篇：二维蜂窝磁体中轨道序驱动的交错磁可实现 219 meV 自旋劈裂并用圆偏振光 Floquet 调控转化为奇宇称劈裂，$\mathrm{V}_{1/3}\mathrm{NbS}_2$ 中六重各向异性压制 DMI 稳定手性交错磁，$\mathrm{MnBi}_2\mathrm{Te}_4/\mathrm{In}_2\mathrm{Se}_3$ 异质结中铁电极化翻转实现反常自旋霍尔电导一个量级以上的非易失开关，以及任意陈数能带下以复合费米子零模统一刻画分数陈绝缘体拓扑。非厄米与开放系统有四篇：电路拓扑实验首次在非厄米点能隙相中观测到临界对数纠缠与带隙内纠缠模，Kawabata 与 Saito 提出时间尺度分辨的 Liouvillian 长时间能谱统计以调和耗散量子混沌的谱与动力学判据，二次 Lindblad 超导高斯系统中用 QFI 分解揭示耗散激活的非费米面传感通道，以及基于层次运动方程证明非马尔可夫环境记忆可作为连续量子传感资源并缓解探测器缺陷。Floquet 与物理信息机器学习另有四篇：结构光把光束斯托克斯纹理逐点写入拓扑绝缘体薄膜的实空间陈纹理，第二 Stiefel–Whitney 数强制保护的循环 Floquet 金属作为反常 Floquet 相的母态，离散时间准晶体在量子相位估计中实现超越混沌区的海森堡标度灵敏度，以及无数据物理信息变分扩散框架 BRAID 解决多模态 PDE 下标准 PINN 坍缩到单一解分支的痛点。按兴趣锚点筛了 **12 篇**，全部为新投稿。本日无法直连本地 Zotero 库，对照了缓存的 arXiv ID 列表（187）与本地库副本题名：**短名单无同 ID，也无同题**。库中有 *Symmetry-resolved entanglement in critical non-hermitian systems*、*Ferroelectric switching of quantum anomalous hall effects in MnBi2Te4 films*、*Sensing with discrete time crystals*，分别与 2612.29945、2612.30205、2612.30086 主题相近，但不是同一篇。

**建议先翻这三篇：**
1. **Orbital-Order-Driven Altermagnetism with Tunable Spin Transport and Floquet-Engineered Odd-Parity Symmetries** —— 同时串起轨道序交错磁、高自旋劈裂输运与圆偏振光 Floquet 宇称反转（偶宇称 $d/g$ 波转向奇宇称 $p/f$ 波），信息密度很高。
2. **Observation of Critical Entanglement in Non-Hermitian Topological Phases** —— 在拓扑电路上实验重建非互易 SSH 晶格的复能谱与双正交纠缠，直接验证非厄米点能隙相保留对数临界纠缠与拓扑纠缠零模。
3. **Long-Time Spectral Signatures of Dissipative Quantum Chaos** —— Kawabata 与 Saito 指出耗散量子混沌应看 Liouvillian 慢衰减模式的长时间能级排斥而非体复能谱统计，把开放系统谱统计与半经典混沌真正对齐。

---

### 1. Orbital-Order-Driven Altermagnetism with Tunable Spin Transport and Floquet-Engineered Odd-Parity Symmetries
- **作者**：Shantanu Pathak, Saswata Bhattacharya
- **arXiv**：[2612.30081](https://arxiv.org/abs/2612.30081)（`cond-mat.mtrl-sci`，新投稿）
- **贴合点**：把交错磁、自旋输运与 Floquet 光控三条核心兴趣一次打通，且给出跨 $d^1$–$d^7$ 构型的系统材料机制。
- **要点**：作者在涵盖 $d^1$–$d^7$（不含 $d^3, d^6$）电子构型的二维蜂窝磁体中研究轨道序驱动的交错磁相。由此形成的单斜相产生高达 219 meV 的非相对论自旋劈裂，呈现以 $d$ 波为主的偶宇称对称性（$\mathrm{TiGeS}_3$ 中还包含显著 $g$ 波成分），并支持高自旋极化率与大自旋劈裂角的电荷–自旋转换。进一步引入圆偏振光进行 Floquet 调控，可将平衡态偶宇称交错磁响应转化为以 $p$ 波和 $f$ 波为主导的奇宇称自旋劈裂，为光学拓展交错磁对称性与自旋输运功能提供新路径。

### 2. Observation of Critical Entanglement in Non-Hermitian Topological Phases
- **作者**：Jia-Hui Zhang, Jianning Han
- **arXiv**：[2612.29945](https://arxiv.org/abs/2612.29945)（`cond-mat.mes-hall`；交叉 `quant-ph`，新投稿）
- **贴合点**：实验直击非厄米拓扑、双正交纠缠谱与临界纠缠交叉点，和本地库里非厄米临界纠缠文献一脉相承。
- **要点**：作者利用拓扑电路搭建带可调长程跃迁的非互易 Su–Schrieffer–Heeger 晶格，通过测量电压动力学重建时间演化算符，从而实验解析复能谱与双正交纠缠性质。实验表明，与线能隙相满足面积律截然不同，绕数为 $W=1/2$ 与 $3/2$ 的非厄米点能隙相都保留了厄米临界态特有的对数纠缠熵标度。尽管两者共享对数标度，唯有 $W=3/2$ 相在纠缠谱中出现一对带隙内纠缠模，复现了对应厄米临界态之间的拓扑区分。

### 3. Long-Time Spectral Signatures of Dissipative Quantum Chaos
- **作者**：Kohei Kawabata, Keiji Saito
- **arXiv**：[2612.30504](https://arxiv.org/abs/2612.30504)（`cond-mat.stat-mech`；交叉 `cond-mat.mes-hall`、`nlin.CD`、`quant-ph`，新投稿）
- **贴合点**：非厄米随机矩阵与开放量子系统 Liouvillian 谱统计的代表性理论进展，澄清了耗散量子混沌的关键争议。
- **要点**：传统做法用 Liouvillian 体复能谱统计刻画耗散量子混沌，但其与半经典动力学的对应关系近来受到质疑。作者提出时间尺度分辨的 Liouvillian 谱统计，指出体复能谱反映的是瞬态过程，而慢衰减本征模之间的长时间能级排斥才真正对应渐近半经典混沌动力学（规则动力学则无能级排斥）。在随机 Lindbladian、耗散量子受驱陀螺与自旋二聚体上的检验显示，长时间能级间距比在半经典混沌区与规则区分别服从随机矩阵统计与泊松统计，统一了耗散混沌的谱方法与动力学方法。

### 4. Chiral Altermagnetism in $\mathrm{V}_{1/3}\mathrm{NbS}_2$
- **作者**：Yun Chen, Kesong Yang
- **arXiv**：[2612.29710](https://arxiv.org/abs/2612.29710)（`cond-mat.mtrl-sci`，新投稿）
- **贴合点**：聚焦手性交错磁体的稳定性判据与手性可控自旋/轨道霍尔响应，直接贴合交错磁与自旋电子学方向。
- **要点**：磁性插层过渡金属硫族化合物 $T_{1/3}MX_2$ 兼具手性晶体对称性与交错磁潜力，但手性对称性同时允许 Dzyaloshinskii–Moriya 相互作用（DMI），从而与共线交错磁竞争诱发螺旋磁序。作者指出面内六重磁各向异性在这场竞争中起决定性作用：当 DMI 足够弱时（如 $\mathrm{V}_{1/3}\mathrm{NbS}_2$），它可压制螺旋磁序并稳定共线手性交错磁。文章还系统分析了反常/自旋/轨道霍尔电导、Rashba–Edelstein 效应及 Kerr/Faraday 磁光响应对晶体手性的依赖，表明反转手性即可有效切换相关自旋与磁光响应。

### 5. Nonvolatile Ferroelectric Switching of the Anomalous Spin Hall Effect in $\mathrm{MnBi}_2\mathrm{Te}_4/\mathrm{In}_2\mathrm{Se}_3$ Heterostructures
- **作者**：X. Zhang, K. Rao, Zhi-Xin Guo
- **arXiv**：[2612.30205](https://arxiv.org/abs/2612.30205)（`cond-mat.mtrl-sci`；交叉 `cond-mat.mes-hall`，新投稿）
- **贴合点**：把磁性拓扑绝缘体 $\mathrm{MnBi}_2\mathrm{Te}_4$、自旋贝里曲率与非易失反常自旋霍尔开关结合起来，与库中 $\mathrm{MnBi}_2\mathrm{Te}_4$ 铁电调控文献高度呼应。
- **要点**：作者通过第一性原理计算表明，铁电 $\mathrm{In}_2\mathrm{Se}_3$ 衬底可对单层 $\mathrm{MnBi}_2\mathrm{Te}_4$ 的反常自旋霍尔效应（ASHE）实现非易失开关。极性界面破缺反演对称性，使反常与常规自旋霍尔电导分别提升 1.3–1.8 倍和 2.1 倍；更关键的是，翻转铁电极化会使能带排列在 I 型与 III 型之间切换，触发 $\Gamma$ 点附近 $\mathrm{MnBi}_2\mathrm{Te}_4$ 价带与 $\mathrm{In}_2\mathrm{Se}_3$ 导带杂化并带来巨大自旋贝里曲率。在适度空穴掺杂下，两种极化态的 ASHE 电导相差 11–14 倍，据此提出的铁电栅控器件可仅靠脉冲切换并在断电后保持自旋流状态。

### 6. Composite Fermion Zero Modes and the Topology of Fractional Chern Insulators
- **作者**：Xiaodong Hu, Di Xiao
- **arXiv**：[2612.29973](https://arxiv.org/abs/2612.29973)（`cond-mat.str-el`；交叉 `cond-mat.mes-hall`，新投稿）
- **贴合点**：从单粒子能带几何与量子度规出发给出莫尔体系任意陈数分数陈绝缘体的微观复合费米子理论，属于拓扑物态硬核工作。
- **要点**：作者发展了任意陈数 $C$ 布洛赫能带中的复合费米子（CF）微观理论：长波极限下 CF 感受到由电子色散以及量子度规迹与贝里曲率之差构成的有效标量势。在势为常数的“椭圆极限”下，给出 Jain 填充 $\nu=p/(2sp+1)$ 时的 Atiyah–Singer 指标 $\operatorname{Ind}(d_+)=2sp(1-C)+1$，据此解释了为何 $C=1$ 时唯一 CF 零模保护常规霍尔响应、$C\ge 2$ 时零模缺失允许理想平带中也发生 CF 能带反转，以及 $C=0$ 时局域破缺迹条件如何隔离出 $\mathcal{C}_{\mathrm{CF}}=+1$ 的拓扑 CF 能带。在两种 $\nu=1/3$ 莫尔石墨烯模型中，理论成功解释了 $C=2$ FCI 的霍尔电导跳变与类 Laughlin 的 $C=0$ FCI 涌现，且 HyperDet 构造的基态子空间与精确对角化重叠达 92.5%–98.2%。

### 7. Structured light writes real-space Chern textures in topological insulator films
- **作者**：Mohammad Shafiei, Milorad V. Milošević
- **arXiv**：[2612.30524](https://arxiv.org/abs/2612.30524)（`cond-mat.mes-hall`，新投稿）
- **贴合点**：把常规全局 Floquet 调控推进到实空间可编程陈数纹理，兼具 Floquet 工程与拓扑边界态调控价值。
- **要点**：作者证明利用空间结构光可在超薄拓扑绝缘体薄膜中按需写入并重构实空间陈纹理。对于缓变非共振光场，旋转与时间平移对称性保证局域 Floquet 拓扑在逆频率展开的所有阶上仅由局域光强与圆偏振度决定，从而建立光束斯托克斯纹理到材料陈纹理的逐点映射：光强定畴界，螺旋度定陈数符号。以 $\mathrm{Bi}_2\mathrm{Se}_3$ 薄膜为例，涡旋光束可写出带反向手性边缘态的量子反常霍尔环带，矢量与全庞加莱光束则沿线偏振线拼出相邻反号陈数畴与成对同向手性通道，超越高频与局域近似的实空间拓扑标记计算进一步验证了方案可行性。

### 8. Stiefel--Whitney Parents of Anomalous Floquet Phases
- **作者**：Volker Karle
- **arXiv**：[2612.30141](https://arxiv.org/abs/2612.30141)（`cond-mat.mes-hall`；交叉 `cond-mat.quant-gas`、`quant-ph`，新投稿）
- **贴合点**：用第二 Stiefel–Whitney 拓扑不变量为反常 Floquet 绝缘体找到对称保护的母态，补齐 Floquet 拓扑分类直觉。
- **要点**：反常 Floquet 相在所有能带陈数为零的情况下仍在每个准能隙中承载手性边缘态，其与平庸相之间的能隙闭合通常被视为偶然且逐个发生。作者构造了频闪算符的无能隙母态——循环 Floquet 金属（cyclic Floquet metal）：其第二 Stiefel–Whitney 数强制要求任意相邻准能带间都出现奇数个狄拉克锥，这在静态能带中是被费米子加倍定理禁止的。引入破缺保护对称性的质量项后，所有狄拉克锥同步打开能隙，并依质量符号分别流入平庸相或反常 Floquet 绝缘体，同时 Stiefel–Whitney 数决定了量子化 Floquet 磁化与轴子耦合跳变的奇偶性；文中还给出了三能带最近邻 kagome 显式驱动协议。

### 9. Characterizing quantum metrological resources and dissipation-induced enhancement in quadratic Lindbladians
- **作者**：Koray Aydoğan, Fiona J. Burnell, Kade Head-Marsden, Anthony W. Schlimgen
- **arXiv**：[2612.29668](https://arxiv.org/abs/2612.29668)（`quant-ph`，新投稿）
- **贴合点**：横跨开放量子系统、非厄米有效描述与量子精密测量，系统拆解稳态耗散如何真正增强量子费舍尔信息。
- **要点**：现有耗散量子传感方案多依赖有效非厄米哈密顿量描述的短时瞬态演化，而稳态耗散增强的物理来源往往纠缠在一起。作者针对 Lindblad 二次超导高斯系统提出量子费舍尔信息（QFI）的分解方法，可清晰区分临界点附近、存在边界模以及耗散改变系统对称性时的不同灵敏度增强机制。借助该分解，文章揭示了一类由环境相互作用激活的新型传感通道——它源自远离费米面的能带交叉，在纯哈密顿基态下无法触及，为设计兼顾稳态与瞬态的鲁棒耗散量子传感协议提供直接指导。

### 10. Non-Markovianity as a Resource for Continuous Sensing
- **作者**：Jan Carlo Schumann, Robert Mattes, Albert Cabot, Igor Lesanovsky, Parvinder Solanki
- **arXiv**：[2612.30898](https://arxiv.org/abs/2612.30898)（`cond-mat.stat-mech`；交叉 `quant-ph`，新投稿）
- **贴合点**：把非马尔可夫开放系统记忆效应直接转化为连续量子传感的精度资源，与开放系统＋量子传感双主线高度契合。
- **要点**：连续量子传感通过收集系统泄漏到环境中的信息估计未知参数，但现有框架大多局限于无记忆的马尔可夫热库。作者基于层次运动方程（HEOM）建立了面向非马尔可夫结构热库的连续传感分析框架，可高效计算可获取信息量与终极精度极限。结果表明，环境记忆不仅显著提升参数估计精度，还能有效抵消实际实验中探测效率不足带来的性能退化；在多体情形下，环境记忆与集体效应可作为彼此互补、独立可调的两种传感资源协同放大灵敏度。

### 11. Quantum phase estimation with discrete time crystals and quasicrystals
- **作者**：Subhajit Podder, Sk Anisur, Sayan Choudhury
- **arXiv**：[2612.30086](https://arxiv.org/abs/2612.30086)（`quant-ph`，新投稿）
- **贴合点**：把 Floquet 周期驱动下的离散时间晶体/准晶体用作海森堡标度量子传感探针，和库里时间晶体传感论文正好接上。
- **要点**：作者在周期受驱 Lipkin–Meshkov–Glick（LMG）模型中系统评估离散时间晶体（DTC）与离散时间准晶体（DTQC）作为量子相位估计资源的潜力。从完全 $+x$ 极化自旋态出发经受驱演化并编码未知集体旋转相位，长时间量子费舍尔信息在 DTC 相边界、DTQC 区及混沌区均呈现随系统尺寸平方增长的海森堡标度。更有意思的是，在很宽的驱动参数范围内，DTQC 相制备的探针灵敏度反而高于延展混沌区；结合 Husimi 分布与相空间参与率分析，作者将该优势归因于 DTQC 演化态被局域束缚在狭窄的赤道带内，说明鲁棒非遍历动力学在量子传感中可胜过混沌演化。

### 12. BRAID: Weaving Multiple Solution Branches in Multi-Modal PDEs
- **作者**：Sawan Kumar, Souvik Chakraborty
- **arXiv**：[2612.30443](https://arxiv.org/abs/2612.30443)（`stat.ML`；交叉 `cs.LG`，新投稿）
- **贴合点**：直击 PINN 在多解分支非线性 PDE 上坍缩到单一分支的经典难题，属于物理信息神经网络方法层面的扎实推进。
- **要点**：同一组物理参数下多模态 PDE 往往存在多个孤立解分支，标准 PINN、神经算子及单分支变分后验在此类问题中容易发生模式坍缩并低估不确定性。作者提出首个纯物理信息、无监督数据的变分求解框架 BRAID：通过耦合离散分支后验、参数–分支空间上的稀疏高斯过程潜变量以及诱导变量上的扩散桥，将离散分支不确定性与分支内连续不确定性解耦，并仅用残差与边界能构成的物理吉布斯势训练频谱场解码器。理论证明了单分支变分族存在非零反向 KL 间隙并给出防坍缩界；在 1D 至 3D 的五个基准测试中，单个 BRAID 模型在所有随机种子下都能完整找回全部目标解分支，而 PINN 集成、不确定性 PINN、物理信息神经算子乃至带参考初场的 deflation 方法均出现漏支或坍缩到平庸解。
