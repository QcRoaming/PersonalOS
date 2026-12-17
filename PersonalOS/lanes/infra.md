---
id: infra.tooling
title: Development and Experiment Infrastructure
role: supporting
priority: P1
status: active
version: 14
updated_at: 2026-12-17
keywords: Docker|WSL|Conda|CUDA|torch|torchvision|container|容器|artifact|依赖|环境|QEMU|网络|代理|只读
imports: none
last_activity_at: 2026-12-17T11:01:34Z
---

# Goal

维护可复现、可调试且不会因环境漂移阻塞研究与学习的开发基础设施。

# Current Checkpoint

WSL /home/jlq/project 下 Buddy-MLIR、IREE、TileLang、Triton 的独立环境均已验证，入口 ./compiler-env，见 COMPILERS.md。Buddy-MLIR 0.1.11 的图优化、Transform 分块和 x86 汇编生成可用。原生源码开发尚缺构建依赖，未切换现有环境。

# Verified Milestones

- 已成功加载并运行过 Transform Dialect/Buddy-MLIR 相关 Docker 镜像和容器。
- 已确认论文核心 CPU 实验不刚需 GPU；不复现 Case Study 1 时无需下载对应模型。
- 已处理过失败 `docker load` 造成的 containerd blob/metadata 不一致，并认识到破坏性清理前必须先 `docker export`/`docker cp` 备份。
- 已在 nature-skills 目录创建虚拟环境并安装部分 MCP server requirements。
- 已掌握容器文件复制、tar.xz 解压和环境清理等基础操作。

# Doing

- BuddyGraph 在 WSL 直接使用项目专属的 Python 与 LLVM/MLIR 依赖，环境入口见 README 的 D0。
- 论文以 /home/jlq/project/thesis 为准。绘图使用 nwputhesis/figures-src 下的图源和数据。

# Next

1. 需要重跑旧论文实验时，先查看现有实验记录与编译器快照，并按目标实验配置路径、依赖和硬件版本。
2. 保留 BuddyGraph 的本机工具链目录，清缓存时避开 ~/.cache/buddygraph。

# Current Blockers

- 旧论文实验脚本可能引用已删除的 `/buddy-mlir`。重跑相关实验前需要单独配置路径和工具链。
- nature-skills 的 Chrome CDP 代理端口 3456 尚未完成端到端验证，自动下载能力可能不可用。

# Decisions

- 研究环境、推理环境和 Skill/MCP 环境必须分开，不在同一个 Python 环境中混装。
- 重要容器先备份再清理；不执行无法恢复的 Docker 重置操作。
- 环境状态使用“最后验证时间”表述，避免把历史运行状态误当成当前事实。

# Last-known Environment

| Area | Last-known state | Confidence |
|---|---|---|
| Host | Windows + WSL Ubuntu + Docker Desktop | confirmed |
| Transform artifact | 包含 MLIR/LLVM、Python、TensorFlow、BaCO；CPU-only 可进行核心复现 | confirmed from artifact discussion |
| Docker Desktop | 2026-12-17 清空容器、镜像、卷和构建缓存后已停止。旧 Buddy-MLIR 项目与挂载已删除，新部署独立运行于 WSL | confirmed |
| 本机编译器 | 2026-12-17 在 /home/jlq/project 使用 ./compiler-env。Buddy 专用 LLVM 与项目专用 CUDA 工具位于 .compilers，清理时保留目录 | confirmed |
| BuddyGraph | WSL 本机使用 `~/.cache/buddygraph/llvm/build` 和同一缓存目录下的 venv、deps、llvm-cmake-relocated | confirmed |
| Qwen environment | 2026-12-17 已清理旧项目和专用环境 | confirmed |
| nature-skills | venv requirements 已部分安装；CDP 未验证 | confirmed historical state |

# Recent Evidence

- 2026-12-17T11:01:34Z — Buddy 默认使用 wheel。临时指向 frontend/Python 可运行 permute 和 matmul 融合。自定义 C++ Pass 可用配套 mlir-opt 加载并将标准 IR 传给 buddy-opt，同一插件直接加载到发布版 buddy-opt 缺少 mlir::Pass 符号。CMake 找到 LLVM/MLIR 24 后在 flatc 缺失处停止，系统也缺 FlatBuffers、NUMA 开发包。
- 2026-12-17T10:55:48Z — 四个环境的依赖检查及示例均通过。Buddy 通过 PyTorch 到 TOSA 和 CPU 向量化矩阵乘法测试。IREE 通过 CPU、CUDA 和 ONNX 导入测试。TileLang 和 Triton 用 PyTorch 2.14.1+cu126 在 GTX 1650 上运行加法内核，结果与 CPU 逐项一致。仅验证本机示例，未全量源码构建。
- 2026-12-17T10:55:48Z — artifact: /home/jlq/project/COMPILERS.md
- 2026-12-17T10:00:37Z — WSL 根文件系统已用量从 123.09 GiB 降到 28.63 GiB。docker system df 的镜像、容器、卷、构建缓存均为 0。已卸载旧项目的残留绑定挂载，保留 Docker Desktop 程序。
- 2026-12-17T10:00:37Z — BuddyGraph 独立保留上游 LLVM/MLIR 工具、头文件、库和 198 个 Python 绑定文件。Release 和 Debug 的 CMake 配置完成，已有构建的 14 项 lit 测试全部通过。
- 2026-12-17T10:00:37Z — 正文使用 6 幅 Visio 和 13 幅 Python 图。已清理旧稿及交付 ZIP 内的过期图件，保留非图片材料与实验数据。阅读版 105 页、印刷版 114 页均编译通过，make check 和 make check-data 通过。旧稿不再具备独立配图。
- 2026-12-17T10:00:37Z — artifact: /home/jlq/project/thesis/nwputhesis/figures-src/README.md
- 2026-12-17T10:00:37Z — artifact: /home/jlq/project/buddygraph/README.md
- 2026-12-05T10:01:28Z — 项目使用 Ubuntu Python 3.12 + uv venv 与项目内 Ubuntu 原生绘图工具。锁记录均已用于干净目录重建。单栏、双栏各 14 图，合计 112 个 PDF、SVG 与 300/600 DPI PNG 通过批量校验。SVG 编辑回写与自定义 CSV 入口通过，系统 LLVM 18 和 Buddy-MLIR 21 的二进制校验和及 MLIR smoke test 前后一致。实验输入是合成测试数据。
