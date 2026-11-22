# Aeon's End Digital Demo

An unofficial digital demo of *Aeon's End*. One player controls two different Mages against one Nemesis.

Online demo: [Play Aeon's End Digital](https://aeons-end-demo.xiaoas.xyz/).

## 中文

### Windows 10/11：Electron 桌面客户端

从项目维护者提供的分享渠道获取 `Aeons-End-Digital-Windows-x64.zip`，完整解压后双击 `AeonsEnd.exe`。GitHub 的源码压缩包不包含这个已构建的 Electron 客户端。替换新版文件时保留同目录下的 `profile/` 文件夹，以保留本地存档。

客户端主菜单的 **Check for Updates** 目前只是约 1 秒的演示动画，不会联网检查或下载更新。更新桌面客户端请获取新版完整压缩包。

### Windows 7：CMD 浏览器启动器

1. 下载并解压 [friend-preview 分支项目压缩包](https://github.com/gcwoody/aeons-end-project/archive/refs/heads/friend-preview.zip)。
2. 打开 `windows-cmd-launcher` 文件夹，双击其中的 `Play Aeon's End Demo.cmd`。
3. 启动器最多用 3 秒连接 GitHub 并读取更新清单。无法及时连接时，如果本地网页和图片文件完整，就跳过更新并使用本地版本；连接成功后只下载缺少或内容变化的游戏文件。
4. 游戏会在浏览器中打开。游玩期间保持 CMD 窗口开启；关闭窗口会停止本地游戏服务。

启动器兼容旧版 PowerShell，不需要安装 Node.js 或 npm。游戏从本地读取图片；存档保存在当前浏览器中。CMD、PowerShell 脚本和更新清单集中放在 `windows-cmd-launcher` 文件夹中。若启动文件已过时，请从 `friend-preview` 分支下载该文件夹中的新版文件并替换。

目录调整发布后，旧版启动器仍会查询旧位置的更新清单。已有玩家第一次需要下载新版完整压缩包并从新目录启动；之后再使用新版 CMD 增量更新。

## English

### Windows 10/11: Electron desktop client

Get the `Aeons-End-Digital-Windows-x64.zip` package from the project maintainer's distribution channel, extract it, then double-click `AeonsEnd.exe`. The GitHub source archive does not contain the built Electron client. Preserve the `profile/` folder beside the executable when replacing the package to keep local saves.

The main-menu **Check for Updates** button currently plays a roughly one-second demo animation. It does not connect to an update server or download files. Get the latest complete package to update the desktop client.

### Windows 7: CMD browser launcher

1. Download and extract the [friend-preview branch archive](https://github.com/gcwoody/aeons-end-project/archive/refs/heads/friend-preview.zip).
2. Open the `windows-cmd-launcher` folder and double-click `Play Aeon's End Demo.cmd`.
3. The launcher spends up to 3 seconds connecting to GitHub and reading the update manifest. If it cannot connect in time, it starts the local copy when the required game files are present. When connected, it downloads only missing or changed game files.
4. The game opens in your browser. Keep the CMD window open while playing; closing it stops the local game server.

The launcher supports older PowerShell versions and does not require Node.js or npm. Images load from local files; saves remain in the browser. The CMD file, PowerShell scripts, and update manifest are grouped in `windows-cmd-launcher`. If an older launcher cannot update itself, replace the files in that folder with the latest versions from the `friend-preview` branch.

After this folder-layout change is published, older launchers will still look for the manifest at its previous path. Existing players need to download and launch the new complete archive once; subsequent updates can use the new CMD updater.
