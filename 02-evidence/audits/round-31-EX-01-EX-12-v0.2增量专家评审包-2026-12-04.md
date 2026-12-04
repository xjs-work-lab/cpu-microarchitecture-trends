# Round 31｜v0.2增量专家评审包（EX-01—EX-12）｜2026-12-04

**状态：SUBMITTED_TO_ISSUE_1 / PUBLIC_REVIEW_INVITATION_POSTED / AWAITING_EXTERNAL_REVIEW / NO_EXPERT_VERDICT**
**适用对象：v0.2详细技术汇报母稿与24页PPT内容合同**
**前置基线：第十三轮EX-01—EX-12研究侧预裁决矩阵**
**当前GitHub状态：Draft PR #2；Issue #1仍OPEN；[Round32增量评审邀请已公开发布](https://github.com/xjs-work-lab/cpu-microarchitecture-trends/issues/1#issuecomment-7413650885)。目前尚无外部专家响应或正式裁决。**

## 1. 评审目的

本包不是要求专家重新审阅2007—2026全部历史资料，而是请专家针对Round 30/31新增或改变的结论做**增量技术裁决**。历史五阶段、厂商路线、CPU微架构因果边界沿用原研究侧预裁决；本轮重点检查移动端异构AI、2026产品化、OS/Runtime资源管理和能耗测量边界。

- [v0.2详细技术汇报母稿](../../05-deliverables/14-智能手机SoC与CPU微架构演进-详细技术汇报母稿-v0.2-2026-12-04.md)
- [v0.2 24页PPT内容合同](../../05-deliverables/15-24页技术汇报PPT逐页取材与证据合同-v0.2-2026-12-04.md)
- [Round 30研究终审与新证据审计](round-30-2026Q4-研究终审与新证据增量审计-2026-12-04.md)
- [Round 30来源卡（含MNN-AECS全文卡LLM30-08）](../sources/round-30-2026Q4-移动SoC异构AI与旗舰产品化来源卡-2026-12-04.md)
- [Round 31整合与source→claim→slide审计](round-31-v0.2内容整合与证据边界审计-2026-12-04.md)
- [第十三轮原始EX预裁决矩阵](round-13-预裁决矩阵与PPT准入清单-2026-10-22.md)

## 2. 本轮关键证据等级说明

| 来源 | 当前核验深度 | 可供专家审查的核心内容 | 不应预设的结论 |
|---|---|---|---|
| YODA（IEEE TMC Early Access, 2026） | 出版元数据与完整摘要已核；2026正文未逐页核验 | MNN/Qualcomm Genie后端、7设备/5模型/4数据集及摘要中的能耗/CPU利用率数字 | 不预设Genie后端直接控制NPU物理core数、频率或affinity |
| MNN-AECS（arXiv:2506.19884, 2025） | 15页全文已逐页检查 | CPU decode core/thread selection、Android affinity、测量方法、设备/模型范围、Table 3控制接口边界 | 不将其视为YODA全文；不将CPU控制接口外推为NPU控制 |
| TurboInfer（MobiSys 2026） | ACM正式摘要/元数据、官方会议public review已核；正文未逐页核验 | PMU instruction-count监控、毫秒级GPU频率控制、TMPC、两类手机的power saving摘要数字 | 不把power saving改写为energy/J/token或续航收益；设备/权限/rail边界未知 |
| NPU Ready / PowerBench | 论文全文关键方法和测量章节已检查 | Qualcomm平台的SoC、CPU cluster、GPU、NPU后端级能耗记录 | 不把后端级能耗等同CPU内部前端/ROB/LSQ等微架构块级功耗 |
| EuroSys 2026 Mobile NPU test-time compute | 论文全文已检查 | Hexagon HMX 32×32 tile利用率、LLVM Hexagon SDK、三代Snapdragon设备、算子级与端到端结果区分 | 不将Hexagon HMX机制外推到所有厂商NPU |
| Android NPU Manager / Wattson | AOSP官方文档已核 | Android 17 NPU Manager、SystemApi、AIDL HAL、Perfetto/Wattson估算边界 | 不预设所有Android 17设备均实现NPU HAL；Wattson不是物理rail直接测量 |
| Arm / MediaTek / OPPO / Qualcomm 2026产品资料 | 官方发布/产品页面已核 | CSS for Mobile 2、Dimensity 9600 Pro/vivo X500、Snapdragon 8 Elite Gen 6/Extreme Gen 6终端节点 | 不将厂商比较数字当独立实测，不做跨厂商单指标排名 |

## 3. 请专家重点裁决的增量问题

| EX编号 | 对应页 | 本轮变化 | 希望专家判断 |
|---|---|---|---|
| EX-01 历史时序 | S13 | 增补2026 Gen 6/Extreme Gen 6、vivo X500与Arm CSS for Mobile 2生态节点 | IP公告、SoC发布、手机发布/供货、独立测量是否分层准确；有无明显日期/产品归属错误 |
| EX-02 SoC/平台/整机边界 | S13、S21 | Arm IP、MediaTek SoC、Qualcomm SoC与具体手机分开呈现 | 机构/品牌/产品归属是否正确；跨机构公开论文/项目联系是否被误画成同一机构或合作 |
| EX-03 Android AI软件可达性 | S20 | 加入Android 17 NPU Manager、SystemApi、AIDL HAL和OEM实现边界 | NPU Manager接口层级和设备部署限制是否准确；普通应用是否可直接调用 |
| EX-04 2027—2028前瞻 | S22 | 加入阶段感知Runtime/OS、多域AI、神经图形、能耗/热控制、PIM观察项 | 哪些是有证据的延续方向，哪些应降级为低置信度假设；最强替代路线是否充分 |
| EX-05 数据局部性 | S14、S22、S23 | 新增后端级能耗证据和HMX tile利用率，但没有证明共享缓存为首要瓶颈 | 是否仍明确区分后端能耗、数据搬运和缓存/DRAM瓶颈；有无过度推断 |
| EX-06 CPU在端侧AI中的角色 | S14、S20 | 加入SME2、MNN-AECS CPU core selection、YODA摘要、TurboInfer和Hexagon HMX | CPU/GPU/NPU分工是否准确；prefill/decode结论是否充分限定设备/框架；YODA NPU机制是否被谨慎处理 |
| EX-07 通信能耗 | 无本轮改动 | 沿用Round 13预裁决 | 若本轮内容未触及，不必重复审阅；若发现会改变主结论的遗漏，请指出 |
| EX-08 持续游戏/热稳态 | S18仅加神经图形功能披露 | 新增Mali G2-Ultra NX neural graphics，不新增独立FPS/功耗收益 | 功能披露与实际游戏体验/独立测量的边界是否足够清晰 |
| EX-09 测量与基准可比性 | S14、S20、S23 | 区分PowerBench/QPT、Wattson trace估算、TurboInfer power saving和论文仿真 | 指标单位、测量层级、baseline和设备范围是否混淆；42.6%/48.3%是否只能写power saving |
| EX-10 代表性/遗漏 | S13、S21 | 补入Qualcomm、MediaTek和Arm 2026产品化节点 | 是否仍属于代表性案例综合；是否存在会改变五问结论的关键厂商/平台遗漏 |
| EX-11 无目标真机时的可执行性 | S20、S23 | 增加公开测量工具和系统机制，不声称本团队完成真机实验 | 是否明确区分公开论文测量、厂商披露、工具能力与本团队未做的实验 |
| EX-12 PPT母稿准入 | S13/S14/S18/S20/S21/S22/S23 | 形成v0.2候选母稿与24页合同，尚未制作PPTX | 内容是否足以冻结；哪些页需补来源/改标题/降级措辞；是否可进入可编辑PPTX制作 |

## 4. 高风险主张的逐项核对清单

1. **YODA与MNN-AECS不能混为一篇论文。** MNN-AECS全文只证明CPU侧core/thread selection；其Table 3明确engine接口不能配置GPU/NPU core number、frequency和affinity。YODA的Qualcomm Genie NPU机制必须等YODA全文核验。
2. **TurboInfer的42.6%/48.3%目前是摘要/公开评审报告的power saving。** 不自动换算成energy-per-token、J/token或电池续航。
3. **Hexagon HMX 32×32 tile不是所有NPU的通用架构。** 19× GEMM与2.2× Softmax属于算子级结果，不是端到端token速度提升。
4. **Android NPU Manager不是普通App公开SDK。** NpuManager为SystemApi，实际设备支持依赖OEM AIDL HAL实现。
5. **Wattson是trace驱动估算，不是直接测量所有芯片物理功耗轨。** PowerBench/QPT的当前样本集中于Qualcomm设备。
6. **Arm/Qualcomm/MediaTek性能数字必须保留厂商比较口径。** 不跨平台直接排名，也不归因为单个CPU微架构结构。
7. **COSM的PIM结果以仿真/建模为主。** 不写成当前量产手机已集成PIM。
8. **后端级能耗测量不等于微架构块级因果。** Q3的CPU前端、ROB、LSQ、分支预测、寄存器文件等独立功耗归因继续BLOCK。

## 5. 建议专家回复格式

对每个需要审查的EX项，请给出：

- **Verdict**：ACCEPT / ACCEPT WITH QUALIFICATION / REVISE / REJECT / NOT EVALUABLE
- **Exact claim**：指出报告/幻灯片中的具体句子或图示
- **Evidence**：原文URL、页码/章节/图表或标准规范条目
- **Strongest alternative explanation**：最强竞争解释或限制
- **Scope**：适用设备、SoC、框架、模型、系统版本或负载
- **Recommended wording**：如需修改，给出可替换的准确表述

请不要仅以“看起来合理”作为通过依据。若公开证据不足，NOT EVALUABLE/UNKNOWN是有效裁决，不要求补造结论。

## 6. 评审边界与未完成事项

- 本包仅是Round31增量评审材料，不代表任何EX项已获得新专家通过。
- v0.2母稿/合同仍为候选稿；main分支未合并，Issue #1仍OPEN。公开邀请已发布，但尚未获得外部专家响应或正式裁决。
- 完整24页可编辑PPTX尚未制作。
- 中央114条台账目前88条映射Claim、26条对应判断空白（其中7条重复、19条背景索引）；记录数量不等于独立实验数量。

**Verdict统一口径：** PASS / PASS WITH QUALIFICATION / REVISE / BLOCK / NOT EVALUABLE（与Issue #1原始裁决口径兼容）。

**建议评审出口：** 专家先审EX-03/05/06/09/12等本轮实质变化最大的项目；其余EX-01/02/04/10按需要抽查；EX-07/08沿用旧裁决，除非发现新反证。
