# RyGT VR Renderer Cloud Builder

Builds `libSceVideoOut.prx` for [RyGT-Team/RyGT](https://github.com/RyGT-Team/RyGT) with OpenXR VR support (`-DRYGT_OPENXR_SDK`) on GitHub Actions (`windows-2022`), matching official Release flags (LLVM 23.1.3, ThinLTO + PGO, Discord RPC, statically linked OpenXR loader).

## Usage

Go to **Actions → Build RyGT VR Renderer → Run workflow** and optionally specify:
- `rygt_repo`: source repo (default `RyGT-Team/RyGT`)
- `rygt_ref`: commit SHA, branch (e.g. `development`), or tag
- `openxr_tag`: `KhronosGroup/OpenXR-SDK` tag (default `release-1.1.65`)

Download the `rygt-vr-libSceVideoOut-<sha>` artifact and replace `libs\libSceVideoOut.prx` in your local RyGT directory, then enable `SHADGT_VR=1` in `CUSA24769.RyGT.ini`.