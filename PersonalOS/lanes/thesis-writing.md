---
id: thesis.writing
title: Thesis Writing
role: branch
priority: P1
status: active
version: 60
updated_at: 2026-12-16
keywords: 论文写作|摘要|绪论|章节|第三章|第四章|XeLaTeX|参考文献|GB/T 7714|西北工业大学
imports: research.kernel_aware_gemm#Decisions|research.kernel_aware_gemm#Verified Milestones
last_activity_at: 2026-12-16T11:07:30Z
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

- 主稿第 4 章保留图 4-1 过渡，更新图题、读图说明和关联引用。主稿图源在 nwputhesis/figures-src/chapter4_four_packings.vsdx。阅读版第 46 页、印刷版第 47 页核验完成。同步交换目录 graduate_new.pdf 并比对一致。

# Next

1. 后续论文修改直接编辑 /home/jlq/project/thesis/nwputhesis，编译核对 nwputhesis/build/graduate.pdf，除非用户另有说明。若取得 K230，按交付包 k230/README.md 补采八个行数。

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

用户明确后续论文修改直接落在 nwputhesis 主稿。灰紫版四种微内核打包图已按标签 fig:chapter4-four-packings 插入主稿，编号为图 4-5，正文图 4-4 写回示例不动。

# Recent Evidence

- 2026-12-16T11:07:30Z — 阅读版 115 页，PDF 第 59 页。印刷版 124 页，PDF 第 65 页。图目录、引用、配色和编译日志已核对。主稿阅读版与交换目录文件 SHA256 同为 7c43f1be9d95d2d17cb59fbbaa9575ba5c7a69bf37fbe16d65cdffa12e9c21a8。
- 2026-12-16T11:07:30Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
- 2026-12-16T10:59:58Z — delivery-ch5-20261216-fig44-soft/fig44/checks.json 核验四个组合、四条方向箭头和 79 个末面板元素，两版第五章与初始增补版逐页渲染一致。
- 2026-12-16T10:59:58Z — artifact: /home/jlq/project/thesis/delivery-ch5-20261216-fig44-soft.zip
- 2026-12-16T10:50:52Z — delivery-ch5-20261216-fig44-four/fig44/checks.json 核实 79 个末面板元素，阅读版第 46 页、印刷版第 47 页。两版第五章与原增补版逐页渲染一致。
- 2026-12-16T10:50:52Z — artifact: /home/jlq/project/thesis/delivery-ch5-20261216-fig44-four.zip
- 2026-12-16T09:59:55Z — 复核标签，只有图 3-4 页码前移一页。阅读版 115 页，图 3-4、算法 3-1 在正文 31、32 页，印刷版 124 页，对应正文 32、33 页。编译无警告，桌面副本与主稿 SHA-256 均为 26f50a1106643433d6baec003633ea65c925205ba4816c61135dd89b4851b450。
- 2026-12-16T09:59:55Z — artifact: thesis/nwputhesis/content/thesis/graduate/chapter3.tex
- 2026-12-16T09:52:30Z — 阅读版 115 页，印刷版 124 页。对照原交付记录核对第五章十图十二表，三处引用随第四章图号更新。34 份输入校验通过，十张重绘图与交付图矢量内容和渲染一致。阅读版与桌面 graduate_new.pdf 的 SHA-256 均为 74a91c749f8596fd3aac999c47742937ed98615e7de75c78da71b2eb9c55fba2。
- 2026-12-16T09:52:30Z — artifact: thesis/nwputhesis/build/graduate.pdf
