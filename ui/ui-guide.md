# UI 开发指南

本文说明前端的结构、共用交互和必须遵守的布局/层级规则。`ui/` 存放界面参考文档和历史截图；实际 Vue 源码在 `aeons-end-ui/`。修改前先查共用组件与 UI Gallery，避免为相同交互另造一套实现。

UI Gallery：`http://127.0.0.1:5173/?ui-gallery=1`

更新时间：2026-11-22

## 1. 界面与规则的边界

- `aeons-end-engine/` 决定合法操作、候选目标、费用、效果顺序和等待玩家选择时的状态。
- Vue 负责呈现引擎状态、收集输入并调用引擎；不要在组件里重算游戏规则。
- 玩家选择要直接使用引擎提供的 `pendingDecision` 和候选项；提交时仍由引擎校验。
- 用户可见界面文字使用英文，代码标识符和注释使用英文；内部文档可以中文。
- 优先复用通用组件、CSS token 和现有 Gallery 示例。只有现有模式无法表达新交互时才增加通用 UI 原语。

## 2. 前端结构与常用组件

| 位置/组件 | 职责 |
| --- | --- |
| `aeons-end-ui/src/components/` | 主菜单、Setup、棋盘、决策、牌堆、Gallery 等 Vue 界面 |
| `aeons-end-ui/src/game/useGame.ts` | 连接玩家输入、引擎操作、阶段流程和动效等待 |
| `aeons-end-ui/src/game/card-motion-*.ts`、`card-zone-motion.ts` | 卡牌实体移动的捕获、投影、排队和临时显示 |
| `aeons-end-ui/src/game/useGameTheme.ts` | Sunforge、Obsidian、Random 的主题选择和本地记忆 |
| `aeons-end-ui/src/styles/`、`src/style.css` | 分职责样式与总导入入口；导入顺序会影响覆盖关系 |
| `CardSurface.vue`、`CardHoverPreview.vue` | 共用卡面/牌背和悬停预览；预览会 Teleport 到 `body`，默认支持滚轮缩放 |
| `ModalBase.vue`、`CardDecisionModal.vue` | 通用弹窗外壳和引擎决策到 UI 的映射 |
| `CardSelectionPanel.vue`、`LargeCardChoicePanel.vue` | 多选/排序选择和需要先读卡面的即时单选 |
| `HandCardRow.vue`、`ZoneScroller.vue`、`PileModal.vue` | 手牌排布、横向牌区滚动和牌堆查看 |
| `NemesisSubBoard.vue`、`SubBoardLayoutEditor.vue` | 按引擎状态显示子棋盘；Gallery 编辑器只标注坐标和显示尺寸 |
| `DamageFeedbackLayer.vue`、`GameThemeSwitcher.vue` | 页面级生命变化反馈和主题选择 |
| `UiGallery.vue` | 可重复检查组件、弹窗、卡牌状态和布局行为的可视目录 |

Sub-board JSON 位于 `aeons-end-ui/src/game/sub-board-layouts/<nemesis>/`。新增子棋盘时复用通用显示组件和 Gallery 编辑器；区域合法性和效果由引擎判定，坐标及 token 锚点留在布局 JSON。编辑操作见 [Sub Board Layout Editor SOP](sub-board-editor-sop.md)。

## 3. 视觉与布局约定

- 游戏 UI 使用统一的金色交互样式；新增按钮、悬停边线和弹窗优先沿用现有 class 与 CSS 变量，不重新引入蓝色通用样式。蓝色只保留给有规则含义的状态，例如 Recall 和 Charge。
- 桌面背景主题只有 **Sunforge**、**Obsidian** 和 **Random**。偏好保存在本地；Random 会在进入游戏时选择当局主题。新增主题时同步维护主题选择与 Gallery 展示。
- 精确颜色、圆角、卡牌比例、层级和动画参数以 `aeons-end-ui/src/styles/tokens.css` 为准。不要在多个组件中复制常量，也不要随意调整 `style.css` 的导入顺序。
- 卡牌面和牌背统一使用 `--card-aspect-ratio`、`--card-radius`。高亮应覆盖卡面、不改变卡牌尺寸；可滚动牌区要完整显示卡牌边缘，空间不足时滚动，不能用容器裁掉卡牌。
- 标准对话框优先使用 `ModalBase.vue`。弹窗表面、按钮、禁用态和遮罩应符合当前金色 UI；不要给普通弹窗重新加一整块不透明深蓝底色。
- 主要设计视口为桌面布局。检查正常游戏、空牌堆、牌区溢出、窄窗口和弹窗拖动状态；Electron 当前允许缩到 1024×700，至少确认缩小时关键内容仍可操作。

高亮候选使用共享 `.game-highlight` 及语义 class：由引擎筛选的候选在弹窗出现时就要可见，不能等悬停后才出现。Vue 不要重新计算候选费用、卡牌类型或合法区域。禁用项保留清晰的禁用态，不套用可操作目标高亮。

## 4. 卡牌完整显示、翻面和层级（重点）

以下约定用于避免卡牌被裁切、遮挡或在错误层级闪现：

1. **先找裁切来源。** 卡牌边缘或翻面被截断时，沿 DOM 祖先检查 `overflow: hidden/clip`、`transform`、`filter` 和 stacking context。仅提高卡片自己的 `z-index` 不能越过祖先层叠上下文或裁切边界。
2. **跨区域预览放页面层。** 悬停放大预览使用 `CardHoverPreview.vue`，它会挂到 `body`，避免被滚动区和棋盘区域裁切。新增页面级预览/飞行层时，复用 Teleport 和 `tokens.css` 中的层级，不要嵌在会裁切它的牌列里。
3. **翻面场景不要裁切。** 可翻面组件使用已有共享场景类（`mage-modal-flip-scene`、`setup-inspector-mat-scene`、`breach-flip-scene`）。翻面场景及其可见面不能设置会截断 3D 变换的 `overflow: hidden/clip`；若父级确实需要裁切静态内容，应把动画场景移出该父级或调整容器结构。
4. **活动翻面提升完整层级。** 交互中的翻面使用 `--z-flip-active`。同时检查弹窗/区域父级的 stacking context；需要覆盖邻近控件时提升正确的祖先或使用页面层，不要只给内部卡图不断叠加更大的数字。
5. **使用统一层级 token。** 全局浮层的 z-index 统一维护在 `tokens.css`。动画、帮助、决策、牌堆、预览、卡牌飞行和伤害反馈分别有既定层次；新增层前先检查现有顺序，并确认关闭、聚焦、滚动和动画结束后都能恢复。

如果一个弹窗里的卡片只在旋转到一半时被截断，必须同时检查旋转场景、弹窗面板、遮罩以及它们的祖先，不要只修正静止状态截图。

## 5. 交互与动效约定

### 游戏操作和目标提示

- 决策候选来自引擎。棋盘/市场目标与弹窗候选使用同一规则来源；颜色表示候选、选中、强制目标或可执行操作，不要让悬停成为唯一提示。
- 通用按钮和弹窗复用现有金色按钮样式及状态。蓝色 Recall/Charge 是语义色，不扩展成普通按钮主题。
- 所有重排卡牌或 token 的交互复用 `aeons-end-ui/src/game/usePointerReorder.ts`，使用 Pointer Events 和 pointer capture；松开、取消、窗口失焦或标签页隐藏时都要清理拖动状态。
- 主题切换、弹窗开关、键盘焦点和鼠标悬停等偏好/临时 UI 状态不要写进 `GameState`，除非它确实属于游戏规则或存档。

### 卡牌动效结构

引擎决定卡牌去向，并为每次实际移动记录实体实例、起点、终点和顺序。UI 按移动记录找来源与落点，再通过共享队列播放：

```text
引擎移动记录 → useGame 协调 → 捕获画面起点/终点 → policy 决定路线
             → card-motion-queue 串行播放 → 临时显示落地并等待完成
```

- 入口和模块索引见 `aeons-end-ui/src/game/card-motion-*.ts`、`card-zone-motion.ts`、`card-motion-queue.ts`、`card-motion-wait.ts` 与 `card-destroy-motion.ts`。
- 不通过动作前后牌堆数量猜测移动了哪张牌；同名副本使用稳定 `instanceId`。决策窗口里的卡牌通常是展示副本，不可误作实体飞行起点。
- 卡牌移动期间，按需保留原牌、牌堆数量/顶牌或目标静态卡面，防止提前出现、重复显示、闪回或空堆突然显牌。
- 若后续规则效果或阶段切换依赖卡牌到达，规则队列使用 `await_card_motions` 等待；仅让 UI 动画排队不能阻止引擎提前结算。
- 新增移动时覆盖手动、自动和批量分支；检查牌背/正面、可见来源、落地时机、撤销以及连续输入。禁止按单张卡牌 ID 增加通用动效特例。

## 6. Gallery、截图和验证

Gallery 使用真实共用组件，地址为 `http://127.0.0.1:5173/?ui-gallery=1`。新增通用决策、视觉状态、主题或布局模式时，补充可重复的 Gallery 示例；改动交互时检查对应 Playwright 用例。

`ui/screenshots/` 中的图片是历史参考，不保证反映当前页面。发生冲突时以当前组件、CSS token、Gallery 和游戏实际行为为准；需要留作当前视觉基线的截图应标注用途并更新。

浏览器开发使用 `cd aeons-end-ui; npm run dev`；Electron 热更新开发使用 `cd aeons-end-desktop; npm run dev`。打包 exe 读取旁边的静态文件，源码更改需先按 [发布维护流程](../aeons-end-desktop/RELEASE-MAINTENANCE.md) 重建后才会进入发行包。
