# 智能手机 SoC 整体架构演进｜技术洞察知识库

> **当前状态（2026-12-04）：Round 29仍是main分支最新基线；Round 30研究刷新、Round 31 v0.2整合与Round 32冻结前终审修订已形成待审PR分支。** v0.2详细母稿与24页内容合同已整合并通过结构检查，但仍是候选稿；YODA/TurboInfer全文待核验，114条台账已有88条Claim映射、26条对应判断空白（7条重复、19条背景索引），Issue #1已发布Round32公开专家评审邀请，尚待外部响应和正式裁决，Round33已完成两条独立AI红队复核，并将关键修订写回v0.2母稿与24页合同；当前待全文QA，之后可制作Review Draft可编辑PPTX，但不能标记最终冻结。完整PPTX尚未制作。

仓名 `cpu-microarchitecture-trends` 沿用早期命名；项目研究对象是**智能手机完整 SoC/平台的 2007—2026 年演进及 2027—2028 年有条件前瞻**，并非只研究CPU。覆盖 CPU/GPU/DSP/NPU、ISP/编解码/显示、Modem-RF/天线、缓存/DRAM/互连、软件运行时、常驻感知/安全、电源域/封装/散热。严格区分**裸片、同封装/配套芯片、平台、手机整机和网络环境**。

## 一、最重要的入口
- **[第31轮：v0.2报告与24页PPT内容合同整合](02-evidence/audits/round-31-v0.2内容整合与证据边界审计-2026-12-04.md)** — 将Round 30新证据真正整合进[详细技术汇报母稿v0.2](05-deliverables/14-智能手机SoC与CPU微架构演进-详细技术汇报母稿-v0.2-2026-12-04.md)和[24页PPT内容合同v0.2](05-deliverables/15-24页技术汇报PPT逐页取材与证据合同-v0.2-2026-12-04.md)；[Round 31状态快照](00-project/project-goal-and-status-round-31-2026-12-04.md) · [事务31](00-project/research-transactions/round-31-2026-12-04.md) · [EX-01—EX-12增量专家评审包](02-evidence/audits/round-31-EX-01-EX-12-v0.2增量专家评审包-2026-12-04.md)。S01—S24结构QA通过，S13/S14/S18/S20/S21/S22/S23定向更新。**v0.2仍为候选稿，Round32已修正标题/链接/台账状态并合并重复前瞻方向；[Draft PR #2](https://github.com/xjs-work-lab/cpu-microarchitecture-trends/pull/2)待审，main未合并，PPTX未制作。**

- **[第30轮：研究终审与2026年Q4证据刷新](02-evidence/audits/round-30-2026Q4-研究终审与新证据增量审计-2026-12-04.md)** — 五个原始研究问题的研究侧裁定、Arm/MediaTek/Qualcomm新产品节点、移动端LLM阶段感知执行与Android系统级资源管理；[Round 30来源卡](02-evidence/sources/round-30-2026Q4-移动SoC异构AI与旗舰产品化来源卡-2026-12-04.md) · [状态快照](00-project/project-goal-and-status-round-30-2026-12-04.md) · [事务30](00-project/research-transactions/round-30-2026-12-04.md) · [母稿增量修订补丁](05-deliverables/12-2026Q4-母稿增量修订补丁-v0.1-2026-12-04.md) · [24页PPT合同修订补丁](05-deliverables/13-24页PPT内容合同-Round30定向修订补丁-v0.1-2026-12-04.md)。**当前在待审分支，尚未合并main；不代表专家签字或正式PPTX完成。**


- **[第29轮：完整技术汇报内容母稿v0.1](05-deliverables/10-智能手机SoC与CPU微架构演进-详细技术汇报母稿-v0.1-2026-10-26.md)** — §0—16及附录，一份独立可读的历史机制/厂商/负载/未来全景；[24页结论式逐页PPT取材与备注合同](05-deliverables/11-汇报PPT逐页内容取材与证据合同-v0.1-2026-10-26.md) · [内容与证据QA](02-evidence/audits/round-29-详细汇报母稿与PPT取材合同内容QA-2026-10-26.md) · [事务29](00-project/research-transactions/round-29-2026-10-26.md)。**该稿已可作为PPT内容来源，但不是专家签字终稿，也不代表PPTX已生成**。

- **[第28轮：历史六条结论v0.2](03-analysis/移动SoC-CPU历史结论收敛草案-v0.2-2026-10-26.md)** — 加强A13/Exynos访存与2026芯片真实手机节点，区分模型/真机和宣传/受控因果；[精确来源卡](02-evidence/sources/round-28-关键因果-产品化与测量口径来源卡-2026-10-26.md) · [10项P0审计](02-evidence/audits/round-28-P0因果与产品化关键证据审计-2026-10-26.md) · [项目目标与状态快照](00-project/project-goal-and-status-round-28-2026-10-26.md) · [事务28](00-project/research-transactions/round-28-2026-10-26.md)。

- **[第27轮：五问题×时间×模块×厂商覆盖审计](03-analysis/全SoC-移动CPU历史演进五问题覆盖矩阵-v0.1-2026-10-26.md)** — 判断哪些历史主线已可有条件收敛，哪些定量因果仍必须阻断；[六条可读历史结论草案](03-analysis/移动SoC-CPU历史结论收敛草案-v0.1-2026-10-26.md) · [证据台账卫生和12条反例审计](02-evidence/audits/round-27-五问题覆盖-证据卫生-因果反例审计-2026-10-26.md) · [第27轮事务记录](00-project/research-transactions/round-27-2026-10-26.md)。

- **[第26轮：Apple A8—A13代际机制与因果链](03-analysis/Apple-A8-A13-代际机制与因果链-v0.1-2026-10-26.md)** — 从Typhoon/Twister到Hurricane/Zephyr、Monsoon/Mistral、Vortex/Tempest、Lightning/Thunder，区分核内改善、P/E控制、系统缓存与DVFS；[18组官方/逆向来源卡](02-evidence/sources/round-26-apple-a8-a13-primary-and-reverse-sources-2026-10-26.md) · [16项Claim审计](02-evidence/audits/round-26-apple-a8-a13-lineage-claim-audit-2026-10-26.md) · [事务26](00-project/research-transactions/round-26-2026-10-26.md)。

- **[第25轮：Apple Cyclone/Firestorm vs Samsung Exynos M1–M5核内因果对照](03-analysis/Apple-Cyclone-Firestorm-vs-Samsung-M1-M5-微架构因果比较-v0.1-2026-10-26.md)** — 正面比较前端宽度、ROB/退休队列的术语、预测、UOC、寄存器与跨层内存延迟；[Samsung第一手工程论文卡](02-evidence/sources/round-25-samsung-m1-m5-engineering-paper-2026-10-26.md) · [Apple黑盒测量卡](02-evidence/sources/round-25-apple-cyclone-firestorm-reverse-evidence-2026-10-26.md) · [逐项审计](02-evidence/audits/round-25-apple-samsung-mechanism-causal-audit-2026-10-26.md) · [事务记录](00-project/research-transactions/round-25-2026-10-26.md)。

- **[第24轮：CPU核组合分化与能效因果对照 v0.1](03-analysis/移动CPU核心组合分化与能效驱动因果对照-v0.1-2026-10-26.md)** — 对照Apple P/E、MediaTek 9300→9600 Pro全大核、Qualcomm Oryon，并拆分核内微架构/核型/频率档位/调度；[原始来源卡](02-evidence/sources/round-24-多层核心组合路线原始来源卡-2026-10-26.md) · [因果审计](02-evidence/audits/round-24-core-topology-causal-audit-2026-10-26.md) · [事务记录](00-project/research-transactions/round-24-2026-10-26.md)。

- **[移动 CPU 微架构历史变化时间线 v0.1](03-analysis/移动CPU微架构历史变化时间线-v0.1-2026-10-23.md)** — 按时间梳理主要转折、动因、收益、代价和未来参考。
- **[第十九轮初始来源审计](02-evidence/audits/round-19-cpu-history-timeline-source-audit-2026-10-23.md)** — 将官方/技术来源映射到历史主张，并明确厂商声明、第三方逆向和未知边界。
- **[第十九轮移动 CPU 核内微架构来源卡](02-evidence/sources/round-19-移动CPU核内微架构原始来源.md)** — A9、Krait、A72、A76、A77/A78、Apple Cyclone 的具体核内变化证据。
- **[第十九轮事务记录](00-project/research-transactions/round-19-2026-10-23.md)** — 本轮完成项、限制与下一步。
- **[第二十轮跨厂商微架构路线与产品化时间 v0.2](03-analysis/移动CPU跨厂商微架构路线与产品化时间-v0.2-2026-10-23.md)** — 比较 Apple、Qualcomm、Samsung、HiSilicon 与 MediaTek 的核设计路线，区分 IP、SoC、终端上市时间。
- **[第二十轮路线/时间审计](02-evidence/audits/round-20-cross-vendor-cpu-route-and-productization-audit-2026-10-23.md)** · [来源卡](02-evidence/sources/round-20-移动CPU跨厂商路线与产品化来源卡.md) · [事务记录](00-project/research-transactions/round-20-2026-10-23.md)。
- **[第二十一轮核内机制证据矩阵 v0.1](03-analysis/移动CPU核内机制证据矩阵-v0.1-2026-10-23.md)** — 逐核比较前端/分支、乱序执行、执行资源、Load/Store、缓存与预取；[机制审计](02-evidence/audits/round-21-mobile-cpu-core-mechanism-evidence-audit-2026-10-23.md)记录指标口径冲突与测量边界；[来源卡](02-evidence/sources/round-21-核内微架构机制原始来源卡.md) · [事务记录](00-project/research-transactions/round-21-2026-10-23.md)。
- **[第二十二轮微架构—LLVM 代码生成桥接矩阵 v0.1](03-analysis/移动CPU微架构与LLVM代码生成桥接矩阵-v0.1-2026-10-23.md)** — 说明目标模型、调度、寄存器分配、向量化、PGO、预取和 SME/ZA 的软件利用路径；[桥接审计](02-evidence/audits/round-22-llvm-hardware-codegen-bridge-audit-2026-10-23.md)与[来源卡](02-evidence/sources/round-22-LLVM代码生成与调度模型原始来源卡.md) · [事务记录](00-project/research-transactions/round-22-2026-10-23.md)。

- **[Cortex-A72 → A76 → A77 → A78 性能/能效声明口径审计](03-analysis/Cortex-A72-A76-A77-A78-%E8%B7%A8%E4%BB%A3%E5%9B%A0%E6%9E%9C%E5%AF%B9%E7%85%A7-v0.1-2026-10-23.md)** — 复核 Arm 官方性能/能效声明的基准、对照条件与制程混杂，避免将不同指标拼成无条件的代际增长曲线。
- **[Cortex-A72 → A76 → A77 → A78 跨代因果对照 v0.1](03-analysis/Cortex-A72-A76-A77-A78-跨代因果对照-v0.1-2026-10-23.md)** — 以 Arm 原始资料对照四代设计动作、明确动机、机制、收益口径、代价与尚未证实的瓶颈转移。
- **[移动 CPU 微架构历史因果链完整性审计 v0.1](03-analysis/移动CPU微架构历史因果链完整性审计-v0.1-2026-10-23.md)** — 检查“前代约束→设计动作→作用机制→收益/代价→后续瓶颈”是否有证据支撑，给出 A72/A76/A77/A78 主线及 Apple/Samsung/Qualcomm/Taishan 的证据等级与缺口；确认尚不能宣称全部代际因果链已闭环。
- **[LLVM—核内机制交叉索引与历史因果补充](03-analysis/移动CPU核内机制证据矩阵-v0.1-2026-10-23.md)**、[历史时间线补充](03-analysis/移动CPU微架构历史变化时间线-v0.1-2026-10-23.md) — 将硬件机制与 LLVM 23.1.4 的软件利用路径关联，并明确模型、profile 与真实手机效果的证据边界。
- **[LLVM 23.1.4 代码生成优化入口审计 v0.1](03-analysis/LLVM-23.1.4-代码生成优化入口审计-v0.1-2026-10-23.md)** — 固定版本核查寄存器压力调度、寄存器分配、向量化成本模型、profile 引导的基本块布局与 SME 状态属性；明确软件机制存在不等于手机端效果已验证。
- **[LLVM 23.1.4 AArch64 目标调度模型核验 v0.1](03-analysis/LLVM-23.1.4-AArch64-目标调度模型核验-v0.1-2026-10-23.md)** — 固定 tag 下核验 A72/A76/A77/A78/A710/A715/A720/X1/X2/X3/X4/X925 的 ProcessorModel 与共享 scheduler model，记录模型参数、源码 SHA 和不应外推的边界。
- **[第二十三轮 LLVM 版本冻结与目标模型核验记录（进行中）](00-project/research-transactions/round-23-2026-10-23.md)** — 已选择 LLVM 23.1.4 固定 tag，明确逐核字段与尚待源码验证的边界；不把 main 的模型映射冒充固定版本事实。
- **[研究目的澄清与下一步框架（2026-10-23）](00-project/research-transactions/round-18-2026-10-23.md)** — 将 CPU 深化支线重新锚定在历史变化、动因、后果和未来趋势参考。
- **[第十七轮 CPU 微架构/LLVM 初始来源筛选](02-evidence/audits/round-17-CPU-uArch-LLVM-initial-seed-discovery-2026-10-22.md)** — 官方 SME/ABI/LLVM 种子、分支预测研究与设备迁移边界。
- **[CPU 微架构历史演进与因果分析框架](00-project/cpu-uarch-llvm-extension-scope-lock-2026-10-22.md)** — 明确通用移动 CPU 核、寄存器/状态、存储层次与 LLVM 代码生成的剩余问题。
- **[第十五轮跨仓范围核对与 CPU/LLVM 成果复用](02-evidence/audits/round-15-跨仓范围核对与CPU-LLVM成果复用-2026-10-22.md)** — 明确本仓全 SoC 报告与已结题 Agentic CPU-uArch 专项的分工，避免重复研究。
- **[第十四轮结论审计与技术决策闭环](02-evidence/audits/round-14-结论审计与技术决策闭环-2026-10-22.md)** — 核心结论强度、竞争解释、可验证性与范围缺口。
- **[当前主报告 v1.3：智能手机 SoC 整体架构演进](05-deliverables/08-智能手机SoC整体架构演进-技术洞察证据收敛版-v1.3.md)** — 历史/CPU/四任务与系统架构综合；待专家评审。
- **[Agentic CPU-uArch 现行技术组合](https://github.com/xjs-work-lab/agentic-CPU-uArch/blob/main/09-roadmap/current.md)** — Agentic 手机 CPU/LLVM/Runtime 的独立结题决策。
- **[CPU/LLVM、微内核与异构 NPU 机制审计](https://github.com/xjs-work-lab/agentic-CPU-uArch/blob/main/analysis/engineering/round15f-cpu-llvm-compiler-pressure-2026-10-08.md)** — 已有 AArch64/SME/LLVM/微内核与 CPU–NPU 分工证据。
- **[PPT逐页内容设计 v0.1（18页候选）](05-deliverables/09-智能手机SoC架构演进-PPT逐页内容设计-v0.1.md)** — 逐页结论、叙事、证据ID、外推边界和备注要求。
- [三页试制与渲染 QA 记录](02-evidence/audits/round-13-ppt-pilot-qa-2026-10-22.md) — 用户视觉验收待完成。
- [第十三轮预裁决矩阵与 PPT 准入清单](02-evidence/audits/round-13-预裁决矩阵与PPT准入清单-2026-10-22.md)。
- [第十二轮反向审查与技术评审准备](02-evidence/audits/round-12-v1.3-反向审查与技术评审准备-2026-10-22.md)；[正式评审 Issue #1](https://github.com/xjs-work-lab/cpu-microarchitecture-trends/issues/1)。
- [第十一轮决策性证据收敛与发布闸门](02-evidence/audits/round-11-关键证据收敛与发布闸门-2026-10-21.md)；[第十轮深入审计](02-evidence/audits/round-10-深入内容与正确性审计-2026-10-21.md)。
- **[续研入口](00-project/00-续研入口.md)** — 唯一主问题、状态、限制和下一步；[五个最终研究问题](00-project/01-任务简报.md)。
- [全 SoC 主报告中央证据台账 CSV（114条唯一记录）](02-evidence/02-证据台账.csv) — 当前88条映射核心 Claim、26条对应判断空白（7条重复/被覆盖、19条背景索引）；CPU 历史/LLVM 深化分支的独立来源卡按轮次归档，暂不计入此数，待映射回主报告 Claim 时再去重合并。
- [早期/普及型/华为路线 A01–A07 来源卡](02-evidence/sources/round-10-audit-早期与普及型结构原始来源.md)；[第1–9轮研究索引](01-research/README.md)；[跨负载判断与待证伪问题](03-analysis/跨负载判断与待证伪问题.md)。
- [v1.2审计补充版（历史）](05-deliverables/07-智能手机SoC整体架构演进-技术洞察审计补充修订版-v1.2.md)；[v1.1审计修订版（历史）](05-deliverables/06-智能手机SoC整体架构演进-技术洞察审计修订版-v1.1.md)；[v1.0原始综合稿（历史）](05-deliverables/05-智能手机SoC整体架构演进-技术洞察终稿-v1.md)。

## 二、目前可以与不可以下的结论

**可以有边界地讨论：** 早期通信/媒体集成、异构CPU与常驻低功耗、专用AI与5G、跨引擎媒体/AI协同、数据/软件与终端电热治理；CPU/GPU/NPU、ISP/媒体、Modem-RF、内存、安全与软件的功能分工；四类负载（4K视频、端侧AI、蜂窝通信、持续游戏）的QoS差异。

**不能宣称已证明：** 某个缓存/NPU/CPU核/互连普遍是首要瓶颈；某个微架构单独带来X% IPC/FPS/续航；主报告台账中的114条来源都已全文核验；不同手机或不同测试口径可以排出无条件赢家。TOPS、RF dB、发射占空比、3DMark稳定性%和CPU/GPU rail功率不可混用。

## 三、项目目录

| 目录 | 职责 |
|---|---|
| [00-project](00-project/README.md) | 目标、状态、续研入口与事务记录 |
| [01-research](01-research/README.md) | 前九轮原始研究与历史版本 |
| [02-evidence](02-evidence/README.md) | 原始来源、台账、Claim映射、审计 |
| [03-analysis](03-analysis/README.md) | 跨源推论、竞争解释与可证伪假设 |
| [04-figures](04-figures/README.md) | 可编辑图源与示意图 |
| [05-deliverables](05-deliverables/README.md) | v1.0/v1.1/v1.2历史稿、v1.3当前稿与未来PPTX |
| [06-tools](06-tools/README.md) | 校验脚本和后续工具 |

- **[Round 32：v0.2冻结前终审](02-evidence/audits/round-32-v0.2冻结前终审-2026-12-04.md)** — 修正24页标题一致性、母稿链接、S23台账口径、S14过强措辞和2027—2028重复方向；核验2026 Arm/MediaTek/OPPO产品化来源。Round32状态快照与事务记录见[状态32](00-project/project-goal-and-status-round-32-2026-12-04.md)和[事务32](00-project/research-transactions/round-32-2026-12-04.md)。

## 四、下一步

1. **独立专家评审已公开启动：** [Issue #1 Round32增量评审邀请](https://github.com/xjs-work-lab/cpu-microarchitecture-trends/issues/1#issuecomment-7413650885)已发布，包含v0.2母稿、24页合同和EX-01—EX-12评审包；目前等待外部专家响应，尚无正式裁决。
2. **补齐未取得全文的来源：** 继续争取2026 YODA与TurboInfer全文/公开artifact；若无法取得，保留摘要级证据边界，不延误内容收敛。
3. **审核v0.2候选稿：** 对[详细母稿v0.2](05-deliverables/14-智能手机SoC与CPU微架构演进-详细技术汇报母稿-v0.2-2026-12-04.md)和[24页合同v0.2](05-deliverables/15-24页技术汇报PPT逐页取材与证据合同-v0.2-2026-12-04.md)做source→claim→slide反向核验，重点S13/S14/S18/S20/S21/S22/S23。
4. **维持台账卫生：** Round31已将S04/E04映射到现有Claim，并标记7条同URL重复；剩余19条背景索引不机械映射，只有进入报告的新来源才补Claim。
5. **保持正式技术审核独立：** 公开邀请已发出，仍待真实外部专家裁决；Q3微架构单因素收益仍BLOCK。
6. **研究内容冻结后再制作可编辑PPTX：** 文字、图标、箭头和图表使用原生可编辑元素，并逐页渲染验收。


## Round 33｜独立AI红队复核（2026-12-04）
- [Round33独立AI红队复核报告](02-evidence/audits/round-33-independent-ai-red-team-review-2026-12-04.md)：两条独立研究Agent分别审查SoC/CPU/异构AI与Android/Runtime/功耗测量；主审再直接对照v0.2母稿、24页合同和EX定义。
- [Round33事务记录](00-project/research-transactions/round-33-2026-12-04.md) · [Round33状态快照](00-project/project-goal-and-status-round-33-2026-12-04.md)。
- 结论：研究主线保留，但v0.2需按P0/P1修订；特别是YODA NPU控制未知、TurboInfer power saving不可换算energy/token、NPU Manager权限/系统接口边界、MNN-AECS测量周期与速度限定、PowerBench/QPT及Wattson测量层级。
- 两条AI Agent不是人类专家签字；实际PPTX尚未制作，版式/渲染QA尚未开始。下一步先修订母稿与24页合同，再制作Review Draft可编辑PPTX。
