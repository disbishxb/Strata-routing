# 22 · 浏览器组件与拖拽

> 范围：`feature/explorer/components/` 与 `feature/explorer/dnd/` 全部文件。
> 浏览器状态、动作与 ViewModel 见 `20`，外壳与弹层宿主见 `10`，共享模型（`FileItem`、`ActionLayout`、`DropSpot`）见 `15`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 22.1 行、栏与底栏

### `feature/explorer/components/FileRow.kt` · 30508 B
- 入口：`PaneColumn` 在列表模式逐项渲染 `FileRow`、在网格模式渲染 `FileTile`；两者只差布局，参数集一致，都由窗格提供条目、选中态与四个回调。
- 状态：`selected` 来自窗格选区；`flashKey`/`flashPulses` 驱动定位后的闪烁；`showThumbnail` 在远程路径下被宿主关掉；`hasApkInDir` 决定 APK 用真实图标还是类型图标；`drop: DropLook` 与 `onDragStart` 由拖拽层注入，`DropLook.NONE` 表示不可放置。
- 流程：按下经 `MutableInteractionSource` 收集，行缩放 0.96、块缩放 0.95；点击、长按、拖拽三种手势统一交给 `fileGestures`，同时提供无障碍 `onClick`/`onLongClick`；`rememberFlash` 按 200/280 ms 进出一共脉冲 `flashDurationMs` 时长；图标区 `Leading` 按“选中勾选→缩略图→APK 图标→STGX 语法图标→类型色板”依次降级，STGX 命中时改用其色板与自定义图标。
- 细节：第二行由 `trailingInfo` 决定右端信息（软链标记、文件大小或留空），日期按 `ListPrefs` 的日期样式与 24 小时制格式化；名称受 `showExtensions`、`wrapNames` 与密度档位控制行数与字号。
- 产出：`onClick`/`onLongClick`/`onIconClick` 三个回调；`PaneColumn` 把点击解释为“选择中则切换、否则打开”，长按打开条目菜单，图标点击始终切换选中。

### `feature/explorer/components/ScrollProgressBars.kt` · 4845 B
- 入口：`FolderList`、`FolderGrid` 与归档 `EntryList` 把它覆盖在列表内容上。
- 流程：读取 `LazyListState.layoutInfo` 或 `LazyGridState.layoutInfo`，仅在条目数超过可见数时绘制纵向轨道与滑块，并把右侧拖动映射到 `scrollToItem`；`enabled` 为假时禁止拖动。
- 产出：无可拖动状态自有存储的纵向滚动条。

### `feature/explorer/components/PaneColumn.kt` · 33859 B
- 更新：全局加载（含应用自发/启动导航）在 0.5 秒阈值后同时显示路径卡片回旋动画、变形加载动画、遮罩与窗格顶部线性加载条；打开书签立即显示。窗格列表与网格在内容溢出时显示可拖动的纵向滚动条，加载期间禁用拖动。
- 更新：窗格加载超过一秒阻塞时，灰/白遮罩覆盖整个窗格（包括路径卡片圆角外区域），路径卡片在遮罩上方重绘，并在非启动加载时恢复圆形加载指示器；拖拽放置区同时移除。
- 入口：`ExplorerScreen` 为每个可见窗格各调一次，传入 `PaneState`、过滤后的 `visible`、活动态、根路径，以及 `onActivate`/`onUp`/`onOpen`/`onToggleSelect`/`onItemMenu`/`onJumpTo`/`onRefresh`。
- 流程：外层 `Box` 挂 `dropSpot("pane:n")` 整窗格投递区与高亮描边，按下先 `onActivate`；`PathHeader` 显示标题、`/sdcard` 友好路径、root 与只读徽标并支持长按跳转（不再显示加载圈）；列表体用 `AnimatedContent` 以路径为 key，前进/后退按方向横向滑入（RTL 取反），其余情况淡入淡出。窗格进入 `blocking` 时，内容区在浅色模式盖灰、深色模式盖白并居中显示 Expressive `LoadingIndicator`，路径头保持在上层，遮罩吞掉指针事件；同时拖拽链接被移除（`drag = null`，不注册窗格/行放置区），该窗格既不能被拖出也不能接受拖入。
- 列表：`FolderList` 用 `LazyColumn` 包在 `PullToRefreshBox` 里，首项是 `..` 的 `ParentRow`；滚动位置按目录记在 `scrollMemory`，进入新目录时按 `cameFrom` 预滚并闪一下来向条目；`reveal`/`revealSeq` 触发定位滚动加闪烁。`rememberDragLinks` 为每项生成 `DropLook`（目录给 `DropKind.FOLDER`）与 `start` 回调，后者按当前选中集决定拖动负载；行为设置可关闭长按拖动，或限制为仅已选项目可起拖。
- 流畅度：列表与网格的条目都不再挂 `animateItem`，去掉放置/淡入淡出布局动画，降低快速滚动时的每项动画开销；拖拽、闪烁与定位逻辑不变。
- 网格与空态：`FolderGrid` 用 `LazyVerticalGrid(GridCells.Adaptive(92.dp))` 复刻同一套闪烁、滚动与拖拽逻辑，父目录项换成方形的 `ParentTile`；`EmptyFolder` 对受限的 `Android/data` 给出 `ExpressiveEmptyState` 加本应用私有目录入口（点击即打开），其余错误与空目录各用一套插画与色调。

### `feature/explorer/components/ExplorerBottomBar.kt` · 20293 B
- 入口：`ExplorerScreen` 的 `bottomBar`，把选区数、前进/后退可用性、剪贴板计数与是否移动、窗格模式与是否中间窗格、远程/项目/保险库/回收站标记，以及 `browse`/`selection` 两套 `Zoned<Action>` 布局一起传入；回调集中为 `BottomBarActions`。
- 流程：`FlexibleBottomAppBar` 内用 `AnimatedContent` 按 `selectionCount > 0` 在浏览态与选择态之间上下滑动切换；整条底栏还接住上滑手势，累计位移超过 48 dp 即打开书签。
- 浏览态：按 `browse.zones[0]` 依次渲染按钮，粘贴按钮带角标且仅在剪贴板非空时出现，新建按钮弹 `ExpressiveMenu`；其余动作先过 `available(context)`；`zones[1]` 收进“更多”菜单并追加清空剪贴板与自定义工具栏，`BrowseAction.EXIT` 调用 `onExit` 回调。
- 选择态与产出：`SelectionActions` 显示计数与全部取消，多窗格下复制/移动换成 `DirectionalAction`（角标箭头指出去向，RTL 取反），中间窗格例外：保持普通按钮，目标由 `PaneTransferSlider` 选择；新增的 `transferEnabled` 在传输目标阻塞时把复制/移动置灰，`canSwap` 在三窗格的中间窗格或交换目标阻塞时禁用交换，三窗格边缘的文案点名中间窗格；组件只做枚举到回调的映射，不直接操作文件，菜单开合等局部状态留在内部。

### `feature/explorer/components/PaneTransferSlider.kt` · 6295 B
- 入口：中间窗格发起复制或移动时，`ExplorerScreen` 在底栏上方显示它，接收移动标志、`onCancel` 与 `onPick(Pane)`。
- 流程：外层胶囊里是一条带左右窗格名的轨道和居中的圆形滑块；滑块用 `detectDragGestures` 拖动，越过可移动距离的 42% 即回调 `Pane.LEFT` 或 `Pane.RIGHT`。
- 细节：没有回弹动画，因为操作即时开始；只有拖动在阈值内结束才回到中心，取消或短距离拖动不产生副作用。

## 22.2 菜单、对话框与浮层

### `feature/explorer/components/ItemActionSheet.kt` · 15861 B
- 入口：长按条目后由 `ExplorerScreen` 以 `Dialog.ItemSheet` 打开，参数是条目、`ItemActions`、`smaliFolder` 与 `Zoned<SheetAction>` 布局。
- 流程：先由条目属性合成 `SheetContext`（是否文件、是否本地、可编辑、可解包、APK、JAR、smali 目录、符号链接、保险库），再用 `available` 过滤两段布局；`SheetAction` 逐个映射为 `SheetEntry`（图标、文案、回调），已加密文件把加密切换为解密，非本地条目不给缩略图。
- 产出：`ModalBottomSheet` 内是头部（图标或缩略图、名称、类型、大小、日期、可选调参按钮）、主操作横排、按 `SheetGroup` 分组的四列宫格，底部固定删除按钮；所有点击只回调 `ItemActions`，由 `ExplorerScreen` 转给 ViewModel 或打开器。

### `feature/explorer/components/ExplorerDialogs.kt` · 17690 B
- 入口：新建文件夹/文件、重命名、跳转路径、删除、排序以及无法访问的外部文件这类基础输入与详情框；`InputDialog` 与 `ConfirmDialog` 也被书签、归档、文件选择器等模块复用。
- 流程：`InputDialog` 自动聚焦并唤出键盘，`InputSelection` 决定初始选区（末尾、全选、只选主名，靠 `baseNameEnd` 找最后一个点），确认前裁掉首尾空白并拒绝空串；`ConfirmDialog` 是最小确认框。
- 删除：`DeleteDialog` 用 `ExpressiveDialog`，勾选移入回收站时切到回收站插画与主色，取消勾选则换成永久删除的警示插画、错误色与额外警告，`onConfirm(toRecycleBin)` 带回最终选择。
- 排序：`SortSheet` 是底部弹层，`SortBy` 四枚 chip、升降序、目录优先、显示隐藏；传入 `SortScope` 时追加“排序应用于”单选项组（所有文件夹、此窗格——仅多窗格或已选中时显示——仅此文件夹），`onScope` 切换保存作用域，`onChange` 直接回传新的 `SortOrder`。
- 外部文件访问：`IncomingAccessDialog` 作为详情弹层，按 `IncomingIssue` 显示对应原因说明，在可选的文本块中展示文件路径，并且只给出该问题可用的操作：`HIDDEN` 保存副本，`PROTECTED` 使用 Shizuku 或 root，`PRIVATE` 授予 root，`UNREACHABLE` 仅关闭。

### `feature/explorer/components/ToolDialogs.kt` · 34815 B
- 入口：压缩、解压口令、加密、建软链、拆分、合并等工具对话框，以及共享的 `PasswordField`。
- 流程：`CreateArchiveDialog` 维护格式、压缩级别、密码、加密文件名、逐个压缩与分卷方式等本地状态，随 `ArchiveFormat` 的能力实时禁用不支持项并给出提示；确认前把分卷文本解析成字节、按格式补扩展名，产出 `ArchiveOptions` 与 `independent`。
- 校验：`SplitDialog` 用 `FileSplitter.parseSize`、`partCount`、`partNames` 预估段数并预览首末文件名，任何不合法都落成一条错误提示且禁用确认；`MergeDialog` 用 `NaturalOrder` 排序、可上下移动，全为 PDF 时可在“拼接页面”和“拼接字节”之间切换并据此改写建议名，输出名再用 `FsUtil.uniqueName` 避开已有文件，与分片同名或已被占用都判为错误。
- 口令与链接：`PasswordDialog`/`EncryptDialog` 复用 `PasswordField`（可见性切换、密码键盘、IME Done 直接提交），加密框要求两次输入一致并展示改名预览；`CreateLinkDialog` 单条目可改链接名与目标、多条只选父目录，产出 `LinkRequest` 列表；父目录不再自动带入另一窗格，右侧箭头弹出 `LinkParentChoice` 菜单（左窗格与右窗格目录）。

### `feature/explorer/components/TransferDialog.kt` · 7282 B
- 入口：复制或移动前检测到同名冲突时由 `ExplorerScreen` 依据 `transferPrompt` 打开；改名冲突由同文件的 `RenameConflictDialog` 承担。
- 流程：显示冲突数量与目标目录，多条时用等宽字体列出前六项；冲突策略三选一（保留两者、替换、跳过），默认保留两者，确认按钮文案随 `move` 在“移动”与“复制”之间切换。
- 产出：`onConfirm(Conflict)` 交给 `vm.confirmTransfer`；`RenameConflictDialog` 同构地回传 `SWAP`/`DELETE`/`BACKUP`。两者都只收集选择，不执行文件操作。

### `feature/explorer/components/ChecksumDialog.kt` · 6597 B
- 入口：条目菜单的“校验和”，由 `ExplorerScreen` 以 `Dialog.Checksum(item)` 打开。
- 流程：进入即在 IO 线程用 `Checksums.compute` 算出各算法摘要，未完成时显示进度圈与“计算中”；每行等宽显示并带复制按钮（走 `rememberTextClipboard`），底部校验框支持从剪贴板粘贴。
- 产出：输入归一化（去空格、转小写）后与各行比对，命中行标主色并提示“匹配某算法”，否则提示不匹配；纯查看，不改动文件。

### `feature/explorer/components/BatchRenameDialog.kt` · 13521 B
- 入口：选区批量重命名，参数带条目、历史规则与一个挂起 `preview` 函数，用于把规则算成 `RenamePlan`。
- 流程：以 `PreviewKey(规则, 编号顺序, 倒序)` 为键，停顿 120 ms 后调用 `preview`；表单含查找/替换（多条默认 `{P}_{1}{S}`）、变量 chip（`{P}` `{S}` `{1}` `{z1}` `{T}` `{E}`）、正则开关，以及仅在替换文本用到日期变量时出现的日期格式框；下面选择编号顺序与倒序。有历史规则时右上角可展开最近用过的规则并一键回填。
- 产出：全屏 `Dialog` 加 `Scaffold`，正文上半是 `Summary`（改动数、未变数、冲突数，出错或冲突时转错误色），下半是逐条“原→新”预览（无效、重复、已存在标红）；右上“重命名”仅在预览为最新且 `plan.canApply` 时可点，`onApply(plan, rule)` 交给 ViewModel 执行。`DialogSystemBarIcons` 让对话框的系统栏图标随明暗反转。

### `feature/explorer/components/BookmarksSheet.kt` · 14053 B
- 入口：工具栏书签按钮，或底栏上滑；参数是 `List<Bookmark>` 与 `BookmarkActions`。
- 流程：用 `Bookmarks.groups`/`inGroup` 按组分区，多组时插组头（默认组没有重命名与删除菜单）；每行点击打开，溢出菜单提供编辑、上移/下移（首末项隐藏）与删除；空列表显示 `ExpressiveEmptyState`，一个不带文字的带加号文件夹图标按钮打开系统 `ACTION_OPEN_DOCUMENT_TREE` 选择器以添加目录树书签，文字按钮把当前目录加为书签。目录树书签在 `BookmarkTrees.isAuthorized` 为假时以红字显示“需要重新授权目录”，点击该行改为请求目录树选择器（`onReauthorize`）而不是打开。
- 产出：编辑用 `BookmarkEditDialog`（名称、路径、分组，`FlowRow` 提供已有分组 chip），删除与改分组名复用 `ConfirmDialog`、`InputDialog`；结果经 `onUpdate`/`onMove`/`onDelete`/`onRenameGroup`/`onDeleteGroup` 回到 ViewModel 持久化。

### `feature/explorer/components/TaskOverlay.kt` · 3366 B
- 入口：`ExplorerScreen`、回收站、应用、归档等页面在任务态非空时渲染，数据是 `TaskState`（标题、详情、进度、是否不确定）。
- 流程：一个既不能取消也不能确认的 `AlertDialog`，标题为任务名，详情单行省略，进度用 `LinearWavyProgressIndicator`——不确定时走循环波浪，否则读 `fraction`。
- 产出：纯只读进度浮层；任务的起始、完成与收起都在持有 `TaskState` 的 ViewModel 侧，宿主页面另按设置决定是否常亮屏幕。

## 22.3 拖拽

### `feature/explorer/dnd/FileDrag.kt` · 11028 B
- 入口：`ExplorerScreen` 创建 `FileDragState` 并用 `LocalFileDrag` 下发；`PaneColumn`、`FileRow`/`FileTile` 通过 `dropSpot`/`dropAnchor` 注册放置区与吸附点，`dragHost` 挂在页面根 `Box`。
- 状态：`DragSession` 记录窗格、参与条目、主条目、指针 id 与起点矩形；`FileDragState` 暴露 `session`/`ghost`/`pointer`/`hover`/`landing`/`gulp`，内部持有 `spots`、`anchors`、`scrollers` 三张表以及 `onDrop`/`onSpring` 钩子。
- 流程：`begin` 记录起点并触发阈值震动；`move`/`retarget` 用 `DropRules.pick` 在命中区里取面积最小者（先目录行、后整窗格），目标变化才再震一次；`end` 有目标时生成 `Landing`（拖进目录时把 `gulp` 记到该 key）并回调 `onDrop`，无目标则回弹到起点；`spring` 由悬停计时器触发，转成 `onSpring` 的“切到该窗格并进入目录”。
- 手势：`fileGestures` 用一个 `awaitEachGesture` 合成点击、长按、拖拽——超时即长按，长按后越过 touchSlop 且 `onDragStart` 返回真才转入拖拽，同时向交互源发 Press/Release/Cancel 保住涟漪；`dragHost` 在 Initial 阶段接管指针，拖拽期间吞掉后续事件，异常中断时 `cancel` 复位。

### `feature/explorer/dnd/DragLayer.kt` · 12167 B
- 入口：`ExplorerScreen` 在内容之后调用 `DragLayer(drag) { host.positionInRoot() }`，以 `zIndex(20)` 浮在整个浏览器之上；`ghost` 为空时不渲染。
- 流程：落点按“已落地则用 `Landing` 点、悬停目录则向吸附点插值 38%、否则跟随指针”计算，用弹簧过渡（减少动态时 `snap`）；缩放随拖入目录降到 0.7、落地时 0.1 或 0.85，起拖时有一个轻微抬升，并按指针横向速度做 ±14° 倾斜、90 ms 后回正。
- 卡片：`GhostCard` 显示主条目图标与一行提示（多选显示数量、悬停目录显示目录名、整窗格提示“移到这里”），多选叠两张扇形偏转底板并在右上角放 `Cookie7Sided` 计数徽标；`GhostIcon` 用 `MorphPainter` 在 `Cookie9Sided` 与 `SoftBurst` 之间循环变形并旋转，减少动态时静止。
- 边缘滚动与收尾：指针进入某窗格上下 72 dp 且朝边缘方向越过 24 dp 时，按比例每帧最多滚 16 dp，滚动后重新 `retarget`；落地动画在 460 ms（进目录）或 380 ms 后清空 `ghost` 与 `landing`。

### `feature/explorer/dnd/DropVisuals.kt` · 5188 B
- 入口：`PaneColumn`、`FileRow`、`FileTile`、`ParentRow`/`ParentTile` 用 `DropLook` 描述自身是否为放置区、是否正被拖走、是否刚被吞入；`DropLook.NONE` 表示与拖拽无关。
- 流程：`rememberDropAnimation` 把 `hovered` 转成 0→1 的悬停量（弹簧，减少动态时 `snap`），`gulp` 变化时把缩放弹到 1.34 再回弹，悬停且存在 `onSpringOpen` 时跑满 `SPRING_OPEN_MS` 的环形进度再回调打开；产出的 `DropAnimation` 携带悬停、环、吞入、旋转四个状态，供光晕与缩放在同一帧里组合。
- 产出：`dropHaloBehind` 在组件背后画 `Circle→Cookie12Sided` 的变形光晕（按悬停量放大、0.28 透明度、慢速旋转），叠加环形进度弧，并按悬停与吞入量整体缩放；`DropHalo` 把光晕包在图标外，悬停过半时打上 `drop-target` 测试标签。

## 22.4 组件协作说明
三个 `dnd` 文件构成一条链：`FileDrag` 管会话与命中判定，`DragLayer` 管跟随指针的幽灵卡片与边缘滚动，`DropVisuals` 管放置区自身的光晕与吸附时序。`components` 只消费它们暴露的 `DropLook`、`FileDragState` 与回调，因此行、栏、网格三处拖拽表现一致；真正的文件移动由 `ExplorerScreen` 注入的 `onDrop` 交给 ViewModel 的 `dropInto` 执行，冲突再回到 `TransferDialog`。

## 22.x 快捷方式（v2.3.0）

- `feature/explorer/ExplorerScreen.kt`：长按菜单的快捷方式动作先弹出选项对话框，提供“桌面快捷方式”和“图标快捷方式（侧边栏书签）”；桌面快捷方式在小屏/小米设备上检查 MIUI 安装快捷方式 AppOps，未授权时提示并跳转权限设置；写入成功后 900 ms 检查 `pinnedShortcuts`，未固定时提示开启“桌面快捷方式”权限。
- `core/util/Shortcuts.kt` · 6584 B：使用 `ShortcutManagerCompat.requestPinShortcut` 并附带 `ShortcutResultReceiver` 回调，API 26 以下回退到旧版广播；`AndroidManifest.xml` 声明 `com.android.launcher.permission.INSTALL_SHORTCUT`。

## 22.y 快捷方式第三轮修正（v2.3.0）

- `core/util/Shortcuts.kt` · 9191 B：新增 `createIconShortcut`（API 25+ 用 `ShortcutManagerCompat.setDynamicShortcuts` 写入长按应用图标菜单的快捷方式，API 24 回退为仅桌面快捷方式）、`ShortcutIcon` 图标枚举、点击动作常量（打开/定位/文本编辑器/十六进制）与 `EXTRA_SHORTCUT_ACTION`；桌面快捷方式改用所选图标与动作。
- `feature/explorer/ExplorerScreen.kt`：快捷方式对话框改为选择类型（API 25+ 才显示“图标快捷方式/桌面快捷方式”）、点击动作和图标；新增 `res/drawable/ic_shortcut_*.xml` 图标资源。
- `MainActivity.kt` / `ui/AppShell.kt`：接收快捷方式动作，按打开/定位/文本编辑/十六进制路由。

## 22.z 快捷方式第四轮修正（v2.3.0）

- `core/util/Shortcuts.kt` · 11948 B：快捷方式可携带文件列表图标位图（`IconCompat.createWithBitmap`，旧版广播用 `EXTRA_SHORTCUT_ICON`）；`ShortcutIcon.FILE_KIND` 由 `ui/IconBitmap.kt` 的 `rememberTileIconBitmap` 将文件类型图标与配色渲染成位图；新增 `entries`/`remove`/`removeAll` 快捷方式管理接口。
- `feature/shortcuts/ShortcutsScreen.kt` · 7726 B：快捷方式管理页，列出图标快捷方式与桌面快捷方式，可逐条或全部删除。
- `feature/explorer/ExplorerScreen.kt`：快捷方式图标选择增加“文件/目录图标”，对话框增加“快捷方式管理”入口。
