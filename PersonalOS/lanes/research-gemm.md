---
id: research.kernel_aware_gemm
title: Kernel-aware GEMM Expert Schedule Space
role: main
priority: P0
status: active
version: 49
updated_at: 2026-12-31
keywords: GEMM|BLIS|OpenBLAS|libxsmm|MLIR|Transform Dialect|BaCO|microkernel|packing|tiling|vectorization|search space|compatibility checker
imports: infra.tooling#Current Blockers|thesis.writing#Current Chapter
last_activity_at: 2026-12-31T07:18:30Z
---

# Goal

从 BLIS 为主、OpenBLAS 和 libxsmm 为补充的高性能 GEMM 库中抽取 microkernel shape、cache blocking、packing、vectorization、alignment 和 tail policy 等专家事实，将其抽象为带条件、硬约束、软先验和证据来源的规则；通过 microkernel contract 与 compatibility checker 自动生成 kernel-aware 的 MLIR Transform Dialect 调优空间，并交给 BaCO 等 tuner 搜索。

# Research Positioning

- Transform Dialect 解决“如何表达调度”。
- BaCO 解决“如何搜索参数”。
- 本课题解决“搜索什么、候选为什么合理、候选为何与目标 kernel 兼容”。
- 实验目标是在相同 autotuning budget 下证明专家空间比通用空间具有更高的有效候选率、高性能候选密度和收敛速度。
- 不把全面超过 BLIS/OpenBLAS/libxsmm 设为必要结论。

# Current Checkpoint

论文实验已收束。现行索引按四项贡献列出成果和适用条件，原始材料留在项目内。

# Verified Milestones

- 当前论文的实现与实验结果按四项贡献汇总，详见 [实验索引](../EXPERIMENTS.md)。各项均列出第五章的适用小节、现有结果、使用条件及证据位置。
- 原始研究报告位于 `/home/jlq/project/thesis/experiments/abstract_closure/20261223T0805Z-i7/FINAL_REPORT.md`。论文的研究表述和章节安排以 `thesis.writing` 的 Current Chapter 为准。

# Doing

- 沿用已完成的结果。项目磁盘清理另有交接，未在本次操作中续做或验收。

# Next

1. 论文工作按现有报告取用证据，不从历史清理指令自动恢复复验或删除。

# Current Blockers

- 当前覆盖单线程、行主序 f32 6x16 与 f64 6x8 两个 Haswell Contract，并完成 i7-10750H/i9-14900 两主机验证；任意 stride、更多后端 Contract、线程扩展和普遍跨主机泛化仍未验证。
- 当前软专家先验没有优于硬 Contract-only B2；论文必须把它表述为本次实现的经验限制和后续规则校准方向，而不是宣称完整专家空间全面获胜。
- BaCO 3.0 分类参数存在重复回调与 GPy 数值稳定性问题；固定预算以回调计，唯一候选数和兼容兜底触发数必须同时披露。
- K230 已完成单块 C908 RT-Smart 板端测量，但该结果不能外推为所有 RISC-V 后端的性能或排名泛化。
- i9-14900 外部归档已通过 importer；两主机结果只支持硬兼容迁移和低预算趋势，不能外推为所有 x86 主机的稳定排名或性能泛化。
- i7-10750H WSL 对 decode 亚毫秒完整 BLIS 基线的跨进程波动未通过预注册门槛；该环境不得用于新的应用级性能或搜索收益主张。

# Decisions

- 将指令集、微内核形状、数据布局、打包格式和调用约定作为兼容条件。性能经验须说明来源和适用范围，不跨后端直接套用。
- 分开描述算子语义、调度生成、运行时控制与微内核实现。计算入口或数据布局不同的整套性能差异，不能全部归因于编译器。
- 区分固定计划与重选、首次准备与稳态、历史已就绪与需转换。保留负面结果，统计口径以对应报告为准。
- 论文实验沿用现有成果。按 `/home/jlq/project/thesis/AGENTS.md` 执行，不从历史任务、构建或验收入口重跑已完成的实验。新增实验须先获作者明确同意。

# Knowledge State

| Topic | State | Evidence | Next evidence |
|---|---|---|---|
| Transform Dialect 调度链路 | applied | 已跑通基础 lowering 与执行链路 | 在 §4.5 artifact 上复现完整 tuning loop |
| GEMM blocking 层次 | understood | 已讨论 MC/KC/NC 与 MR/NR 的职责 | 对照 BLIS 配置与源码符号记录证据 |
| BLIS packing | applied | A/B micro-panel、K padding、M/N 临时 C 与 scatter 已通过动态 7-shape 测试 | 评估 packing/fringe 开销并扩展任意 stride |
| microkernel contract | verified | f32 6x16 and f64 6x8 direct/adapt predictions match runtime across i7-10750H and i9-14900; K230 compatibility evidence is physically measured | extend to arbitrary stride and additional backends |
| Contract mutation robustness | verified | 3 packages, 30 independent cases, 24/24 dangerous mutations rejected or safely downgraded; no false accepts or rejects | add runtime memory-safety instrumentation for descriptor-consistent buffer corruption |
| search economics | verified | i7 posthoc point/LCB95 break-even is 165865/741587 synthetic equal-frequency cycles with explicit Cc/sum-Cs decomposition; i9 and K230 exact-shape generated paths have no finite positive-cost break-even | validate only when a future generated path first beats the complete-library baseline |
| BaCO 参数接口 | applied | 固定 BaCO 3.0 已完成 B1-B4、消融和探索壳共 680 次五种子离线重放，17,000/17,000 回调有效 | 校准软先验并评估重复分类点与 GPy 数值稳定性 |
| RVV 后端 | applied | K230 物理板完成既有560条后端测量、45条MLIR闭环和429条完整候选池测量；10-shape adapter/OpenBLAS为0.6730 [0.6193,0.7253] | 增加第二个 RVV 目标或硬件计数器分析以扩大外部有效性 |
| performance prior calibration | verified | i7 的低预算校准收益未在 i9 显著复制；当前专家软性能特征相对 Data-only 无显著增量 | 正文报告环境依赖与停止条件，扩展前先证明校准可摊销 |
| Transformer fan-out shared packing | verified | Optimized QKV and Gate-Up formal probe shows packing-count reduction but no stable latency gain against repeated packing and a significant loss against complete-BLIS portfolio. | Test fused epilogue or phase-specific portfolio mechanisms that cannot be reduced to weight concatenation. |

# Completion Criteria

- 能从真实库源码生成带证据的专家事实。
- 能将事实编译为规则和 microkernel contract。
- 能自动生成并校验 BaCO 可消费的搜索空间。
- 在相同预算下完成 A/B/C 公平对比并报告搜索空间质量与性能结果。

# Recent Evidence

- 2026-12-31T07:18:30Z — 四项成果均已定位至现稿第五章和相关图表来源。本次仅更新索引，未执行实验。
- 2026-12-31T07:18:30Z — artifact: registries/experiments.json
- 2026-12-27T09:20:55Z — 三个清理批次已有移除清单，原始窗口离线复核及桌面 13 项校验通过。
- 2026-12-27T09:20:55Z — artifact: experiments/abstract_closure/20261223T0805Z-i7/maintenance/20261227T0846Z/HANDOFF.md
- 2026-12-27T08:32:52Z — web_eval_bundle_20261227.zip 4896798 字节，112 个成员，Windows 和 WSL 均已检查。
- 2026-12-27T08:32:52Z — artifact: experiments/abstract_closure/20261223T0805Z-i7/delivery/desktop_20261227/receipt.json
- 2026-12-27T08:17:42Z — q292，17 份主产物与 34 份扩展对照通过。Python 3.12 与 3.13 复算日志相同。根目录正式包包含 18157 份清单项。
- 2026-12-27T08:17:42Z — artifact: experiments/abstract_closure/20261223T0805Z-i7/delivery/accepted01.json
- 2026-12-27T08:05:15Z — M25 BLIS 比值 1.136 和 1.129。M31 接收普通历史两步仅 0.919 和 0.921。M32 检查 97 种签名。q289 复核 18 个验证进程与 75 个 IREE 入口。
- 2026-12-27T08:05:15Z — artifact: experiments/abstract_closure/20261223T0805Z-i7/READING_GUIDE.md
