---
id: thesis.writing
title: Thesis Writing
role: branch
priority: P1
status: active
version: 98
updated_at: 2026-12-21
keywords: 论文写作|摘要|绪论|章节|第三章|第四章|XeLaTeX|参考文献|GB/T 7714|西北工业大学
imports: research.kernel_aware_gemm#Decisions|research.kernel_aware_gemm#Verified Milestones
last_activity_at: 2026-12-21T11:10:25Z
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

- 阅读版115页、印刷版128页已重编，交换目录 graduate_new.pdf 与最新阅读版一致。

# Next

1. 后续改稿沿用正常正文段首格式，检查章节和附录的排版一致性。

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

第3章3处、第4章2处、附录4处段首行内粗体小标题已融入正文，恢复宋体常规字重、首行缩进两字。保留正式标题、独立版本标识、表格和公式所需的粗体。

# Recent Evidence

- 2026-12-21T11:10:25Z — 读版 d0c99efb751c、印版 e4034898b54d。PDF 描边与坐标核对两版各9处，阅读版文字变更限于物理页39、40、48、112，目录及引用未变。
- 2026-12-21T11:10:25Z — artifact: nwputhesis/content/thesis/graduate/{chapter3,chapter4,appendix}.tex；nwputhesis/build/graduate.pdf、graduate-print.pdf
- 2026-12-21T09:23:55Z — 2026-12-21 阅读版2cac7539442f，印刷版1cebe55c11af，修改前8ea8332d1615。两版52式38表19图、85条文献顺序与引用通过检查。档案复核2264项路径、24+12项变异、77对编译、96+144项跨库测试，未新增外部计时，历史i9和K230数值限指定投影。
- 2026-12-21T09:23:55Z — artifact: documents/reviews/20261221-第3稿评阅意见修改说明.md，nwputhesis/build/graduate-review-3-response.pdf、graduate-review-3-before.pdf、graduate-review-3.patch 及 graduate.pdf、graduate-print.pdf（交换目录 graduate_new.pdf 与阅读版一致）
- 2026-12-21T09:05:54Z — 核查副本的 SHA-256 前缀为 8ea8332d1615。PyMuPDF 默认文本将第4页标题“摘”“要”拆行。第48–49页内链分别指向式(4-8)第47页、表4-1第48页、式(4-9)第49页和表5-9第70页。评阅服务实际输入及解析过程未核实。
- 2026-12-21T09:05:54Z — artifact: /mnt/d/onedrive/OneDrive - ss.z/桌面/交换/基于MLIR 的动态矩阵乘法调度生成与微内核适配.pdf
- 2026-12-21T08:46:18Z — 从当前源码隔离重编，115页阅读版和128页印刷版逐页文字、目录与项目 PDF 一致。两版均缺名单、致谢、在学成果页，声明未签。19图中15图至少一边超过指南最大列示规格。37表均通栏，52个公式编号正确，85条参考文献与首次引用顺序一致。
- 2026-12-21T08:46:18Z — artifact: /home/jlq/project/thesis/documents/reviews/20261221-当前稿格式核查.pdf
- 2026-12-21T08:35:46Z — 核对表 5-8 及 E1_pairs.csv，按候选计数复算图 5-2，复查 40 组各 25 次 BaCO 查询及 736 阶进程记录。当前阅读版 SHA-256 前缀 8ea8332d1615，未取得另命名的送审副本。
- 2026-12-21T08:35:46Z — artifact: documents/reviews/20261221-第3稿评阅意见核查.md 和 nwputhesis/build/graduate-review-3-audit.pdf（2页）
