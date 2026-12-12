# 哺乳动物味觉受体与五种基本味觉编码：Zuker–Ryba 的 T1R/T2R 体系

> **日期 / Date：** 2026-12-12 20:15（Asia/Shanghai）
> **学科 / Field：** 生理学或医学（感官神经科学 / 化学感受 / Physiology or Medicine — Sensory Neuroscience, Chemoreception）
> **状态 / Status：** Open — formal statement, NOT proved（开放命题，仅作形式化占位，未完成证明）
> **仓库 / Repo：** `haibo18/doubao-nobel-taste-receptors-zuker-skill`

## 1. 研究背景 / Background

味觉是哺乳动物最后被阐明的基本感觉之一。长期以来，学界不清楚舌头上的味觉受体细胞如何把甜、咸、酸、苦、鲜五种基本味质编码为神经信号。1990 年代末起，智利裔分子遗传与神经生物学家 **Charles S. Zuker** 与美国国立牙科与颅面研究所（NIDCR/NIH）遗传学家 **Nicholas J. P. Ryba** 长期合作，通过对舌味蕾的 cDNA 差异筛选与对人类基因组草图的数据挖掘，鉴定并表征了介导五种基本味觉的 G 蛋白偶联受体（GPCR）与专属味觉受体细胞，确立了“一个细胞编码一种味质、并硬连接至吸引或厌恶本能行为”的编码范式。

里程碑论文：

- **Hoon, Adler, Lindemeier, Battey, Ryba, Zuker**, “Putative mammalian taste receptors: a class of taste-specific GPCRs with distinct topographic selectivity,” *Cell* 96: 541–551 (1999)：以味觉细胞与非味觉舌组织 cDNA 文库差异筛选，鉴定出两个味觉特异的 C 类 GPCR，初名 TR1/TR2（后命名 T1R1/T1R2）。
- **Adler, Hoon, Mueller, Chandrashekar, Ryba, Zuker**, “A Novel Family of Mammalian Taste Receptors,” *Cell* 100: 693–702 (2000)：借助 5p15 上与苦味物质 PROP（6-n-propyl-2-thiouracil）尝味能力连锁的位点，从人类基因组草图挖掘出首个苦味受体 T2R-1，并扩展出整个 **T2R（Tas2R）苦味受体家族**（小鼠约 36 个功能基因、人约 25 个），均选择性表达于味觉受体细胞并与味转导素（gustducin）共表达。
- **Nelson, Hoon, Chandrashekar, Zhang, Ryba, Zuker**, “Mammalian sweet taste receptors,” *Cell* 106: 381–390 (2001)：确立 **T1R2+T1R3 异二聚体为甜味受体**（响应天然糖与人工甜味剂），**T1R1+T1R3 异二聚体为鲜味（umami，谷氨酸）受体**；T1R3 对应小鼠 sac（糖精偏好）位点。
- **Tan, Sisti, Jin, …, Ryba, Zuker**, “High salt recruits aversive taste pathways,” *Nature* 494: 472–475 (2013)：极高盐度并非由独立“咸”受体通道编码，而是招募厌恶性的酸/苦通路。
- 2003 年 Zuker–Ryba 组首次在行为小鼠中以 RASSL（设计受体）靶向表达于甜/苦味觉细胞，改写其对无味配体的吸引/厌恶行为，证明受体细胞与本能行为之间的硬连接；2025 年 Zuker 组解析人甜味受体（TAS1R2/TAS1R3）结构，为理性设计甜味调节剂、减糖控热量提供结构基础。

**人物与机构：**
- Charles S. Zuker，1957 年生于智利阿里卡（Arica）；智利瓦尔帕莱索天主教大学生物本科（1973–1977），MIT 博士（1977–1983，导师 Harvey Lodish），UC Berkeley 博士后（1983–1986，师从 Gerald Rubin）；1987–2009 年任教于加州大学圣迭戈分校（UCSD，1989 年起任 HHMI 研究员，Kinsella 神经生物学讲席），2009 年起任哥伦比亚大学生物化学与分子生物物理学及神经科学教授、Zuckerman 研究所首席研究员，1989 年起为霍华德·休斯医学研究所（HHMI）研究员，2009–2017 年兼任 Janelia 研究园 Senior Fellow。荣誉（非诺奖）：**2026 年 Wolf Prize in Medicine**（颁奖词：“For revolutionizing our understanding of taste, the last of our senses to be elucidated”）；2004 年当选美国国家科学院（NAS）院士、2006 年国家医学院（NAM）院士、2001 年美国艺术与科学院院士、2014 年 AAAS Fellow、1999 年 ARVO Cogan Award。
- Nicholas J. P. Ryba，NIDCR/NIH 遗传学家，与 Zuker 长期合作完成受体鉴定与编码范式。

**理论前置与划界：** 需与 **2004 年诺贝尔生理学或医学奖嗅觉受体**（Richard Axel、Linda Buck，嗅觉 GPCR 与嗅球拓扑映射）区分：本课题为舌面味觉 T1R/T2R 体系；Matsunami–Montmayeur–Buck 2000 年 *Nature* 曾平行独立报道 T2R 家族，属同代竞争发现，核心归属以 Zuker–Ryba 系列 *Cell* 工作为准。需与 **2021 年温度与触觉受体**（Julius 的 TRPV1、Patapoutian 的 PIEZO 通道）区分：后者为皮肤温度/机械感受，非味觉。酸受体 Otop1、上皮钠通道 ENaC 介导的低盐咸味由其他实验室主导，不并入本课题。味觉受体方向迄今未获诺贝尔生理学或医学奖。

## 2. 待解命题 / Open Problem

- 单细胞—单味质编码的定量模型：如何形式化“每个味觉受体细胞只表达并传导一种味质、其输出硬连接至吸引或厌恶环路”的细胞—神经对应关系？
- 受体组合调谐与配体识别：T1R 异二聚体的广谱甜味/鲜味调谐、T2R 家族的多配体交叉识别，如何定量预测受体—配体结合谱与阈值？
- 受体细胞到本能行为的硬连接：受体类型、中枢投射与先天趋近/回避行为之间的因果映射如何严格建模？
- 高盐招募厌恶通路、gut–brain axis 对糖脂“想要（wanting）”与舌面“喜欢（liking）”分离等后续发现，如何纳入统一编码框架？

> 说明：本仓库的 `Topic.lean` 仅提供占位 stub（`def candidateStatement : Prop := True`；`theorem candidate : candidateStatement := by sorry`），并未把上述命题完整形式化为可证明定理。

## 3. 预期贡献 / Expected Contribution

- 为味觉受体文献提供可追溯事实骨架：Hoon–Adler–Ryba–Zuker 1999 *Cell* 96:541-551、Adler–Hoon–Mueller–Chandrashekar–Ryba–Zuker 2000 *Cell* 100:693-702、Nelson–Hoon–Chandrashekar–Ryba–Zuker 2001 *Cell* 106:381-390、Tan 2013 *Nature* 494:472-475，以及人物履历与所获非诺奖认可（2026 Wolf Prize、NAS/NAM/AAAS）。
- 划清本课题与已建仓嗅觉受体（2004 已获奖）、2021 温度触觉 PIEZO/TRPV、以及酸受体 Otop1/咸味 ENaC 之间的边界，聚焦 T1R/T2R 甜味—鲜味—苦味编码与单细胞硬连接范式。
- 为后续把味觉受体表达、单细胞调谐与行为硬连接形式化为 Lean 4 命题留出占位。

## 4. 局限与风险 / Limitations and Risks

- 「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测**，不代表原创科研成果；味觉受体方向迄今未获诺贝尔生理学或医学奖。
- 五种味质中酸（Otop1）、低盐咸（ENaC）由其他团队主导，本课题以 Zuker–Ryba 的 T1R/T2R 甜—鲜—苦与单细胞编码为主，不替代完整味觉生物学。
- T2R 家族存在多实验室平行发现（含 Buck 组 2000 *Nature*），归属与贡献权重存在历史叙事差异；高盐、酸、咸的完整机制仍有争论。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。

## 5. 关键资料 / References

1. Hoon, M. A., Adler, E., Lindemeier, J., Battey, J. F., Ryba, N. J. P., Zuker, C. S., “Putative mammalian taste receptors: a class of taste-specific GPCRs with distinct topographic selectivity,” *Cell* 96: 541–551, 1999（T1R1/T1R2 鉴定）。
2. Adler, E., Hoon, M. A., Mueller, K. L., Chandrashekar, J., Ryba, N. J. P., Zuker, C. S., “A Novel Family of Mammalian Taste Receptors,” *Cell* 100: 693–702, 2000（T2R 苦味受体家族）。
3. Nelson, G., Hoon, M. A., Chandrashekar, J., Zhang, Y., Ryba, N. J. P., Zuker, C. S., “Mammalian sweet taste receptors,” *Cell* 106: 381–390, 2001（T1R2+T1R3 甜、T1R1+T1R3 鲜）。
4. Columbia Zuckerman Institute，Charles S. Zuker 教授页（履历、荣誉、研究概述，含 2026 Wolf Prize 条目）：https://zuckermaninstitute.columbia.edu/charles-s-zuker-phd
5. Columbia Zuckerman Institute，“Wolf Prize in Medicine Goes to Neuroscientist Charles Zuker”（2026-10-01，颁奖词与五项基本味觉、gut–brain 概述）：https://zuckermaninstitute.columbia.edu/wolf-prize-medicine-goes-neuroscientist-charles-zuker
6. Columbia Zuckerman Institute，“From The Tongue To The Brain”（1999 T1R1/T1R2、2000 T2R、2001 T1R3 史与单细胞编码）：https://zuckermaninstitute.columbia.edu/tongue-brain
7. Charles S. Zuker 官方 CV（论文与任职清单，含上述 *Cell* 页码）：https://zukerlab.squarespace.com/s/Charles-Zuker-CV-a8dc.pdf
8. HHMI 新闻，“Scientists Unveil the Structure of the Receptor Responsible for How We Taste Sweetness”（2025-05-07，人甜味受体 TAS1R2/TAS1R3 结构与减糖应用）：https://www.hhmi.org/news/scientists-unveil-structure-receptor-responsible-how-we-taste-sweetness

## 6. 仓库结构 / Repository Structure

```
doubao-nobel-taste-receptors-zuker-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md      # 逐条对齐的英文摘要
├── Topic.lean        # Lean 4 开放命题 stub（namespace NobelDaily，sorry 占位）
├── lakefile.toml     # Lake 配置，lean_lib 名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 7. 许可 / License

本仓库内容以 **Apache-2.0** 许可发布；`Topic.lean` 中的 `sorry` 为开放目标占位，不代表已完成证明或原创科研成果。
