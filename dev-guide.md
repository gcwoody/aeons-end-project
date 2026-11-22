# 开发指南与项目地图

本文是新 AI 和开发者的快速入口：先了解项目各部分如何连接，再按目录找到该改的位置。规则易错点见 [game-rulings.md](game-rulings.md)，界面约定见 [ui/ui-guide.md](ui/ui-guide.md)。发布或更新本地包时，必须同时阅读 [本地版本更新与发布流程](aeons-end-desktop/RELEASE-MAINTENANCE.md)。

更新时间：2026-11-22

## 1. 项目如何运行

```text
aeons-end-engine（纯 TypeScript 规则与数据）
              ↓ @engine
aeons-end-ui（Vue 游戏界面、网页入口与 UI Gallery）
       ├── Vite 开发服务器 → 浏览器 / Electron 开发窗口
       ├── Vercel 网页部署
       └── local-demo-site（本地发行构建）+ image-database（图片）
                    ├── Windows 10/11：AeonsEnd.exe
                    └── Windows 7：CMD + 低版本 PowerShell → 浏览器
```

引擎是规则的唯一来源，原地更新一个 `GameState`；Vue 通过 `reactive()` 观察状态并采集玩家操作。Electron 发行程序是加载本地构建文件的桌面壳，不包含另一个规则引擎。Windows 7 的 CMD 更新器从 GitHub `friend-preview` 读取更新清单；Electron 主菜单的 **Check for Updates** 目前只是演示动画，没有联网更新功能。

## 2. 目录速查

| 目录/文件 | 用途 |
| --- | --- |
| `aeons-end-engine/src/data/wave*/` | 按 Wave 保存卡牌、Mage、Nemesis 和专属牌堆数据 |
| `aeons-end-engine/src/engine/` | 规则执行、决策恢复、牌区移动、伤害、抽牌等共享逻辑 |
| `aeons-end-engine/src/nemesis/` | Nemesis 专属开局、触发、子棋盘及回合规则 |
| `aeons-end-engine/src/types.ts`、`src/engine.ts` | 类型化规则/决策模型与引擎公共入口 |
| `aeons-end-engine/src/tests/` | 引擎规则回归测试 |
| `aeons-end-ui/src/components/` | Vue 页面和可复用界面组件 |
| `aeons-end-ui/src/game/` | 阶段协调、存档、主题、键盘操作和卡牌动效模块 |
| `aeons-end-ui/src/styles/`、`src/style.css` | 按职责拆分的样式；导入入口与顺序在 `style.css` |
| `aeons-end-ui/src/game/sub-board-layouts/` | Nemesis 子棋盘的坐标布局 JSON |
| `aeons-end-ui/tests/` | Playwright 浏览器交互回归 |
| `aeons-end-ui/src/components/UiGallery.vue` | 可重复查看界面状态和交互示例的 Gallery |
| `aeons-end-desktop/` | Electron 开发启动、主进程、图标与发行打包脚本 |
| `windows-cmd-launcher/` | Win7 CMD 启动器、PowerShell 启动/更新脚本、更新清单及旧兼容修复包 |
| `image-database/` | 游戏图片资源；本地发行包与两个启动器共用 |
| `local-demo-site/` | 生成的本地网页构建；CMD 增量更新器和打包 Electron 都读取它 |
| `scripts/` | 图片导入映射、CMD 更新清单等生成工具 |
| `documents/` | 卡牌文字、规则来源、勘误和 Wave 收集资料 |
| `design/wave9-plan.md` | Wave 9 接入状态；其他已完成的 Electron/图片托管方案不再保留 |
| `ui/` | UI 开发指南、子棋盘编辑 SOP 与历史截图；这是参考资料目录，源码在 `aeons-end-ui/` |
| `crop-images/` | 图片裁剪工具代码；不是游戏运行时的一部分 |

## 3. 规则和数据开发约定

- 卡牌、Mage、Nemesis 的规则优先用共享的 typed effects、triggers、conditions 和 pending decisions 表达。只有现有模型确实无法表达新机制时，才新增可复用引擎/UI 原语。
- Vue 只显示引擎提供的状态与合法候选，不复制费用、目标或规则判断。提交操作时仍由引擎校验。
- 不在公共流程里按单张卡牌 ID 写特例。新增内容前阅读 `documents/` 下对应资料，并检查同类数据与现有测试。
- 图片新增或改名后运行 `cd aeons-end-ui; npm run generate:images`；不要手改生成的 `aeons-end-ui/src/generated-image-imports.ts`。
- 当前玩法是一名玩家控制两位不同 Mage 对抗一名 Nemesis；其他玩家人数流程尚未实现。Wave 9 的具体接入状态以 `design/wave9-plan.md` 和实际注册数据为准。

## 4. 高频问题检查

### Main Phase 自动结束

新增任何合法 Main Phase 操作后，检查 `getMainPhaseActionHint()` / `canPlayerAct()` 是否识别它，且提示使用与实际操作相同的费用和合法性规则。需要考虑 Mage 能力、Nemesis 专属牌堆和 Sub-board 操作；优先使用通用规则能力，不按 Nemesis ID 补洞。

### 卡牌动作顺序

引擎可以先更新规则状态，界面再播放飞行动画；但后续效果、伤害、决策或回合切换若依赖卡牌到达，必须在规则效果队列中等待 `await_card_motions`。手动选择、自动选择和集体选择等分支都要检查。UI 动画队列本身不能阻止引擎继续结算。

卡牌移动必须沿用引擎记录的实体实例、起点、终点和共享 UI 队列。不能通过牌堆数量变化猜是哪张牌，也不能只按卡牌 ID 区分同名副本。具体动效入口见 [UI 指南的卡牌动效结构](ui/ui-guide.md#卡牌动效结构)。

### 效果来源与卡牌归属

嵌套效果要分别保留效果行动者、来源卡持有者和当前目标；`sourcePlayerId`、`sourceCardOwnerId` 与 `effectPlayerId` 不可互相替代。Nemesis 在场卡使用稳定实例 ID，不能把同名卡牌当成同一张。

规则边界、Reveal 补牌、实例记忆及其他裁定细节集中在 [game-rulings.md](game-rulings.md)，避免在此重复一套完整规则手册。

## 5. 本地开发与验证

浏览器热更新：

```powershell
cd aeons-end-ui
npm run dev
```

Electron 开发窗口（同时启动 Vite）：

```powershell
cd aeons-end-desktop
npm run dev
```

开发时让 Vite 进程保持运行，普通界面/引擎源代码修改会热更新或刷新渲染层。解压包里的 `AeonsEnd.exe` 读取旁边的 `local-demo-site/` 和 `image-database/`，不会直接读取源码；修改后需先重建本地网页，再重启打包客户端。**不要用打包 exe 代替日常迭代。**

常用检查命令：

```powershell
cd aeons-end-engine
npm test

cd ..\aeons-end-ui
npx vue-tsc --noEmit
npm run build
npm run test:e2e -- --workers=2
npm run test:ui-gallery
```

生产构建会生成图片导入映射。视觉改动优先更新 Gallery 示例；最终层级、裁切和动画效果应在目标桌面视口中检查。具体验收按任务范围选择，不要为单纯源码改动重打发行包。

## 6. 发布与本地更新

发布前必须阅读 `aeons-end-desktop/RELEASE-MAINTENANCE.md`。它记录 GitHub `friend-preview`、Vercel 检查、CMD 清单、Electron 便携程序、分享 ZIP 和存档保留等完整步骤。不要只推源码而漏掉本地网页构建或更新清单。
