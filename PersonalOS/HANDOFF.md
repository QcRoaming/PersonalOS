# PersonalOS Handoff

> Generated recovery packet. The owning lane files remain authoritative.

## Resume Anchor

- Canonical repository: `QcRoaming/PersonalOS`
- Repository subdirectory: `PersonalOS`
- Main lane: `research.kernel_aware_gemm`
- State watermark: 2026-12-31T23:33:09Z

## Recent Lane State

| Lane | Last activity | Checkpoint | Doing | Next |
|---|---|---|---|---|
| `thesis.writing` | 2026-12-31T23:33:09Z | T40.4 全图迭代修订已交付。15 幅进入主稿，图 1-1 另附甲乙。图 4-1 采用保留模块和外框、由中央连接四标题的 V7。完成六次整本试排、空辅助目录编译、独立复核和双端核验。 | T40.4 已完成。唯一主稿 nwputhesis/ 的 build/graduate.pdf 共 131 页，图 3-1 采用设计 V6（历史 v8），图 4-1 采用 V7（历史 v9）。23 幅审阅，五幅重构、十幅局部修改、七幅原图和图 1-1 保留。T40.4_全图迭代修订/ 与桌面交换同名目录 468 个文件逐字节一致。156 个独立设计稿、两份图 1-1 试放、整页及对页、六份技术与十五组匿名视觉审阅、离线对读、617 文件源码和可逆补丁已交付。不重跑实验或重算统计。 | T40.4 指定工作已交付。若作者明确决定更换图 1-1，优先参考独立候选甲，现阶段仍用原图。图面仅做数字灰度检查，未做实体打样。 |
| `research.kernel_aware_gemm` | 2026-12-31T07:18:30Z | 论文实验已收束。现行索引按四项贡献列出成果和适用条件，原始材料留在项目内。 | 沿用已完成的结果。项目磁盘清理另有交接，未在本次操作中续做或验收。 | 论文工作按现有报告取用证据，不从历史清理指令自动恢复复验或删除。 |
| `infra.tooling` | 2026-12-17T12:22:26Z | 在 /home/jlq/project 执行 ./compiler-env buddy-dev 进入 Buddy-MLIR 0.1.11 本地源码开发环境，buddy-build 增量构建，./compiler-env buddy-mlir 保留发布包。Buddy 复用 LLVM 24 SDK，支持 Python 图优化、C++ Pass、CPU 降级与调试。原版转置融合后默认向量化有数值错误，候选修复仅在隔离目录验证，见 .compilers/buddy-dev/README.md。 | BuddyGraph 在 WSL 直接使用项目专属的 Python 与 LLVM/MLIR 依赖，环境入口见 README 的 D0。 | 需要重跑旧论文实验时，先查看现有实验记录与编译器快照，并按目标实验配置路径、依赖和硬件版本。 |
| `skills.mcp` | 2026-07-18T16:41:09Z | 完成 PersonalOS 仓库迁移对齐：GitHub 已将项目从 QcRoaming/PersonalOS-v1 重命名为 QcRoaming/PersonalOS，origin、ROUTES、README、START_HERE、AGENTS 与便携 Skill 均已更新到新权威地址。 | 在真实文本窗口和语音窗口验证导入触发、会话选择、触发点截断与覆盖级别。 | 重启 Codex CLI 或 VS Code Codex 扩展，并在真实文本/语音窗口、第二账号和第二设备完成端到端验收。 |
| `learning.inference` | 2026-07-10 | 从 Transformers baseline 进入 vLLM 源码调试；框架学习尚未形成已验证的端到端修改实验。 | 准备建立可断点进入 Qwen/Transformers 模型和量化层的最小推理脚本。 | 固定一个可运行的 Transformers text-generation baseline，并验证 Qwen3.5 环境。 |
| `markets.ai_infrastructure` | 2026-07-10 | 已完成 AI → 存储 → 半导体 → 光模块/CPO → 电力与基础设施的初步讨论；当前没有明确持续任务，支线暂停。 | — | 只有在用户重新激活本支线并明确市场、风险偏好和分析范围后再建立任务。 |

## Recovery Rule

1. Read PERSONAL.md and ROUTES.md.
2. Select exactly one lane; read only that lane and declared dependency sections.
3. Treat the newest remote commit as canonical; do not infer current state from chat memory.
4. Read KNOWLEDGE.md only for an explicit cross-domain learning review.
5. Read EXPERIMENTS.md or its registry entry only when experiment evidence is relevant.
