# RyGT 新版本更新与 VR 渲染器云端复编指南

## 常见问题：每次出新版前，需要同步本仓库代码吗？

**不需要。**

本仓库**不是** `RyGT-Team/RyGT` 的 Fork，仓库里不保存任何 RyGT 源码，只有一个 GitHub Actions 构建脚本（`.github/workflows/build-rygt-vr.yml`）。  
每次点击 **Run workflow** 时，云端 Runner 都会**实时从 GitHub 拉取**你填写的 `rygt_repo` + `rygt_ref` 以及 `KhronosGroup/OpenXR-SDK` 最新代码进行编译。

仅在以下两种情况需要调整本仓库：
1. 上游大幅改动了 `ci/build-windows.ps1` 中 `-DSHADGT_RYTY_GPU=ON` 参数行导致工作流报错；
2. 未来官方 CI 正式内置了 OpenXR VR 支持（届时直接用官方包即可，不再需要本仓库）。

---

## 一、以后更新到 RyGT 新版本（完整步骤）

> **核心原则**：尽量让本地 RyGT 程序包版本与云端编译的 `libSceVideoOut.prx` 对应**同一个 commit**，避免启动器/其他 `.prx` 与渲染器版本不匹配。

### 第 1 步：确定目标版本的 Commit（推荐以官方最新 CI 包为准）

1. 打开官方 CI 页面：https://github.com/RyGT-Team/RyGT/actions/workflows/ci-package-release.yml
2. 点进最新一条绿勾（成功）的 `RyGT Release development build` 记录：
   - 在页面底部 **Artifacts** 下载 `ci-<40位commit>-renderer-<40位commit>`（解压得到 `RyGT-ci-xxxxxxxx.zip`）。
   - 记下这个 **40 位 commit SHA**（或前 8 位，如果是最新提交也可以直接填 `development`）。

> 也可以在命令行用 `gh` 直接看最新成功构建并下载：
> ```powershell
> gh run list -R RyGT-Team/RyGT -w ci-package-release.yml -s success -L 5
> gh run download <RUN_ID> -R RyGT-Team/RyGT -p "ci-*" -D C:\Games\GT7\_rygt_upgrade
> ```

---

### 第 2 步：在网页一键触发云端编译 VR 渲染器

1. 打开本仓库的 **Actions** 页：https://github.com/Descatles/rygt-vr-builder/actions/workflows/build-rygt-vr.yml
2. 点击右侧 **Run workflow**，填写参数：
   - **`rygt_repo`**：默认 `RyGT-Team/RyGT`（官方版本保持默认）
   - **`rygt_ref`**：粘贴第 1 步记下的 **40 位 commit SHA**（或保持默认 `development` 直接编最新；如果是正式 Release 也可填 tag 名如 `rygt-2027-xx-xx`）
   - **`openxr_tag`**：默认 `release-1.1.65`（通常无需改）
   - **`parallel_jobs`**：默认 `4`（如果遇到偶发内存不足可改 `2`）
3. 点击绿色的 **Run workflow**，等待约 **20–30 分钟**。
4. 构建变绿后，滑到页面最下方 **Artifacts**，下载 `rygt-vr-libSceVideoOut-<8位SHA>.zip`，解压得到：
   - `libSceVideoOut.prx`（已静态链接 OpenXR，内置 `xrWaitFrame`）
   - `BUILD-INFO.txt`（记录了源码 commit、OpenXR 版本和 SHA256）

> **命令行方式触发并等待下载（可选）**：
> ```powershell
> gh workflow run build-rygt-vr.yml -R Descatles/rygt-vr-builder -f rygt_ref=<40位commit或development>
> gh run list -R Descatles/rygt-vr-builder -L 3
> gh run watch <RUN_ID> -R Descatles/rygt-vr-builder --exit-status
> gh run download <RUN_ID> -R Descatles/rygt-vr-builder -D C:\Games\GT7\_rygt_vr_new
> ```

---

### 第 3 步：更新本地 `C:\Games\GT7\RyGT`

1. **退出游戏和启动器**（确保无 `RyGTLauncher.exe`、`Gran Turismo 7.exe`、`RyGTServer.exe` 运行）。
2. **先备份关键数据**（建议复制到 `C:\Games\GT7\_rygt_backup_<日期>\`）：
   - `C:\Games\GT7\RyGT\user\`（存档、画质、外设配置）
   - `C:\Games\GT7\RyGT\CUSA24769.RyGT.ini`
   - `C:\Games\GT7\RyGT\RyGT-Launcher.ini`
3. **覆盖官方新版程序包**：
   - 打开第 1 步下载的 `RyGT-ci-xxxxxxxx.zip`，点进内层 `RyGT-ci-xxxxxxxx\` 文件夹；
   - 把里面的全部文件和子目录解压覆盖到 `C:\Games\GT7\RyGT\`（注意不要多套一层文件夹）；
   - 你的 `user\`、`Modules & Fonts\`、`dlss\nvngx_*.dll`、`.ini`、`Toggle-ZhCN.ps1` 不会被覆盖。
4. **替换 VR 版渲染器**：
   - 将第 2 步下载的 `libSceVideoOut.prx` 覆盖到 `C:\Games\GT7\RyGT\libs\libSceVideoOut.prx`。
   - （可选）可先把官方非 VR 版 `libSceVideoOut.prx` 另存到 `libs\` **外面**的备份目录，方便排查问题时回退。

---

### 第 4 步：检查是否需要重新 `Set up` 与简体中文补丁

打开 `C:\Games\GT7\RyGT\RyGTLauncher.exe`：

- **如果首页主按钮依然是 `Play`**：说明新版没有改动转译器/游戏补丁，直接进游戏即可。
- **如果首页主按钮变成了 `Set up`**：
  1. 先点击 **`Set up`** 等待重新生成 `Gran Turismo 7.exe`；
  2. 完成后在 `C:\Games\GT7\RyGT\` 打开 PowerShell 重新应用简中补丁：
     ```powershell
     powershell -ExecutionPolicy Bypass -File .\Toggle-ZhCN.ps1
     ```
  3. 确认输出 `Simplified Chinese ENABLED` 且 `RyGT Gt7Update173.Current() = True`。

---

## 二、如何编译第三方 PR 或实验分支（例如 VR 优化分支）

如果你想尝鲜尚未合并进官方的 PR（例如 `flyingkangooroo/RyGT` 的 `feat/gt7-vr-speed`）：

1. 在 **Run workflow** 里填写：
   - **`rygt_repo`**：对方仓库，如 `flyingkangooroo/RyGT`
   - **`rygt_ref`**：对方分支名或 commit，如 `feat/gt7-vr-speed`
2. 构建完成后替换 `libs\libSceVideoOut.prx` 即可。
3. **注意**：如果该 PR 不仅改了 `renderer/`，还改了 `loader/`（启动器新开关）或 `core/libs/`（其他 `.prx`），只换 `libSceVideoOut.prx` 会缺少启动器上的新选项，但通常仍可在 `CUSA24769.RyGT.ini` 的 `Advanced` 里手填对应环境变量生效。

---

## 三、VR 开关与日常使用提示

- **开启 / 关闭 VR**：在 `RyGTLauncher.exe` → **Settings → Advanced** 勾选或取消勾选 `SHADGT_VR=1`（对应 `CUSA24769.RyGT.ini` 中的 `env=1|SHADGT_VR=1` / `env=0|SHADGT_VR=1`）。
- **启动顺序**：先连接头显并启动 **SteamVR**（或你设定的活动 OpenXR 运行时），再点启动器的 **Play**。
- **VR 细节调优**：在启动器 **Settings → Graphics → VR headset** 中可调节 `Car detail` 与 `Scenery detail`。
- **异常排查**：更新渲染器后如遇花屏或着色器异常，退出游戏后清空 `C:\Games\GT7\RyGT\shaders\` 目录内的缓存文件（保留空文件夹）再重进。