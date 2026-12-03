# 12/3 arXiv 兴趣摘要（工作日）

扫了今晚新上线的 `cond-mat`、`quant-ph`、`hep-th`、`math-ph`，以及 `cs.LG` / `stat.ML` 里偏物理信息或量子的条目。公告页标注 **Thursday, 3 December 2026**，是常规周四批次（约周二 14:00–周三 14:00 ET 的投稿，周三 20:00 ET 公布）。新投稿：cond-mat 96、quant-ph 63、hep-th 40、math-ph 17、cs.LG 132、stat.ML 14（交叉与替换未计入）。已排除此前已荐的 571 篇。本日主题较集中的有：用晶体对称性工程打开交错磁中被对称禁戒的反常霍尔、用八极磁光响应读取自旋分流电导，以及无点击极限下非厄米费米点对如何决定稳态纠缠标度。此外还有环境相干诱导的 Liouvillian 例外点、从体测量读出开放边界谱与复动量、混态与无隙拓扑相的统一分类、开放自旋系统的簇截断 Wigner 方法、用物理引导神经网络量子态处理极性分子的自束缚与手性配对、抗退相干的分布式量子传感，以及量子点–拓扑环中的连续谱束缚态和无序格子中的量子 Mpemba 效应。按兴趣锚点筛了 **12 篇**（全部为新投稿；未收交叉或替换稿；跳过假阳性或弱相关如钍核同核异能素布居转移的 PINN 控制、向列微腔中的缺陷结构、硬质合金形变、上皮组织力学信号、电力系统潮流的物理信息图网络，以及更偏器件热管理的斯格明子衬底散热；近邻但未再拉长名单的还有谱局域器下的非均匀体边对应、无隙拓扑相中的分数化激发、二次带接触重构产生的量子几何 pinch points、用编码器–解码器估计开放系统参数、自适应量子核小样本分类，以及用经典预热算法复现 Floquet 量子优势实验等）。本日用户机 Zotero 离线，仅对缓存的 arXiv ID 列表（187，约 10/30）做只读核对：**短名单无同 ID**；主题近邻未逐条标注。

**建议先翻这三篇：**
1. **Spin-orbit-induced magnetism and crystal-symmetry design of anomalous Hall effect in altermagnets** —— 给出交错磁反常霍尔电导的自旋 Laue 群分类，并说明如何用薄膜晶体取向打开体态中被对称禁戒的 AHE——交错磁 × 自旋轨道/对称性工程。
2. **Octupolar magneto-optics of altermagnets: Spin conservation, spin-orbit coupling, and surfaces** —— 建立交错磁八极磁光响应的第一性原理理论，把零光子波矢磁光看不到的自旋分流电导读出来——交错磁 × 磁光探测。
3. **Universal mechanism for entanglement phase transitions in the no-click limit** —— 在无点击极限的长程 Kitaev 链中，解析给出非厄米费米点对如何决定稳态纠缠标度与有效中心荷——非厄米开放极限 × 纠缠相变。

---

### 1. Spin-orbit-induced magnetism and crystal-symmetry design of anomalous Hall effect in altermagnets
Jiahao Shentu · Jianting Dong · Yizhuo Song · Qing Zhang · Chen Wang · Jia Zhang · [arXiv:2612.04072](https://arxiv.org/abs/2612.04072) · cond-mat.mtrl-sci · new

**为何相关：** 给出交错磁反常霍尔电导的自旋 Laue 群分类，并说明如何用薄膜晶体取向打开体态中被对称禁戒的 AHE——交错磁 × 自旋轨道/对称性工程。

要点：交错磁原则上允许净磁矩与反常霍尔，但大多数已发现材料的磁基态里反常霍尔电导被对称性强迫为零，因而难以用普通 AHE 电学读取反铁磁序。与铁磁体不同，这里的 AHE 同时依赖 Néel 矢量与自旋轨道耦合诱导的净磁矩。作者按群表示与自旋群理论，为 10 个自旋 Laue 群给出领头阶贡献，并在 $g$ 波交错磁 CrSb 上检验：体相基态 AHC 为零，但薄膜可以出现可观 AHC。尤其是 CrSb (1-100) 薄膜即使在非相对论极限下能带自旋简并，费米能处本征 AHC 仍可达数百 S/cm，且随反铁磁序参量的变化得到第一性原理验证。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 2. Octupolar magneto-optics of altermagnets: Spin conservation, spin-orbit coupling, and surfaces
Shun Zhou · Fangwei Han · Qi Zhang · Shen V. Chong · [arXiv:2612.03259](https://arxiv.org/abs/2612.03259) · cond-mat.mtrl-sci · new

**为何相关：** 建立交错磁八极磁光响应的第一性原理理论，说明它如何在零光子波矢磁光看不到自旋分流电导时把它读出来——交错磁 × 磁光探测。

要点：自旋分流电导 $\Delta\sigma$ 是交错磁用于自旋电子学的关键输运量，但 $q=0$ 的常规磁光对它不敏感。作者给出对光子波矢 $\mathbf{q}$ 二阶、时间奇数的反对称电导（八极磁光），并计算 CrSb、RuO$_2$ 与 KV$_2$Se$_2$O。无自旋轨道耦合时，各自旋的连续性方程把该响应与 $\Delta\sigma$ 精确联系起来；常展宽只是把 $1/\omega$ 换成 $1/(\omega+i/\tau)$。SOC 通过 $\lambda L_zS_z$ 产生的轨道流在可见光区随 $\lambda$ 增大，并在 RuO$_2$（1.7 eV）与 KV$_2$Se$_2$O（2.2 eV）处超过自旋贡献；$g$ 波 CrSb 的 $\Delta\sigma$ 为零，响应全部来自 SOC。十个表面中只有 KV$_2$Se$_2$O(001) 满足干净读出条件：约 0.8 eV、斜入射 Kerr 角 0.8–1.8 $\mu$rad，可由对角介电函数的闭式因子给出复的 $\Delta\sigma_{xx}$，并进而得到直流自旋分流比。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 3. Universal mechanism for entanglement phase transitions in the no-click limit
Shan-Zhong Li · Zhi Li · [arXiv:2612.02993](https://arxiv.org/abs/2612.02993) · quant-ph · new

**为何相关：** 在无点击极限的长程 Kitaev 链中，解析给出非厄米费米点对如何决定稳态纠缠标度与有效中心荷——非厄米开放极限 × 纠缠相变。

要点：作者用块 Toeplitz 关联矩阵的 Fisher–Hartwig 分析，得到有效中心荷的解析式：每一对有效费米点给出一项可加贡献，大小由局域谱参数决定，并与数值模拟相符。每对费米点对绕数贡献 $+1$ 或 $-1$；绕数的绝对值等于对数，当且仅当所有贡献同号。由此把稳态纠缠标度与谱结构直接联系起来，并提供调节有效中心荷的途径。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 4. Measuring the spin-splitter conductivity of altermagnets with light
Shun Zhou · Fangwei Han · Qi Zhang · Shen V. Chong · [arXiv:2612.03247](https://arxiv.org/abs/2612.03247) · cond-mat.mtrl-sci · new

**为何相关：** 与第 2 篇同一作者组的短文，把八极磁光与自旋分流电导的对应收成可操作的光学读出方案——交错磁 × 光探测。

要点：无自旋轨道耦合时，自旋守恒把八极磁光响应与自旋分流电导精确绑定。对 CrSb、RuO$_2$ 与 KV$_2$Se$_2$O 的第一性原理计算表明，可见光区占主导的是自旋轨道激活的轨道流；在约 0.8 eV，C 型 KV$_2$Se$_2$O(001) 斜入射 Kerr 角 0.8–1.8 $\mu$rad 即可测量该电导，表面修正低于 1%。可与长文 [2612.03259](https://arxiv.org/abs/2612.03259) 对照阅读。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 5. Environmental-Coherence-Induced Liouvillian Exceptional Points: A Collision-Model Approach
Kazunari Hashimoto · Luyang Li · [arXiv:2612.03424](https://arxiv.org/abs/2612.03424) · quant-ph · new

**为何相关：** 用碰撞模型证明，不必外加相干驱动，环境本身的量子相干就可以诱导 Liouvillian 例外点——开放系统 × 例外点。

要点：Liouvillian 例外点通常来自相干与耗散的竞争，常见做法是外加驱动。作者用量子碰撞模型，在精确的离散时间量子通道中解析给出例外点条件；连续时间极限下，它还原为 LEP，其中相干贡献来自环境量子态而非外场。在有限步通道中还找到三阶例外点，说明环境相干可以更丰富地调控谱结构。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 6. Exposing Open-Boundary Spectra and Complex Momenta from Bulk Measurements
Ao Yang · Chen Fang · [arXiv:2612.04099](https://arxiv.org/abs/2612.04099) · cond-mat.mes-hall · new

**为何相关：** 指出对周期体加上弱静态势，即可从推迟格林函数的一阶变化中读出开放边界谱与复动量——非厄米皮肤效应/开放边界 × 体探测。

要点：非厄米系统打开边界会重塑体谱并引入复动量，但深体内的动力学看起来不变。作者证明，用弱静态势探测周期体时，推迟格林函数的一阶变分同时暴露开放边界谱与复动量：势把出射波散射成能量与空间衰减率相同的回流波，时域演化与空间剖面给出相应能量和动量。精确选择定则表明，这种出射–回流配对一般不同于开放边界配对，但二者在开放边界谱的上包络上重合。多次散射把机制推广到高维；由于直接作用在推迟格林函数上，也可用于具有有限寿命准粒子的相互作用体系。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 7. Mixed-State and Gapless Topological Phases: a Unified Framework
Rui Wen · Alison Warman · Francisco Divi · Dominic V. Else · Sakura Schafer-Nameki · [arXiv:2612.02573](https://arxiv.org/abs/2612.02573) · cond-mat.str-el · new

**为何相关：** 用对称性拓扑场论给出任意维混态拓扑相的分类框架，并建立它与无隙拓扑相的一一对应——混态/开放 × 拓扑分类。

要点：零温纯态的有隙、无隙拓扑相已有大量分类，但退相干或开放动力学产生的混态一直缺少系统框架。作者提出，尽管物理解读不同，无隙拓扑相与混态拓扑相由同一套数据刻画：微观对称性 $\mathcal{C}$ 的 SymTFT 中的可凝聚代数，因而两者一一对应。在 1+1 维与已知混态分类一致，在 2+1 维恢复用前模张量范畴对混态拓扑序的分类，并推广到混态的对称性丰富拓扑序。一般结论依赖于把微观对称性作为关联通道的强对称性；对群对称，弱对称通道下的分类也可作为推论得到。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 8. Cluster truncated Wigner approximation for open quantum spin systems
Javad Vahedi · Martin Gärttner · [arXiv:2612.02819](https://arxiv.org/abs/2612.02819) · quant-ph · new

**为何相关：** 把截断 Wigner 方法推广到按自旋团簇精确处理的开放系统，用于 Lindblad 动力学——开放自旋系统 × 半经典模拟。

要点：已有开放系统截断 Wigner 方法以单自旋为变量，在无序或二聚化等强关联小团簇上会失准。dctwa 对团簇内部精确处理，团簇之间半经典耦合。局域耗散子在团簇相空间上呈 Kronecker 积，孤立团簇的开放动力学在团簇变量中是线性封闭的。据此构造扩散式与量子跳跃两种展开：平均起来都精确再现孤立团簇，近似只出现在团簇间的平均场耦合。对耦合对与二聚化链的精确 Lindblad 对照表明，把强相互作用自旋归入同一团簇可明显减小误差；团簇耦合强时，跳跃展开更稳健。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 9. Self-Binding and Chiral Pairing in Microwave-Shielded Fermionic Polar Molecules: Physics-Guided Neural Quantum States
Leonard Paul Bleiziffer · Lei Wang · Tao Shi · [arXiv:2612.03288](https://arxiv.org/abs/2612.03288) · cond-mat.quant-gas · new

**为何相关：** 用物理引导的神经网络量子态描述微波屏蔽费米极性分子中自束缚液滴与手性 $p$ 波配对的竞争——神经网络波函数 × 量子气体。

要点：强吸引既增强 $p$ 波配对，也倾向形成自束缚液滴。作者在准二维、零温下比较约 300 参数的紧致 Pfaffian–Jastrow 拟设与约 8000 参数的消息传递 backflow 表示：前者能抓住主要物理并便于解读配对与短程关联，解析核心因子用来施加短距渐近并稳定优化。密度关联与连通结构因子把内部成团与质心运动分开，即使实验室密度均匀也可识别紧致液滴。在扩展气体中，对称性分辨与二体密度矩阵给出手性 $p_x\pm ip_y$ 配对；经壳修正的奇偶能交错给出有限尺寸能隙估计，约达费米能的 4%。所选手性态可重构为数投影 BCS 参考加上 Jastrow 关联，并估计关联态的热力学凝聚分数约为 0.083。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 10. Decoherence-resilient distributed quantum sensing beyond the standard quantum limit
Dong-Hyun Kim · Ilhwan Kim · Yosep Kim · Seongjin Hong · Yong-Su Kim · Kwang Jo Lee · Changhyoup Lee · Hyang-Tag Lim · [arXiv:2612.02966](https://arxiv.org/abs/2612.02966) · quant-ph · new

**为何相关：** 实验演示在退相干下仍能超越标准量子极限的分布式量子传感，用局域幺正把纠缠资源保住——量子传感 × 纠缠网络。

要点：分布式量子传感用纠缠估计全局函数，但退相干常把优势降到经典以下。作者提出并实验验证一种抗噪声协议：借助局域幺正（文中为 Hadamard）在退相干下维持超越 SQL 的增强。用四光子 GHZ 态，经约 7 km 光纤在四个节点上估计平均相位，在退相干环境中相对 SQL 的增强从 $1.72\pm 0.29$ dB 提高到 $3.01\pm 0.17$ dB。为现有纠缠资源下的抗退相干量子传感网络提供一条可行路径。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 11. Topological bound states in the continuum in a non-Hermitian Hamiltonian: A single quantum dot coupled to a topological necklace
Clemente Becerra · David Zambrano · Juan Pablo Ramos-Andrade · Sergio Bravo · Pedro Orellana · [arXiv:2612.04076](https://arxiv.org/abs/2612.04076) · cond-mat.mes-hall · new

**为何相关：** 讨论量子点耦合 SSH 拓扑环中的两类连续谱束缚态，其中包括受手性子对称保护的拓扑 BIC——拓扑物态 × 开放输运。

要点：作者用格林函数研究耦合正常电极与 SSH 链环的量子点输运，发现两类连续谱束缚态。对称耦合时，孤立 SSH 链的本征态可在宇称选择定则下成为 BIC（微扰保持宇称，反称态不被耦合）。非对称耦合时，零能处出现新的 BIC，局域在链端并指数衰减进入体态，被识别为拓扑 BIC：全局系统仍继承 SSH 链的手性子对称。传输概率与态密度给出相应谱特征。标题将其放在非厄米哈密顿框架下，公开摘要未展开非厄米谱的细节。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*

---

### 12. Quantum Mpemba Effect in Disordered Lattices
P. E. Chuklanov · M. A. Less · P. V. Zakharenko · D. E. Zaitsev · A. P. Alodjants · [arXiv:2612.03770](https://arxiv.org/abs/2612.03770) · quant-ph · new

**为何相关：** 在带局域退相干的无序格子量子行走中分析量子 Mpemba 效应，并给出构造异常弛豫初态的谱启发方法——开放系统 × 无序/Liouvillian 谱。

要点：量子 Mpemba 效应是指初态离平衡更远反而弛豫更快。作者在耦合光波导网络的单光子动力学中，用 Lindblad 主方程描述图上的带局域退相干量子行走，并对规则方格子的 Liouvillian 做谱分解，找出具有选择性模态含量、异常弛豫明显的初态。引入 Watts–Strogatz 式改边后，拓扑无序对最慢弛豫扇区的布居局域化增强更明显。据此计算局域可激发性图，区分对基模的「亮区」与「暗区」，并给出确定性启发式算法来生成显著 Mpemba 初态对。强退相干经典马尔可夫极限下，无序网络的交叉与慢模局域化仍然存在，但规则格子上的交叉、振荡慢模与非正规性等没有非相干对应。

*Zotero：本日无法访问实时库；缓存 ID 列表中无同 ID。*
