# Round 33｜独立 AI 红队复核：v0.2母稿与24页PPT准入｜2026-12-04

**状态：TWO_INDEPENDENT_AI_REVIEW_RUNS_COMPLETED / CLAIM_LEVEL_REVIEW_PLUS_REPOSITORY_SPOT_CHECK / REVISE_BEFORE_PPTX / NOT_HUMAN_EXPERT_SIGNOFF**

## 0. 本轮目的与审查边界

用户要求不要只等待外部专家，而是先由独立 subagent 复核。本轮并行启动两个互相独立的 Exa Research Agent：

- **Reviewer A — SoC / CPU / heterogeneous AI**：CPU核内机制、历史分期、Apple/Arm/Samsung证据口径、prefill/decode、YODA、TurboInfer、2026产品化与2027–2028前瞻。
- **Reviewer B — Android / Runtime / power measurement**：Android 17 NPU Manager、NNAPI、MNN-AECS、YODA、TurboInfer、PowerBench/QPT、Wattson/Perfetto、EnerInfer/COSM与指标边界。

两条 Agent run 均已完成；每条分别报告60次搜索、约US$0.50。两者都是AI研究代理，不是具名人类专家，也不构成专业机构签字。

**重要限制：** Agent收到的是本轮详细审查任务书、明确列出的核心主张与页面合同摘要，没有直接挂载完整GitHub文件作为附件。因此它们的意见是**claim-level independent red-team review**，不能冒称已逐行审阅全部44KB母稿、全部24页备注和实际PPT图形。本轮主审又直接读取了GitHub PR #2中的v0.2母稿、24页合同、Round31评审包和Round32终审记录，对关键章节和S13/S14/S18/S20/S21/S22/S23逐项对照。实际PPTX尚未制作，不能做渲染/版式QA。

## 1. 执行摘要

1. **总建议：REVISE FIRST；暂不制作正式冻结版PPTX。** 这不是推翻五阶段历史框架或全SoC主线，而是修正少数测量口径、来源成熟度和控制接口表述。
2. 两位Reviewer独立收敛到相同核心边界：**MNN-AECS不能证明YODA的NPU控制变量；TurboInfer的42.6%/48.3%是power-saving maxima，不是energy/token或续航；后端级能耗不能归因到CPU内部ROB/LSQ/前端等结构；Android NPU Manager不是普通第三方Java SDK。**
3. Reviewer A支持保留S14当前结论式标题，支持S20将CPU SME2、NPU Manager/HAL和测量路径分开，支持S23保留“backend-level energy ≠ CPU microarchitecture block power”警示。
4. Reviewer B指出，NPU Manager需进一步精确到Android 17 AOSP分支、SystemApi/FlaggedApi/权限、npu system service、NPU scheduling AIDL HAL与OEM驱动；它不是通用推理API，也不意味着每台Android 17手机已实现。
5. MNN-AECS正文明确50ms轮询BatteryManager，但OS数据更新间隔约250ms；短于500ms测试不精确。报告若只写“50ms采样”会让人误以为有50ms独立传感器分辨率。
6. MNN-AECS摘要的“23% average energy reduction without slowdown”应保留为作者的跨设备/数据集平均结果；论文正文同时报告V30 Pro约6% decode slowdown，其他结果大多在0–20% speedup范围。需将“无减速”限定为平均/汇总口径，不写成每台设备均无减速。
7. PowerBench/QPT不是泛泛的软件trace估算：论文报告使用Qualcomm Power Telemetry累积能量计数器，映射到SoC/CPU cluster/GPU/NPU逻辑区域，测试4款Qualcomm手机。它仍不提供CPU内部微架构单元的独立能耗归因，也不是本项目自己的测量。
8. Wattson基于Perfetto trace与设备模型生成硬件块/虚拟rail估算；官方文档列明设备与组件支持范围，并说明与实验室测量有较好相关性但不保证数值完全一致。报告称其为“估算而非直接rail测量”方向正确，但不应弱化为未经校准的任意推算。
9. 公开材料不足以验证YODA Genie后端的物理NPU core/frequency/affinity控制；TurboInfer的设备型号、PMU权限、driver/kernel改动、功率测量边界、baseline和误差范围仍未知。
10. 2027–2028前瞻可保留为条件性观察；应显式列出量化/模型缩小、算子融合/软件kernel、带宽扩张、固定功能单元、云端/混合执行等竞争路线。

## 2. 对本轮EX-01—EX-12的独立裁决整合

以下EX编号按Round31增量评审包本身的定义映射；不沿用Reviewer A自动生成的错位编号。Agent A的EX标签与本项目Round31 EX定义不一致，因此仅采纳其具体技术发现，不采纳其EX编号映射。Reviewer B明确拒绝在未拿到EX register时猜测编号；本轮已直接读取Round31评审包并完成映射。

| EX | Round31问题 | 本轮裁决 | 理由 / 动作 |
|---|---|---|---|
| EX-01 | 2026历史时序与产品化节点 | PASS WITH QUALIFICATION | 保留IP公告、SoC发布、手机发布/供货、独立测量四条时间线；五阶段为分析分期，不是发明时间或全行业同步采用。 |
| EX-02 | SoC/平台/整机/机构归属 | PASS WITH QUALIFICATION | 当前分层原则正确；逐页图示必须避免把跨机构论文联系画成同一机构或已确认合作。实际PPT图形尚未生成。 |
| EX-03 | Android 17 NPU Manager / NPU软件可达性 | REVISE | 核实SystemApi、权限、FlaggedApi、npu service、AIDL scheduling HAL；需明确模型准入/优先级协调不是通用NPU inference API，实际部署取决于OEM实现。 |
| EX-04 | 2027–2028条件性前瞻 | REVISE | 保留条件性语言；将量化/小模型、kernel优化、带宽、固定功能、cloud/hybrid列为竞争路线，PIM继续低置信度。 |
| EX-05 | 数据局部性 / 共享缓存 | PASS WITH QUALIFICATION | 当前报告已说明共享缓存不是所有任务共同答案；保留DRAM/带宽/缓存/压缩/调度的竞争解释，不将后端能耗升级成cache/NoC因果。 |
| EX-06 | CPU在端侧AI中的角色 | PASS WITH QUALIFICATION | S14标题可保留；CPU SME2属于CPU侧ISA，CPU可承担控制/编排，但不暗示其是算术瓶颈或对所有任务不可替代。MNN-AECS/YODA分开。 |
| EX-07 | 通信能耗 | NOT REOPENED | Round30没有触及旧裁决；沿用历史预裁决，除非出现改变主结论的新反证。 |
| EX-08 | 持续游戏/热稳态 | PASS WITH QUALIFICATION | 神经图形只作为功能/生态披露；不写独立FPS、瓦数或持续热收益。 |
| EX-09 | 测量与基准可比性 | REVISE | 增加MNN-AECS采样更新周期、PowerBench/QPT硬件计数器边界、Wattson模型估算、TurboInfer power-only、operator-vs-end-to-end标签。 |
| EX-10 | 代表性 / 遗漏 | PASS WITH QUALIFICATION | 五阶段与六厂商是代表性机制综合，不是全行业普查；需要说明并行路线与非旗舰样本边界。 |
| EX-11 | 无目标真机时的可执行性 | PASS WITH QUALIFICATION | 公开资料/源码/工具能力审计可做；本项目未做目标真机实验。硬件块级因果、目标设备rail、持续热稳态保持NOT EVALUABLE。 |
| EX-12 | v0.2 / PPT母稿准入 | REVISE | 24页叙事可保留，但先修订下列证据与测量文字，再允许做标注为review draft的可编辑PPTX；不能称最终冻结或专家签字版。 |

## 3. P0 / P1问题与准确修改建议

### P0-01｜禁止从MNN-AECS外推YODA的NPU控制机制 — BLOCK

- MNN-AECS 2025全文Table 3：CPU core number可配置；Android CPU affinity可配置；CPU/GPU/NPU frequency均不可由其engine配置；GPU/NPU core number与affinity不可配置。
- YODA 2026 IEEE摘要称其集成MNN CPU backend与Qualcomm Genie NPU backend，并报告能耗结果，但摘要没有解释Genie具体控制变量。
- 不能从“XPU/cores/CPU utilization”推断物理NPU core disable、NPU affinity或NPU frequency控制。

**建议替换文本：**

> MNN-AECS展示的是特定engine中的CPU线程/核心选择与Android CPU affinity控制。YODA摘要报告了Qualcomm Genie NPU backend集成及decode能耗结果，但公开可核验材料尚未说明其具体NPU侧控制变量；不得据此声称已实现物理NPU核心数、频率或affinity控制。

来源：
- https://arxiv.org/html/2506.19884 （§2.3 Table 3）
- https://doi.org/10.1109/tmc.2026.3751036 （IEEE摘要）
- https://ieeexplore.ieee.org/abstract/document/11775982 （本轮无法取得可逐页核验的完整正文）

### P1-02｜Android 17 NPU Manager术语与权限边界 — REVISE

AOSP android17-release源码与官方文档支持以下区分：
- android.npumanager.NpuManager Java类是@SystemApi，并带@FlaggedApi/@hide；相关调用需要android.permission.ACCESS_NPU_MODEL_MANAGER_API。
- npu是system_server中的系统服务。
- android.hardware.npu.IScheduling是独立AIDL scheduling HAL接口，连接framework scheduling policy与vendor driver。
- 该接口主要涉及model admission/capacity reservation与priority/lifecycle协调，不等于通用模型推理API，也不证明普通App能直接操纵NPU物理核心/频率/affinity。
- 设备是否启用、OEM是否实现HAL、实际runtime是否使用，仍须逐设备验证。

**建议替换文本：**

> Android 17 AOSP引入permission-gated、flagged的NPU模型准入与优先级协调机制。NpuManager是SystemApi；npu系统服务通过android.hardware.npu AIDL scheduling HAL与厂商驱动协作。它不是普通第三方Java inference SDK，也不代表所有Android 17手机均已部署或开放物理NPU资源控制。

来源：
- https://source.android.com/docs/core/perf/npu-manager/scheduling
- https://android.googlesource.com/platform/packages/modules/NpuManager/+/refs/heads/android17-release/framework/java/android/npumanager/NpuManager.java
- https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/android17-release/npu/aidl/android/hardware/npu/IScheduling.aidl

### P1-03｜NNAPI NDK与HAL边界 — PASS

AOSP明确：NNAPI NDK API从Android 15开始deprecated；Neural Networks HAL interface仍受支持。二者不可混写，也不说明NPU硬件消失。注意Neural Networks execution HAL与Android 17 NPU scheduling HAL是不同接口。

来源：
- https://source.android.com/docs/core/interaction/neural-networks
- https://source.android.com/docs/core/ota/modular-system/nnapi

### P1-04｜MNN-AECS能耗测量的采样语义与速度限定 — REVISE

全文§4.2明确：
- Android BatteryManager底层OS数据更新周期约250ms；
- 论文每50ms轮询current/voltage，以便观察OS更新；
- 短于500ms的测试被作者认为不精确；
- iOS Xcode Energy Gauge是relative power、没有绝对单位；依赖Developer Mode与PC/WLAN tunneld，且AECS在线搜索阶段不使用它；
- MNN-AECS的23%是跨7台设备/4数据集的平均摘要结果；论文§5.3指出V30 Pro约6% slowdown，其他设备0–20% speedup；§5.4表述其余slowdown低于7%。

**建议替换文本：**

> MNN-AECS在Android通过BatteryManager读取电流/电压，并以50ms间隔轮询；但OS底层更新周期约250ms，因此50ms不是独立传感器采样分辨率，短于500ms的测量不精确。iOS采用无绝对单位的Xcode Energy Gauge相对读数。摘要所称平均23%能耗下降不代表每台设备均无减速；正文报告V30 Pro约6% decode slowdown。

来源：
- https://arxiv.org/html/2506.19884 （§4.2、§5.3、§5.4）
- https://arxiv.org/abs/2506.19884

### P0-05｜TurboInfer百分比不得转成energy/token或续航 — BLOCK

ACM摘要使用的是“power saving up to 42.6% and 48.3%”，分别对应static/dynamic resource scenarios；官方MobiSys public review描述PMU GPU instruction monitoring、millisecond frequency scaling与TMPC。可写最大功率节省，但不能换算成J/token、energy saving或电池续航。公开材料未给出足够信息核实精确设备型号、功率仪器/rail边界、baseline设置、权限、驱动改动、误差和重复次数。

**建议替换文本：**

> TurboInfer摘要报告：在其两类移动设备与baseline条件下，static/dynamic resource scenarios的最大power saving分别为42.6%/48.3%。这是作者报告的功率指标，不等同energy/token或电池续航收益；具体设备、测量边界、baseline和误差范围以完整方法披露为准。

来源：
- https://dl.acm.org/doi/10.1145/3745756.3809208
- https://sigmobile.org/mobisys/2026/accepted_papers/

### P1-06｜PowerBench/QPT应精确描述为硬件telemetry counter，不是CPU微架构单元测量 — REVISE

NPU Ready / PowerBench论文v2描述通过Qualcomm Power Telemetry累积能量计数器（Linux powercap sysfs）读取SoC/CPU-cluster/GPU/NPU逻辑区域能量。研究覆盖4台Qualcomm手机，论文部分端到端效果表明确标为estimated。它比纯trace估算更接近硬件telemetry，但仍不分解CPU ALU、branch predictor、ROB、LSQ、register file等核内单元，也不是本项目自行测量。

**建议替换文本：**

> PowerBench报告使用Qualcomm Power Telemetry硬件计数器，对所测Qualcomm设备的SoC、CPU cluster、GPU与NPU逻辑区域进行能量记录；论文中的部分端到端结果为估算。该证据不提供CPU内部微架构块级能耗归因，也不是本项目目标手机实测。

来源：
- https://arxiv.org/html/2607.05475v2

### P1-07｜Wattson边界：trace-based model estimate，非直接仪器rail读数 — PASS WITH QUALIFICATION

Android官方文档说明Wattson基于Perfetto trace活动数据估算CPU/DSU/SCU/GPU等硬件块/虚拟rail功率与能量，并在若干设备/负载上与实验室硬件测量比较；官方文档明确数值完全一致并非目标。支持设备、Android build和组件因设备而异；不能外推到所有Android手机。报告目前“trace估算而非直接物理rail测量”的方向正确，但可补充其校验性质和支持设备清单边界。

来源：
- https://source.android.com/docs/core/power/wattson/wattson
- https://source.android.com/docs/core/power/wattson/how-to-wattson
- https://perfetto.dev/docs/data-sources/battery-counters

### P1-08｜Hexagon HMX与operator结果不可外推 — PASS WITH QUALIFICATION

EuroSys 2026移动NPU论文实现面向Qualcomm Hexagon的端到端系统，结合hardware-aware fine-grained tile group quantization、weight rearrangement/quantization group coalescing、LUT Softmax/dequantization等。HMX 32×32 tile与19× GEMM/2.2× Softmax属于平台/算子级机制和结果，不是所有NPU通用结构或端到端token加速倍数。

来源：
- https://www.microsoft.com/en-us/research/publication/scaling-llm-test-time-compute-with-mobile-npu-on-smartphones/
- https://arxiv.org/html/2509.23324
- https://2026.eurosys.org/preliminary-program.html

### P1-09｜2026产品化时间线与厂商数字 — PASS WITH QUALIFICATION

两位Reviewer未发现足以推翻2026产品化 cohort 的关键反证。保留Arm IP/生态、MediaTek SoC、Qualcomm SoC、具体手机与独立设备测量分层；不得把厂商对比数字变成跨厂商独立排名。需在最终图中明确公告、SoC发布、手机发布/供应和独立测量四种事件。

### P1-10｜2027–2028方向应继续与替代路线竞争 — REVISE

建议每个方向都加入最强替代：模型缩小/量化、kernel/算子融合、带宽/DRAM改进、固定功能路径、cloud/hybrid与算法变化。PIM保持探索性，不称量产手机已普及。

## 4. 页面准入结论

| 页 | 本轮建议 | 必须执行 |
|---|---|---|
| S13 | PASS WITH QUALIFICATION | 时间轴分开IP/SoC/手机/独立测量；五阶段是重叠分析视角，不是首创日期。 |
| S14 | REVISE | 保留当前标题；prefill/decode和CPU/GPU/NPU路径按模型、precision、context、batch、framework与资源状态标条件；SME2标CPU ISA；分开MNN-AECS全文、YODA摘要、TurboInfer摘要/会议评审证据等级，并补MNN-AECS 250ms OS更新周期与V30 Pro slowdown。 |
| S18 | PASS WITH QUALIFICATION | 本页实际主题为持续游戏与热稳态；Mali G2-Ultra NX仅作为功能/生态披露，不加独立FPS/功耗收益。MNN-AECS/YODA/TurboInfer不放在本页。 |
| S20 | REVISE | 分开CPU SME2编译/库路径、NPU Manager模型准入/调度HAL、具体runtime执行路径、PowerBench/Wattson测量路径；箭头注明API调用/策略请求/驱动执行/观测，不能暗示有API就必然硬件执行。补充SystemApi权限与OEM/HAL边界。 |
| S21 | PASS WITH QUALIFICATION | 本页实际主题为六厂商路线矩阵；保留产品/架构路线分层与UNKNOWN字段，不将厂商对比数字做成跨厂商独立排名。TurboInfer的power-saving数字不应放入本页。 |
| S22 | REVISE | 前瞻页增加量化/模型缩小、kernel、带宽、固定功能、cloud/hybrid竞争路线；所有方向标条件与置信度。TurboInfer只可标最大power saving，不能转成energy/token/续航；PIM保持探索性。 |
| S23 | REVISE | 继续保留“后端级能耗 ≠ CPU内部微架构块级功耗”；新增PUBLIC_ONLY / no target-phone validation；不把QPT/Wattson/作者测量/仿真混成一个数据集。 |

**页面内容合同与实际PPT图形尚未渲染。** 本表是内容准入，不是视觉QA。

## 5. 决策：哪些结论改变，哪些只是措辞

### 不改变的主结论
- 2007—2026手机SoC长期演进仍可解释为负载和电热约束推动计算/通信/媒体/AI/数据/系统职责重分工。
- CPU核内资源、核群拓扑、内存系统和OS/Runtime必须分层分析。
- 不存在已被公开证据证明的跨负载通用CPU/GPU/NPU赢家。
- 厂商采用不同资源与平台边界取舍；峰值能力不等于持续终端体验。

### 必须阻止的错误推论
- MNN-AECS证明YODA能直接控制NPU物理核心/频率/affinity。
- TurboInfer 42.6%/48.3%是energy/token或续航提升。
- PowerBench/QPT后端级计数证明CPU内部ROB/LSQ/前端的单因素功耗收益。
- Wattson trace estimate等于外接仪器直接测得的真实rail功率。
- HMX operator speedup等于端到端LLM token speedup。
- Android 17 NPU Manager是所有App可用的通用推理SDK或所有Android 17设备都已实现。

这些错误如果出现在领导汇报结论中，会实质改变技术判断；应BLOCK。其他产品化节点、标题和图示精度属于重要但可修订的证据/编辑边界。

## 6. 最终准入建议

Round33修订已写回以下两个候选文件（尚未合并main）：
- [v0.2详细母稿](../../05-deliverables/14-智能手机SoC与CPU微架构演进-详细技术汇报母稿-v0.2-2026-12-04.md)
- [v0.2 24页内容合同](../../05-deliverables/15-24页技术汇报PPT逐页取材与证据合同-v0.2-2026-12-04.md)

本轮只做定向内容修订，没有制作PPTX，也没有完成逐页视觉QA。

**本轮已将Round33关键修订写回v0.2母稿与24页合同；当前状态为内容修订已落地、仍待复核。允许下一步制作“Review Draft”可编辑PPTX的条件：**
1. 先完成P0-01、P0-05及P1-02/P1-04/P1-06/P1-07/P1-08/P1-10的文本修订；
2. 每个百分比旁边标明指标、单位、baseline、设备/负载范围和证据层级；
3. S20严格区分系统API、HAL接口、engine可控变量、驱动实际行为和测量观测；
4. S23显式写明PUBLIC_ONLY，未做目标真机测量；
5. 制作后必须检查24页实际PPTX的可编辑文字、原生图标/箭头、图表、页码、备注和逐页渲染；本轮不能提前宣布这些通过。

**不允许：** 将PPTX称为专家签字终稿、研究正式冻结版或目标手机实测结论。

**Round33状态：** TWO_AI_RED_TEAM_REVIEWS_COMPLETE / CLAIM_LEVEL_FINDINGS_INTEGRATED / V02_REVISIONS_REQUIRED / EDITABLE_REVIEW_DRAFT_PPTX_GATE_CONDITIONAL / HUMAN_EXPERT_REVIEW_OPTIONAL_NOT_BLOCKING_INTERNAL_RESEARCH / FINAL_SIGNOFF_NOT_GRANTED。
