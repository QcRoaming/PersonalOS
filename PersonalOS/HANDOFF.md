# PersonalOS Handoff

> Generated recovery packet. The owning lane files remain authoritative.

## Resume Anchor

- Canonical repository: `QcRoaming/PersonalOS`
- Repository subdirectory: `PersonalOS`
- Main lane: `research.kernel_aware_gemm`
- State watermark: 2026-12-16T09:30:41Z
- Latest successful registered experiment: `thesis.chapter6_contract_space_validation`
- Experiment completed at: `2026-07-24T06:03:58Z`

## Recent Lane State

| Lane | Last activity | Checkpoint | Doing | Next |
|---|---|---|---|---|
| `thesis.writing` | 2026-12-16T09:30:41Z | 第四章图 4-1 拆开静态任务和原始调度空间，按执行路径分流。图 4-3 的 N、K、M 嵌套分块采用无填充彩色虚线框和同色文字。 | 总图用水平或垂直直线连接，只有 60 组可调用配置接入动态 BLIS 生成。调整图 4-2 后的浮动体边界并精简式（4-1）引导句，避免图打断正文。 | 图 4-1 与图 4-3 的原生 Visio 源文件均在 20261216/fig4-2-transform。第五章独立增补版如取得 K230，按交付包 k230/README.md 补采固定分块的八个行数。主稿如需合并，先核对 qa/thesis-changes.patch 与并行修改。 |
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
