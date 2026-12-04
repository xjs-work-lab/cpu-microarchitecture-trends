# 第31轮审计｜v0.2报告与24页PPT内容合同整合｜2026-12-04

**状态：V0.2_CANDIDATE_INTEGRATED / CONTENT_QA_PARTIAL_PASS / FULL_PAPER_REVIEW_PENDING**
**工作模式：PUBLIC_ONLY**
**基线：Round 29 v0.1详细母稿 + v0.1 24页内容合同；Round 30增量来源卡与审计**

## 1. 本轮目标与范围锁定

本轮不重新开展大范围历史调研，也不改动研究对象。目标是将Round 30已经确认的产业/学术证据从“修订补丁”整合成可审阅的v0.2候选稿，同时修正YODA与其相关CPU-only先前论文之间的证据边界。

原始研究目标仍为：解释2007—2026智能手机完整SoC/终端平台演进的阶段、模块分工、驱动机制、收益与代价、瓶颈转移和厂商差异，并对2027—2028给出条件性参考；不转成新技术立项清单。

## 2. 两项未完成论文的证据核验更新

### 2.1 YODA（IEEE TMC Early Access，2026-11-05）

- 已核对IEEE Xplore与IEEE Computer Society的正式出版元数据、作者名单、DOI及完整摘要。
- 论文页码标注1—18页，但本轮未取得可逐页审查的2026 YODA正文；不能写成“全文已核验”。
- 摘要报告：YODA集成Alibaba MNN与Qualcomm Genie，分别对应CPU与NPU backend；7台设备、5种LLM、4组数据集；MNN路径相对MNN能耗降低23%且无速度下降；相对其他主流引擎节能26%—92%、速度提升12%—363%；Genie decode能耗降低15%且无速度损失；两路径CPU利用率降低超过38%。
- **关键限制**：摘要的“fewer cores / XPU (CPU/NPU)”不能证明YODA直接控制NPU物理core数、频率或affinity。Qualcomm Genie后端实际控制变量仍UNKNOWN。

### 2.2 MNN-AECS（arXiv:2506.19884，2025-06-24）

- 已逐页检查15页公开全文中方法、设备/模型、控制接口、能耗计量、实验条件和ablation章节。
- 与YODA研究团队高度重叠，研究主题/方法路线相关，但标题、作者名单、论文版本与后端范围不同；没有正式版本说明前，标记为related earlier work / likely research lineage，不视为YODA全文。
- 其Table 3明确：engine可配置CPU core number；Android可配置CPU affinity；CPU/GPU/NPU频率均不能由engine直接设置；GPU/NPU core number和affinity亦不可配置。因此该全文只证明CPU侧core/thread selection，不证明NPU core selection。
- 评估覆盖5台Android + 2台iOS、5种LLM、4类数据集。Android使用BatteryManager OS接口约50ms采样电流/电压；iOS评估用Xcode Energy Gauge相对能量指标，但AECS调优阶段因Developer Mode要求不直接使用该测量。测试unplugged，测试前温度低于40°C、电量高于50%。
- 论文摘要报告相对MNN平均能耗下降23%且无速度下降；相对其他engine平均节能39%—78%、速度提升12%—363%。这些是2025 MNN-AECS自己的结果，不能与2026 YODA的26%—92%结果合并。

### 2.3 TurboInfer（MobiSys 2026）

- 已核对ACM正式论文页/摘要/参考文献、ACM Artifact徽标信息，以及MobiSys官方会议public review。
- 未取得可逐页审查的完整论文正文；ACM页面显示Artifacts Available / Artifacts Evaluated & Functional，但本轮尚未定位可核验的公开artifact仓库URL。
- 摘要/评审报告：GPU stalls由host-controlled kernel准备与共享DRAM竞争等造成，累计超过token generation latency的74%；通过PMU instruction-count监控、毫秒级GPU频率控制与Tube-based Model Predictive Control，在两类手机上报告静态资源场景最高42.6%、动态资源场景最高48.3%的power saving，token latency未见损害。
- **关键限制**：数字当前应写power saving，不改写为energy-per-token或续航收益；设备型号、PMU事件与权限、driver/kernel修改、功率测量工具与rail边界、baseline governor、温控条件仍UNKNOWN。

## 3. 已完成的v0.2整合

### 3.1 详细技术汇报母稿

新建：
- `05-deliverables/14-智能手机SoC与CPU微架构演进-详细技术汇报母稿-v0.2-2026-12-04.md`

实际整合内容：
- §6.1：加入Mali G2-Ultra NX神经图形功能与厂商披露边界。
- §6.2：加入CPU SME2软件路径、移动LLM prefill/decode差异、HMX tile利用率、engine/OS能效控制。
- §7.3：新增移动LLM阶段、执行域、控制点与证据边界对照。
- §8.4：加入CPU矩阵扩展、NPU Manager/HAL、MNN-AECS/YODA边界、TurboInfer和能耗测量分层。
- §9—10：补入Qualcomm Gen 6/Extreme Gen 6、MediaTek/vivo X500与Arm CSS for Mobile 2产品化节点。
- §12：新增多域AI、阶段感知调度、OS级资源仲裁、GPU神经图形和联合能耗/热控制观察方向。
- §13—16：更新Q2/Q3/Q4/Q5研究侧回答、来源边界、禁止误用数字、PPT映射和未完成事项。

### 3.2 24页PPT内容合同

新建：
- `05-deliverables/15-24页技术汇报PPT逐页取材与证据合同-v0.2-2026-12-04.md`

只定向更新S13、S14、S18、S20、S21、S22、S23；其余17页保留原合同内容。已把MNN-AECS CPU-only接口边界和YODA摘要级证据状态写入S14备注；将TurboInfer的power saving与energy saving区分。

## 4. 结构与一致性QA

- v0.2母稿：43,744字符；保留原有16章/附录结构，增加移动LLM阶段案例与软件/OS协同内容。
- v0.2合同：14,566字符；检测到S01—S24恰好24页，每页标题各出现一次，无缺页/重复页。
- S13/S14/S18/S20/S21/S22/S23七页已按Round 30增量更新。
- 新合同对母稿的链接已更新到v0.2文件名。
- v0.1母稿和v0.1合同保持原样，作为可追溯基线。
- 本轮没有制作PPTX，也没有以PNG整页图替代可编辑PPT。

### 4.1 七页定向更新的source→claim→slide反向核验

| 页码 | 主要新增主张 | 对应来源 | 核验判断与保留边界 |
|---|---|---|---|
| S13 | Arm C2/SME2/Mali G2-Ultra NX；MediaTek 9600 Pro/OPPO Find X10 Pro Max/vivo X500；Qualcomm Gen 6/Extreme Gen 6及终端 | ARM30-01、MT30-01、MT30-02、OPPO30-01、QCOM30-01 | **CONDITIONAL PASS**。官方产品/生态披露可支持节点与功能状态；厂商性能数字不等于独立实测，IP/SoC/手机上市/独立测量必须分栏 |
| S14 | Prefill/decode阶段差异；HMX 32×32 tile利用率；CPU/NPU排序随设备与框架变化 | LLM30-02、LLM30-03、LLM30-07、LLM30-08、LLM30-01 | **CONDITIONAL PASS**。HMX仅是Qualcomm Hexagon研究；MNN-AECS只证明CPU侧core/thread选择；YODA NPU后端控制机制未知，不得画成已控制NPU物理核心 |
| S18 | Mali G2-Ultra NX神经超分、神经帧率重建与降噪 | ARM30-01 | **PASS WITH VENDOR-CLAIM LABEL**。功能/生态可见；不宣称普遍FPS、画质或功耗收益 |
| S20 | CPU SME2编译/库路径；Android NPU Manager/HAL；PowerBench/QPT与Perfetto/Wattson测量 | ARM30-01、AND30-01、AND30-02、LLM30-02、LLM30-08、LLM30-04 | **CONDITIONAL PASS**。NpuManager是SystemApi且需OEM HAL；Wattson是trace估算；PowerBench是Qualcomm样本的后端级能耗测量；TurboInfer权限/设备范围待全文 |
| S21 | 六厂商路线矩阵补入Qualcomm Gen 6、Arm C2/SME2/Mali、MediaTek/OPPO/vivo产品化 | ARM30-01、MT30-01、MT30-02、OPPO30-01、QCOM30-01 | **CONDITIONAL PASS**。仅支持产品/路线差异，不支持跨厂商性能排名；未公开ROB/LSQ/PRF继续UNKNOWN |
| S22 | 多域AI、阶段感知调度、NPU test-time compute、GPU神经图形、能耗/热控制与PIM观察方向 | ARM30-01、AND30-01/02、LLM30-02—08 | **CONDITIONAL PASS**。这是条件性方向而非确定产品预测；EnerInfer为预印本，COSM以仿真为主，TurboInfer/YODA全文未审 |
| S23 | Q3后端级能耗证据升级；微架构单因素消融仍BLOCK；114/88/26台账状态 | Round 30 audit、LLM30-02、LLM30-08、AND30-02 | **PASS WITH LIMITATION**。后端级能耗不等于CPU内部结构级功耗；Round30/31新增来源未改写中央114条唯一ID |

**标题与结构QA**：母稿§15与合同S13/S14/S18/S20/S21/S22/S23的结论式标题已对齐；合同S01—S24各出现一次，无缺页/重复页。以上为内容边界反向核验，不是全文逐句专家审稿，也不等于全部外链和114条台账的逐页核验。

## 5. 仍未完成 / 不得宣称

1. 2026 YODA与TurboInfer全文尚未逐页核验。
2. YODA-Genie实际控制NPU资源的接口/变量尚未知。
3. TurboInfer设备型号、PMU权限、功率测量边界、baseline与artifact仓库尚未知。
4. 中央台账仍为114条唯一ID记录；Round31将S04映射至C01、E04映射至C04/C05；另将7条同URL/已被更准确来源覆盖的记录标记为重复，不计作独立证据。当前88条映射Claim、26条对应判断仍空白，其中7条已标记重复、19条为当前报告未引用的历史/背景索引。
5. GitHub Issue #1仍OPEN，尚未取得独立技术专家裁决。
6. 完整24页可编辑PPTX尚未制作；本轮仅形成可审核内容合同v0.2。

## 5.1 中央114条证据台账：Round 31有限映射

| 处理 | 记录 | 结果 |
|---|---|---|
| 新增Claim映射 | S04 Apple iPhone 8/A11 → C01 | 作为2017年产品化/历史节点；CPU/GPU性能数字仍标厂商比较 |
| 新增Claim映射 | E04 Snapdragon 820/Symphony → C04; C05 | 支撑ISP/媒体任务与CPU/GPU/DSP/ISP系统级资源管理；不证明独立能效 |
| 同URL重复 | S02→P03；S13/R11→M03；R10→V11；T02/E06→P08；T07→E11 | 在“独立性说明”字段标记重复/被更精确来源覆盖，不重复计为独立证据 |
| 保留未映射 | 其余19条 | 当前v0.2未直接引用；保留为历史/背景索引，不为凑数强行映射 |

**更新后统计：** 114条唯一ID；88条对应Claim；26条对应判断仍空白。26条空白不是26个实质研究缺口：其中7条已标记为同URL重复/被覆盖记录，19条是当前报告未引用的旧轮次背景来源。CSV唯一ID、行数和来源内容均保留，没有删除或合并记录。

## 6. 本轮结论

- **KEEP**：历史五阶段、CPU核内机制、SoC跨域分工、厂商多路线与证据分层框架。
- **REVISE**：移动AI从“CPU控制/NPU计算”的简化图，扩展为CPU SME2、GPU神经图形、NPU、Runtime/OS、阶段感知调度和数据/热控制。
- **BLOCK**：任何从YODA摘要推断NPU物理core control、从MNN-AECS CPU论文推断NPU接口、从TurboInfer power saving推断energy/J/token的写法。
- **DELIVERABLE**：v0.2母稿与24页合同候选稿已整合，等待用户/技术审阅；不覆盖v1.3专家评审基线，不代表专家通过。

## 7. 下一步

1. 继续争取YODA与TurboInfer全文/可复现artifact；拿不到时保持摘要级边界，不无限等待。
2. 对v0.2母稿与24页合同做一次source→claim→slide反向核验，优先检查S13/S14/S18/S20/S21/S22/S23。
3. 已对28条历史未映射记录完成一次URL级核对：2条补入Claim映射，7条标记重复，19条保留背景索引；后续只在报告实际引用且改变Claim判断时继续补映射。
4. [Round31 EX-01—EX-12增量专家评审包](round-31-EX-01-EX-12-v0.2增量专家评审包-2026-12-04.md)已准备；下一步由用户确认后再将其提交到Issue #1并邀请独立专家，不代替专家签字。
5. 用户确认内容冻结后，才进入可编辑PPTX制作与逐页视觉验收。

**状态：** ROUND31_V02_CONTENT_INTEGRATED / STRUCTURE_QA_PASS / YODA_FULLTEXT_PENDING / TURBOINFER_FULLTEXT_PENDING / LEDGER_MAPPING_INCOMPLETE / EXPERT_REVIEW_PENDING / PPTX_NOT_STARTED。
