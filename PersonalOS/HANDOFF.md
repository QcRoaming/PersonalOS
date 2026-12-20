# PersonalOS Handoff

> Generated recovery packet. The owning lane files remain authoritative.

## Resume Anchor

- Canonical repository: `QcRoaming/PersonalOS`
- Repository subdirectory: `PersonalOS`
- Main lane: `research.kernel_aware_gemm`
- State watermark: 2026-12-20T12:14:32Z
- Latest successful registered experiment: `thesis.chapter6_contract_space_validation`
- Experiment completed at: `2026-07-24T06:03:58Z`

## Recent Lane State

| Lane | Last activity | Checkpoint | Doing | Next |
|---|---|---|---|---|
| `thesis.writing` | 2026-12-20T12:14:32Z | 根据 review (10) 修订复核，保留第7、20条原方案，其余24条通过。补齐第21条式（3-4）及算法3-1的判定输入，修正第4章选包计分和同分规则、第23条入口符号与打包要求漏检，实验说明及数据包同步更正表号A-10。 | 论文阅读版110页和印刷版120页已重编，两版各13页文字变化。补充12项变异单列，修订前均被接纳，修订后全部拒绝并定位；原30项不变。此次未增加矩阵性能测量。 | 第7条历史访问日期、第20条章首统述按用户要求暂保留。中英文摘要保持同步，沿用修订复核报告定位证据。 |
| `infra.tooling` | 2026-12-17T12:22:26Z | 在 /home/jlq/project 执行 ./compiler-env buddy-dev 进入 Buddy-MLIR 0.1.11 本地源码开发环境，buddy-build 增量构建，./compiler-env buddy-mlir 保留发布包。Buddy 复用 LLVM 24 SDK，支持 Python 图优化、C++ Pass、CPU 降级与调试。原版转置融合后默认向量化有数值错误，候选修复仅在隔离目录验证，见 .compilers/buddy-dev/README.md。 | BuddyGraph 在 WSL 直接使用项目专属的 Python 与 LLVM/MLIR 依赖，环境入口见 README 的 D0。 | 需要重跑旧论文实验时，先查看现有实验记录与编译器快照，并按目标实验配置路径、依赖和硬件版本。 |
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
