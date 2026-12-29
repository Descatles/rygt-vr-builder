# RyGT VR Renderer Cloud Builder

Builds `libSceVideoOut.prx` for [RyGT-Team/RyGT](https://github.com/RyGT-Team/RyGT) with OpenXR VR support (`-DRYGT_OPENXR_SDK`) on GitHub Actions (`windows-2022`), matching official Release flags (LLVM 23.1.3, ThinLTO + PGO, Discord RPC, statically linked OpenXR loader).

📖 **中文更新与复编完整指南**：见 [`docs/UPDATE-GUIDE.md`](docs/UPDATE-GUIDE.md)

## Quick Start

> **无需同步本仓库代码**：本仓库不包含 RyGT 源码，每次运行工作流都会实时拉取你指定的 `rygt_repo` 与 `rygt_ref` 最新代码。

1. 打开 **Actions → Build RyGT VR Renderer → Run workflow**
2. 填写参数：
   - `rygt_repo`：源码仓库（默认 `RyGT-Team/RyGT`）
   - `rygt_ref`：Commit SHA、分支名（如 `development`）或 Release tag
   - `openxr_tag`：`KhronosGroup/OpenXR-SDK` tag（默认 `release-1.1.65`）
   - `parallel_jobs`：Ninja 并行线程数（默认 `4`）
3. 构建完成后下载 `rygt-vr-libSceVideoOut-<sha>` 产物，用其中的 `libSceVideoOut.prx` 替换本地 `RyGT\libs\libSceVideoOut.prx`，并在 `CUSA24769.RyGT.ini` 中启用 `SHADGT_VR=1`。