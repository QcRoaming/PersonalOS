# PersonalOS Handoff

> Generated recovery packet. The owning lane files remain authoritative.

## Resume Anchor

- Canonical repository: `QcRoaming/PersonalOS`
- Repository subdirectory: `PersonalOS`
- Main lane: `research.kernel_aware_gemm`
- State watermark: 2026-12-01T10:41:45Z
- Latest successful registered experiment: `thesis.chapter6_contract_space_validation`
- Experiment completed at: `2026-07-24T06:03:58Z`

## Recent Lane State

| Lane | Last activity | Checkpoint | Doing | Next |
|---|---|---|---|---|
| `research.kernel_aware_gemm` | 2026-12-01T10:41:45Z | 2026-12-01 研究项目已在独立本地工作目录完成首轮审核与先导实验，恢复前读取项目内研究状态。 | 按本地研究任务书重新评审论文候选。 | 先读取本地 RESEARCH_STATE.md 及实验索引，核对本阶段结论和下一阶段资源边界。 |
| `infra.tooling` | 2026-11-08T12:03:07Z | 2026-11-08 将 /home/jlq/project/thesis 首次上传至 GitHub 私有仓库 QcRoaming/thesis；main 指向 e787bbde5ac4489b78795d75b0e035741e7f265f。 | 重新确认当前 Docker 容器、镜像和实验 artifact 的有效状态。 | 为 Transform Dialect 实验建立一条可重复执行的环境检查命令和版本清单。 |
| `thesis.writing` | 2026-10-17T11:30:08Z | 2026-10-17 新增可直接面向面试官展示的编译链流程图，精简文字并突出微内核接入，提供独立 4K PNG/PDF/SVG 与绘图脚本；原图全部保留且哈希未变。 | 使用精简展示版准备 AI 编译器面试，以完整编译链原图和讲稿作为技术备讲材料。 | 用展示版演练三分钟讲解，重点展开微内核接入与 ABI adapter；追问时切换完整原图、动态尾块案例及真实源码。 |
| `skills.mcp` | 2026-07-18T16:41:09Z | 完成 PersonalOS 仓库迁移对齐：GitHub 已将项目从 QcRoaming/PersonalOS-v1 重命名为 QcRoaming/PersonalOS，origin、ROUTES、README、START_HERE、AGENTS 与便携 Skill 均已更新到新权威地址。 | 在真实文本窗口和语音窗口验证导入触发、会话选择、触发点截断与覆盖级别。 | 重启 Codex CLI 或 VS Code Codex 扩展，并在真实文本/语音窗口、第二账号和第二设备完成端到端验收。 |
| `learning.inference` | 2026-07-10 | 从 Transformers baseline 进入 vLLM 源码调试；框架学习尚未形成已验证的端到端修改实验。 | 准备建立可断点进入 Qwen/Transformers 模型和量化层的最小推理脚本。 | 固定一个可运行的 Transformers text-generation baseline，并验证 Qwen3.5 环境。 |
| `markets.ai_infrastructure` | 2026-07-10 | 已完成 AI → 存储 → 半导体 → 光模块/CPO → 电力与基础设施的初步讨论；当前没有明确持续任务，支线暂停。 | — | 只有在用户重新激活本支线并明确市场、风险偏好和分析范围后再建立任务。 |

## Recovery Rule

1. Read PERSONAL.md and ROUTES.md.
2. Select exactly one lane; read only that lane and declared dependency sections.
3. Treat the newest remote commit as canonical; do not infer current state from chat memory.
4. Read KNOWLEDGE.md only for an explicit cross-domain learning review.
5. Read EXPERIMENTS.md or its registry entry only when experiment evidence is relevant.
