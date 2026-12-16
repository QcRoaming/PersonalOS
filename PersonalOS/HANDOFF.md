# PersonalOS Handoff

> Generated recovery packet. The owning lane files remain authoritative.

## Resume Anchor

- Canonical repository: `QcRoaming/PersonalOS`
- Repository subdirectory: `PersonalOS`
- Main lane: `research.kernel_aware_gemm`
- State watermark: 2026-12-16T11:07:30Z
- Latest successful registered experiment: `thesis.chapter6_contract_space_validation`
- Experiment completed at: `2026-07-24T06:03:58Z`

## Recent Lane State

| Lane | Last activity | Checkpoint | Doing | Next |
|---|---|---|---|---|
| `thesis.writing` | 2026-12-16T11:07:30Z | 用户明确后续论文修改直接落在 nwputhesis 主稿。灰紫版四种微内核打包图已按标签 fig:chapter4-four-packings 插入主稿，编号为图 4-5，正文图 4-4 写回示例不动。 | 主稿第 4 章保留图 4-1 过渡，更新图题、读图说明和关联引用。主稿图源在 nwputhesis/figures-src/chapter4_four_packings.vsdx。阅读版第 46 页、印刷版第 47 页核验完成。同步交换目录 graduate_new.pdf 并比对一致。 | 后续论文修改直接编辑 /home/jlq/project/thesis/nwputhesis，编译核对 nwputhesis/build/graduate.pdf，除非用户另有说明。若取得 K230，按交付包 k230/README.md 补采八个行数。 |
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
