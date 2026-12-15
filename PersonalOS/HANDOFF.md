# PersonalOS Handoff

> Generated recovery packet. The owning lane files remain authoritative.

## Resume Anchor

- Canonical repository: `QcRoaming/PersonalOS`
- Repository subdirectory: `PersonalOS`
- Main lane: `research.kernel_aware_gemm`
- State watermark: 2026-12-15T08:38:10Z
- Latest successful registered experiment: `thesis.chapter6_contract_space_validation`
- Experiment completed at: `2026-07-24T06:03:58Z`

## Recent Lane State

| Lane | Last activity | Checkpoint | Doing | Next |
|---|---|---|---|---|
| `thesis.writing` | 2026-12-15T08:38:10Z | 完成固定微内核 GEMM 的 44 篇论文对读，单列 25 条新增题录。CGO 2025 图 10 已呈现 LIBXSMM 与向量化分支，BLIS 2015 已说明边缘暂存回写。 | 文献报告、Excel 与独立 BibTeX 已核验，论文参考库和正文未改。109 页署名版及图 4-1、4-3 独立预览保留。 | 如修订相关工作，优先对照 Transform Dialect 图 10、Mosaic 与 PLDI 2004 的失活阶段处理，区分路径归并与同批次实测追溯。两张独立预览仍待作者审阅。 |
| `infra.tooling` | 2026-12-05T10:01:28Z | 2026-12-05 已建成并验证 WSL Ubuntu 24.04 项目内的 MLIR 论文绘图工具链。 | 重新确认当前 Docker 容器、镜像和实验 artifact 的有效状态。 | 为 Transform Dialect 实验建立一条可重复执行的环境检查命令和版本清单。 |
| `research.kernel_aware_gemm` | 2026-12-04T01:03:29Z | 本机分割完整图与独立复测已归档；降低短轴 Softmax 独立立题优先级。 | 真实模型短轴与标签两个先导已完成，无任务在跑；FPRev 维持保留。 | 若扩展本机 MLIR 方向，先把实际 IREE 热点映射到 3×3 卷积并与 ORT 的同层同布局对照，验证编译可影响的开销。 |
| `skills.mcp` | 2026-07-18T16:41:09Z | 完成 PersonalOS 仓库迁移对齐：GitHub 已将项目从 QcRoaming/PersonalOS-v1 重命名为 QcRoaming/PersonalOS，origin、ROUTES、README、START_HERE、AGENTS 与便携 Skill 均已更新到新权威地址。 | 在真实文本窗口和语音窗口验证导入触发、会话选择、触发点截断与覆盖级别。 | 重启 Codex CLI 或 VS Code Codex 扩展，并在真实文本/语音窗口、第二账号和第二设备完成端到端验收。 |
| `learning.inference` | 2026-07-10 | 从 Transformers baseline 进入 vLLM 源码调试；框架学习尚未形成已验证的端到端修改实验。 | 准备建立可断点进入 Qwen/Transformers 模型和量化层的最小推理脚本。 | 固定一个可运行的 Transformers text-generation baseline，并验证 Qwen3.5 环境。 |
| `markets.ai_infrastructure` | 2026-07-10 | 已完成 AI → 存储 → 半导体 → 光模块/CPO → 电力与基础设施的初步讨论；当前没有明确持续任务，支线暂停。 | — | 只有在用户重新激活本支线并明确市场、风险偏好和分析范围后再建立任务。 |

## Recovery Rule

1. Read PERSONAL.md and ROUTES.md.
2. Select exactly one lane; read only that lane and declared dependency sections.
3. Treat the newest remote commit as canonical; do not infer current state from chat memory.
4. Read KNOWLEDGE.md only for an explicit cross-domain learning review.
5. Read EXPERIMENTS.md or its registry entry only when experiment evidence is relevant.
