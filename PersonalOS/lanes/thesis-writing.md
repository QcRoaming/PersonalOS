---
id: thesis.writing
title: Thesis Writing
role: branch
priority: P1
status: active
version: 53
updated_at: 2026-12-16
keywords: 论文写作|摘要|绪论|章节|第三章|第四章|XeLaTeX|参考文献|GB/T 7714|西北工业大学
imports: research.kernel_aware_gemm#Decisions|research.kernel_aware_gemm#Verified Milestones
last_activity_at: 2026-12-16T09:16:06Z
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

- 总图以附录第 17 项任务说明 2600 组配置中有 740 个可执行、60 个可调用。展开图缩小代码和降级、生成程序两个虚线框。分别标明静态任务和写回示例的运行时尺寸。

# Next

1. 总图和展开图的可编辑源文件在 20261216/fig4-2-transform。第五章独立增补版如取得 K230，按交付包 k230/README.md 补采固定分块的八个行数。主稿如需合并，先核对 qa/thesis-changes.patch 与并行修改。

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

第四章开篇新增图 4-1 总体架构，动态 BLIS 代码生成合并为一个模块，在第 4.3 节图 4-3 展开。

# Recent Evidence

- 2026-12-16T09:16:06Z — 已核对两图 32 个连接端点和第四章全部五图在两版 PDF 中的原始矢量流与题注。阅读版 113 页，图 4-1 和图 4-3 在正文 36、42 页，桌面交换副本 SHA-256 与主稿同为 0b981b82da16c40b9749203ec5b3880c080db8e05047d27bedaa3c4601c08d0c。印刷版 122 页，对应正文 37、43 页。
- 2026-12-16T09:16:06Z — artifact: thesis/documents/revisions/20261216/fig4-2-transform/chapter4_schedule_overview.vsdx
- 2026-12-16T08:48:45Z — 已核对 6 条箭头方向和 18 个 Visio 端点，代码位置与高亮均未变。两版仍为 113 页与 122 页，变化限于图 4-2 所在页。桌面 graduate_new.pdf 与阅读版 SHA-256 一致，为 064dc5f9d74343741279563572c964392ada1af780f83593790d7dcd8d47b3ec。
- 2026-12-16T08:48:45Z — artifact: thesis/documents/revisions/20261216/fig4-2-transform/chapter4_blis_lowering.vsdx
- 2026-12-16T08:29:21Z — 核对 input.mlir、分阶段载荷 IR 和 BLIS 包装函数。18 个 Visio 端点通过移动与复位测试。正文图宽 153 mm。阅读版 113 页，印刷版 122 页，图在正文第 42 和 43 页。桌面 graduate_new.pdf 与阅读版 SHA-256 同为 88604462d725552cd80b207ebf8dea1824cc206410664653b91524269e2fbc6e。
- 2026-12-16T08:29:21Z — artifact: thesis/documents/revisions/20261216/fig4-2-transform/chapter4_blis_lowering.vsdx
- 2026-12-16T08:06:42Z — Visio 18 个连接端点均通过移动测试。17 行代码与加框版本相比坐标未变。两版论文分别为 113、122 页，正文第 42、43 页嵌图已核对。桌面 graduate_new.pdf 与阅读版哈希一致，SHA-256 f587b0e17031731cc8361634bf66ba33e6ad5ce80415fbfd5e6780a8f515b82b。
- 2026-12-16T08:06:42Z — artifact: thesis/documents/revisions/20261216/fig4-2-transform/chapter4_blis_lowering.vsdx
- 2026-12-16T07:55:18Z — Visio 18 个连接端点移动复位，69 个文字对象核对通过，PDF 可检索句柄与包装函数。阅读版正文 42 页、印刷版正文 43 页，全文分别 113 和 122 页。桌面 graduate_new.pdf 与阅读版同一 SHA-256 b17eb8141bc2fb6d0eccf12ccee6a76439fd89ab634f4188770696bc9250fd01。
- 2026-12-16T07:55:18Z — artifact: thesis/documents/revisions/20261216/fig4-2-transform/chapter4_blis_lowering.vsdx
