---
id: thesis.writing
title: Thesis Writing
role: branch
priority: P1
status: active
version: 93
updated_at: 2026-12-21
keywords: 论文写作|摘要|绪论|章节|第三章|第四章|XeLaTeX|参考文献|GB/T 7714|西北工业大学
imports: research.kernel_aware_gemm#Decisions|research.kernel_aware_gemm#Verified Milestones
last_activity_at: 2026-12-21T01:06:37Z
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

- 已完成第1至6章、摘要、附录与图表修订。阅读版115页，印刷版128页，阅读版已按构建流程同步至交换目录。

# Next

1. 后续若需提升外部正确性证据，在原i9、K230重新采集完整输出并逐元素复核。现有档案只支持指定投影和路径检查。

# Blockers

- 姓名、学号和导师等基础信息已提供。上会月份、封面细节、评阅与答辩名单、在学成果、致谢和签字材料仍待按阶段核实。
- 附录的 artifact 归档获取方式仍待落实。既有 i9 与物理 K230 结果已完成，不再列为待运行硬件实验。

# Decisions

- 论文落稿时避免连续使用过多短句。将围绕同一结论的条件、证据和解释自然衔接，比较对象或统计口径变化时保留必要的停顿。
- 修改中文摘要时同步更新英文摘要，两版的段落、编号、统计口径、实验数据和结论范围须对应。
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

按《冀鲁群_基于MLIR的动态矩阵乘法调度生成与微内核适配_评阅意见书》逐项核对22条。双语摘要保留引言与三段工作，修订调用语义、规范键和技术比较，分开报告原始结果、修正后补测与外部投影局限，附两页修改对照。

# Recent Evidence

- 2026-12-21T01:06:37Z — 20261220T104101Z-i7 档案复算同规则直接枚举3757键，BLASFEO原96与144项非有限值补测分列，核对同核边缘、投影及三批计时。52式均显式引用，双版编译、归档和图表数据检查通过。
- 2026-12-21T01:06:37Z — artifact: /home/jlq/project/thesis/documents/reviews/20261221-评阅意见修改对照.md
- 2026-12-21T01:06:37Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
- 2026-12-21T01:06:37Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate-print.pdf
- 2026-12-21T01:06:37Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate-review-response.pdf
- 2026-12-20T14:05:08Z — 实测目标文本均为 TimesNewRomanPSMT 11.955 PDF pt。双版逐页核对文字、渲染和目录，页数仍为110和122，编译无警告，make check 通过。
- 2026-12-20T14:05:08Z — artifact: /home/jlq/project/thesis/nwputhesis/content/thesis/graduate/chapter2.tex、chapter4.tex 与 nwputhesis/build/graduate.pdf、graduate-print.pdf
- 2026-12-20T13:52:27Z — 核对 e1_binding_before.csv、e1_binding_results.csv 和原30项记录。两个字段各6项，修复前全误接纳，后全拒绝并定位，未执行变异原生调用。两版110/122页，目录和图目录不变，日志无警告，make check通过，阅读版已与交换副本核对。
- 2026-12-20T13:52:27Z — artifact: /home/jlq/project/thesis/nwputhesis/content/thesis/graduate/chapter1.tex、chapter4.tex、chapter5.tex、chapter6.tex
- 2026-12-20T13:30:44Z — Visio 重开后 24/24 个端点跟随移动与复位；29 行文字与图元描述一致，PDF 字体已嵌入。双版 110/122 页，图目录与标签页码不变，文本变化限第4章三页，阅读版与交换副本相同。make check 与 make check-data 通过。
