# Round 32｜v0.2冻结前技术与内容终审｜2026-12-04

**状态：V0.2_CONTENT_REVIEW_PASS_WITH_QUALIFICATIONS / READY_FOR_USER_AND_EXPERT_REVIEW / PPTX_NOT_STARTED**
**范围：PUBLIC_ONLY；详细母稿v0.2、24页PPT内容合同v0.2、Round31增量来源与中央114条台账**
**目标：确认v0.2是否足以进入技术专家审阅；不提前制作PPTX、不替代专家签字。**

## 1. 终审结论

v0.2的**研究主线和24页叙事结构可以保留**。本轮没有发现需要推翻五阶段历史框架、CPU微架构主线或SoC跨域分工结论的新证据。发现并修正了若干交付一致性问题和一处过强结论措辞。

当前结论是：**内容候选稿通过本轮研究侧终审，但不等于正式专家通过或最终PPT冻结。** Q1/Q2/Q4仍是带边界的研究侧通过；Q3后端级能耗证据增强，但CPU内部微架构单因素因果仍BLOCK；Q5仍为条件性参考。

## 2. 本轮发现并已修正的问题

| 编号 | 发现 | 修正 |
|---|---|---|
| R32-01 | PPT合同S23仍写旧台账86/28，与中央CSV当前88/26不一致 | 改为88条Claim映射、26条对应判断空白，并说明7条重复/被覆盖、19条未被当前报告引用 |
| R32-02 | PPT合同多处指向不存在的v0.2母稿文件名（旧的10-前缀） | 统一改为真实文件14-智能手机SoC与CPU微架构演进-详细技术汇报母稿-v0.2-2026-12-04.md |
| R32-03 | 母稿与PPT合同有10个页面标题存在轻微文字差异 | S01—S24标题现已逐页完全一致 |
| R32-04 | S14标题“CPU仍不可替代”过于绝对，容易把特定任务/软件路径推广为普遍规律 | 改为“移动AI执行域随阶段、框架和资源条件变化，CPU仍承担关键编排职责” |
| R32-05 | 母稿§12将多域AI、LLM阶段调度、OS仲裁等拆成重复方向，内容重叠 | 合并为8个系统级方向：多域AI与阶段感知、OS/Runtime仲裁、数据局部性、核心拓扑、持续热管理、无线、ISP/媒体、常驻感知/安全 |
| R32-06 | 2026 MediaTek/OPPO/vivo产品化节点虽有部分链接，但来源卡对SoC发布和终端节点不够完整 | 新增MT30-02与OPPO30-01，补齐MediaTek 9600 Pro发布、OPPO Find X10 Pro Max和vivo X500产品化来源；补入Arm CSS 9月初始发布与11月生态更新 |
| R32-07 | Round31审计S23行保留了旧86/28统计 | 修正为114/88/26，并将状态标记为LEDGER_TRIAGED_88_26 |

## 3. 2026产品化时间线复核

| 日期 | 公开事件 | 可确认内容 | 不可外推 |
|---|---|---|---|
| 2026-09-08 | Arm发布CSS for Mobile 2 | C2 CPU cluster、SME2、Mali G2-Ultra NX、系统IP与软件生态 | 不等于某款手机已上市或独立性能/功耗已测 |
| 2026-09-15 | MediaTek发布Dimensity 9600 Pro | 2nm、2+3+3 all-big CPU，C2-Ultra/C2-Pro组合、Mali G2-Ultra NX、双NPU等官方规格 | 厂商性能/能效数字不是独立跨厂商测量 |
| 2026-09-15 | OPPO预告Find X10 Pro Max采用Dimensity 9600 Pro | SoC与终端型号归属可确认 | 预告不是全球上市 |
| 2026-09-22 | Qualcomm发布Snapdragon 8 Elite Gen 6/Extreme Gen 6 | 两款SoC产品节点与官方性能声明 | 不作跨厂商独立排名 |
| 2026-10-21 | OPPO全球发布Find X10系列 | Find X10 Pro Max采用Dimensity 9600 Pro；官方称10月下旬全球供应 | 不证明CPU/GPU/NPU单项因果收益 |
| 2026-11-10 | MediaTek披露vivo X500系列 | vivo X500与Dimensity 9600 Pro产品化关系 | 不证明持续热/能效独立表现 |
| 2026-11-30 | Arm更新CSS for Mobile 2生态采用情况 | 披露vivo X500 Pro/Pro Max、OPPO Find X10 Pro Max等设备与Arm技术生态关系 | 不等于各终端均完成独立测量 |

主要来源：
- [Arm CSS for Mobile 2初始发布](https://newsroom.arm.com/news/arm-css-for-mobile-2-agentic-ai-mobile-graphics)与[11月生态更新](https://newsroom.arm.com/blog/arm-css-for-mobile-2-smartphones-mobile-gaming)（ARM30-01）
- [MediaTek Dimensity 9600 Pro发布](https://www.mediatek.com/press-room/mediatek-dimensity-9600-pro-sets-new-standard-for-flagship-smartphone-chips)及[产品规格页](https://www.mediatek.com/products/smartphones/mediatek-dimensity-9600-pro)（MT30-02）
- [OPPO Find X10 Pro Max预告](https://www.oppo.com/en/newsroom/press/oppo-mediatek-findx10promax/)与[10月21日全球发布](https://www.oppo.com/en/newsroom/press/oppo-find-x10-series-global-launch/)（OPPO30-01）
- [vivo X500 Pro官方规格](https://www.vivo.com/en/products/param/x500-pro)及MediaTek合作产品文章（MT30-01）
- [Qualcomm Gen 6系列公告](https://www.qualcomm.com/news/releases/2026/09/snapdragon-leads-the-agentic-ai-age-with-two-of-the-worlds-fast)（QCOM30-01）

## 4. 技术主张与证据边界复核

### 4.1 移动AI / CPU / GPU / NPU

- CPU SME2是CPU侧矩阵指令扩展，不是独立NPU；是否被实际工作负载调用仍取决于编译器目标、库/内核、Runtime和真实执行轨迹。
- Mali G2-Ultra NX的neural graphics属于GPU内集成的神经处理能力，不应画成外置独立NPU。
- Hexagon HMX 32×32 tile是Qualcomm特定研究平台，不能推广为所有NPU通用结构；19× GEMM和2.2× Softmax是算子级结果，不是端到端token加速。
- Prefill/decode的执行域优劣随设备、模型、框架、量化和算子实现变化；不能写成“NPU总是比CPU/GPU快”。
- MNN-AECS 2025全文只证明CPU侧thread/core selection；不能据此解释YODA-Genie的NPU控制机制。
- YODA 2026仍只有出版社元数据/摘要级核验；TurboInfer仍只有ACM摘要与MobiSys公开评审级核验。两篇全文未逐页审查。

### 4.2 Android系统资源管理与测量

- AOSP Android 17 NPU Manager文档明确：NpuManager为@SystemApi，非普通公开App SDK；框架调用需要相应权限；设备厂商需实现android.hardware.npu AIDL HAL。不能推断所有Android 17设备均部署。
- Wattson从Perfetto trace生成硬件活动/功耗估算；可提供虚拟rail和线程/进程归因，但不是外接功率仪对每个物理rail的直接测量。
- PowerBench/QPT当前公开研究样本集中于Qualcomm设备，提供部分SoC/CPU cluster/GPU/NPU后端级能耗信息；不等于CPU内部前端、ROB、LSQ等微架构块级功耗消融。
- TurboInfer 42.6%/48.3%保持为摘要/公开评审所述power saving，不换算成energy-per-token或续航提升；设备型号、PMU权限、功率测量边界与baseline仍UNKNOWN。

## 5. 叙事、完整性与可读性检查

- **研究目标未漂移**：仍解释2007—2026完整手机SoC/平台的阶段、模块分工、驱动机制、收益/代价、瓶颈转移与厂商差异；不是新技术立项清单。
- **历史主线保留**：五阶段、Arm A72—A78、Apple A7—A14、Samsung M1—M5、核群路线、跨域访存、四类工作负载和厂商差异仍构成主体。
- **反例保留**：Apple A13 E核/DRAM状态、同SoC不同手机持续表现、非旗舰路线、外挂/集成Modem并存、不同论文CPU/NPU执行域排序不一致。
- **未来方向去重**：§12已从重复的AI/调度条目整理为8个系统层级方向，保留无线、ISP/媒体、常驻感知与安全，避免报告被Agentic AI单一主题吞没。
- **页面叙事**：24页从研究问题/对象边界→历史阶段→CPU微架构→访存/核群→工作负载/SoC模块→软件/OS→厂商路线→前瞻→研究结论，主线完整。
- **可编辑PPT要求**：合同仍要求主标题、正文、核名、关键数据、箭头采用原生PPT元素或可编辑矢量；复杂照片/厂商图仅作为局部资产，不铺成整页图片。

## 6. QA结果

| 检查项 | 结果 |
|---|---|
| PPT页面标题 | S01—S24共24页，逐页标题与母稿§15完全一致 |
| 母稿/合同内部链接 | 63处内部Markdown链接、20个唯一目标；本轮逐项确认目标存在，0个断链 |
| 证据台账 | 114条唯一ID；88条Claim映射；26条空白（7条重复/被覆盖、19条未被当前报告引用的背景索引） |
| 关键产品化来源 | Arm、MediaTek、OPPO、vivo、Qualcomm官方来源已补齐 |
| 专家状态 | Issue #1仍OPEN；尚无独立专家裁决 |
| PPTX状态 | 尚未制作；本轮只修订Markdown母稿与内容合同 |

## 7. 尚未解决的阻塞项

1. YODA 2026全文及Genie后端控制变量仍未取得。
2. TurboInfer全文/公开artifact、设备型号、PMU权限、功率计量边界与baseline仍未知。
3. CPU内部微架构单因素功耗/性能因果仍缺同条件独立消融；Q3继续BLOCK。
4. Issue #1已发布公开专家评审邀请，但尚未获得真实技术专家的EX-01—EX-12裁决。
5. 可编辑PPTX尚未制作，也未做逐页渲染/视觉验收。

## 8. 冻结建议与下一步

**研究侧建议：v0.2可以进入用户审阅和独立专家增量评审；暂不标记为最终冻结版。**

建议顺序：
1. 用户审阅v0.2母稿与24页合同，确认研究叙事和页面范围；此项可与外部评审并行。
2. 在[Issue #1公开邀请评论](https://github.com/xjs-work-lab/cpu-microarchitecture-trends/issues/1#issuecomment-7413650885)收集独立专家响应，按专长分配EX项；当前尚无外部专家响应或正式裁决。
3. 根据专家意见修订并冻结内容；若长期无人响应，再评估是否需要定向联系具名候选专家。
4. 再制作可编辑PPTX，按既定蓝白学术风格保留原生图标、箭头、图表和可编辑文字；逐页渲染验收。

**状态：** ROUND32_CONTENT_REVIEW_PASS_WITH_QUALIFICATIONS / V02_READY_FOR_USER_AND_EXPERT_REVIEW / YODA_FULLTEXT_PENDING / TURBOINFER_FULLTEXT_PENDING / Q3_MICROARCH_CAUSALITY_BLOCKED / EXPERT_INVITATION_POSTED_AWAITING_RESPONSES / PPTX_NOT_STARTED。
