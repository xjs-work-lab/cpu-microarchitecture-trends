# 项目目标与状态快照｜Round 31｜2026-12-04

## 研究目标
解释2007—2026智能手机完整SoC/终端平台演进的阶段、模块分工、驱动机制、收益与代价、瓶颈转移和厂商差异；对2027—2028给出有证据边界的条件性参考。采用PUBLIC_ONLY资料，不以新技术立项清单替代历史洞察研究。

## 当前状态
- main分支仍以Round 29（2026-10-26）为基线；Round 30/31工作位于[Draft PR #2](https://github.com/xjs-work-lab/cpu-microarchitecture-trends/pull/2)待审分支，PR可合并性检查为mergeable，但尚未合并。
- Round 30研究终审已形成；Q1/Q2/Q4有条件通过，Q3后端级能耗证据升级但CPU微架构单因素归因仍BLOCK，Q5需更新多域AI/阶段感知调度/OS资源仲裁/神经图形。
- Round 31已将Round 30增量整合为v0.2候选母稿和24页PPT内容合同；原v0.1文件保持不变。
- v0.2母稿：`05-deliverables/14-智能手机SoC与CPU微架构演进-详细技术汇报母稿-v0.2-2026-12-04.md`。
- v0.2合同：`05-deliverables/15-24页技术汇报PPT逐页取材与证据合同-v0.2-2026-12-04.md`。
- 中央证据台账仍为114条唯一ID记录；Round31将S04映射到C01、E04映射到C04/C05，并标记7条同URL重复。当前88条映射Claim、26条对应判断空白（7条重复、19条未引用的背景索引）；Round30/31新增来源卡不擅自重写历史ID。
- Issue #1仍OPEN，未见独立技术专家裁决。
- 完整24页可编辑PPTX尚未制作。

## 关键证据边界
- YODA（2026）：IEEE Early Access元数据/摘要已核，正文未逐页审查；Genie NPU后端具体控制变量未知。
- MNN-AECS（2025）：15页全文已检查，是同团队相关CPU-only研究；明确engine侧不能配置GPU/NPU core number/frequency/affinity，不等于YODA NPU机制。
- TurboInfer（2026）：ACM摘要和MobiSys官方public review已核；全文未逐页审查。42.6%/48.3%只标power saving，不换算为energy/J/token。
- 后端级CPU cluster/GPU/NPU能耗测量不等于CPU内部前端、ROB、LSQ等微架构块级独立功耗消融。

## Round 31入口
- [Round 31整合审计](../02-evidence/audits/round-31-v0.2内容整合与证据边界审计-2026-12-04.md)
- [Round 31 EX-01—EX-12增量专家评审包](../02-evidence/audits/round-31-EX-01-EX-12-v0.2增量专家评审包-2026-12-04.md)
- [Round 31事务记录](research-transactions/round-31-2026-12-04.md)
- [v0.2详细技术汇报母稿](../05-deliverables/14-智能手机SoC与CPU微架构演进-详细技术汇报母稿-v0.2-2026-12-04.md)
- [v0.2 24页PPT内容合同](../05-deliverables/15-24页技术汇报PPT逐页取材与证据合同-v0.2-2026-12-04.md)
- [Round 30来源卡（含LLM30-08）](../02-evidence/sources/round-30-2026Q4-移动SoC异构AI与旗舰产品化来源卡-2026-12-04.md)

## 下一步
1. 补齐YODA与TurboInfer全文/公开artifact；无法取得时维持摘要级边界。
2. 对v0.2母稿和24页合同做source→claim→slide反向审计，重点S13/S14/S18/S20/S21/S22/S23。
3. 台账已完成Round31有限分流：88条映射Claim、26条对应判断空白（7条重复/被覆盖、19条当前报告未引用背景索引）；后续仅在新来源进入报告并改变Claim判断时再更新。
4. 增量专家评审包已准备；待用户确认后提交Issue #1并邀请独立专家。研究侧预审不等于专家签字。
5. 内容冻结并经用户确认后，再制作可编辑PPTX。

**状态：** ROUND31_V02_CONTENT_INTEGRATED / STRUCTURE_QA_PASS / YODA_FULLTEXT_PENDING / TURBOINFER_FULLTEXT_PENDING / LEDGER_TRIAGED_88_26 / EXPERT_REVIEW_PENDING / PPTX_NOT_STARTED。
