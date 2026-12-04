# 智能手机 SoC 与 CPU 微架构演进（2007—2026）
## 详细技术汇报内容母稿 v0.2｜历史变化、驱动机制、厂商分化与 2027—2028 条件性参考

**编制日：2026-10-26｜研究轮次：第29轮内容整合｜状态：REPORT_CONTENT_CANDIDATE / QUALITATIVE_CONDITIONAL_PASS / EXPERT_REVIEW_PENDING / NOT_FROZEN_FOR_PPT**

> **阅读指引。** 这是一个**完整可独立阅读、可以作为后续 PPT 唯一叙事母稿**的候选报告。技术专家可按章节核查原始出处；PPT制作者应按第15章的逐页合同取材，不应将原文段落整页贴入幻灯片。它不是已签字的专家正式终稿，更不是新的CPU技术路线立项建议。原始评审基线[v1.3](08-智能手机SoC整体架构演进-技术洞察证据收敛版-v1.3.md)保持不变。

---

## 0. 给领导/技术专家先看的摘要

> **v0.2候选稿（2026-12-04）**：在v0.1基础上纳入Round 30产品化与异构AI证据，重点更新§6.1/6.2、§7、§8、§9/10、§12—16。新增证据包括CPU SME2、GPU神经图形、移动LLM prefill/decode与engine级能效、Android NPU Manager。2026 YODA和TurboInfer全文尚未逐页核验，相关数字按摘要/公开评审主张处理；MNN-AECS 2025全文只作为CPU侧相关研究，不等同于YODA的NPU扩展。**本稿仍是内容候选稿，不是专家签字终稿。**

### 0.1 本研究究竟回答什么

**一个主问题**：2007—2026，为什么智能手机SoC不是单纯“CPU越来越快、晶体管越来越多”，而是持续改变计算单元、内存/互连、无线、媒体、软件与电热管理的职责和协作方式？其中 CPU 的核内结构究竟如何变化，为什么这种变化值得投入面积/功耗，下一代又会遇到什么新瓶颈？

**我们得到的最重要判断**：

1. **[OBSERVATION] 手机SoC长期演进的核心是负载和约束驱动的职责重分工。** 早期集成计算/通信/媒体，随后出现异构核、DSP/ISP、常驻感知、NPU，再到跨引擎的共享数据、QoS与终端持续热预算。并非单一模块替代其他模块。[全SoC v1.3 §3—6](08-智能手机SoC整体架构演进-技术洞察证据收敛版-v1.3.md)
2. **[OBSERVATION] 高性能CPU不是每代只靠更宽前端、更大的ROB。** Arm A72→A76→A77→A78的变化同时涉及分支/前端、乱序/执行、缓存预取和受限功耗下的性能；Apple A8/A9未持续扩大6-wide，A12→A13的大核宽度也未再明显扩张；Samsung M3设计者强调扩宽与预测/寄存器资源匹配。[Arm连续因果](../03-analysis/Cortex-A72-A76-A77-A78-跨代因果对照-v0.1-2026-10-23.md) · [Apple历史](../03-analysis/Apple-A8-A13-代际机制与因果链-v0.1-2026-10-26.md) · [Samsung工业论文来源](../02-evidence/sources/round-25-samsung-m1-m5-engineering-paper-2026-10-26.md)
3. **[FACT+INFERENCE] 前端逐渐同时承担两个目标：充分喂饱大核，以及避免反复做低收益工作。** Arm A77的macro-op cache与Samsung M5的384-µop UOC支持热点供给；后者作者明确提出可停用部分取指/译码路径以控制动态活动。**不等于已测得每台手机单项节能X%**。[Arm机制](../02-evidence/sources/round-21-核内微架构机制原始来源卡.md) · [Samsung ISCA 2020](https://people.engr.tamu.edu/djimenez/pdfs/exynos_isca2020.pdf)
4. **[OBSERVATION] “大核/小核”不是只有一个工业标准答案。** Apple继续P/E、MediaTek采用不同层级的all-big、Qualcomm自研Oryon Prime/Performance、Arm仍供应LITTLE类IP；有的SoC三组频点只对应两种IP。核型、核数、频率档、调度与系统内存状态应分开叙述。[核组合对照](../03-analysis/移动CPU核心组合分化与能效驱动因果对照-v0.1-2026-10-26.md)
5. **[DESIGNER_FACT+THIRD_PARTY] 访存瓶颈可移到SoC跨时钟域路径。** Samsung M4/M5针对CPU、互连、存储控制器三个V/F域的往返请求增设DRAM返回快路径/投机旁路；Apple A13第三方测评又揭示E核内存性能状态与任务迁移的耦合。二者不是同口径功耗对照，却从不同角度说明核内IPC不能解释完整任务时延。[第28轮精确审计](../02-evidence/audits/round-28-P0因果与产品化关键证据审计-2026-10-26.md)
6. **[OBSERVATION] 峰值指标与持续用户体验要分开。** 同一型号Dimensity 9500在不同手机的3DMark压力稳定性观察不同；它证明终端实现不能忽略，**不能证明CPU/GPU芯片本身设计不同或某结构增益**。[X07/X08/X09](../02-evidence/02-证据台账.csv)
7. **[HYPOTHESIS] 2027—2028最值得继续关注的是多域任务分工、数据/内存治理、OS和DVFS的动态协调、无线协议电量、影像实时期限与热稳态，而不是预测某一个CPU拓扑成为唯一赢家。** 历史规律是参考，不是确定的市场采用率或收益幅度预测。

### 0.2 面向汇报时必须同时说出的三句话

- **已证事实**：具体芯片/产品采用了什么核/模块/功能；Samsung设计者公开了什么机制；哪些软件接口和协议真实存在。
- **机制推论**：这些结构如何应对预测失误、数据等待、无效活动或电热预算；对哪些负载有可能有效。
- **明确未知**：结构A单独贡献多少IPC/瓦数/帧率/续航；相同制程、频点、软件、缓存、散热下哪个厂商更强；未公开的NoC/ROB/真实设备调度策略。

### 0.3 这份母稿的用途、边界与证据语法

| 条目 | 已锁定范围 |
|---|---|
| 研究对象 | **手机完整SoC/平台**，CPU重点深化；GPU/NPU/DSP、ISP/媒体/显示、Modem-RF、缓存/DRAM/互连、常驻安全、软件和供电热管理必须覆盖 |
| 历史窗口 | **2007—2026**，2027—2028是**条件性**延伸；早期产品和中端路线避免旗舰幸存者偏差 |
| 工作方式 | PUBLIC_ONLY；未运行本地真机、功耗rail测试、benchmark、芯片仿真或PoC |
| 资料层级 | 官宣结构与上市日期／工业论文直接机制／第三方逆向微基准／第三方整机测试／LLVM静态源码模型／分析推论，互不替代 |
| 目标读者 | 技术领导和SoC/CPU/编译优化背景的工程专家；先讲结论，再讲因果与反例 |
| 本文版本 | 新增CPU深化内容**整合候选稿**；未取代待评审的v1.3，也未宣布专家Issue #1已通过 |
| 名词规则 | [FACT]原文事实、[CLAIM]来源声称、[OBSERVATION]跨源观察、[INFERENCE]分析推论、[HYPOTHESIS]预测假设、[UNKNOWN]未证实 |

**证据强度说明**：可将“官方/论文明确设计事实”标A，“多源技术观察、第三方逆向”标B，“合理因果解释”标C，“未公开/不可比较”标U；**来源直接程度不等于结果可泛化程度**。例如Samsung作者直接给出模型结果，是A类方法说明，但“所有手机省电X%”仍为U。更详尽规则见[五问审计](../03-analysis/全SoC-移动CPU历史演进五问题覆盖矩阵-v0.1-2026-10-26.md)与[v1.3 §1/7](08-智能手机SoC整体架构演进-技术洞察证据收敛版-v1.3.md)。

---

## 1. 研究方法：先分层，才能正确理解“变化”

### 1.1 同一款手机至少有五层对象

| 层级 | 典型对象 | 能回答 | 最容易犯的错误 |
|---|---|---|---|
| 核内微架构 | 前端、分支预测、ROB/PRF/LSQ、执行端口、预取 | 处理器利用ILP、MLP与数据供给的潜在能力 | 把LLVM调度模型当裸片端口数、把retire queue当ROB |
| SoC裸片与芯粒/同封装 | CPU核群、DSU/SLC、互连、NPU/GPU/ISP、功率域 | 资源共享、数据/功率边界和功能配置 | 把“CPU核性能”与“全SoC内存系统”混淆 |
| 平台配套 | 分离Modem、RF模块、PMIC、DRAM/UFS与软件栈 | 部件边界与协同 | 把X55、射频前端或M7全部画进主SoC裸片 |
| 手机终端 | 机身均热、供电、电池、驱动、DVFS、屏幕、camera | 实际设备响应/长期温度/功耗 | 把不同手机散热差异归因GPU或CPU核结构 |
| 网络、环境、真实任务 | 5G小区/信号、游戏版本、模型质量、光照/拍摄流程 | 任务端到端QoS和可重复条件 | 不控网络、分辨率、亮度和热就比较电池能耗 |

### 1.2 因果链最小表达

**上一代主要约束/需求 → 设计动作 → 改变的机制 → 理论改善什么 → 新增的面积/功耗/复杂度 → 适用负载 → 新瓶颈/强反例**。

其中“设计者为何做”须找到设计者原文；否则只能标[INFERENCE]。单个厂商的发布对照数字是[CLAIM]，不能自动提升为独立消融结果。涉及数值时需要任务、系统、频率/功耗/热、指标与单位、软件工具链、基线和重复次数；公开不能控制的要列出。

---

## 2. 2007—2026年全SoC的五个转折阶段

**五阶段是研究归纳，不是所有厂商/价格带同年同步换代。** 每个阶段同时看用户负载、设计响应和系统代价。

| 阶段 | 驱动负载/系统约束 | 可核结构代表 | 本质变化 | 代价/后来瓶颈 | 证据 |
|---|---|---|---|---|---|
| **I 2007—2012 集成平台** | 移动网页、3G/LTE、媒体与GPU并存；电池/面积受限 | 2007 Qualcomm QSD82/8650移动计算平台；2010 Apple A4；2011/12 Snapdragon S4 Krait+GPU+Hexagon+fabric与集成LTE | 从分立功能走向CPU/DSP/GPU/媒体/通信协同 | 面积、存储共享、RF与网络能耗；制程/时钟混杂 | v1.3 [A01][E14][P01][P02][E02] |
| **II 2013—2016 异构+低功耗域** | 峰值交互和长时待机同时存在；影像/常驻传感 | 2013 Exynos5 Octa big.LITTLE、晚些的HMP；A7 64位+独立M7；A10 2P+2E；Snapdragon820 ISP/HVX/Sensor Core | 计算和常驻功能按任务电热点分工 | 迁移/调度成本，软件可达性；M7与A7片内/片外边界 | [R05][R07][P03][P14][T24-01] |
| **III 2017—2020 NPU+5G分化** | 人脸/语音/摄影AI实时化，5G频段/射频复杂 | A11 Neural Engine/Kirin970 NPU及手机；Samsung M3/M5；2019 865+X55与765集成5G | 矩阵任务有专用路径，通信SoC方案并行 | NPU不支持算子回退、内存搬运，外置/集成不能无条件排名 | [S05][A06][A07][E05][E15] |
| **IV 2021—2024 跨引擎执行** | 视频多模态、计算摄影、复杂游戏、AI多个阶段 | Google Tensor ISP/TPU的已披露独立用例；Exynos2200 Xclipse/集成5G；MediaTek9300 all-big；Snapdragon8Elite Oryon | 单任务由多个引擎和软件链完成；CPU/GPU/NPU能力部分重叠 | NoC、拷贝、软件分区、同步和设备热 | [P08][P09][P10][E07][S10] |
| **V 2025—2026 数据/持续预算** | 模型权重/状态、图形帧时间、AI任务切换与有限持续功率 | Dimensity9500动态共享数据/SLC；Qualcomm Hexagon共享存储/Tile Memory Heap；Arm C2/CSS；Apple A20Pro系统与热 | 更强调任务级QoS、memory/SLC、电源域和封装热协同 | 软件/内存复用收益因任务而异；新品大多缺独立因果测量 | [E08][E09][E10][E11][V13][V14] |

### 2.1 不能遗漏的同时期“非旗舰”路线

- **MT6589（2012）**：Cortex-A7四核、3G/区域网络、多SIM、ISP/媒体集成，说明低成本与多制式覆盖也是架构驱动；**不是LTE SoC**。[A03，见v1.3 §3]
- **Snapdragon410（2013公告、2014计划商用、2015部署披露）**：64位与LTE下沉大众机，说明SoC价值可由成本、网络支持和OEM设计效率驱动，而非只有旗舰峰值；**发布/送样/终端部署时点分离**。[A04][A05]
- **Kirin970（2017-09 SoC）与Mate10（2017-10手机）**：独立NPU与相关软件/ISP同代进入产品；“首个/多少倍”只记作厂商口径，不把产品事件与功率消融混用。[A06][A07]

### 2.2 为什么不能把“集成度”画成一直向上的箭头

Snapdragon S4是LTE/AP集成样例，但2019同厂Snapdragon765/765G公开集成5G，而865使用**配套X55 Modem-RF**。两种方案在同一年代不同产品层级并存，反驳“旗舰集成度越高必然越先进”。更恰当的解释是**频段/RF、产品线、性能与热预算、成本、产能和上市节奏同时作用**；这些是可能的选择因素，不是从两张产品页中识别出的内部决策权重。[E02][E05][E15][P07]

**PPT可提炼的结论**：2007—2026年不是“每个IP各自越做越强”的线性故事，而是**约束和任务变化→能力分工→共享数据/控制→终端持续体验**的反复调整过程。

---

## 3. CPU核内变化：从并行资源到“有效利用并行资源”

### 3.1 为什么现代CPU需要宽前端与大乱序窗口

CPU适合通用控制、复杂分支、短延迟任务、操作系统和加速器编排。对单线程复杂代码，性能上限不只取决于时钟，还取决于：
- **前端连续供给**：指令cache/TLB、目标预测、微操作缓存、译码、错预测恢复；
- **指令在途并行**：重命名、ROB/retire、issue队列/执行端口与物理寄存器；
- **访存并行**：load/store队列、TLB、cache、MSHR/MLP、预取、内存控制与跨域返回；
- **实际工作负载的依赖/分支/工作集**：再大ROB也不能凭空消除真实串行依赖；
- **移动电热边界**：更多比较器、存储表、预测器、端口和高频布线的面积、漏电和动态切换成本。

> **简化但正确的机制图描述**：I-cache/预测 → Decode/µop供给 → Rename/ROB/PRF → Schedule/Issue/Exec → L1/L2/共享内存与DRAM → Retire，反馈箭头从分支验证回到预测、从load返回到依赖唤醒。图上**ROB、rename-retire、issue队列、LSQ不得用同一个“队列容量”代替**。

### 3.2 Arm Cortex A72→A76→A77→A78是公开资料较连续的机制样本

| 代际 | 所需解决的矛盾 | 公布/分析的结构变化 | 为什么有效（机制） | 不可强推结论 |
|---|---|---|---|---|
| **Cortex-A72** | 移动功率包络下提高高性能Arm核的响应 | 预测、取指、执行/缓存、功率效率相较前代演进；具体原文在第21轮来源卡 | 更少前端等待、更高单位功率的有用指令执行 | A72工程博客“5-wide dispatch”与优化手册“3 µops”可能是不同阶段/计量，不能同字段作同比 |
| **Cortex-A76** | 宽前端、乱序并行与可持续移动工作点并重 | Arm公开较宽decode、可至8ops后端dispatch、更多执行/访存并行及前端解耦 | 让分支/前端与OOO资源协同，充分利用ILP/MLP | 4-wide decode、8-op dispatch、8条execution pipelines不是同一计量；发布+频率/工艺变化无法分解增益 |
| **Cortex-A77** | 更宽后端需要稳定微操作供给；重复译码产生活动 | 引入MOP cache并继续优化分支/缓存/MLP；公开约160-window等字段需保持“instruction vs µop/ROB”定义 | 对热点代码避免重复解码，减少前端成为吞吐限制的机会 | 6 MOP与10 µop dispatch不能相加；160 OoO window不是可与Apple rename-retire换算的统一ROB |
| **Cortex-A78** | 移动设备长时功耗约束下继续增效，而非只扩大名义峰值 | 更多尺寸/预测/预取/执行细化与平衡；官方强调受约束工作点的效率 | 更少低价值活动，缩短常见瓶颈路径，争取更高的可持续性能/功率 | 不把不同Arm新闻稿提升百分比串乘或作为不同厂商真实芯片的A/B结论 |

**可以讲的趋势**：单核高性能设计既扩张可利用ILP/MLP的资源，也不断优化资源利用、前端命中和动态活动。**不可讲成**“所有相邻代的结构单独收益已量化”。详细参数、原文术语与分歧见[Arm连续对照](../03-analysis/Cortex-A72-A76-A77-A78-跨代因果对照-v0.1-2026-10-23.md)及[第21轮原始卡](../02-evidence/sources/round-21-核内微架构机制原始来源卡.md)。

### 3.3 Apple A7→A14：不是每年只增大宽度和ROB

| 节点 | 实际变化/来源性质 | 可能解决的负载问题与成本 | 必须保留的边界 |
|---|---|---|---|
| **A7 Cyclone（2013）** | AnandTech2014逆向/Apple LLVM代码线索约6 µops与192 ROB，宽整数/访存资源 | 较高单线程并行容量，有利短突发任务；面积/漏电/预测资源成本升高 | 非Apple官方规格；不是全部字段来自同一实机测量 |
| **A8 Typhoon（2014）** | 后续第三方称Enhanced Cyclone，约6-wide仍持续；部分执行延迟微调 | 更倾向改善已有宽核效率，而非每年重构前后端 | A8表中“192 ROB?”等问号字段未被实证消除 |
| **A9 Twister（2015）** | 第三方约6-wide/192ROB；branch mispredict penalty从约16→9 cycles，部分FP延迟与L2调整 | 控制流失误恢复、依赖链与工作集更有效 | 误预测惩罚不等于预测准确率；Apple“CPU+70%”宣称不能分给某一子模块 |
| **A10 Hurricane/Zephyr（2016）** | Apple官方2 performance+2 efficiency，公开异构CPU | 轻载/峰值功率工作点差异，调度与切换成为系统机制 | “小核功耗1/5”为厂商特定条件；核内隐藏ROB/预测器仍UNKNOWN |
| **A11 Monsoon/Mistral（2017）** | Apple官方2P+4E，第二代performance controller可六核同时使用 | 提升并发灵活性，不只是物理核数变化 | 多线程百分比是系统级结果，不等于六核均有效率或一定同时激活 |
| **A12 Vortex/Tempest（2018）** | 第三方约7-wide大核、128KB类L1，Tempest小核为**3-wide OoO** | 大核提高并行上限；小核承担更丰富的性能/低能耗负载 | 第三方黑盒、SPEC编译环境与cache/SLC条件不能当Apple官方裸片参数 |
| **A13 Lightning/Thunder（2019）** | 约7-wide大核保持、乘除路径优化；Thunder FP/SIMD及L1D投入；SLC有变化 | 强化E核能力并协调内存/OS的功率响应 | 部分E核隔离内存密集负载可能因DRAM频点更慢；非“E核微架构退步” |
| **A14 Firestorm（2020）** | Dougall Johnson **M1平台**黑盒估约8-wide、~330 coalesced retire groups、~623 rename-retire entries、大在途load/store | 深并行+融合/指令消除等机制提供更高潜能 | **不能写成“传统ROB=623”或从Cyclone192推3.25倍增幅**；M1黑盒≠iPhone A14同口径实测 |

**重要辨析**：Apple的设计“有较大并行资源”有第三方来源，但“苹果每代内部为什么决定增加这些资源、单项节省了多少瓦数”未直接披露。具体来源和逐条误读参见[第25轮Apple逆向卡](../02-evidence/sources/round-25-apple-cyclone-firestorm-reverse-evidence-2026-10-26.md)、[第26轮Apple代际来源卡](../02-evidence/sources/round-26-apple-a8-a13-primary-and-reverse-sources-2026-10-26.md)、[第28轮跨层修正](../02-evidence/sources/round-28-关键因果-产品化与测量口径来源卡-2026-10-26.md)。

### 3.4 Samsung Exynos M1—M5：少见的“设计者直接讲为什么”工业来源

**论文**：Brian Grayson et al., *Evolution of the Samsung Exynos CPU Microarchitecture*, ISCA 2020；[作者公开PDF](https://people.engr.tamu.edu/djimenez/pdfs/exynos_isca2020.pdf)（[第25轮原始卡](../02-evidence/sources/round-25-samsung-m1-m5-engineering-paper-2026-10-26.md)）。

| 代际/机制 | 发生了什么（论文表/节） | 设计者明确动因 | 代价与边界 |
|---|---|---|---|
| **M1/M2** | 4-wide Dec/Ren/Ret，ROB96→100，L1D32KB；perceptron和µBTB/L2BTB逐代设计 | 短循环、taken branch气泡与早期前端吞吐约束 | 属公开设计事实；未代表所有手机系统功率 |
| **M3** | 6-wide Dec/Ren/Ret，ROB至228，整数PRF96→192；增强µBTB/L2BTB与执行资源；L1D64KB、cache层级重组 | **为了扩大可利用ILP，必须同时提高预测供给和重命名/在途资源**；IEEE Micro M3论文摘要称广泛负载IPC/频率/功率效率权衡 | 6-wide不是所有发射/执行步骤都同宽；更大PRF与队列有面积/活动代价 |
| **M4** | 预测器关注更大网页代码工作集；扩大BTB；DRAM返回专用fast path | 代码工作集扩大；普通访存返程互连/跨频率域路径抬高load latency | 缓存/互连/MC是SoC级，不宜叫“核内增加了L1”等 |
| **M5** | 384-µop UOC的Filter/Build/Fetch；自适应动态预取；投机cache tag旁路、early DRAM activate | **热点反复译码浪费功率；过量预取浪费带宽/缓存/功率；关键读请求必须尽早返回** | UOC训练与模式切换、投机失败的取消与额外请求成本；不保证所有任务受益 |
| **M6** | 论文Table I模型的未来设计参数，8-wide与ROB256等 | 是对未来设计的探索 | **禁止写成量产手机M6**或把M1→M6模型变化称真实硬件同条件实测 |

**Samsung模型的精确定义**：作者针对**4,026个trace**、统一**2.6GHz**采用cycle-accurate trace-driven模型；论文Table IV给出的平均load latency（cycles）M1 14.9、M2 13.8、M3 12.8、M4 11.1、M5 9.5、M6 8.3。**这是多项并变下的模拟统计，不是M5 UOC、fast path或预取单独的效果。** 建模时M5和M6的硅片不能用于逐代模型校验。正文须明示M6未来设计和“厂商自研核终止的内因UNKNOWN”。[第28轮审计](../02-evidence/audits/round-28-P0因果与产品化关键证据审计-2026-10-26.md)

### 3.5 横向合成：Apple、Arm、Samsung互相验证了什么，没验证什么

**共同问题**：宽/深的执行窗口如不能持续得到预测正确的µops与及时返回的load，就只增加昂贵容量而难以转化吞吐。[OBSERVATION]

**不同证据**：Arm白皮书/工程指南多揭示功能与官方动机；Samsung工业论文明确内部结构和统一模型；Apple更多由AnandTech/Dougall等外部逆向推导。**公开程度不同≠厂商架构能力不同**。不能把Samsung ROB228和Apple Firestorm623 rename-retire或Arm“window160”当同一资源排名。

**可引出的新瓶颈**：Branch→Fetch/Decode→Rename/Issue→L1/L2→DRAM/互连→OS/DVFS→手机热稳态可能在不同工作负载下轮流成为限制；这是一张**候选瓶颈传播示意**，不是从单项实验已确定所有芯片按该顺序演进。

---

## 4. 从核内走向CPU核群：P/E、全大核、自研与分频档

### 4.1 为什么同一手机要考虑不同工作点

用户任务具有不同到达率、并行度、尾延迟和活跃时间。一个大核在短时间可能快速做完任务并休眠（race-to-idle），但低频轻负载时其静态功耗/面积成本未必比高效核划算；高效核若太弱又可能拉长活跃时长或需要迁往大核。**核群拓扑的目标函数不是固定“单核最大IPC”而是各任务的响应、能量、面积和热预算**。[INFERENCE，产品事实见T24来源卡]

| 路线与代表 | 配置/进展 | 为什么被采用（已知目标与推论） | 关键代价/误读 |
|---|---|---|---|
| **Arm big.LITTLE与DynamIQ** | 高性能/高能效IP可混组，2013 Exynos大/小物理核与后续HMP时间不同 | 不同性能/电热点；系统允许在不同类型核上分配任务 | IP能力、OS同时运行、实际手机采用日期要分开 |
| **Apple P/E** | 2016 A10 2P+2E；2017 A11 2P+4E六核可并用；2024 A18 Pro仍2P+4E | 交互/后台/并发不同工作点；A12 OoO效率核表明“小核也可很复杂” | 需要performance controller/OS调度、cache/DVFS；不能与全大核跨厂硬比 |
| **MediaTek all-big** | 2023 D9300 4×X4+4×A720；2024 D9400 1×X925+3×X4+4×A720 | 高吞吐/多任务/AI/游戏的公司产品目标；仍有big核内部分档 | A720不等于X4，不是八个同样大的核；省电声明混制程与系统 |
| **MediaTek多层big** | 2025 D9500 1×C1-Ultra+3×C1-Premium+4×C1-Pro；2026 D9600Pro 2×C2-Ultra+3×C2-Pro高频+3×C2-Pro低频 | 更丰富性能/频点选择，试图匹配峰值与持续负载 | **2+3+3是3组频点、2类IP**；61%宣传非核群单因素；OEM已在2026-10-21发布搭载终端 |
| **Qualcomm Oryon** | 2024 Snapdragon8Elite有Prime+Performance自研核，典型8核2+6（SKU需核） | 高响应/吞吐和能效为公开平台目标 | Prime/Performance是产品档位，不是跨产品统一微架构分类；隐藏ROB/PRF/LSQ UNKNOWN |
| **Arm LITTLE仍存在** | 2025—26 Arm C1-Nano仍针对常驻/轻载工作 | 证明IP供应端保留更低功耗等级 | IP存在≠旗舰一定采用；全大核流行≠轻载能效核被行业淘汰 |

### 4.2 “三档”至少有三种含义，画图必须分开

- **Core microarchitecture/IP type**：例如C2-Ultra和C2-Pro，具体名称来自Arm/OEM。
- **Product core tier / scheduling class**：厂商Prime、Performance、Efficiency命名与系统调度层级。
- **Frequency/power group**：即使是同一类IP，也可因频率、电压/缓存配置不同而分两档。

2026 Dimensity 9600 Pro的2+3+3不能画成3种完全不同微架构核；应标2 C2-Ultra +（3+3）C2-Pro的频率档位。对应的完整芯片功能升级还有制程、缓存、存储/软件、热策略。官方SoC宣传的61%多核功耗下降不能独立归于核数或拓扑。[T24-10/11、第28轮PR28来源](../02-evidence/sources/round-28-关键因果-产品化与测量口径来源卡-2026-10-26.md)

### 4.3 对历史规律的最稳妥解释

**[OBSERVATION] 没有发现移动CPU核群在2026年收敛到唯一拓扑。** 不同公司可以在相同“性能+能耗+热”目标下选择不同架构解；其选择还由OS任务模型、芯片面积、产品档位、功率工作点和缓存/内存系统共同决定。[第24轮对照](../03-analysis/移动CPU核心组合分化与能效驱动因果对照-v0.1-2026-10-26.md)

**不能讲成“全大核效率低/高于P/E”**：没有固定同样工艺、软件、缓存、热、任务和电压曲线的受控独立比较。未来参考是观察**负载与工作点匹配**，不是押某个配置必胜。

---

## 5. 从核内Load队列扩展到SoC访存返回路径

### 5.1 访存瓶颈的机制层级

| 层级 | 可能阻塞什么 | 历史响应 | 不应错误归因 |
|---|---|---|---|
| 核内 | 地址依赖、LSQ满、TLB miss、load-use链、store forwarding | 多load/store队列、TLB/预取、ROB与发射协同 | “ROB大”不自动消除DRAM等待 |
| 核私有cache | L1/I-cache、L2工作集溢出、命中/替换 | L1容量、cache层次、宏/微操作缓存、预取 | cache增大不保证所有软件受益 |
| 共享SoC cache / DSU/SLC | CPU/GPU/NPU中间结果与带宽争用 | 可重用中间数据、共享cache、QoS策略与存储压缩 | SLC不能称CPU专属L3；结构披露不等于任务带宽降幅 |
| coherent fabric/MC | 频率/电压域 crossing、buffer、snoop、排队、DRAM page activate | Samsung M4 fast path、M5 speculative bypass和early activate | 是SoC平台数据路径，不一定归CPU core microarchitecture |
| OS/功率域/终端 | E核访问的DRAM频率、任务迁移、热稳态 | Apple P/E controller、DVFS、手机供电与均热 | 三十毫秒迁核观测非全系统固定阈值 |

### 5.2 Samsung M4/M5是“设计者直接说明跨层瓶颈”的高价值证据

ISCA2020 Sec IX介绍CPU cluster、coherent interconnect和memory controller三个独立电压/频率域。普通DRAM访问跨越这些时钟域出站/回程及若干缓存/互连返回级，可能增加核心能看到的load等待。M4为DRAM→CPU cluster加入数据返回fast path，降低返回排队；M5允许对关键load、I-cache miss、page walk等请求在cache lookup过程中进行投机旁路，并由snoop filter/目录或MC拒绝不必要请求/提前页激活提示。[SS28-01—03](../02-evidence/sources/round-28-关键因果-产品化与测量口径来源卡-2026-10-26.md)

**收益逻辑**：减少跨域/排队周转，降低串行load链的有效延迟。**新增成本**：额外旁路/目录、投机误发的带宽功耗、状态/取消管理与验证成本。**不可分配的量化结果**：论文M1→M6平均14.9→8.3cycle是统一2.6GHz、4,026 traces的多项结构合成模型，含非量产未来M6，不能宣传为快路径单独使手机load快44%或每瓦更强。

### 5.3 Apple A13是“更强小核未必让每个场景更快”的反例

AnandTech在其iPhone A12/A13测试中观察，A13 Thunder在一些FP/SIMD路径强化，但部分E核memory-limited场景因内存控制器的performance-state选择受限而表现不佳；其测试中E→P迁移约从A12最多54ms到A13约30ms。**这两个数字是同一研究者的具体测试观察与机制解释**，不是Apple承认固定阈值；实际游戏/摄影/多域负载同时唤醒GPU/ISP时，DRAM频率状态可能不同。[AP28-01/02](../02-evidence/sources/round-28-关键因果-产品化与测量口径来源卡-2026-10-26.md)

**逻辑意义**：把E核、SLC/DRAM DVFS、调度及任务并发一起看，才能判断局部微架构增量在真实任务上的兑现条件。这里说的是**可能的瓶颈转移**，并未根据单一benchmark证明A13整体能耗策略“优于/劣于”A12。

### 5.4 什么情况下值得看更大共享缓存

当反复读写的中间结果在多个引擎间复用，或DRAM流量/控制器功率显著限制任务时，更大的SLC、动态管理、局部SRAM、压缩与更合理的执行分区可能有效。但如果限制来自分支依赖、算子unsupported、网络RF、软件同步、热限频或视频硬帧期限，单纯扩共享缓存未必是第一选择。**这不是要求项目做缓存新立项，只是解释历史为何出现多个替代机制。**

---

## 6. 其他SoC模块的历史机制与CPU关系

### 6.1 GPU：从图形吞吐到图形、数据局部性和长期帧时间

- **最初压力**：移动UI、2D/3D、视频与高分辨率显示要求可并行像素/几何处理；以专门图形流水线避免CPU承担所有像素运算。[v1.3 §4.2](08-智能手机SoC整体架构演进-技术洞察证据收敛版-v1.3.md)
- **变化**：tile-based rendering、本地tile缓冲、压缩与更灵活shader/compute；在部分产品中出现移动光追、AI辅助图形以及CPU/GPU/NPU共享资源的声明。[P10][G01—G09][V14]
- **为什么**：真实游戏体验受GPU计算、CPU提交、内存/驱动、显示合成和长期温度共同限制。tile/locality能够降低某些画面中间数据的外存往返，但高画质/高分辨率也提高访问量和峰值功率。
- **代价/条件**：GPU微架构峰值FLOPS/光追特性需要应用实际启用；热稳态可能比首轮峰值更重要。应区分GPU工作负载、p95/p99帧时间、API/画质/温控，不用3DMark稳定性百分比推芯片单因素能效。
- **与CPU联系**：游戏CPU场景管理/渲染提交和GPU并行/驱动资源争用不同，降低GPU计算时间不保证呈现时序同时改善。

- **2026神经图形补充**：Arm CSS for Mobile 2生态披露Mali G2-Ultra NX支持Neural Super Sampling、Neural Frame Rate Upscaling与Neural Super Sampling and Denoising，并披露部分游戏/引擎生态集成。该信息证明的是GPU神经图形功能与生态披露，不等于所有游戏已启用，也不构成跨手机独立FPS/功耗收益。[ARM30-01]

### 6.2 DSP/NPU/CPU/GPU：AI能力是多条并行路线

- **历史节点**：Hexagon DSP/HVX长期承担低功耗可编程DSP与向量工作；2017 A11 Neural Engine及Kirin970 NPU作为专用网络处理路线；2024—26又有NPU/shared memory、GPU神经路径和CPU SME2等多域能力。[S05][A06][A07][P04][V13][E10]
- **驱动**：矩阵乘、卷积、低精度以及持续语音/摄像AI的吞吐、精度和实时性约束。NPU可改善部分已支持算子，但模型加载、权重占用、分区/同步、CPU fallback、驱动和内存流量也可能主导总时延。
- **软件关键边界**：Android **NNAPI NDK应用API**已宣布弃用，但AOSP **Neural Networks HAL仍受支持**；“API弃用≠NPU硬件退出”“HAL存在≠该设备应用一定走这个HAL”。[V11][V12][Y01，见v1.3 §4.3]
- **PPT机制图**：应用/模型 → runtime/driver → 分区/编译/数据同步 → CPU/GPU/DSP/NPU多个候选域 → 结果；候选路径用虚线。必须注明只有trace才能认定某款手机真实执行域。
- **比较指标**：固定模型/精度/质量后看加载、first token/首任务延迟、持续token/s、内存峰值、每任务焦耳和温控，不以TOPS推迟延/能耗。MLPerf Mobile方法页是提交/比较规则，不等于我们的手机实验。[M03]

- **CPU矩阵路径**：Arm C2/SME2把矩阵类能力扩展到CPU侧；LiteRT、XNNPACK、KleidiAI等软件栈提供相应可达路径。指令/库存在不等于应用自动调用，仍需确认模型算子覆盖、编译目标、运行时和真实trace。[ARM30-01]
- **移动LLM阶段差异**：prefill常呈较高矩阵并行度，decode在batch=1时更容易受权重/KV搬运和内存带宽限制；不同设备/框架可能使CPU、GPU、NPU的优劣顺序变化。Hexagon HMX tile研究显示单token decode下矩阵tile利用率可能不足，test-time compute可通过并行路径利用部分空闲矩阵资源，但这是Qualcomm特定平台的研究，不可推广为所有NPU结构。[LLM30-02][LLM30-03][LLM30-07]
- **Engine与OS能效控制**：MNN-AECS 2025全文展示CPU decode的engine-level core/thread selection及Android affinity；2026 YODA摘要报告MNN/Qualcomm Genie两个backend，但Genie NPU侧控制变量仍未知。TurboInfer摘要/会议公开评审描述GPU kernel间stall期间的PMU instruction-count监控、毫秒级GPU频率控制与TMPC。三者分别属于CPU engine配置、未公开细节的NPU backend集成、GPU频率控制，不能合并成一个“AI加速器动态调度”黑箱。[LLM30-01][LLM30-04][LLM30-08]
- **证据边界**：YODA 23%/15%来自IEEE摘要级作者报告，完整方法尚未逐页核验；不得推断Genie具体NPU控制变量。TurboInfer 42.6%/48.3%来自ACM摘要，对应static/dynamic resource scenarios的最大power saving；不能改写成energy/token、J/task或续航收益，且设备型号、PMU权限、功率测量边界与baseline仍未知。MNN-AECS Android BatteryManager以50ms间隔轮询，但论文说明OS底层数据更新周期约250ms，短于500ms测试不精确；iOS Xcode Energy Gauge只有relative power、无绝对单位。MNN-AECS摘要的23%为跨设备/数据集平均能耗下降，正文仍报告V30 Pro约6% decode slowdown；不得写成每台设备均无减速。[LLM30-01][LLM30-04][LLM30-08]

### 6.3 ISP、视频编解码与显示：实时帧期限塑造功能组合

- **功能分工**：sensor输入→ISP像素流水线→可选DSP/NPU语义增强→视频硬件编码/缓存/显示；典型功能图，不假装它是每款SoC的确定片上连线。Snapdragon820公开Spectra ISP/HVX/Sensor Core；Google Tensor公开了ISP与TPU在**不同**影像/语音用例中的作用。[P04][P08][P09][V01—V07]
- **为什么**：摄像预览和4K60视频是连续硬时限，必须在每帧期限内处理和交付，同时顾及画质、内存缓存、编码与显示延迟。3840×2160×60×10bit /8 ≈ **0.622 GB/s** 只是单次原始像素流量量纲，不包括多次读写、压缩/去噪、多摄和缓冲，**绝不是任何SoC的实测DRAM吞吐**。
- **代价**：更多固定功能降低某类算子成本但牺牲灵活性；语义模型兼容/推理延迟/内存搬运可能使整个相机任务更复杂。Camera HAL/Buffer只证实软件抽象边界，不是裸片布线图。
- **与CPU联系**：CPU更多负责相机应用、元数据/模式控制、调度、API/同步，而不应按每帧像素带宽推CPU算力需求。

### 6.4 Modem-RF：网络与射频是“通用共享缓存”之外的独立维度

- **变化**：早期从基带/RF与AP平台协同→LTE集成与配套两类并行→5G制式/频段/RF架构愈加复杂；DRX/BWP/WUS/SCell dormancy在协议/厂商资料中体现通信节能。[E02][E05][E15][P10][N01—N08]
- **为什么**：网络唤醒、空闲监听、切换、重传、信号质量与协议状态决定功率。即使AP共享缓存更大也不能直接消除天线/RF/协议带来的能量代价。
- **必须区别**：Modem baseband、RF transceiver、PA/前端模块、天线、网络基站；配套X55不等于独立手机的外置USB设备，也不等于整机LTE/5G方案总能耗可直接比较。
- **测量限制**：TRP/TIS属于射频性能指标、不是W；部分5G文献测Laptop/CPE而非手机，DRX收益取决于真实网络设置。不能拿RF指标来表示SoC微架构能效。[X01—X06]

### 6.5 常驻感知/安全：既有低功耗职责，也有攻击面/接口成本

- **演进事实**：2013 iPhone5s另有独立M7运动协处理器而Secure Enclave位于A7内；其它平台有sensor core/sensing hub、常驻DSP/低功耗岛、TEE/安全协处理等不同边界。[P03][P14][P04][E09]
- **驱动**：移动端音频/姿态/唤醒/隐私/支付等任务不需要一直唤醒强CPU，安全隔离也避免敏感数据与通用软件共享同样攻击面。
- **CPU核内安全**：Samsung论文讨论Spectre v2背景下预测目标混淆/哈希等技术，安全约束本身影响分支预测器的性能/功耗/状态设计；但论文机制不等于每个量产手机已部署或完备安全。
- **代价**：常驻岛也有固定/静态功耗；安全分区、密钥/权限、固件升级和软硬件接口增加维护复杂度。

### 6.6 制程、封装、供电与散热：必须与微架构各自记账

- **工艺**改变频率/电压/泄漏/面积边界；**封装/DRAM/互连**改变信号与内存能耗；**PMIC和DVFS**调节工作点；**终端均热与机身**决定持续散热。
- **2026 A20 Pro示例**：Apple官方同时披露2nm、CPU/GPU/NPU、内存带宽、封装设计和机身热路径；这些并变时，任何“持续性能提高X%”都不应直接归因CPU内核预测器或ALU改进。[PR28-05/06](../02-evidence/sources/round-28-关键因果-产品化与测量口径来源卡-2026-10-26.md)
- **终端反例**：相同Dimensity9500在不同手机的3DMark稳定性有差异是一个有价值的**设备级信号**，不证明每个终端CPU/GPU rail、驱动、电池或散热的单独贡献。详见第8章。

---

## 7. 四类真实工作负载如何把不同SoC设计连起来

**方法**：同一SoC不能用单一TOPS、GHz或峰值GPU分数评估所有任务。每类任务按**执行链/时限或吞吐/QoS/候选瓶颈/实证门槛**描述。

| 代表任务 | 功能链（不是未经证实的物理布线） | 核心QoS与潜在瓶颈 | 可能的架构取舍与替代解释 | 什么证据才可称有效 |
|---|---|---|---|---|
| **连续4K60摄像** | sensor→ISP→可选语义处理→视频编解码→buffer/显示或存储；CPU控制 | 帧期限、帧间抖动、持续带宽/功耗 | 传统硬件管线、可编程ISP/DSP/NPU、压缩、缓存/DRAM频率、降低模型复杂度可互为替代 | 同分辨率/画质/帧率、每帧时间与端到端能耗；不能用原始像素下界当实测流量 |
| **端侧AI/多模态推理（含移动LLM）** | CPU应用/Tokenizer→runtime→CPU/GPU/NPU候选路径；LLM再分prefill与decode阶段 | TTFT、decode tok/s、质量、模型加载、峰值内存、J/任务与持续热状态 | CPU SME2、GPU矩阵/神经图形、NPU、量化/压缩、test-time compute、engine core selection、GPU stall-aware DVFS、OS资源仲裁 | 固定模型/量化/提示长度/框架/设备；分开报告kernel/operator、stage、端到端和整机功率；不同研究执行域排序不一致时并列解释，不选通用赢家 |
| **蜂窝通信/在线业务** | App/AP→协议栈→Modem/baseband→RF→天线/网络 | 吞吐、覆盖、掉线/重传、空闲监听与电池功耗 | AP/基带集成/配套、DRX/BWP/WUS、RF工作点、网络配置 | 固定频段/信号/速率/业务、模块或设备功耗，保留网络参数；禁用cache万能论 |
| **持续游戏** | CPU任务逻辑/图形提交→GPU渲染→内存→合成/显示，温度/电源反馈 | p95/p99帧时间、稳定帧率、长时功率、散热 | GPU架构/缓存、驱动/API、CPU调度、动态画质、内存与均热 | 统一游戏/设置/测试时长、绝对FPS/帧时间/功耗/温度；单一稳定性%不够 |

### 7.1 两个必须讲清的定量例子

**例一：同SoC、不同手机。** Notebookcheck评测中，同为Dimensity9500的OPPO Find X9与vivo X300，3DMark Wild Life Extreme stress稳定性分别为**74.3%**与**46.7%**。[X08][X07][X09] 这说明“同芯片不代表手机持续表现相同”；它不等于FPS、W或内核因果。样本来自**同一媒体机构**，不是两家独立机构复现。终端热/OS/驱动、测评条件/功率调度都是替代解释。

**例二：三星低层load latency。** 14.9→8.3cycle来自模型/跨代多种同时变化（M1→未产品化M6），**不能作为实机同频IP改善值**。两例分别是**设备观测**与**厂商周期精确模型**，都不足以分解某单项架构机制收益。

### 7.2 能耗与性能比较的最小记录表

| 必填项 | 例子 | 没有它会怎样 |
|---|---|---|
| 对象与层级 | CPU rail / GPU rail / 主板估算 / 终端电池 / 模型trace | 从主板功耗误判某核功耗 |
| 负载和版本 | GB5或GB6、MLPerf提交版本/模型、游戏API/画质 | 不同任务的分数不可比 |
| 工作点与时长 | 电压/频率、DVFS、冷机/热稳态、测试秒/分钟 | 短跑分不能说明持续效益 |
| 计量指标与单位 | GHz、IPC、ms、token/s、FPS、W、J/任务、稳定性% | 百分比或单位互相错位 |
| 基线、改变项 | 同工作负载固定其它变量的A/B | 无法推断微架构单因素收益 |
| 软件/独立性 | OS、驱动/编译器、评测机构与重复次数 | 将单机构估算说成独立普适证明 |

中央[114条来源台账](../02-evidence/02-证据台账.csv)已于第28轮对M01/M03/M04、X07/X08/X09、E11七项补字段，**并未完成全114条页码级验收**。[第28轮审计](../02-evidence/audits/round-28-P0因果与产品化关键证据审计-2026-10-26.md)

---

### 7.3 移动LLM：prefill与decode的执行域和控制粒度并不相同

| 阶段/现象 | 典型机制（条件性，不是普遍定律） | 可能控制点 | 证据与边界 |
|---|---|---|---|
| Prefill | 输入prompt以矩阵计算为主，常有较高GEMM并行度 | CPU矩阵扩展、GPU/NPU矩阵单元、算子融合/量化、框架分区 | 不同论文在不同设备/后端上对CPU/NPU排序不一致；不能宣称NPU总是更快 |
| Decode | batch=1逐token生成，可能从GEMM退化为GEMV，权重/KV访问与共享内存带宽影响突出 | Engine线程/核心选择、KV布局、内存频率、NPU tile利用率 | MNN-AECS是CPU-only完整研究；YODA摘要报告MNN/Genie路径，但NPU侧机制仍待全文核验 |
| GPU kernel间stall | Host准备下一kernel和DRAM竞争可能形成短时GPU等待 | PMU监控、细粒度GPU频率控制、预测控制 | TurboInfer公开摘要/评审报告两类手机power saving；设备型号、功率测量边界与特权接口尚未知 |
| NPU矩阵tile未充分填充 | 单token decode可能只使用矩阵tile部分区域 | 并行test-time compute、tile量化、低层kernel与编译工具链 | EuroSys 2026研究限Qualcomm Hexagon V73/V75/V79；算子级19× GEMM/2.2× Softmax不是端到端token加速 |
| 持续运行 | NPU/DDR/GPU频率与热状态相互影响 | Runtime/OS资源仲裁、频率与热QoE控制 | EnerInfer为预印本；Wattson为trace估算，PowerBench为Qualcomm平台后端级能耗测量，不能混成同一测量层 |

**研究侧综合**：不同工作分别优化“核心数量/亲和性”“GPU kernel间频率”“NPU矩阵利用率”“NPU/DDR热与频率”。它们不是同一个控制变量，也不能把各自报告的节能比例相加。端到端收益必须同时扣除调度、数据搬运、fallback、测量边界与持续热状态。

## 8. CPU与LLVM/OS：硬件能力如何变成真实程序行为

### 8.1 硬件微架构、编译器模型、SoC调度是不同对象

1. **硬件**：核实现的decoder/issue/PRF/LSQ、cache、执行单元、预测器；可能未被厂商公开。
2. **LLVM/Clang静态配置**：target CPU features、ProcessorModel、subtarget tuning、MachineScheduler资源/latency/itinerary、寄存器分配和目标指令选择；部分核复用同一模型。**这不是硅片反向测得的ROB/执行端口规格。**
3. **操作系统/运行时**：P/E task placement、QoS、热和频率域管理、向NPU/GPU派工/回退，以及实际应用代码热点。
4. **用户任务结果**：设备、版本、模型/场景、功耗/散热及网络等共同作用。

### 8.2 哪些软件入口与硬件变化有关

| 微架构/ISA变化 | 公开可确认的软件路径 | 对“变化为什么有效”的解释 | 不能由LLVM源码推出的结论 |
|---|---|---|---|
| 分支/控制流 | PGO/profile-driven layout、Machine Block Placement、branch folding | 热基本块布局可改变跳转密度和取指局部性 | 无特定SoC实测MPKI/省电时，不保证所有代码受益 |
| OOO/执行端口与寄存器压力 | machine scheduling、hazard/resource model、register allocation/spill、rematerialization | 减少依赖与spill，有机会发挥ILP | 资源表的宽度/队列不等于物理ROB/PRF；LLVM model复用很常见 |
| SIMD/向量化/低精度 | loop/slp vectorizer、目标指令与cost model | 合适的循环可转到更高数据并行效率 | 向量化存在≠手机应用热点已转化，频率和尾部处理有成本 |
| SME/SME2、ZA状态 | AArch64 ISA/ABI、函数attribute、编译器lowering、矩阵状态保存/恢复 | CPU有条件承担更强的特定矩阵算子 | SME是CPU内部能力，不与NPU画为平行芯片；算子实现、工具链、运行时和持续功耗需验证 |
| Prefetch/LSU | loop优化、prefetch hints、library/kernel布局 | 数据依赖/局部性可更好匹配硬件预取策略 | LLVM静态层看不到真实DRAM队列/温控与预取冲突 |
| P/E与DVFS | QoS/scheduler/EAS/运行时策略 | 让不同核心在合适时间/功率点执行 | 单一编译器 -mcpu设置不能代表整个SoC核群配置或OS实际迁移 |

**固定源码审计基线**：第23轮采用LLVM 23.1.4并核对多个Arm/Apple/Qualcomm target及共用schedule model。不得将未来LLVM main映射冒充2026-10-23冻结版本；详见[LLVM目标模型核验](../03-analysis/LLVM-23.1.4-AArch64-目标调度模型核验-v0.1-2026-10-23.md)及[代码生成入口审计](../03-analysis/LLVM-23.1.4-代码生成优化入口审计-v0.1-2026-10-23.md)。

### 8.3 以A13举例说明软硬交界

即使Thunder小核执行资源和cache更强，如果某任务只触发小核低DRAM频率，load等待可能吞掉IPC潜力；OS将任务转去P核的时机又影响用户响应和活跃功耗。在另一类多引擎任务中GPU/ISP可能将DRAM频率提升，结果变成相反。由此不能把“更强的小核”转化为所有任务确定更快/更省电的叙述，也不能从某个静态 LLVM scheduler model读出A13固定任务迁移阈值。[AP28-01/02]

---

### 8.4 CPU矩阵扩展、NPU后端和OS仲裁：软件可达性决定多域能力是否生效

- **CPU侧**：C2/SME2属于CPU指令扩展，不是独立NPU；需要编译器目标特性、库/内核实现和Runtime实际调用。Arm披露LiteRT、XNNPACK与KleidiAI等软件路径，但不能由指令存在推断所有App已启用。[ARM30-01]
- **NPU侧**：Android 17 AOSP的NPU Manager是permission-gated、flagged的系统级模型准入/优先级协调机制：Java NpuManager为SystemApi，npu运行于system_server，并通过android.hardware.npu AIDL scheduling HAL与vendor driver协作。它不是通用第三方Java inference SDK，也不证明所有Android 17手机均已启用或允许App直接控制NPU物理核心/频率/affinity；需逐设备核验OEM/HAL实现。[AND30-01]
- **Engine侧**：MNN-AECS全文证明的是特定engine中的CPU thread/core selection与Android CPU affinity；其Table 3未显示GPU/NPU core number、frequency或affinity可由该engine配置。YODA摘要称集成Qualcomm Genie NPU backend，但未公开全文/实现前，其NPU侧控制变量仍UNKNOWN，不能从MNN-AECS外推。[LLM30-01][LLM30-08]
- **GPU侧**：TurboInfer摘要/会议评审披露PMU instruction-count监控与stall-aware GPU频率控制；其权限/驱动接口和设备范围待全文核验。[LLM30-04]
- **测量侧**：PowerBench/QPT论文报告读取Qualcomm Power Telemetry累积能量计数器，对所测设备的SoC、CPU cluster、GPU、NPU逻辑区域进行能量记录；它不分解CPU内部ROB/LSQ/branch predictor等微架构块，也不是本项目自行测量。Wattson则根据Perfetto trace与设备模型生成CPU/DSU/SCU/GPU等硬件块/虚拟rail估算；官方文档提供与实验室测量对照的校验信息，但设备、组件和build支持范围有限，估算值不等于外接仪器直接测得的物理rail读数。[LLM30-02][AND30-02]

## 9. 厂商路线：相同矛盾，不同取舍

| 厂商/路线 | CPU演进主线 | 全SoC协同特征 | 可讲的共性与差异 | 最大证据缺口 |
|---|---|---|---|---|
| **Arm（IP）** | A72/A76/A77/A78前端/窗口/预取连续化；big.LITTLE→DynamIQ；后有premium-efficiency big与C2/CSS | DSU/缓存/互连/QoS/SME2；Mali G2-Ultra NX神经图形 | 清楚的IP方向和设计者动力，但不是OEM设备采用率；2026生态披露了CPU矩阵扩展与GPU神经图形 [ARM30-01] | 各厂商微结构改动/工艺/OS后真实手机收益；神经图形独立FPS/W数据 |
| **Apple** | Cyclone→Twister→P/E→OoO E核→Firestorm；A13涉及OS/DRAM状态，2026 A20Pro更多SoC/热变化 | Neural Engine、ISP、系统cache和深度平台软件控制 | P/E持续且E核功能并不“极简”；自研核高并行 | 内部微结构多依赖逆向，未披露设计因果和域功耗 |
| **Samsung** | M1→M5 4→6 Dec/Ren/Ret、预测、UOC、pre-fetch、跨域访存；后自研核项目结束 | Exynos还包含GPU/NPU、ISP、集成5G等 | 工业论文提供最明确“为什么”的核内案例；终止研发内因未知 | 模型与silicon差、M6未量产、其它Exynos整体实机因果 |
| **Qualcomm** | Krait自研→原始Kryo→半定制Kryo等→Oryon；2026 Gen 6/Extreme Gen 6为新产品节点 | Adreno、Hexagon/HVX/NPU、Spectra ISP、System Fabric、Modem-RF产品配套 | 自研核并行于Arm标准IP，DSP/Modem/ISP深度整合长期存在；Gen 6官方性能数字仍属厂商对比口径 [QCOM30-01] | Oryon等未公开ROB/LSQ和同频同热结构效益；Gen 6缺跨厂商同条件独立比较 |
| **MediaTek** | Cortex等Arm IP→2023 D9300 all-big→2025 9500多层core→2026 9600Pro的2+3+3频点组合 | APU、ISP/NPU、存储压缩、动态cache与多媒体；OPPO Find X10 Pro Max与vivo X500系列产品化节点 | 核群工作点细分和高吞吐路径是另一种商业解法 [MT30-01][MT30-02][OPPO30-01] | all-big相对P/E轻负载/持续能效缺控制对照；Dual NPU/Neural Graphics独立收益未隔离 |
| **HiSilicon/Kirin** | 标准Arm IP与部分声称自研/Taishan路线；公开核内参数有限 | Kirin970 NPU/HiAI/双ISP等有同期产品证据 | 移动AI专用化并非Apple孤例；不同生态的软件可达性重要 | Taishan/近代手机核的原始结构披露不足，不能编造ROB/IPC |

**Round 30产品化增量**：Arm于2026-09-08发布CSS for Mobile 2，并于2026-11-30更新生态采用情况，包含C2/SME2与Mali G2-Ultra NX；MediaTek于2026-09-15发布Dimensity 9600 Pro，OPPO Find X10 Pro Max于2026-10-21全球发布，vivo X500系列于11月披露产品化；Qualcomm于2026-09-22公布Snapdragon 8 Elite Gen 6/Extreme Gen 6，相关OEM终端资料随后可核实。厂商百分比均须标明官方比较口径，不作跨厂商独立排名。[ARM30-01][MT30-02][OPPO30-01][MT30-01][QCOM30-01]

**横向合成**：厂商选择反映性能与能效工作点、软件系统可达性、产品成本/供应链、通信与影像市场位置等共同制约；现有证据不支持简单的“Apple靠大ROB、Samsung靠小ROB、MediaTek靠全大核必省电”。此外，厂商IP产品公告、SoC实际集成与上市手机的日历日期应该写在不同栏，不能串联推论市场普及。

---

## 10. 2025—2026产品化精确节点：不要把“发布”当“真实手机实测”

| 时间点与对象 | IP能力公布 | SoC公布 | 明确手机终端 | 独立设备观测 / 不可证实 |
|---|---|---|---|---|
| **Arm C2/CSS for Mobile 2（2026-09-08）** | 是，C2-Ultra/C2-Pro、SME2/互连/平台能力 | 不等于OEM SoC量产 | 不能仅由Arm IP发布推所有2027手机采用 | 无统一可归因于C2的手机独立实测 |
| **MediaTek 9600 Pro（2026-09-15）** | 基于Arm C2类别 | 是；2Ultra+6Pro，三频率组 | **OPPO Find X10 Pro Max（2026-10-21正式发布）**，官网称10月下旬起全球供应 | 终端发布已确证；地区实际到货与CPU rail/微架构消融未核 |
| **Apple A20 Pro（2026-09-09）** | Apple自研CPU/GPU/神经路径 | 与手机一并披露 | iPhone18 Pro/Max官方9月18起供货 | 官方带宽/GPU/持续表现声明混工艺、封装与均热，非独立单因素收益 |
| **Dimensity9500（2025）** | Arm类别多核组合/芯片级cache机制 | 已宣布 | OPPO Find X9、vivo X300有上市/评测证据 | 可引用Notebookcheck不同整机压力稳定性，**不得推芯片内部核差异** |
| **Qualcomm Snapdragon 8 Elite Gen 6 / Extreme Gen 6（2026-09-22）** | Qualcomm公布新一代Oryon CPU平台，官方披露最高5GHz与CPU/GPU/NPU代际提升 | 是；Gen 6 / Extreme Gen 6平台 | Xiaomi 18 Pro Max、HONOR Magic9 Pro Max官方规格/发布资料可核实Extreme Gen 6终端 | 性能百分比为Qualcomm官方比较，不是独立实测或CPU单因素收益 |
| **MediaTek Dimensity 9600 Pro / vivo X500（2026-11-10）** | MediaTek披露2+3+3 CPU、Dual NPU、Neural Graphics GPU、AI Imaging Fusion ISP | 是；Dimensity 9600 Pro | vivo X500系列由MediaTek官方产品文章确认 | 属厂商产品/合作披露；未证明CPU核型、NPU/ISP独立能耗收益 |
| **Arm CSS for Mobile 2生态更新（2026-11-30）** | C2 CPU cluster、SME2、Mali G2-Ultra NX及神经图形生态披露 | IP/平台生态，不等同单一OEM SoC发布 | Arm披露vivo X500 Pro/Pro Max、OPPO Find X10 Pro Max采用相关技术；Xiaomi XRING O3采用Mali G2-Ultra NX | 功能/生态状态可核；跨终端独立FPS、功耗与持续热收益UNKNOWN |

详细[第28轮产品化来源及日期](../02-evidence/sources/round-28-关键因果-产品化与测量口径来源卡-2026-10-26.md)。Round 30将产品化观察窗口延伸至2026-12-04；公告、SoC发布、手机正式发布/供货和独立测量仍须分栏。新增节点不意味着完成独立性能/功耗验证。

---

## 11. 七条宏观技术规律与其反例（PPT必须保留至少一条反例）

| 历史规律 | 代表性支撑 | 最强反例/边界 | 听众应该得到的启发 |
|---|---|---|---|
| 1. 单核资源增长最终受有效利用和数据供给限制 | Arm A76/A77与Samsung M3；Apple A8/A9、A12/A13 | 更宽不一定有更多可用ILP，手机工作点并变 | 看瓶颈而非宽度数值 |
| 2. 前端同时追求供足µops和避免无效活动 | A77 MOP cache，M5 UOC | 冷代码/大工作集可能无收益，UOC也要能量和面积 | 命中/场景/错预测决定价值 |
| 3. 更强的E核或all-big不是唯一能效答案 | Apple P/E+OoO E，MediaTek all-big、Arm C1-Nano | 制程/OS/热/任务不受控 | 核型与频率组数不是优劣排名 |
| 4. CPU微结构瓶颈可能转移到跨域数据路径 | Samsung M4/M5 DRAM fast path，Apple A13 E核DVFS | Samsung为模型、Apple为逆向，不能量化同一件事 | 分清core、SoC、OS、终端 |
| 5. 专用NPU并未消灭CPU/GPU/DSP AI职责 | A11/Kirin970、Hexagon、CPU SME2/GPU神经功能 | 算子支持、数据搬运、软件与热约束 | 跨域任务是否值得由软件和负载决定 |
| 6. 通信/媒体的最佳集成边界不单调 | Snapdragon765集成与865配X55同代共存；ISP/TPU多用例 | 同代不同定位不是纯能效A/B | 明确裸片、平台、网络与功能协作 |
| 7. 长期体验来自芯片和终端协同 | Dimensity9500设备稳定性差、2026 iPhone封装均热 | 不同手机不是同条件因果 | 讲峰值、稳态与测量方法三层 |

---

## 12. 2027—2028有条件参考：先判未来什么“可能继续重要”，不预测谁赢

| 方向与历史依据 | 条件性机制推论 | 强竞争路线 / 为什么可能不成立 | 可观察的公开证据；不能宣称 |
|---|---|---|---|
| **多域AI执行与阶段感知**：Arm C2/SME2、Mali G2-Ultra NX、NPU、ISP及移动LLM prefill/decode研究同时出现 | Runtime可按阶段、模型形态、QoS和数据驻留选择CPU/GPU/NPU/ISP执行路径；CPU继续承担上下文、控制流和任务编排 | 更小模型、量化/算子融合、GPU shader/固定功能、云协同或更大内存带宽可能更简单；同步/fallback/数据搬运会抵消收益 | 同模型/同质量/同设备的分阶段trace、TTFT、tok/s、J/任务和持续热；**不预测所有agent任务都转NPU，也不预设NPU总是最快** |
| **OS/Runtime资源仲裁与能耗可观测性**：Android 17 NPU Manager/AIDL HAL、GPU stall-aware DVFS研究、Perfetto/Wattson与PowerBench | 模型准入、UID优先级、引擎线程选择、GPU等待窗口控制与trace观测可能改善多应用QoS和能效 | OEM未实现HAL、PMU/驱动权限受限、固定DVFS策略、框架私有调度和trace模型误差可能削弱实际收益 | 按设备核验HAL/权限/驱动；区分PowerBench/QPT后端级测量与Wattson trace估算；**不称所有Android 17手机均部署NPU Manager** |
| **数据局部性与内存层次**：SLC/dynamic cache、Tile Memory、DRAM返回路径、KV cache压缩与PIM研究 | 减少重复搬运、提高中间数据复用，可能改善部分LLM/图形/多媒体任务 | DRAM带宽扩张、更多SRAM、压缩/量化、算子融合、算法重排和软件分区都是竞争路线；PIM仍是探索性研究信号 | DRAM bytes、stall、cache命中、每任务能量及数据驻留；**不称所有任务的首要瓶颈都是共享缓存，PIM也不是已普及手机功能** |
| **核心拓扑、频率档与工作负载调度**：P/E、all-big和多频点分档长期并存 | 更多可选工作点有机会匹配突发、轻载、并发和长时负载 | 迁移成本、静态功耗、OS预测误差、同构核DVFS与更好的负载分区可能获得相近收益 | 真实负载分布、迁核开销、持续性能/能量；**不赌某一种核型成为唯一最优** |
| **持续功率与封装热管理**：同SoC不同设备的持续表现差异，以及2026封装/均热系统披露 | 封装、机身均热、功率策略和负载调度共同决定长时QoS，而非只看SoC峰值 | 算法/驱动降功率、帧率锁定、不同散热材料/结构与电池容量也会改变观测 | 长时性能、功率、温度、帧时间分层；**不能从短时分数或厂商峰值声明推稳态收益** |
| **无线状态与Modem-RF**：5G/DRX/BWP/WUS和集成/配套两种边界 | 连接态监听、唤醒与协议配置仍可能显著影响整机电量 | 覆盖、网络调度、PA效率、应用业务和RF物理边界可能主导结果 | 固定网络/信号/业务条件下端到端测量；**不能把RF指标或duty cycle直接换算为手机电池瓦数** |
| **ISP/媒体与AI协同**：固定图像/视频流水线与可编程语义任务并存 | 在视频帧期限内组合ISP/NPU/DSP/GPU与编码器，可对特定算法提供效率 | 传统固定功能滤波、更高DRAM带宽、纯GPU或软件方案可能更简单 | 每帧deadline、画质、带宽、端到端能量；**不绘制未经公开的固定物理直连** |
| **常驻感知与安全**：低功耗岛、TEE/SE与后台AI职责长期存在 | 更细粒度任务唤醒和隔离可能减少高功耗域常驻时间 | 固定漏电、攻击面、内存占用、权限和生态维护成本可能抵消收益 | 任务角色、唤醒频度、隔离机制和长期功耗；**不预测固定节能百分比** |

**方向置信度高于收益幅度置信度。** 2027—2028不是“某芯片必有多少TOPS/缓存MB/CPU核数”的规格预测；出现相反的产品/任务级证据时应修改趋势判断。

---

## 13. 五个原始研究问题的逐项最终研究侧回答

| 问题 | 本稿答案（可用表述） | 证据成熟度/仍缺 |
|---|---|---|
| **Q1：2007—2026经历哪些阶段和转折？** | 五阶段已能解释移动计算/连接平台集成→异构/媒体与常驻→专用神经/5G→多域任务协同→数据治理/长期电热；同时存在大众价格段路线 | **定性有边界通过**；不是覆盖每厂、每终端的全行业样本 |
| **Q2：模块如何重新分工/取得何种收益与代价？** | CPU/GPU/DSP/NPU/ISP多域AI能力并行；移动LLM的prefill/decode、NPU矩阵tile利用率、engine core selection和GPU stall控制显示软件/运行时也能改变端到端结果 | **机制有条件通过并需更新；不同执行域收益不可跨论文合并，净功率仍未隔离** |
| **Q3：哪些是微架构 vs 制程/软件/终端？** | 本稿逐层区分核内、SoC、平台、手机和网络；PowerBench等公开研究提供部分CPU cluster/GPU/NPU后端级能耗测量，但不等于CPU内部前端/ROB/LSQ等结构的独立功耗消融 | **证据能力升级；跨厂商同条件比较与微架构单因素因果仍BLOCK** |
| **Q4：同问题是否有不同厂商解法？** | Arm/Apple/Samsung/Qualcomm/MediaTek/HiSilicon在高IPC、异构能效、AI多域、通信集成、内存与热方面采用并行解决方案；补入Qualcomm Gen 6/Extreme Gen 6、vivo X500和Arm CSS for Mobile 2产品化节点 | **代表性解法有边界通过并更新，不做无条件性能/瓦数排名** |
| **Q5：2027—2028的合理方向？** | 多域AI执行、阶段感知Runtime/OS调度、NPU test-time compute、GPU神经图形、NPU/DDR/GPU能耗与热控制值得持续观察；PIM仍是探索性研究方向 | **条件性参考增强，仍不预测单一硬件路线胜出** |

---

## 14. 证据图谱、重要原文链接及不可使用的数字

### 14.1 论文/设计者原文（重点讲“为什么”）

| 编号 | 原始来源与直达 | 支持的主张 | 不支持的主张 |
|---|---|---|---|
| PRIM-01 | [Samsung Grayson et al., ISCA 2020, DOI](https://doi.org/10.1109/ISCA45697.2020.00015) / [公开PDF](https://people.engr.tamu.edu/djimenez/pdfs/exynos_isca2020.pdf)，Table I, Sec IV/VI/VII/IX/X | Samsung 4→6、预测、UOC/动态prefetch、三V/F域与DRAM返回快路径；统一模拟方法 | M6手机量产、每项机制的真实IPC/W增量、Apple/Samsung同条件排名 |
| PRIM-02 | [Arm第21轮原始资料导航](../02-evidence/sources/round-21-核内微架构机制原始来源卡.md) + [Arm跨代对照](../03-analysis/Cortex-A72-A76-A77-A78-跨代因果对照-v0.1-2026-10-23.md) | A72/A76/A77/A78产品设计机制和术语口径 | 同工作负载同工艺量产终端净IPC/W曲线 |
| PRIM-03 | [AnandTech Cyclone 2014](https://www.anandtech.com/show/7910/apples-cyclone-microarchitecture-detailed) | A7 Cyclone逆向宽度、较大资源及LLVM线索 | Apple官方核规格 |
| PRIM-04 | [Dougall Firestorm M1黑盒实验](https://dougallj.github.io/applecpu/firestorm.html)、[Load/store队列方法](https://dougallj.wordpress.com/2021/04/08/apple-m1-load-and-store-queue-measurements/) | 非传统retire group、rename-retire与在途访存压力测量的研究者模型 | “Firestorm传统ROB623”、所有A14 iPhone手机硬件公开证据 |
| PRIM-05 | [AnandTech A9](https://www.anandtech.com/show/9686/the-apple-iphone-6s-and-iphone-6s-plus-review/4)、[A12](https://www.anandtech.com/show/13392/the-iphone-xs-xs-max-review-unveiling-the-silicon-secrets/5)、[A13](https://www.anandtech.com/show/14892/the-apple-iphone-11-pro-and-max-review/2) | Apple中间代指令/分支/小核变化和A13 DRAM状态反例 | 苹果设计者所有内因、统一基准跨年纯IPC增长率 |

### 14.1.1 端侧LLM、能耗与软件执行研究（Round 30补充）

| 来源 | 本稿可用结论 | 必须保留的边界 |
|---|---|---|
| [MNN-AECS（arXiv:2506.19884，2025）](https://arxiv.org/pdf/2506.19884v1.pdf) | CPU engine层可按decode阶段选择thread/core配置；7台设备、5种模型、4类数据集；摘要报告平均能耗下降23% | CPU-only；Table 3不支持GPU/NPU core/frequency/affinity控制。Android BatteryManager 50ms轮询但OS更新约250ms，短于500ms测试不精确；iOS Energy Gauge为无绝对单位的relative power。正文报告V30 Pro约6% slowdown，平均结果不能表述为每台设备均无减速；不等于YODA的NPU机制 |
| [YODA（IEEE TMC Early Access，2026）](https://ieeexplore.ieee.org/abstract/document/11775982) | 摘要报告MNN/Qualcomm Genie后端的engine-level能效结果 | 本轮未取得可逐页核验的全文；23%/15%等只标publisher abstract claim；Genie侧控制变量UNKNOWN，不推断物理NPU core/frequency/affinity |
| [TurboInfer（MobiSys 2026）](https://dl.acm.org/doi/10.1145/3745756.3809208) | 摘要/公开评审报告GPU stall监控、PMU instruction count与毫秒级频率控制；static/dynamic场景最大power saving为42.6%/48.3% | 全文未逐页核验；设备型号、PMU权限、driver/kernel改动、功率计量边界、baseline与误差UNKNOWN；power saving不可改写为energy/token或续航 |
| [NPU Ready（PACM MAS 2026）](https://arxiv.org/abs/2607.05475) | PowerBench通过Qualcomm Power Telemetry累积能量计数器报告SoC/CPU cluster/GPU/NPU逻辑区域能量 | 当前全文v2描述4台Qualcomm手机；部分端到端结果标为estimated；不是CPU内部微架构块级消融，也不是本项目自行测量 |
| [When NPUs Are Not Always Faster（AICAS 2026）](https://arxiv.org/abs/2605.27435) | 说明特定Snapdragon/llama.cpp配置下NPU算子优势可能被fallback/调度抵消 | 单设备/单SoC，不得外推为NPU普遍慢 |
| [Scaling LLM Test-Time Compute with Mobile NPU（EuroSys 2026）](https://doi.org/10.1145/3767295.3769382) | Hexagon HMX tile利用率、test-time compute与低层编译/Runtime协同 | 限Qualcomm Hexagon V73/V75/V79；算子级加速不等于端到端token加速 |

### 14.2 核群产品与2026最新日期（重点讲“发生了什么”）

- [Apple A10 Fusion / iPhone7发布，2016-09](https://www.apple.com/newsroom/2016/09/apple-introduces-iphone-7-iphone-7-plus/)；[Apple A11/iPhone8，2017-09](https://www.apple.com/newsroom/2017/09/iphone-8-and-iphone-8-plus-a-new-generation-of-iphone/)；[2024 A18 Pro来源T24-06](../02-evidence/sources/round-24-多层核心组合路线原始来源卡-2026-10-26.md)。
- [Arm CSS for Mobile 2，2026-09](https://newsroom.arm.com/news/arm-css-for-mobile-2-agentic-ai-mobile-graphics) [ARM30-01]；[MediaTek Dimensity 9600 Pro，2026-09-15](https://www.mediatek.com/press-room/mediatek-dimensity-9600-pro-sets-new-standard-for-flagship-smartphone-chips) [MT30-02]；[OPPO Find X10 Pro Max预告，2026-09-15](https://www.oppo.com/en/newsroom/press/oppo-mediatek-findx10promax/)与[正式全球发布，2026-10-21](https://www.oppo.com/en/newsroom/press/oppo-find-x10-series-global-launch/) [OPPO30-01]。
- [Apple A20 Pro/iPhone18 Pro公告，2026-09-09](https://www.apple.com/newsroom/2026/09/apple-debuts-iphone-18-pro-and-iphone-18-pro-max/)；[供货日期，2026-09-11公告](https://www.apple.com/newsroom/2026/09/get-ready-to-experience-iphone-18-pro-the-new-apple-watch-lineup-and-airpods-5/)。
- [Qualcomm Snapdragon 8 Elite Gen 6/Extreme Gen 6，2026-09-22](https://www.qualcomm.com/news/releases/2026/09/snapdragon-leads-the-agentic-ai-age-with-two-of-the-worlds-fast) [QCOM30-01]；[Xiaomi 18 Pro Max规格](https://www.mi.com/uk/product/xiaomi-18-pro-max/specs/)；[HONOR Magic9全球发布，2026-11-24](https://www.honor.com/global/news/honor-magic9-launch-global/)。
- [MediaTek Dimensity 9600 Pro与vivo X500，2026-11-10](https://www.mediatek.com/tek-talk-blogs/the-vivo-x500-series-powered-by-mediatek-dimensity-9600-pro) [MT30-01]；[Arm CSS for Mobile 2生态更新，2026-11-30](https://newsroom.arm.com/blog/arm-css-for-mobile-2-smartphones-mobile-gaming) [ARM30-01]。
- 全SoC早期、产品、软件、ISP和RF等114条中央来源以[v1.3 §11—12](08-智能手机SoC整体架构演进-技术洞察证据收敛版-v1.3.md)、[中央台账CSV](../02-evidence/02-证据台账.csv)为主索引；不要重复发明新ID覆盖历史来源。

### 14.3 最易被错用的指标：最终汇报版禁止清单

| 不可直接写 | 应如何写 |
|---|---|
| Firestorm ROB有623项，是Cyclone192的3.25倍 | Dougall在**M1 Firestorm**反向观察~623 rename-retire entries和~330 coalesced retire groups，和传统ROB语义不同 |
| Samsung M1→M6手机load延迟降低44% | Samsung ISCA给出**2.6GHz/4,026 traces**内部模型的跨设计累计变化，M6非产品实测 |
| MediaTek 9600 Pro 2+3+3有三种不同微架构 | 2 C2-Ultra + 6 C2-Pro，其中6 Pro分两频率组；结构宣传变化不能独立带来61%手机省电 |
| A13 iOS所有任务都固定30ms迁到性能核 | 第三方在指定基准下观察约30ms，作者结合DRAM性能状态作解释，不能泛化为系统配置 |
| 同SoC Find X9 74.3% vs X300 46.7%证明CPU/GPU架构好坏 | 这是两种完整手机的**设备级压力稳定性百分比**，与绝对FPS/瓦和芯片内部因果不同 |
| 单帧/视频像素流量下界是SoC测得DRAM带宽 | 仅为数学像素量纲，不含多次搬运、压缩、cache、其它模块与内存访问 |
| MLPerf官网方法页已证明某手机NPU优于另一家 | 方法与提交是规则/原始结果来源，需筛同版本同模型/质量/功率设置再比较 |
| NPU TOPS增长说明CPU已经无价值 | CPU仍有OS、控制流、分区、数据变换和fallback，真实选择取决于运行时与QoS |
| YODA摘要提到fewer cores和CPU/NPU XPU利用率，证明其直接控制NPU物理核心 | 2026 YODA全文未逐页核验；2025 MNN-AECS全文明确只展示CPU core selection，不能据此推断YODA-Genie的NPU控制变量 |
| MNN-AECS 2025的23%节能和YODA 2026的23%/15%可以合并为一组通用结果 | 两篇论文版本、后端、作者名单与对比基线不同；分别引用、分别标证据成熟度 |
| TurboInfer 42.6%/48.3% power saving等于同幅度J/token或电池续航提升 | 公开摘要写power saving；全文/测量定义尚待核验，不换算成energy或续航 |
| Arm SME2、Mali Neural Graphics或Android NPU Manager已被所有App/手机实际使用 | 指令/功能/API披露不等于OEM HAL实现、App调用与设备端测量 |
| 集成Modem一定省电、外挂一定落后 | 2019同一厂商集成765与配套865/X55并行；无隔离能耗对照 |
| 2026 Arm IP公告说明2027所有手机实际采用 | IP发布、SoC产品化、OEM手机发布、零售销售和独立实测须分别确认 |

---

## 15. 直接支持后续PPT的逐页内容映射（建议24页，可调整）

**这不是现在生成PPTX，也不覆盖旧18页脚本。** 建议因CPU核内实证扩充到24页；如果最终时长有限，可以根据P0/P1压缩，不能仅缩小字体导致图表失真。每页均提供**结论式标题、主画面证据对象、应讲逻辑、来源入口与不能外推边界**。更完整的逐页主持备注/审稿合同见[Round 31 24页PPT内容合同 v0.2](15-24页技术汇报PPT逐页取材与证据合同-v0.2-2026-12-04.md)。

| 页 | 页面结论式标题（建议） | 图表/核心可见证据 | 讲述主线与可追溯来源 | 证据闸门 |
|---:|---|---|---|---|
| 01 | **手机SoC的长期变化，是任务与电热约束推动职责重分工** | 封面：负载→执行域→数据/控制→电热/终端 | 全文0、1章 | 不暗示独立新架构发明 |
| 02 | **长期演进同时发生在CPU核内、核群、跨域数据与终端层** | 七条长期规律与六结论的因果层次图 | §0、§11 | 事实/归纳/未来颜色或符号分开 |
| 03 | **芯片裸片、平台与整机不分层就无法判断架构因果** | 五层对象边界图与来源等级 | §1，v1.3§1、§7 | 物理连线未知用虚线 |
| 04 | **五个历史阶段反映负载转折，不是所有厂商同步换代** | 五阶段横向时间线，附大众机支线 | §2、[A01—A07][E14] | 公告/手机上市时点分开 |
| 05 | **移动CPU的演进目标，从峰值IPC扩大到有效利用与能耗** | 前端→OOO→Load/Cache→DRAM机制链 | §3.1 | 宽度/ROB/retire不同语义 |
| 06 | **Arm A72→A78同时优化前端、窗口和数据供给** | 四代受约束机制表/瓶颈-响应 | §3.2，Arm原文 | 不串乘厂商% |
| 07 | **Apple A7→A14并非每一代都持续增加CPU宽度** | A7—A14时间线与结构/不确定性标签 | §3.3，Apple逆向来源 | A14 Firestorm数据多来自M1 |
| 08 | **Samsung M1→M5证明扩宽需要预测、寄存器与数据路径配套** | 工业论文各代资源表及同频模型徽标 | §3.4，ISCA Table I | M6非量产 |
| 09 | **前端缓存热点µops的价值，是供给吞吐并避免重复译码** | Samsung UOC Filter→Build→Fetch和Arm MOP对照 | §3.4，ISCA Sec VI | 不声称手机省X%瓦 |
| 10 | **访存瓶颈不仅发生在L1/L2，也跨越互连与频率域** | 三V/F域及M4/M5数据fast path，标投机取消 | §5.2，ISCA Sec IX | 别画成每款手机唯一真实NoC |
| 11 | **Apple A13表明更强的能效核也可能受内存频点与调度约束** | E核→DRAM状态/迁核示意与470.lbm反例 | §5.3，AP28 | 30ms是特定第三方观测 |
| 12 | **P/E、全大核和多频点分档并存，没有统一最优核型** | Apple/MediaTek/Qualcomm/Arm四列分类 | §4、§9 | 核IP数≠时钟档数 |
| 13 | **2026新品表明IP、SoC、手机发布和独立测量仍是四个节点** | Arm C2→9600Pro→Find X10ProMax、Apple A20Pro两条产品化泳道 | §10 | OEM上市≠独立功耗 |
| 14 | **移动AI执行域随阶段、框架和资源条件变化，CPU仍承担关键编排职责** | Prefill/Decode两阶段、CPU/GPU/NPU候选路径、HMX tile利用率与engine/OS控制点 | §6.2、§7.3、§8.4 | 不画通用NPU物理结构；YODA NPU控制机制待全文核验 |
| 15 | **共享缓存是一类负载的候选机制，而非四类任务的共同答案** | SLC/压缩/DRAM带宽/调度四种竞争路线 | §5.4、§12 | 未证明NoC实际物理连接 |
| 16 | **影像视频需要ISP、DSP/NPU和编码器在帧期限内协作** | 功能处理链＋60fps期限，标像素量纲 | §6.3、§7 | 不把0.622GB/s当实测DRAM |
| 17 | **5G通信功耗由协议、Modem-RF和网络共同决定** | 765集成/865+X55并行与DRX状态逻辑 | §6.4、§2.2 | RF与整机能耗跨边界 |
| 18 | **持续游戏的瓶颈可能来自CPU提交、GPU、显示与热共同作用** | CPU/GPU frame-time+温控反馈 | §6.1、§7 | 绝对FPS与稳定性%不同 |
| 19 | **同SoC不同手机的持续表现差异阻止单芯片因果排名** | 9500 FindX9 74.3% / X300 46.7%双设备图 | §7.1，X07/08/09 | 同机构、不同手机、非rail功率 |
| 20 | **编译器、Runtime与OS共同决定CPU/NPU/GPU能力能否被工作负载利用** | SME2编译路径、NPU Manager/HAL、PowerBench/Wattson与GPU stall控制分层 | §8，LLVM23.1.4、Round30 | LLVM模型≠芯片ROB；Wattson估算≠物理rail测量 |
| 21 | **厂商差异主要是资源和系统边界取舍，而非单指标赢家** | Arm/Apple/Samsung/Qualcomm/MediaTek/HiSilicon路线矩阵 | §9 | UNKNOWN显性保留 |
| 22 | **2027—2028的关键观察是跨域协同、阶段感知调度与持续电热管理** | 多域AI、test-time compute、NPU Manager、neural graphics、能耗/热控制及竞争路线 | §12 | 不预测具体型号或通用赢家 |
| 23 | **五个研究问题在定性层面可回答，单因素量化仍不通过** | 五问状态＋证据计量分层 | §13/14 | 114条≠114篇全审/独立实验 |
| 24 | **本研究已识别长期演进逻辑，正式结题仍需专家裁决** | 六条总结与正式专家审阅闸门 | §0/§16 | 不宣称Issue#1已通过 |

**建议备注模板（逐页都需）**：先讲“这页一句话结论”，再分3—5步解释“上代问题→响应机制→为何改善→代价/后续瓶颈”，最后按**来源标题/机构/发表时间/原文页或章节/它支撑的哪条句子/不能证明什么**逐一讲明；补关键术语定义、最强反例、过渡下一页。**禁止旧备注按旧PPT页码简单平移**。

### 15.1 哪些页适合什么类型的科研图

| 页面类型 | 推荐图形语法 | 不美观/易误导做法 |
|---|---|---|
| 历史阶段/产品化 | 直接SVG水平时间线、swimlane | 杂乱交叉箭头、公告与手机上市用同一种形状 |
| CPU核内机制 | 分阶段block diagram +单方向粗主链；回传细箭头 | 箭头压文字、硬把ROB/PRF/issue定义混合 |
| UOC/访存快路径 | 论文机制功能化重绘（原始事实支持的才画实线） | 擅自补NoC实际物理走线，多个颜色突出不相干图标 |
| 厂商分化/核群 | 定义一致的矩阵或分层芯片示意 | 用面积/核数暗示跨厂IPC胜负 |
| 工作负载/QoS | 功能数据流与条件性队列；可加延迟预算 | 无来源的每模块耗时/功耗饼图 |
| 证据/审计 | 表格＋上方一句结论＋右侧反例 | 堆十几个source脚注却不说支持了什么 |

---

## 16. 未完成事项、内容准入和正式验收

### 16.1 当前研究侧可通过的内容

- 2007—2026五阶段代表性SoC历史；
- CPU宽度/前端/预测/OOO/预取、核群以及跨SoC/OS控制的主要历史机制；
- Apple/Samsung/Arm三种直接证据透明度不同但共同处理供给/等待的技术模式；
- Qualcomm/MediaTek/HiSilicon代表性产品路线与已证实的最新手机产品化节点；
- GPU/ISP/NPU/Modem/RF/安全/持续功耗分工、四任务QoS、2027—2028的有限条件参考；补入SME2、神经图形、移动LLM阶段感知执行和系统资源调度。

### 16.2 当前仍不能标PASS的内容

- 中央114条来源记录不是114篇全量逐段、逐页、全部外链重核；当前88条映射Claim、26条“对应判断”仍空白，其中7条已标记为同URL重复/被更准确来源覆盖，19条为当前报告未直接引用的历史/背景索引；这26条不等于26个实质研究缺口。[第27轮卫生审计](../02-evidence/audits/round-27-五问题覆盖-证据卫生-因果反例审计-2026-10-26.md)
- Apple/Oryon/Taishan若干核内部字段未直接公开、没有同定义跨厂ROB/PRF/LSQ数值；
- 缺CPU/GPU/NPU单独功耗域、相同工艺与软件/热条件下的单因素真实芯片消融；
- 2026新品的官方产品化节点已补入，但独立CPU/GPU/NPU rail与微架构单因素能效仍未核验；新品发布不等于普遍采用；
- 2026 YODA和TurboInfer的完整论文正文尚未逐页核验；YODA-Genie的NPU侧控制机制未知。2025 MNN-AECS已检查全文，但它是CPU-only相关研究，不能代替YODA全文；TurboInfer的设备型号、PMU权限、功率计量边界和artifact仓库仍UNKNOWN；
- **真正专家评审**：[Issue #1](https://github.com/xjs-work-lab/cpu-microarchitecture-trends/issues/1)尚未按EX条目获得真实专家裁决。本母稿不能伪称专家已签署PASS。
- 正式PPT还需证据映射检查、可编辑图形、箭头/排版/字号/备注与全页视觉验收。

### 16.3 下一步最有效的顺序

1. 对本稿进行**内容反向审查**：逐章查结论是否可从所引原始来源推得；与v1.3及第28轮审计对齐，不能把作者推论提升为厂商设计动因；优先补齐YODA/TurboInfer全文和测量口径。
2. 用第15章和[逐页取材合同 v0.2](15-24页技术汇报PPT逐页取材与证据合同-v0.2-2026-12-04.md)逐页核对**页标题、可见文字、图示结构、逐条来源与解说备注**；如果技术专家认为24页预算不足，可拆关键机制页，不牺牲可读字号。
3. 将待评审问题交给真实技术专家对EX-01—EX-12及新增CPU核内/产品化关键主张进行PASS/REVISE/BLOCK/NOT EVALUABLE裁决；研究侧审计不替代专家。
4. **在专家意见和内容冻结前不批量制作PPT**。现有18页候选和三页样板作为可复用历史资料，不按旧页码移植新母稿内容。

**最终定位**：v0.2已吸收Round 30主要产业与学术增量，可作为下一轮逐章审核候选稿；仍不是严格因果定量报告，也不是正式专家签字稿。

---

## 附录A. 推荐术语与图中标注

- **IPC**：instructions per cycle，必须说明工作负载与口径；**MOP/uop/µop**在不同厂商、工具/代际定义不完全一致。
- **ROB**：reorder buffer（传统顺序退休重排缓冲）；**rename-retire queue**或coalesced retire group不能不经定义直接写成ROB。
- **PRF**：physical register file；**LSQ/LQ/SQ**：load/store queue；**MLP**：memory-level parallelism。
- **BTB/uBTB/mBTB**：分支目标预测表的不同层级/用途，跨代标记按原文；**UOC/MOP cache**：缓存微操作/宏操作的前端供给路径，不能等同L1I容量。
- **LITTLE/Efficiency/premium-efficiency**：厂商职责等级不同，不总等于同一种Arm IP，亦不决定是否顺序/乱序。
- **DSU/SLC**：核簇共享单元/系统级缓存，不能全部画成CPU核私有L3。
- **IP/SOC/OEM**：授权IP/产品SoC/手机整机不同时间节点；**Power rail/board estimate/battery power**属不同测量边界。
- **DVFS/QoS**：动态电压频率调整/任务质量或服务保障；前者改变实际功率工作点，后者约束尾延迟/响应/带宽等。
- **SME/SME2、ZA**：Arm CPU体系结构的矩阵扩展与状态，不是独立的NPU或SoC互连单元。
- **NNAPI NDK / Neural Networks HAL**：Android应用接口/底层硬件接口，弃用前者不等于后者失效。

## 附录B. 作者给PPT制作和技术审计人员的最后提醒

1. 先看每章**结论标题和证据等级**，再决定投影画面；不要把所有Markdown文字强塞一页。
2. 架构图中只画**已证实的功能层级/方向关系**，没有直接片上物理来源的连线用虚线或说明“示意，非物理布线”。
3. 每个具体数字旁保留**对象/单位/来源/是否模型或第三方/为什么不能外推**。
4. 所有标题写成可独立理解的结论句，少用提问或“洞察金字塔”“技术机会点”等空标题；不在封面/目录写“投资”“立项”。
5. 蓝白学术工程配色、模块留白、字体层级和箭头审计适用于未来PPT，可参照旧三页试制的**已核内容和可编辑原则**，但不要照搬旧页号与旧备注。
6. **v0.1内容候选稿仍可修订**：凡新来源证明某发布日期、代码路径或模型收益不同，应通过独立审计并更新本稿，而非静默改动已经审计的旧基线。
