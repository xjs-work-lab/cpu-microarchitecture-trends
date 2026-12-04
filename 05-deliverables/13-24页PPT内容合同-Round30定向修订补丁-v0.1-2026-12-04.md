# 第30轮24页PPT内容合同定向修订补丁｜v0.1｜2026-12-04

**状态：PROPOSED_PATCH / NOT_YET_MERGED_INTO_CONTRACT_V0.1**
**适用基线：05-deliverables/11-汇报PPT逐页内容取材与证据合同-v0.1-2026-10-26.md**

本补丁只修订S13、S14、S18、S20、S21、S22、S23。其余页面沿用v0.1合同。所有新内容仍须遵守FACT / CLAIM / REVERSE / MODEL / INFERENCE / UNKNOWN标记。

## S13｜2026新品表明IP、SoC、手机发布和独立测量是四个节点
**修订后的可见内容：**
- 增加Arm CSS for Mobile 2：C2 CPU + SME2 + Mali G2-Ultra NX；标注Arm生态披露与实际设备产品化。
- 增加MediaTek Dimensity 9600 Pro / vivo X500系列。
- 增加Qualcomm Snapdragon 8 Elite Gen 6 / Extreme Gen 6；以Xiaomi 18 Pro Max、HONOR Magic9 Pro Max核实终端。
- 维持Apple A20 Pro等既有节点。
- 底部保留“厂商性能声明 ≠ 独立设备测量；平台发布 ≠ 长期量产表现”。

**图示：** 用四列时间轴：IP/CPU-GPU架构、SoC公告、手机产品、独立测量。没有证据的独立测量列写UNKNOWN。

**备注：** 解释Arm C2/SME2与Mali G2-Ultra NX属于IP/系统能力；Dimensity 9600 Pro和Qualcomm Gen 6是SoC产品；手机发布/供货是另一个节点。性能百分比标VENDOR_CLAIM。

**来源：** ARM30-01、MT30-01、QCOM30-01。

## S14｜CPU仍承担控制与软件可达性，NPU不是它的全部替代品
**修订后的可见内容：**
- 任务流程保留CPU控制/预后处理、GPU/NPU候选执行和回退。
- 新增移动LLM两阶段：Prefill与Decode；两阶段可能有不同的执行域优势。
- 增加“Hexagon HMX tile在单token decode下可能利用率不足；并行test-time compute可利用闲置矩阵资源”的机制示意。
- 增加“没有跨设备、跨框架通用的CPU/NPU赢家”结论。

**图示：**
- 上半部分：Prefill → Decode两阶段，分别显示CPU/GPU/NPU候选路径。
- 下半部分：32×32 HMX tile示意，只显示tile填充不足的机制，不画成所有NPU共有结构。
- 旁边放研究对照：NPU Ready与When NPUs Are Not Always Faster结果不同，明确标出设备/框架差异。

**备注：** EuroSys Hexagon研究使用三代Snapdragon设备、llama.cpp和LLVM Hexagon SDK；19× GEMM与2.2× Softmax是算子级数字，不是端到端token加速。NPU Ready与When NPUs论文的prefill排序不同，原因可能包括平台、框架、量化和算子实现；不强行合并成单一排名。YODA数值暂不显示，待全文核验。

**来源：** LLM30-02、LLM30-03、LLM30-07；LLM30-01仅列待全文核验。

## S18｜持续游戏的瓶颈可能来自CPU提交、GPU、显示与热共同作用
**修订后的可见内容：**
- 增加Mali G2-Ultra NX Neural Super Sampling、Neural Frame Rate Upscaling和Denoising作为GPU神经图形功能实例。
- 标注“功能/生态披露”，不写成独立FPS或功耗收益。
- 继续保留peak与sustained两个时间点、p95/p99 frame-time和热反馈闭环。

**图示：** 在GPU渲染路径旁增加“传统shader/固定功能 + neural graphics”分支；箭头标注为功能路径，不暗示实际SoC内部物理连线。

**来源：** ARM30-01；v1.3既有游戏/热证据。

## S20｜编译器与OS决定硬件能力能否被真实工作负载利用
**修订后的可见内容：**
- CPU软件路径：C2/SME2 → LLVM/Clang/库支持 → LiteRT/XNNPACK/KleidiAI等应用路径。
- NPU软件路径：框架/Delegate → NPU Manager模型准入与调度 → 厂商AIDL HAL/驱动。
- 测量路径：PowerBench/QPT后端级能耗；Perfetto/Wattson trace估算；两者证据等级不同。

**图示：** 分为CPU、GPU/NPU、OS/Runtime、Measurement四条泳道。将“可用指令/库”“运行时实际调用”“系统调度”“设备测量”分开，不用一条无边界箭头串起来。

**备注：** NPU Manager为Android 17及更高版本的系统级机制，NpuManager是SystemApi，厂商需实现HAL；不能写成所有Android 17手机都部署。Wattson基于trace估算，不是物理rail直接测量。PowerBench使用Qualcomm Power Telemetry/QPT，当前样本集中在Qualcomm手机。

**来源：** AND30-01、AND30-02、LLM30-02、ARM30-01、LLM30-07。

## S21｜厂商差异主要是资源与系统边界取舍，而非单指标赢家
**修订后的可见内容：**
- 六厂商矩阵保留Arm、Apple、Samsung、Qualcomm、MediaTek、HiSilicon。
- Qualcomm列新增Snapdragon 8 Elite Gen 6/Extreme Gen 6及Oryon CPU官方产品信息。
- Arm列增加C2/SME2与Mali G2-Ultra NX神经图形。
- MediaTek列增加Dimensity 9600 Pro / vivo X500产品化。
- 对CPU宽度、ROB、LSQ等未公开字段继续写UNKNOWN。

**备注：** 厂商对比数据必须统一口径或分开展示；Qualcomm性能百分比只标官方比较，不与Arm/MediaTek不同工作负载测试横向排名。

**来源：** QCOM30-01、ARM30-01、MT30-01。

## S22｜2027—2028只能给带竞争解释的条件性方向
**修订后的可见内容：**
1. CPU/GPU/NPU/ISP多域AI执行能力更紧密协同。
2. Prefill/decode与其他阶段感知的Runtime/OS资源调度。
3. CPU SME2与GPU neural graphics的软件利用。
4. NPU/DDR/GPU频率与热/QoE联合控制。
5. PIM作为探索性内存计算方向，不写成商用手机主流路线。

**图示：** 七行或五行技术判断表，每行“历史证据 → 可能延续 → 最强替代/反证”；将PIM标为低置信度研究观察。

**来源：** ARM30-01、AND30-01、AND30-02、LLM30-02、LLM30-03、LLM30-04、LLM30-05、LLM30-06、LLM30-07。

## S23｜五个问题在定性层面可回答，单因素量化仍不通过
**修订后的可见内容：**
- Q1/Q2/Q4：条件性通过。
- Q3：部分公开研究已提供CPU cluster/GPU/NPU后端级能耗测量；跨厂商同条件比较与CPU微架构单因素消融仍BLOCK。
- Q5：多域AI与系统级调度的证据增强，但2027—2028仍是条件性参考。
- 114条中央台账仍为86条关联Claim、28条未关联；Round30新增来源卡不计入原114条唯一记录。

**图示：** 五问状态矩阵；在Q3下方加一句“后端级能耗 ≠ CPU内部微架构块级功耗”。

**备注：** 解释PowerBench、Wattson、厂商测试、论文实验和仿真各自能证明什么；不把来源数量等同于独立实验数量。

**来源：** Round 30审计、LLM30-02、AND30-02、Round 29/28审计。

## 全局新增绘图约束
- 不能把HMX tile图画成所有NPU共有架构。
- 不能把SME2画成独立NPU；它是CPU侧指令扩展。
- 不能把Mali G2-Ultra NX神经图形功能画成独立外置NPU。
- 不能把NPU Manager的系统API画成普通App可直接调用的SDK。
- 不能把Wattson trace估算画成直接物理功耗测量。
- 不能把COSM仿真结果画成商用手机PIM芯片实测。
- 不显示YODA/TurboInfer未完成全文核验的百分比结果。

**本补丁通过内容审查后，再合并进24页合同v0.2；此时仍不等于PPTX已制作。**
