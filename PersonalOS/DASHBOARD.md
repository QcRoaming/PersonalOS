# PersonalOS Dashboard

> Generated view. Do not edit facts here; edit the owning lane and regenerate.

## Global

- Main lane: `research.kernel_aware_gemm`
- State watermark: 2026-12-29T15:02:39Z
- Canonical store: `private_git`
- Remote repository: `QcRoaming/PersonalOS`

## Lane Overview

| Lane | Role | Priority | Status | Last activity | Current checkpoint |
|---|---|---:|---|---|---|
| `research.kernel_aware_gemm` | main | P0 | active | 2026-12-27T09:20:55Z | 实验清理分窗口接续，原窗口预留给论文重构。 |
| `infra.tooling` | supporting | P1 | active | 2026-12-17T12:22:26Z | 在 /home/jlq/project 执行 ./compiler-env buddy-dev 进入 Buddy-MLIR 0.1.11 本地源码开发环境，buddy-build 增量构建，./compiler-env buddy-mlir 保留发布包。Buddy 复用 LLVM 24 SDK，支持 Python 图优化、C++ Pass、CPU 降级与调试。原版转置融合后默认向量化有数值错误，候选修复仅在隔离目录验证，见 .compilers/buddy-dev/README.md。 |
| `thesis.writing` | branch | P1 | active | 2026-12-29T15:02:39Z | T38 经主审通过，T38.1 完成实名及匿名预览各 141 页。D01 已依据 T38.1 实名稿独立制作答辩初稿，19 页主讲约 15 分钟，另 10 页备查。含备注的可编辑 PPTX、PDF、讲稿、24 题及参考回答、来源索引和含源文件的 ZIP 共六份成品已放入桌面交换目录。 |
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

1. 清理窗口先读 maintenance/20261227T0846Z/HANDOFF.md。沿用 ap01v 的回执，从 rva 复验继续；与论文重构隔离。

## Active Blockers

- learning.inference: 最近一次 Qwen3.5 import 链路出现 `torchvision::nms` 与 torch/torchvision 兼容问题；当前环境状态需要重新验证。
- infra.tooling: 旧论文实验脚本可能引用已删除的 `/buddy-mlir`。重跑相关实验前需要单独配置路径和工具链。
- research.kernel_aware_gemm: 当前覆盖单线程、行主序 f32 6x16 与 f64 6x8 两个 Haswell Contract，并完成 i7-10750H/i9-14900 两主机验证；任意 stride、更多后端 Contract、线程扩展和普遍跨主机泛化仍未验证。
- skills.mcp: 跨账号恢复仍需在第二个真实 ChatGPT 账号完成 GitHub 私有仓库授权和固定启动消息验收。
