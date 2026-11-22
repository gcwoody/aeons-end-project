# 本地版本更新与发布流程

只要改动要发布给玩家，就先读完本文件。它覆盖 GitHub、Vercel、本地 CMD 更新器、Electron 便携程序和分享压缩包。

## 当前更新机制

- **在线网页：** Vercel 部署的是 `aeons-end-ui/` 下的网页应用；该目录的 `vercel.json` 配置 SPA 路由。Vercel 的 Git 分支绑定和构建设置保存在项目后台，不由仓库保证。推送 `friend-preview` 后，要到 Vercel 确认部署使用了正确提交；未自动部署时按项目设置手动 redeploy。
- **Windows 7 CMD：** 启动相关源文件集中在 `windows-cmd-launcher/`。CMD 调用兼容旧版 PowerShell 的 `update-local-demo.ps1`，启动时最多用 3 秒读取 GitHub `friend-preview` 的 `windows-cmd-launcher/local-update-manifest.tsv`；超时或连接失败时，若本地网页和图片齐全，就启动本地版本。连接成功后按清单的文件大小和 SHA-256 只下载缺少或变化的文件。下载所需时间不包含在这 3 秒内。
- **更新清单：** `windows-cmd-launcher/local-update-manifest.tsv` 登记 `local-demo-site/`、图片资源和 `windows-cmd-launcher/play-local-demo.ps1`。由 `scripts/generate-local-update-manifest.mjs` 生成，不要手工修改。版本 2 含 UTC 构建时间，可避免较旧更新源覆盖较新的本地包。
- **启动引导文件：** CMD 和更新脚本本身不在增量清单中，以避免更新进程覆盖正在运行的文件。若改了 `windows-cmd-launcher/Play Aeon's End Demo.cmd` 或 `windows-cmd-launcher/update-local-demo.ps1`，玩家必须另外取得新版启动文件，通常随新版完整 ZIP 分享。
- **本次目录迁移：** 旧版 CMD 更新器仍从仓库根目录读取旧位置的清单，因此首次发布目录迁移时，既有玩家需要获取新版完整包并从新目录启动一次；之后即可通过新版 CMD 增量更新。
- **Windows 10/11 Electron：** `AeonsEnd.exe` 没有在线自更新。游戏主菜单的 **Check for Updates** 只播放约 1 秒演示动画，不连接 GitHub，也不下载文件。Electron 从 exe 旁边读取 `local-demo-site/` 和 `image-database/`；CMD 更新器可改写这些共用游戏文件，但会按 CMD 流程再打开浏览器，且不会更新 Electron exe。Electron 外壳、图标或主进程变化必须分发新 exe。玩家用新版包替换文件时要保留 `profile/` 才能保留本地存档。
- **ZIP 分发：** 执行打包生成的 ZIP 位于 `aeons-end-desktop/out/`，该目录被 Git 忽略，不会随源码推送。当前仓库没有自动发布 Release 资产的工作流；构建后仍需将 ZIP 单独分享（例如 QQ 群），或另行上传到 GitHub Release。

## 发布步骤

1. **确认发布内容。** 检查源码、规则和 UI 改动；确定这次是否改了 CMD 启动引导、Electron 主进程/图标，或只改了游戏网页与图片。
2. **构建并检查。** 按改动范围运行引擎测试、UI 类型检查和浏览器构建/回归。要制作可分享 Windows ZIP 时，从 `aeons-end-desktop/` 运行：

   ```powershell
   npm run package:share
   ```

   该命令依次重建 `local-demo-site/`、生成更新清单、构建 Windows x64 便携 Electron exe，并组装 `out/Aeons-End-Digital-Windows-x64.zip`。它当前每次都会重新执行 Electron Windows 打包。

3. **检查 ZIP 内容。** 解压到新的临时目录，确认根目录有 `AeonsEnd.exe`、`Play Aeon's End Demo.cmd`、`START-HERE.txt`、`local-demo-site/` 和 `image-database/`；`windows-cmd-launcher/` 中应有两个 PowerShell 脚本和更新清单。图片只应有一份，测试存档 `profile/` 不应进入包。
4. **冒烟启动。** 分别启动 Electron exe 和 CMD。确认主菜单、游戏界面、图片、保存/读取正常。CMD 需确认 3 秒超时回退逻辑与更新提示；Win7 PowerShell 2 兼容性要在 Win7 环境验证，不能仅凭 Win10/11 成功推断。
5. **发布网页和更新源。** 在 `friend-preview` 提交所需源码、最新 `local-demo-site/`、`windows-cmd-launcher/local-update-manifest.tsv` 及本次修改的脚本/文档，然后推送。CMD 更新器只读这个分支；只推源码而不推本地构建和清单，会让 CMD 玩家继续取得旧网页。确认 GitHub 分支指向目标提交，再确认 Vercel 实际部署成功。
6. **分发 Windows 包。** 将本次 ZIP 单独上传到玩家可下载的渠道。Electron 玩家需要新版包才能更新 exe；替换时提醒玩家保留自己的 `profile/`。如果只更新了启动引导文件，也要确保新版 CMD 和更新脚本随包发出。

## 日常迭代与发行的区别

- 开发验证优先使用 `aeons-end-desktop/` 下的 `npm run dev`，让 Electron 连接 Vite；不需要每次保存源码都打包 exe。
- Electron 解压包和 CMD 浏览器包读取的是静态 `local-demo-site/`。它们不会因源码编辑或按 F5 而自动重建；发行验证或给玩家更新前才重新生成本地构建。
- 只改主菜单的演示更新按钮，不代表实现了在线更新。若未来增加真正的 Electron 更新器，更新本节机制、README 和发布检查步骤。
