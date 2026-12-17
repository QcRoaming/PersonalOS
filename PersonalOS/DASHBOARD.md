# PersonalOS Dashboard

> Generated view. Do not edit facts here; edit the owning lane and regenerate.

## Global

- Main lane: `research.kernel_aware_gemm`
- State watermark: 2026-12-17T12:22:26Z
- Canonical store: `private_git`
- Remote repository: `QcRoaming/PersonalOS`

## Lane Overview

| Lane | Role | Priority | Status | Last activity | Current checkpoint |
|---|---|---:|---|---|---|
| `research.kernel_aware_gemm` | main | P0 | active | 2026-12-04T01:03:29Z | 本机分割完整图与独立复测已归档；降低短轴 Softmax 独立立题优先级。 |
| `infra.tooling` | supporting | P1 | active | 2026-12-17T12:22:26Z | 在 /home/jlq/project 执行 ./compiler-env buddy-dev 进入 Buddy-MLIR 0.1.11 本地源码开发环境，buddy-build 增量构建，./compiler-env buddy-mlir 保留发布包。Buddy 复用 LLVM 24 SDK，支持 Python 图优化、C++ Pass、CPU 降级与调试。原版转置融合后默认向量化有数值错误，候选修复仅在隔离目录验证，见 .compilers/buddy-dev/README.md。 |
| `thesis.writing` | branch | P1 | active | 2026-12-17T06:58:23Z | 在当前总稿第三章导语后原样放回 chapter3_admission_framework.pdf 作图 3-1，并补充读图说明，章首单页总览。取数图、接口事实图顺延为 3-2、3-3。第 3.4.2 节插入 chapter3_candidate_example.pdf 作图 3-4。 |
| `learning.inference` | independent | P2 | active | 2026-07-10 | 从 Transformers baseline 进入 vLLM 源码调试；框架学习尚未形成已验证的端到端修改实验。 |
| `skills.mcp` | supporting | P2 | active | 2026-07-18T16:41:09Z | 完成 PersonalOS 仓库迁移对齐：GitHub 已将项目从 QcRoaming/PersonalOS-v1 重命名为 QcRoaming/PersonalOS，origin、ROUTES、README、START_HERE、AGENTS 与便携 Skill 均已更新到新权威地址。 |
| `markets.ai_infrastructure` | independent | P3 | paused | 2026-07-10 | 已完成 AI → 存储 → 半导体 → 光模块/CPO → 电力与基础设施的初步讨论；当前没有明确持续任务，支线暂停。 |

## Experiment Registry

- Human-readable index: `EXPERIMENTS.md`
- Registered experiments: 22
- Fully available paths: 22/22
- Runner-maintained entries: 21/22
- Main-text eligible entries: 16/22
- Last refreshed: `2026-07-24T06:03:58Z`

## Conversation Archive

- Archived conversations: 0
- Latest archive: never
- Human-readable index: ARCHIVES.md

## Main-line Next Actions

1. 若扩展本机 MLIR 方向，先把实际 IREE 热点映射到 3×3 卷积并与 ORT 的同层同布局对照，验证编译可影响的开销。

## Active Blockers

- learning.inference: 最近一次 Qwen3.5 import 链路出现 `torchvision::nms` 与 torch/torchvision 兼容问题；当前环境状态需要重新验证。
- infra.tooling: 旧论文实验脚本可能引用已删除的 `/buddy-mlir`。重跑相关实验前需要单独配置路径和工具链。
- research.kernel_aware_gemm: 当前覆盖单线程、行主序 f32 6x16 与 f64 6x8 两个 Haswell Contract，并完成 i7-10750H/i9-14900 两主机验证；任意 stride、更多后端 Contract、线程扩展和普遍跨主机泛化仍未验证。
- skills.mcp: 跨账号恢复仍需在第二个真实 ChatGPT 账号完成 GitHub 私有仓库授权和固定启动消息验收。
