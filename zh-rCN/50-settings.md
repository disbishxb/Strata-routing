# 50 · 设置

> 范围：`feature/settings/` 下的 15 个设置文件（`ApiPage.kt` 见 `95`）。
> 设置的读写实现见 `52`，设置模型与 `Zoned`/`ActionLayout` 见 `15`，主题生成见 `10.3`，抽屉本体见 `10.2`，保险库实现见 `90`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 50.1 设置首页与页面分发

### `feature/settings/SettingsScreen.kt` · 27886 B
- 入口：`AppShell.Screen()` 在 `Route.Settings` 与 `Route.Customize(tab)` 时调用，参数带首屏设置、`SettingsRepository`、root 状态、当前活动目录、返回与打开保险库回调；定制路由另传 `startPage`/`startTab`，直接落到工具栏页的对应标签。
- 流程：`rememberSaveable` 持有当前页，两个 `AnimatedVisibility` 在首页与子页之间淡入淡出；直接进入时返回键交回外层，否则先清空当前页；一个 `when` 把 `SettingsPage` 枚举（20 项，各带标题、图标与 `Tint.PRIMARY`/`SECONDARY`/`TERTIARY`/`NEUTRAL` 色调）映射到具体页面，并注入 `SettingsActions`、起始标签页、回收站、保险库与 root 回调。
- 流程：首页搜索框非空时列出命中页（同时滤掉插件用 `isSettingsPageHidden` 隐藏的页），为空时先放 `SupportCard` 再按 `settings_home_look`、`settings_home_files`、`settings_home_system` 三组列入口；每行摘要由 `summary()` 按设置拼成，如主题 + 种子 + 文字比例、视图 + 密度、底栏与快捷按钮数、左右窗格起始位置。
- 产出：全部写入经 `SettingsActions` 回到仓库（`editAppearance`/`editList`/`editBehavior`/`editOperations`/`editBackup`/`editSecurity`/`editEditor`/`editReader`/`editActions`，其余整体写入走 `run`），页面本身不碰存储也不缓存设置；搜索索引是“标题 + 页面名 + 关键词”并叠一份英文串，查询时折叠波斯语字符、去掉零宽连接符，逐词全部命中才返回，空结果给单独提示，命中项仍可继续进入原页面。

## 50.2 通用页面

### `feature/settings/ContributorWallCanvas.kt` · 22669 B
- 入口：`ContributorsSection` 把打乱后的贡献者交给它绘制；点击头像或底部聚焦信息条回传选中者。
- 流程：按人数用 `contributorWallGeometry` 生成六边形坐标；初始缩放 1.5，`awaitEachGesture` 支持拖动与双指缩放（0.6–3 倍），拖动越界用弹性阻尼，松手交给 `settleContributorWall` 做惯性滑动与边界回弹；画布铺主题主色径向光晕，头像用 `graphicsLayer` 按 `wallBubbleTransform` 向边缘压缩缩小，离中心最近的头像描边高亮；右上角按需显示回到中心与全屏按钮，底部聚焦信息条显示最近贡献者的头像、姓名、@login 与图标；全屏用 `Dialog` 承载同一画布并放大头像；全屏或缩放状态下点击头像只打开详情弹窗，不退出全屏、也不重置缩放。
- 产出：可拖动、缩放、全屏的蜂巢头像墙与聚焦信息；`AuthorAvatar` 从 assets 解码本地头像，失败显示首字母，头像与名单随 assets 打包，不访问网络。

### `feature/settings/ContributorWallEdgeFade.kt` · 2631 B
- 入口：`ContributorWallCanvas` 在画布修饰符上调用 `wallEdgeFade()`。
- 流程：用 `drawWithCache` 生成横向与纵向渐变，`BlendMode.DstIn` 在离屏层上把四边渐隐；边缘较窄时把渐变条裁到淡出宽度加 2 像素以避免角落变淡。
- 产出：蜂巢墙四周的柔和淡出遮罩。

### `feature/settings/ContributorWallGeometry.kt` · 4440 B
- 入口：画布布局与手势算法调用。
- 流程：按人数算环半径，六边形网格按环距离与角度排序，成对取外圈位置避免人数不足一整圈时偏斜；同时计算 `fitScale`、`panLimit`、以双指中心为锚的缩放、越界阻尼与还原、以及把位置与缩放一同压缩的边缘气泡变换。
- 产出：蜂巢中心点、内容尺寸与全部几何/阻尼函数。

### `feature/settings/ContributorWallMotion.kt` · 2695 B
- 入口：`ContributorWallCanvas` 松手后启动的协程。
- 流程：`settleContributorWall` 让横纵两轴分别做衰减滑动，越界时改用弹簧回弹；`WallVelocityHandoff` 只保留 40 ms 内紧跟抬指的速度，双指变单指时把剩余惯性交给后续拖动。
- 产出：自然的惯性滚动与边界回弹动画。

### `feature/settings/ContributorsSection.kt` · 7195 B
- 入口：`AboutPage` 在版本、许可证、设备与组件清单之后调用。
- 流程：从 `assets/github_contributors.json` 读取贡献者（login/name/profileUrl/本地头像路径/贡献次数），打乱后交给 `ContributorWallCanvas`；标题旁人数徽章与内部蜂窝画布保留原圆角矩形外壳；点击头像弹 `ExpressiveDialog`，内容仍为大头像、@login 与贡献次数，贡献次数改用同色胶囊，确认按钮用 `ButtonDefaults.shapes()` 的圆角按钮以系统意图打开 GitHub 主页。
- 产出：关于页底部的贡献者区；无数据时整段隐藏。

### `feature/settings/SettingsPages.kt` · 61196 B
- 入口：`SettingsScreen` 的 `when` 逐页分发；每页接收设置快照、`SettingsActions` 与返回回调，只做取值与呈现，副标题与分组标题都取自资源。
- 流程：列表页顶部复用 `ThemePreview`，布局组设 `ViewMode`、`UiDensity`（走 `setUiDensity`）与文件名换行，文件组管隐藏文件、扩展名、文件夹优先、`SortBy` 与降序，其后是缩略图/APK 图标组与日期、大小、`DateStyle`、`SizeUnits`、24 小时制组；行为页给启动位置入口（跳 `StartLocationPage`）、窗格模式步进卡、双击返回退出、点图标即选中与任务期间常亮。
- 流程：操作页设 `ConflictChoice`（ASK/KEEP_BOTH/OVERWRITE/SKIP，对话框里带 `photo (1).jpg` 式示例）、保留修改时间、默认进回收站、自动清理天数（0 为从不）、打开回收站链接，以及备份开关与时间戳；阅读器只设 `ReaderTheme`、阅读常亮，并把“忘记阅读位置”做成一次性动作，触发后原地换成已完成的说明；编辑器主题从 `assets/textmate/themes.json` 解析且首项为跟随应用，清单只在进页时读一次、解析失败就退化为只有跟随应用，字号滑杆外还有行号、固定行号、当前行、括号、缩进参考与空白符，输入组管 `EditorPrefs.TAB_WIDTHS`、自动缩进、自动闭合、换行与符号栏，滚动组管粘性滚动、双指缩放、光标动画与常亮，字号与 Tab 宽度都按整数提交。
- 流程：应用页用 `InstallAccess.probe` 与 `policyOf(...).resolve` 算各后端可用性与生效策略，`InstallBackend.Root`/`Shizuku`/`Dhizuku` 先授权成功才落盘，后端可用性随相关开关与优先级变化重新探测，优先级列表用上下按钮重排并即时落盘，第三方安装器带包名，APK 提取目录与命名模板各用一个单行对话框；权限页的 root 开关先经 `RootManager.request` 再决定落盘，失败即回滚，Shizuku 与 Dhizuku 走各自 `ensurePermission`；打开方式页把 `OpenTarget.BuiltIn`/`App` 按扩展名列出并逐条删除，无扩展名单独一行，无记录时给空态说明；备份页用 `BackupLocations.exportFolder` 选目录（活动目录或 `DIRECTORY_DOWNLOADS`），以 UTF-8 文本导出、列出最近若干份、经文件选择器导入（限 `MAX_BYTES`）且二次确认，重置全部设置同样确认，读取失败换成错误提示。
- 产出：关于页给版本、AGPL 许可、设备与组件清单（组件清单含 LocalSend / Apache-2.0 致谢），底部挂 `ContributorsSection` 展示贡献者，应用图标按 192 像素取一次，安装后端的标签、图标与未启用提示都由同一处扩展函数提供；`TextSettingDialog`（单行输入）与 `PriorityList`（带上下箭头的排序卡）补齐剩余交互，空列表与空摘要都有对应文案，这些页合起来覆盖了除外观、工具栏、安全、支持之外的全部设置项。

## 50.3 外观、工具栏与分区编辑

### `feature/settings/AppearancePage.kt` · 18684 B
- 入口：设置首页的外观入口；读 `settings.appearance`，写一律经 `act.appearance`。
- 流程：主题组给 `ThemeMode.SYSTEM`/`LIGHT`/`DARK` 三段选择，纯黑在浅色下禁用；壁纸取色以 `StrataColors.wallpaperAvailable` 为前提，不可用时开关禁用并说明所需系统版本；种子色板用 `StrataColors.generate` 现算三色圆盘，自定义色走 `ColorPickerDialog` 并补不透明 alpha，选任一色板即关闭壁纸取色，其后是 `ThemeStyle` chips 与 `ContrastLevel`。
- 流程：文字比例滑杆夹在 `AppearancePrefs.MIN_TEXT_SCALE..MAX_TEXT_SCALE` 内，按当前值反算样例字号、松手才提交；圆角为 `CornerStyle` 分段单选，`IconShape` 用真实文件夹图标预览，彩色图标开关影响列表着色；动画方案为 `MotionStyle`，另设触感与音效，音效开启后才出现“静音下也响”。
- 产出：只落 `AppearancePrefs`，落到主题时由 `StrataTheme` 据此重建 colorScheme、Density、Shapes 与 MotionScheme；`ThemePreview` 用 `KindPalette` 与 `Formatters` 把当前图标形状、彩色图标、扩展名、日期与大小格式渲染成一张模拟文件列表，供上述开关实时预览，示例路径与文件名都是固定假数据。

### `feature/settings/ToolbarPage.kt` · 19353 B
- 入口：设置首页的工具栏入口，或 `Route.Customize` 直接带 `startTab` 进来；`ToolbarTab` 分底栏、选择栏、长按菜单三页，顶部用 `ConnectedChoice` 切换、内容用 `AnimatedContent` 缩放淡入。
- 流程：本地 `layout` 跟随 `settings.actions` 同步，写回时先记 `pending` 再经 `act.actions` 提交，避免回写造成的跳动；每页由预览、一行容量说明、`ZoneEditor` 与底部重置按钮组成，重置只影响当前页那份布局，恢复的是该页对应的默认 `Zoned`。
- 流程：分区容量是 `ActionLayout.BROWSE_SLOTS`（6）、`SELECTION_SLOTS`（5）、`QUICK_SLOTS`（4），`barStyles` 给“栏内 / 更多或菜单 / 隐藏”三区各自的造型与色调，`zoneButtons` 按所在区给出移入、移出、隐藏动作；动作被挤出时用 snackbar 报出名单并说明容量，行间说明文字给出本页槽位上限。
- 产出：`ActionLayout`（`browse`/`selection`/`sheet` 三个 `Zoned`）持久化；预览实时跟随编辑中的分区，图标与标签直接取自动作枚举，条件动作半透明，选择栏预览额外加关闭项与计数，长按菜单预览按 `SheetGroup` 显示条目数与隐藏数，快捷区为空时给占位文案。

### `feature/settings/ZoneEditor.kt` · 23032 B
- 入口：`ToolbarPage` 三页与 `DrawerBoxPage` 共用；参数为 `Zoned`、每区容量、`ZoneStyle`、每区 `ZoneButton`、标签/图标/提示映射、滚动状态、预览与变更回调、溢出回调。
- 流程：`Zoned` 是若干区、每区一串枚举，摊平后成为 `ZoneSlot.Header`/`Item` 序列；容量由 caps 给出，超限时把末项推到下一区且不挤掉正在拖的项，重排先经 `dropAt`/`moveTo` 再溢出，最后以新 `Zoned` 提交，并经 `onPreview` 让上方预览同步。
- 流程：长按整行或拖右侧手柄起拖（`detectDragGesturesAfterLongPress` 与手柄上的即时拖动并存），按中心点换算插入位，跨区发 `ToggleOn`、同区只发 `SegmentTick`，松手发 `Confirm` 提交并对被挤出项回调；靠近上下边缘按帧自动滚动，滚动位移计入拖动偏移，使长列表也能跨区拖放。
- 产出：自定义 `Layout` 按摊平顺序算目标位置，未拖动行用 `Animatable` 弹性归位、拖动行抬高；分区头显示标题、计数/容量与小格进度条，空区以虚线占位、插入位所属区取该位置之前最后一个分区头；行抬起时放大、微转并混入主色，图标在 `MorphShape` 里按区形状变形并缓慢旋转，行高按 key 缓存、滚动后仍能正确落位；每行以 `stateDescription` 报所在区并提供上移/下移 `CustomAccessibilityAction`，减少动态时位移直接落位。

## 50.4 安全、支持、抽屉盒与启动位置

### `feature/settings/SecurityPages.kt` · 13711 B
- 入口：安全页与语言页；安全页接收设置、act 与打开保险库回调。
- 流程：应用锁开启前先用 `DeviceAuth.lockAvailability` 判定 `AuthAvailability.READY`/`NOT_ENROLLED`/`UNAVAILABLE`，就绪时 `AppLock.authStarted` 后再认证，`AuthResult.Success` 才 `turnedOn`、落盘并放 `UiSound.LOCK`；另有 `LockDelay`（与保险库共用同一组档位）、立即锁定，`SecureScreen.ignoredBySystem` 检测到系统忽略遮罩时在脚注说明，可用性在每次开启时重新判定。
- 流程：`VaultStore.State.NONE` 时只给创建入口；已创建则显示状态（已锁，或已解锁并给出文件数与占用）、打开保险库、生物识别开关（未解锁先弹解锁框）、上锁延迟、立即上锁、改密码与删除，对话框在创建、先解锁再启用生物识别、改密码、删除之间切换，改密码与删除都需再次确认，完成后刷新摘要并提示。
- 产出：语言页列出 `AppLanguage.SYSTEM` 与内置语言并标出当前项，点击即调 `AppLocales.set` 并立即生效；波斯历开关写在列表设置里，说明文字用波斯语 locale 加太阳历生成真实样例日期；系统语言在 Android 13 以下另有脚注提醒。

### `feature/settings/SupportPage.kt` · 9708 B
- 入口：设置首页置顶的 `SupportCard` 与支持页本身。
- 流程：先给说明正文；第一组把 `Donation` 里的收款地址以等宽可选中文本列出，右侧按钮写剪贴板并 snackbar 反馈；第二组给说明文字与二维码按钮，缺说明时留空白占位，复制与二维码互不影响，地址只做展示、不直接跳转。
- 产出：二维码由 `QrCode.generate` 现生成位图，放进 `ExpressiveDialog` 展示，`QrCode.saveToGallery` 保存到相册并分成功/失败提示；本页不写任何设置，也不改托盘或通知。

### `feature/settings/DrawerBoxPage.kt` · 6837 B
- 入口：设置首页的抽屉盒入口；把 `DrawerBoxEntry` 列表转成两区 `Zoned`（已放回 / 已收纳）。
- 流程：走同一个 `ZoneEditor`，容量不限，每行只给一个方向按钮（`MoveToInbox` 收纳或 `Outbox` 放回），拖动与按钮都会改布局，变更立即经 IO 协程写 `repo.setDrawerBox`，回写时用 pending 防止跳动，两组内都保留相对顺序，重置走同一条提交路径。
- 产出：布局持久化并可一键恢复 `DrawerBoxEntry.defaults()`；`DrawerComponent` 各档（语言、命令、应用、取色、签名、插件、语法、抽屉盒）都有固定图标，空分组显示各自占位文案，抽屉据此生成工具链接。

### `feature/settings/StartLocationPage.kt` · 8911 B
- 入口：行为页的“起始位置”链接进入，参数带当前活动目录。
- 流程：左右窗格各一组，点开后在 `StartFolder.HOME`/`LAST`/`CUSTOM` 之间选择，选自定义时弹单行对话框填路径，可一键填入当前活动目录，选定即写回、没有独立的保存按钮；`applyPane` 分别写 `leftStart`/`leftPath` 与 `rightStart`/`rightPath`，路径留空时按自定义项显示。
- 流程（窗格模式）：窗格模式是 `SettingsGroupScope.stepper` 行——模式名在尾侧、下方叠着上下箭头，点击整行或箭头即经 `SettingsActions.paneMode` 在 SINGLE/DUAL/TRIPLE 间切换，值写进 DataStore 的 `pane_mode`，文件浏览器从设置流里取到新模式。
- 产出：`describeStart` 把单窗格设置还原成文字摘要，未单独设置时回落到全局起始位置，路径过长时摘要省略显示，行为页与设置首页共用这段摘要。

## 50.5 组件

### `feature/settings/SettingsComponents.kt` · 19857 B
- 入口：全部设置页的骨架与条目构件。
- 流程：`SettingsPageScaffold` 用可折叠的 `LargeFlexibleTopAppBar`（标题、可选副标题、动作区、snackbar）包一层纵向滚动列；`SettingsGroup` 收集条目后按 `ListItemDefaults.segmentedShapes` 切成首尾圆角的分段列表，可带组标题与脚注，空组直接不渲染；副标题在折叠前显示、折叠后只留标题。
- 流程：`switch`、`link`、`custom`、`choice`、`pick`、`slider` 都是组作用域扩展，统一走 `SegmentedListItem` 与 `settingColors`；`ConnectedChoice` 用 `ButtonGroupDefaults` 的连体 `ToggleButton` 做单选，`pick` 弹可滚动单选对话框，`slider` 只在松手时提交，可带数值标签与自定义预览区。
- 产出：`SettingIcon` 用 `MaterialShapes.Cookie9Sided` 形状加色调容器，`Tint` 五档映射到主题容器色；`SettingNote` 提供脚注式说明；各页只描述自己的内容，骨架、图标底、分段形状与色调都由本文件统一，分组标题用 `titleSmall` 并带标题语义，动作区与 snackbar 都可选，组内条目按顺序取分段形状，`item` 是唯一的底层入口。

## 50.6 说明
本册页面只负责把设置项映射到 `SettingsActions`，真正的读写、默认值与迁移在 `52` 的 `SettingsRepository`；`SettingsPage` 与 `ToolbarTab` 是页面分发的唯一依据，接入新页面时要在枚举、首页分组、搜索条目与 `when` 中同时登记。外观类页面只写偏好，主题计算与生效在 `10.3`；工具栏与抽屉盒共用 `ZoneEditor` 与 `Zoned` 分区模型，模型定义与编解码在 `15`；文件 API 页（`ApiPage.kt`，含应用策略搜索与厂商后台弹窗权限行）在 `95` 说明；本册不重复枚举定义与存储细节。

## 50.7 工具栏“选择”页签闪退修复（v2.3.0）

- `core/model/ActionLayout.kt`：`DEFAULT_SELECTION` 的 `AUDIO_TAGS` 误加成了第四个分区，`ZoneEditor` 访问分区时越界导致“选择”页签闪退；现改回固定三区，将 `AUDIO_TAGS` 放入隐藏区。
