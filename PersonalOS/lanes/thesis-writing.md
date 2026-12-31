---
id: thesis.writing
title: Thesis Writing
role: branch
priority: P1
status: active
version: 174
updated_at: 2027-01-01
keywords: 论文|论文写作|修稿|摘要|绪论|章节|第三章|第四章|第五章|第六章|论文插图|答辩|盲审|送审|XeLaTeX|参考文献|GB/T 7714|西北工业大学
imports: research.kernel_aware_gemm#Decisions|research.kernel_aware_gemm#Verified Milestones
last_activity_at: 2026-12-31T19:35:32Z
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

- 唯一正式工程 /home/jlq/project/thesis/nwputhesis/。图 3-1、图 4-1 当前使用 figures-src/framework/ 与 content/figures/framework/ 下的 v3 图源及 PDF。历史图件均保留。

# Next

1. 等待作者的下一项指令。论文沿用既有实验结果，只用独立排版命令 latexmk -outdir=build -halt-on-error graduate.tex。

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

第二轮总体框架图已在正式主稿接入 v3。图 3-1 从 55 字减至 37 字，选中组距下各记录与右面板逐行连接。图 4-1 从同一主题引出四条无箭头分支，四类场景及其方法并列。阅读版仍为 127 页，插图在印刷第 17、31 页。

# Recent Evidence

- 2026-12-31T19:35:32Z — 两章仅各改一处 includegraphics 路径。已检查图内行对应关系、图目录和跳转、整页彩色与灰度渲染、前后对比及独立编译。补丁正反向均通过检查，交换目录 15 个交付文件逐一相符。未运行实验。
- 2026-12-31T19:35:32Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
- 2026-12-31T19:35:32Z — artifact: /home/jlq/project/thesis/图片专项修订_第二轮总体框架图_20270101
- 2026-12-31T19:35:32Z — artifact: /mnt/d/onedrive/OneDrive - ss.z/桌面/交换/图片专项修订_第二轮总体框架图_20270101
- 2026-12-31T19:22:02Z — 新旧图内汉字为 310→55、281→60。已看彩色和灰度渲染、论文整页与同尺度对比，图目录和引图链接正确。差异补丁含 3 个章节文件、2 个 TikZ 图源和 2 个 PDF，正反向检查通过。交换目录的 17 个文件与项目交付件逐一相同，未运行实验。
- 2026-12-31T19:22:02Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
- 2026-12-31T19:22:02Z — artifact: /home/jlq/project/thesis/图片专项修订_第一轮总体框架图_20270101
- 2026-12-31T19:22:02Z — artifact: /mnt/d/onedrive/OneDrive - ss.z/桌面/交换/图片专项修订_第一轮总体框架图_20270101
- 2026-12-31T15:37:56Z — T40 从空目录解压重编，152 个书签、128 页文字与 72 dpi 渲染均一致。相对于起点的 7 个文件补丁已核对双向还原。未改动实验和论文仓库历史。
- 2026-12-31T15:37:56Z — artifact: /home/jlq/project/thesis/nwputhesis/build/graduate.pdf
