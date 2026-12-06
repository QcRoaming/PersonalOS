---
id: thesis.writing
title: Thesis Writing
role: branch
priority: P1
status: active
version: 12
updated_at: 2026-12-06
keywords: 论文写作|摘要|绪论|章节|第三章|第四章|XeLaTeX|参考文献|GB/T 7714|西北工业大学
imports: research.kernel_aware_gemm#Decisions|research.kernel_aware_gemm#Verified Milestones
last_activity_at: 2026-12-06T13:38:17Z
---

# Goal

形成与真实实现和实验一致、符合西北工业大学 2025 版规范的硕士学位论文。

# Current Chapter

2026-12-06 工作区已按大纲改写六章与中英文摘要，以 19×65×17 的 BLIS 调用及 XNNPACK、BLASFEO 的留出实验贯穿，阅读版 72 页、印刷版 84 页。本人贡献按照作者给出的暂定分工口径表述，保留上游职责。2026-10-17 面试主图以 tensor matmul 到 CPU 运行的完整编译链展开，已有独立展示版（thesis_architecture_present，4K PNG/PDF/SVG）与完整备讲版，配套讲稿、动态边界例子及源码入口；原四模块总览与完整编译链原图均保留。

# Verified Milestones

- 2026-10-17 新增精简投屏展示版，独立绘图脚本与 PNG/PDF/SVG 已落盘；64 项文字、30 个本地链接、字体/尺寸与目视检查通过，10 个原图及源码/检查文件的哈希确认未变。
- 2026-10-17 编译链版面试图与集成入口、packing pass、Transform 绑定和 ABI adapter 核对一致；明确 Transform 为调度控制、尾块临时 C 由生成代码处理。79 项文字检查、PDF 页面与字体、SVG、图像尺寸、25 个本地链接及目视复核通过。
- 2026-10-17 已对论文整体架构与当前源码、冻结证据核对，生成 4K 16:9 面试图、嵌入字体 PDF、轮廓 SVG 和讲解稿；文字尺寸、字形、页面边界、本地链接与目视检查通过。
- 论文分页调整已完成：原 108 页中的 12 个无内容隔页移除，阅读版 96 页，另保留 108 页印刷版；硕士可行性评估与具体送审待办已落盘。

- 已明确论文题目、研究问题、贡献边界和总体章节结构。
- 已多轮生成并修改中文摘要、绪论、研究背景及意义、贡献描述与实验定位。
- 已将西北工业大学研究生学位论文写作指南（2025版）设为默认格式约束。
- 已建立包含第三章、第四章图表和章节结构的论文草稿材料。
- 已形成 Kernel-aware GEMM 实验执行计划 v1.0。
- 已用 22 条 BLIS Fact、2 个真实 Contract、5 类 Rule、多来源冲突、f32/f64 路径验证和低预算校准结果重写第三章九节正文。
- 图 3-1 至图 3-4 已改为 R 可复现流程，提供 PDF/SVG/TIFF/PNG、源数据和机器 QA；29 项 Chapter 3 测试全部通过。
- 完整学位论文已由 XeLaTeX/Biber 成功生成 90 页 PDF；第三章 12 个物理页逐页抽样检查，无未解析引用、越界框或空白图。

# Doing

- 现稿可供导师预审，分工依作者本轮暂定口径。

# Next

1. 按导师或作者对个人贡献的核实意见修订，再据学籍及当届要求核准封面并检查匿名定稿。

# Blockers

- 送审信息仍未齐全：学号、作者、导师、实际提交日期，以及对应阶段的委员会、科研情况和签名需要真实资料。
- 附录的 artifact 归档获取方式仍待落实。既有 i9 与物理 K230 结果已完成，不再列为待运行硬件实验。

# Decisions

- 面试投屏使用精简展示版，保留六步主链与 A/B/C/D 贡献标记；完整原图保留用于备讲与技术追问，不被展示版覆盖。
- 面试讲解以一段 matmul MLIR 的端到端编译执行链为主轴，在对应步骤标注调用建模、候选生成、微内核接入和验证贡献；Transform 调度独立画为控制箭头。
- 论文具体内容默认给出 XeLaTeX 可编译片段。
- 采用正式简体中文和顺序编码制引用。
- 核心贡献表述围绕专家事实抽取、contract 兼容性和搜索空间生成，而不是“使用 Transform Dialect 优化 GEMM”。
- 实验结论强调相同预算下的搜索质量，不承诺全面超过成熟库。
- 硬兼容性 Contract 与软性能先验分离；软先验必须保留来源、范围和置信度，并允许在线反馈校准。
- 第三章只用后续实验验证表示与边界，不提前展开第六章完整调优器优劣结论。

# Knowledge State

| Topic | State | Evidence | Next evidence |
|---|---|---|---|
| 学位论文格式约束 | applied | NWPU 2025 模板完整编译为 90 页 PDF，第三章页面已检查 | 在后续章节重写后持续回归 |
| 摘要与绪论边界 | understood | 已多轮讨论目的、方法、结果和意义 | 结合最终实验结果重写定稿 |
| 方法与实验章节边界 | applied | 第三章已按 Fact/Contract/Rule、证据边界和贯穿案例落稿 | 用同一对象链重写第四至第六章 |

# Current Checkpoint

已按大纲完成六章及中英文摘要的第一轮实质改写，阅读版与印刷版均通过构建。

# Recent Evidence

- 2026-12-06T13:38:17Z — 阅读版 72 页、印刷版 84 页，最终日志无未解析引用、缺字或越界框。新编译的方阵对照与归档逐字节一致，两种 beta 均为保留映射 0/16、去映射 15/16。第五章 checker 数值已统一到 e2_summary.json。
- 2026-12-06T13:38:17Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
- 2026-12-06T13:38:17Z — artifact: /home/jlq/project/thesis/nwputhesis/content/thesis/graduate/chapter5.tex
- 2026-12-05T10:51:52Z — 大纲对照当前主工作区、12 月 3 日修订底稿和冻结结果，核验 19×65×17 的三条路径耗时以及 BLASFEO 去映射错误计数。本次产物为写作规划。
- 2026-12-05T10:51:52Z — artifact: /home/jlq/project/thesis/documents/planning/学位论文大修大纲.md
- 2026-12-05T10:38:35Z — 图中从 BLIS/OpenBLAS 字段事实引出 Contract 和 Performance Profile 两条支路，连接调优器选点、Transform 驱动的真实执行和 RQ1–RQ4。新版图 1-2 在阅读版预览正文第 10 页；矢量字体、SVG 编辑、文字布局、PNG 双分辨率及灰度页面均已检查。
- 2026-12-05T10:38:35Z — artifact: /home/jlq/project/thesis/nwputhesis/content/figures/chapter1_research_route_redrawn.pdf
- 2026-12-05T10:08:32Z — 用项目 Matplotlib 样式在 14.4 cm 版面重绘 L1 语义、L2 实现接纳、L3 排序与四条路径；原图保留。新版 PDF、可编辑 SVG、300/600 DPI PNG 通过字体、版面和编辑复验。XeLaTeX 阅读版 96 页，图 1-1 位于正文第 2 页。
- 2026-12-05T10:08:32Z — artifact: /home/jlq/project/thesis/nwputhesis/content/figures/chapter1_microkernel_admissibility_redrawn.pdf
- 2026-12-03T01:50:56Z — artifact: /home/jlq/project/thesis-abi-revision-20261203/nwputhesis/build/graduate.pdf @c40684f23
