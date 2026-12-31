---
id: thesis.writing
title: Thesis Writing
role: branch
priority: P1
status: active
version: 171
updated_at: 2026-12-31
keywords: 论文|论文写作|修稿|摘要|绪论|章节|第三章|第四章|第五章|第六章|论文插图|答辩|盲审|送审|XeLaTeX|参考文献|GB/T 7714|西北工业大学
imports: research.kernel_aware_gemm#Decisions|research.kernel_aware_gemm#Verified Milestones
last_activity_at: 2026-12-31T09:12:10Z
---

# Goal

完成《基于MLIR的动态矩阵乘法调度生成与微内核适配》及答辩材料。格式遵循 `PERSONAL.md` 的论文规范。

# Current Chapter

正文已完成六章。第三章研究微内核访问条件与面板复用判定，第四章说明调度和数据准备程序如何生成，第五章评估四项贡献，第六章总结结果与适用条件。

- 现稿四项贡献为动态矩阵乘法调度与微内核适配、动态更新与外部布局下的面板复用、有限工作区下多路联合调度、从读取实参推导键值写入与调用程序。
- [成果索引](../EXPERIMENTS.md)按第五章小节列出已交付结果及证据。区分首次准备与稳态、写入量与耗时、整层回放与完整模型、历史已就绪与需转换。保留对照更快的情形。

# Verified Milestones

工程根目录为 `/home/jlq/project/thesis/`。以下为已交付版本，交付不代表主审通过或已正式提交。

| 用途 | 项目内入口 | 桌面交换目录下的位置 |
|---|---|---|
| 正式主稿，2026-12-31 合入 T39 插图专项，阅读及匿名版各 143 页，双面打印 152 页 | `nwputhesis/content/thesis/graduate/`，输出在 `nwputhesis/build/` | `T39_主稿合并_20261231/` |
| T38.2 正式清稿，插图与答辩的共同基线 | `T38_2_20261229/nwputhesis/` | `T38_2_论文最终清稿/` |
| T39 插图专项，实名与匿名各 143 页，26 幅图 | `T39_figures_20261230/nwputhesis/` | `T39_插图专项/` |
| D02.2 答辩流程表达版，主讲 21 页、备查 10 页 | `D02_2_20261230/delivery/` | `D02/D02_2_流程表达版/` |
| 配图参考，56 篇文献、72 幅图，限个人阅读 | `documents/reviews/figure_search_20261230/dist/` | `论文配图深度检索_20261230/` |

同名的 `T39_20261229/`（交换目录 `T39/`）从 T38.1 派生。它与插图专项的补丁基线不同，不混用。

# Doing

- 在 nwputhesis/content/thesis/graduate/ 按作者指定范围修改。图件见 nwputhesis/T39_图件索引.md。答辩使用 D02_2_20261230。

# Next

1. 后续直接修改主稿。仅需排版时在 nwputhesis/ 运行 latexmk -outdir=build -halt-on-error graduate.tex。沿用已有结果，不重跑实验。
2. 答辩前由作者确认正式日期，按 15 分钟实讲校准。

# Current Blockers

- 正式提交前请作者确认封面、日期、致谢、在学成果与分工、评阅及答辩名单、签章和学院匿名范围。完整工程包和连续阅读稿含实名信息。
- 答辩封面尚缺正式日期。T39 插图专项尚未做纸质打样，提交纸本前建议查看印刷第 70 页的灰度效果。

# Decisions

- 作者指定唯一正式论文工程为 `/home/jlq/project/thesis/nwputhesis/`。已合入 T38.2 派生的 `T39_figures_20261230`。后续所有章节直接在主稿修改、编译与审校。除非作者明确要求，不再另建论文副本、候选工程或平行工作版本。历史稿只供查阅，插图单独保留版本。
- 接手时先定位作者指定的版本和修改范围。按研究问题、方法、证据和结论组织正文。已验收内容跨会话和版本保持完成，不自动推进下一阶段。
- 中英文摘要同步修改，段落、编号、统计口径、数据与结论范围对应。相关条件、证据和解释连贯表达，比较对象或口径变化处适当分句。
- 依照 `/home/jlq/project/thesis/AGENTS.md`，已有实验在原适用范围内直接使用。仅核对改动相关的引用、指标及表述，按需换算或转换格式。允许必要的独立 LaTeX 编译和排版检查。
- 禁止直接或借助脚本、构建、打包、验收或子代理重复执行性能、正确性、消融、基线、模型回放和全量复验，不重复全量审计、统计分析和交叉验证。
- 仅当核心结论证据不足、存在实质性数据矛盾且查阅记录或调整论述仍无法解决时，才提出最小补测方案，说明必要性、范围及资源消耗。须经作者明确同意方可执行，其余获授权工作照常推进。
- 按授权范围审校正文、图表、交叉引用和版面。每阶段全部交付件自动复制到 `/mnt/d/onedrive/OneDrive - ss.z/桌面/交换/`，包括 PDF、连续阅读稿、主审包及单独成果。保留项目原件与历史版本，同名另存，告知实际位置。作者自行提交网页端。
- 主审反馈按指定范围定点修改。记录已交付、待确认及锁章状态，保存证据入口并同步 PersonalOS。

# Knowledge State

| Topic | State | Evidence | Next evidence |
|---|---|---|---|
| 学位论文格式约束 | applied | 插图专项的实名和匿名版均完成排版检查 | 按学院要求确认匿名范围和纸样 |
| 摘要与绪论边界 | understood | T38.2 的中英文摘要与四项贡献对应 | 后续修订时保持双语一致 |
| 方法与实验章节边界 | applied | 第三、四章阐明方法，第五章给出对照，第六章说明适用条件 | 后续局部修改时保持结论范围 |

# Current Checkpoint

正式主稿摘要按作者确认更新两句，明确微内核调用过程中的重复打包，以及后续注意力计算预期读取键值的位置。中英文各六个关键词按作者指定顺序保留。最新全文阅读版为交换目录下 20261231_v2。

# Recent Evidence

- 2026-12-31T09:12:10Z — 仅改 abstract.tex 第 3、28 行。排版编译全文 144 页，核对了两处修改及两组关键词，交付文件与编译输出一致。
- 2026-12-31T09:12:10Z — artifact: /home/jlq/project/thesis/nwputhesis/content/thesis/graduate/abstract.tex
- 2026-12-31T09:12:10Z — artifact: /mnt/d/onedrive/OneDrive - ss.z/桌面/交换/论文主稿_中英文摘要更新_20261231_v2.pdf
- 2026-12-31T09:08:06Z — 主稿 graduate.tex 编译成功，双语引言及四项贡献与来稿逐段吻合，检查了摘要分页及章节目录。交换目录内 PDF 与编译输出字节一致。
- 2026-12-31T09:08:06Z — artifact: /home/jlq/project/thesis/nwputhesis/content/thesis/graduate/abstract.tex
- 2026-12-31T09:08:06Z — artifact: /mnt/d/onedrive/OneDrive - ss.z/桌面/交换/论文主稿_中英文摘要更新_20261231.pdf
- 2026-12-31T08:27:28Z — 196 个源文件及资源与指定交付包相同。实名与匿名各 143 页，26 图 39 表，逐页文字、书签、96 dpi 渲染与各自原交付一致。双面 152 页。三个入口清理后均只使用主稿内的项目文件。
- 2026-12-31T08:27:28Z — 清理 T34 至 T37 四套工作稿和 T34 六套试编译稿，约 405 MiB。T38.2 旧打包依赖的 T34 图源原路径保留。T37 旧差异输入可在原交付 ZIP 找到。
- 2026-12-31T08:27:28Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
- 2026-12-31T08:27:28Z — artifact: /mnt/d/onedrive/OneDrive - ss.z/桌面/交换/T39_主稿合并_20261231/
