---
id: thesis.writing
title: Thesis Writing
role: branch
priority: P1
status: active
version: 63
updated_at: 2026-12-17
keywords: 论文写作|摘要|绪论|章节|第三章|第四章|XeLaTeX|参考文献|GB/T 7714|西北工业大学
imports: research.kernel_aware_gemm#Decisions|research.kernel_aware_gemm#Verified Milestones
last_activity_at: 2026-12-17T01:53:57Z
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

- 当前 nwputhesis 主稿保留一处附录表 A-8 的括号引用，区分调用条件与契约包、降低与回退，统一边缘微块及跨库适配模板，明确 D、d、n、N、s_r 与实际段长。Visio 图 1-1、1-2、4-1、4-2 的当前可编辑图源位于 nwputhesis/figures-src/visio。

# Next

1. 继续直接编辑主稿，按现行图表目录与标签定位。旧指南的 115 页版行号已变。若交换目录的 graduate_new.pdf 仍有文件占用，关闭后再用 make pdf 更新。若取得 K230，按交付包 k230/README.md 补采八个行数。

# Blockers

- 姓名、学号和导师等基础信息已提供。上会月份、封面细节、评阅与答辩名单、在学成果、致谢和签字材料仍待按阶段核实。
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

按 full_thesis_revision_guide.md 六大系统性病灶第 2、5 项修订主稿。清理括号跳转引用，统一全书术语、符号、千分位、插图宽度及图中文字。

# Recent Evidence

- 2026-12-17T01:53:57Z — 阅读版 105 页，印刷版 114 页，编译日志无警告。18 图、29 表编号不变，各表数字核对一致。7 幅图 PDF 及 SVG 复建一致，图 5-5 与表 5-9 在阅读版正文第 59 页。交换目录 graduate_new_引用与术语修订.pdf 与主稿 SHA-256 相同，前缀 f78f99cbcbcb。
- 2026-12-17T01:53:57Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
- 2026-12-17T01:38:44Z — 阅读版 110 页、印刷版 120 页，均 18 图 29 表。两版目录及引用核对通过。原始记录复算表 5-12 的三组估值和区间、表 A-8 八项任务的分块和耗时，均与主稿一致。交换目录 graduate_new_附录复核.pdf 与主稿 SHA-256 相同，前缀 3710313d3e29。
- 2026-12-17T01:38:44Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
- 2026-12-17T01:24:43Z — 已核对阅读版 112 页、印刷版 122 页，图目录 23 减至 18，31 个表格数据区与原稿逐一相同。34 个绘图输入校验通过，隔离重绘图 5-5 的 PDF 和 SVG 与主稿一致。交换目录 graduate_new_图5-5.pdf 与主稿 SHA-256 一致，前缀 606d5b454660。
- 2026-12-17T01:24:43Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
- 2026-12-16T11:07:30Z — 阅读版 115 页，PDF 第 59 页。印刷版 124 页，PDF 第 65 页。图目录、引用、配色和编译日志已核对。主稿阅读版与交换目录文件 SHA256 同为 7c43f1be9d95d2d17cb59fbbaa9575ba5c7a69bf37fbe16d65cdffa12e9c21a8。
- 2026-12-16T11:07:30Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
- 2026-12-16T10:59:58Z — delivery-ch5-20261216-fig44-soft/fig44/checks.json 核验四个组合、四条方向箭头和 79 个末面板元素，两版第五章与初始增补版逐页渲染一致。
- 2026-12-16T10:59:58Z — artifact: /home/jlq/project/thesis/delivery-ch5-20261216-fig44-soft.zip
