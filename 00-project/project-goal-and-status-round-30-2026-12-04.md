# 项目状态快照｜Round 30｜2026-12-04

## 项目目标
研究2007—2026智能手机完整SoC/平台架构演进，解释变化原因、模块协同、收益/代价、瓶颈转移和厂商差异，并对2027—2028作有证据边界的条件性判断。仅使用公开资料，不以提出新技术立项为目标。

## 当前判断
- Q1：CONDITIONAL PASS；历史框架仍成立，但属于代表性综合。
- Q2：CONDITIONAL PASS / UPDATE；增加移动LLM阶段感知执行、NPU test-time compute、CPU/GPU/NPU/Runtime/OS协同及神经图形证据。
- Q3：PARTIAL UPGRADE；公开研究已出现CPU cluster/GPU/NPU后端级能耗归因，微架构单因素因果仍BLOCK。
- Q4：CONDITIONAL PASS / UPDATE；2026产品路线补入Qualcomm Snapdragon 8 Elite Gen 6/Extreme Gen 6及正式终端。
- Q5：REVISE；2027—2028观察方向增加多域AI、NPU系统级仲裁、GPU神经图形、阶段感知后端调度和能耗/热控制。

## 仓库与审查状态
- main最新基线：Round 29，2026-10-26。
- Round 30已形成研究审计、来源卡和事务记录，当前位于分支 research/round-30-evidence-refresh-2026-12-04。
- 中央证据台账：114条唯一记录；86条关联Claim，28条未关联。28条已按来源类别分流，尚未完成全部实质引用项映射。
- GitHub Issue #1：OPEN；5条现有评论均为研究侧记录，未见独立专家裁决。
- 24页PPT内容合同仍不是PPTX；正式完整PPTX_NOT_STARTED。不得将图片或内容合同冒充可编辑PPT交付。

## Round 30入口
- [研究终审与新证据增量审计](../02-evidence/audits/round-30-2026Q4-研究终审与新证据增量审计-2026-12-04.md)
- [移动SoC异构AI与旗舰产品化来源卡](../02-evidence/sources/round-30-2026Q4-移动SoC异构AI与旗舰产品化来源卡-2026-12-04.md)
- [Round 30事务记录](research-transactions/round-30-2026-12-04.md)
- [母稿增量修订补丁](../05-deliverables/12-2026Q4-母稿增量修订补丁-v0.1-2026-12-04.md)
- [24页PPT内容合同修订补丁](../05-deliverables/13-24页PPT内容合同-Round30定向修订补丁-v0.1-2026-12-04.md)

## 下一步
1. 补齐YODA与TurboInfer全文和测量方法核验；对COSM不同段落的性能/CPU损失口径逐图表绑定。
2. 审阅母稿和24页合同定向修订补丁；确认后合并为v0.2候选稿，涉及S13、S14、S18、S20、S21、S22、S23。
3. 对28条未映射来源中当前报告实际引用的高优先级记录补Claim映射。
4. 将研究侧预审结果交由外部技术专家裁决，Issue #1保持OPEN。
5. 研究内容冻结后再推进可编辑PPTX制作和页面级验收。

**状态：** ROUND30_RESEARCH_REFRESH_PARTIAL_PASS / Q5_REVISED / Q3_BACKEND_LEVEL_EVIDENCE_UPGRADED / MICROARCH_CAUSAL_ATTRIBUTION_BLOCKED / FULL_LEDGER_AUDIT_INCOMPLETE / EXPERT_REVIEW_PENDING。
