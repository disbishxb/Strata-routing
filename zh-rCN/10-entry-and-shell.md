# 10 · 入口与外壳

> 范围：`MainActivity.kt`、`StrataApp.kt`、`ui/` 全部、`core/sound/`、`core/security/AppLockPolicy.kt`、`feature/drawerbox/`。
> 设置页见 `50`，设置数据的读写见 `52`，共享模型见 `15`，保险库实现见 `90`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 10.1 进程与应用入口

### `StrataApp.kt` · 3418 B
- 入口：进程创建时系统实例化 `StrataApp`；`attachBaseContext` 先于 `onCreate` 执行。
- 流程：`attachBaseContext` 用 `AppLocales.wrap` 包装 base，并在有文本覆写或代码插件时套上 `PluginContext`；`onCreate` 按固定顺序初始化——重载 STGX 语法注册表、初始化 MTSX 词法目录、把 `DshzArchive.stagingRoot`、`GshzArchive.stagingRoot` 与 `ChmArchive.stagingRoot` 指向 `cacheDir`、安装应用语言（`AppLocales.install`）、重载插件运行时（`PluginRuntime.reload`）、设置 `Formatters` 的 locale、`Vault.init`、`HomeDir.ensure`（在 `files/home` 内建 sdcard 软链）、`PasswordStore.init`、`AppLock.track`、`RootManager.init`、`TaskBoard.init`、`SafFileSystem.appContext`，最后在 `runCatching` 中依次拉起 Shizuku、Dhizuku 和 `SoundPoolDevice`（预载音效并跟踪前台 Activity）。
- 产出：全局单例就绪；`newImageLoader` 给 Coil 装上视频帧、GIF/APNG、SVG 解码器以及 APK 图标 fetcher/keyer，全应用的图片请求都走这个 loader。

### `MainActivity.kt` · 10228 B
- 通知和悬浮窗通过启动或新 Intent 请求返回已有快传会话。
- 入口：LAUNCHER 启动，或被 `OpenFileActivity` 与各查看器 `activity-alias`（`VIEW`/`EDIT`/`SEND`/`SEND_MULTIPLE`，file/content 与常见 MIME）唤起；`attachBaseContext` 先套应用语言与插件文本上下文。
- 流程：`onCreate` 先装启动屏并开启 edge-to-edge，`DeviceAuth.attach` 绑定生物识别；创建 `SettingsRepository`，用 500 ms 超时取首帧设置；按设置加 `FLAG_SECURE`、应用 `AppLock`、按应用锁开关设置最近任务截图开关、写入波斯历与音效开关。随后解析意图并按组件别名决定模式：`VIEW`/`EDIT` 与 `SEND`/`SEND_MULTIPLE`（取 `EXTRA_STREAM` 首个 Uri）传入 `IncomingRequest`，`OpenFileActivity` 走定位、各查看器别名映射到 `IncomingMode`、`PdfViewerActivity`（及直接指向 MainActivity 的 PDF VIEW）转成 `ReaderSource`（file 路径或 content Uri）；每次解析递增序号，`onNewIntent` 用同一路径更新，复用中的 Activity 也能响应；仅 DEBUG 构建读取 `EXTRA_PATH` / `EXTRA_PATH_OTHER`。
- `setContent`：持续收集设置流；设置变化时同步安全标志、AppLock、音效与日历偏好；用 `StrataTheme`、`LocalUiDensity`、`LocalSettings` 提供全局环境；`Box` 内由 `AppLockGate` 包住 `AppShell`，上层叠加 `PluginSplashHost` 显示插件开屏。
- 产出：单一 Activity 承载整个 Compose 应用；`startActivityForResult` 先调用 `AppLock.leavingForResult`，避免跳去系统认证/选择器后被误判为离开而重新上锁。

## 10.2 路由、外壳与抽屉

### `ui/AppShell.kt` · 68275 B
- 监听快传导航事件，最小化时清空路由返回文件页，恢复时打开快传。
- 入口：`MainActivity` 在主题与锁屏门之后调用；参数带首屏设置、设置仓库、启动路径、外部 PDF `ReaderSource`、外部文件 Uri、`IncomingMode` 与递增序号。
- 流程：先检查存储权限——未授权时显示 `PermissionScreen`，但外部 PDF 例外，直接给只读 `PdfReaderScreen`。随后创建 `ExplorerViewModel`、`RouteStack`、抽屉状态、Snackbar、`TermuxViewModel` 与可保存状态容器；订阅浏览器的书签与存储列表供抽屉使用。
- 意图与生命周期：`LaunchedEffect` 分别处理外部 PDF（清栈后压入 `Route.Pdf(external = true)`）、启动路径（活动/非活动窗格）、外部文件（按序号与 `IncomingMode`：定位则清栈调 `locateIncoming`，图片/视频/音频/文本/Markdown 经 `IncomingContent.viewerItem` 物化后压对应路由或弹音乐面板）；回到 `Route.Files` 时触发 `refreshAll` 与 `checkRemoteEdits`；`ON_RESUME` 注册包安装/媒体挂载广播并刷新，`ON_PAUSE` 注销。
- 打开文件：`.stgx` 打开语法操作面板，`.strp` 打开插件包操作菜单（安装/查看插件包、作为压缩包查看、以文本打开、打开方式）；用户显式设置的打开默认值优先，其后依次是插件 `actions.open` 处理、代码插件的文件处理器（受限目录文件先经 `MediaFiles.readable` 复制）与 `OpenResolver.resolve` 决定的内置打开器（按 `Opener` 分发到 APK、分卷安装、归档、CHM 阅读器、编辑器、Markdown、NinePatch、Hex、图片、视频、音乐、字体、PDF、DEX、ARSC、数据库）或外部应用，失败时弹 `OpenWithDialog`。
- 导航：`RouteStack` 保存页面，`AnimatedContent` 按入栈顺序做左右滑动/淡入淡出；每个条目提供独立的 `ViewModelStore` 与 saveable 状态，出栈后清理。`BackHandler` 处理抽屉关闭与设置/回收站/搜索/APK 信息等页面的返回。抽屉内容用 `StrataDrawerContent`，回调统一走 `DrawerActions`（快捷目录、书签、存储、回收站、应用、设置、分享、保险库、插件菜单等）；插件菜单在打开 URL、Intent 或代码注册界面前先关闭抽屉，插件管理页（`Route.Plugins`）与插件界面（`Route.PluginScreen`）禁用侧边栏滑动手势。代码插件的共享事件流除打开插件界面或显示消息外，还把内置文件选取器请求与通知权限请求排入 `ActivityResult` 启动器并在结果返回后解析回调。
- 页面分发：`Screen()` 是一个大 `when`，把 `Route` 映射到具体屏幕，并注入设置、VM、动作回调；`Route.Files` 本身由常驻的 `ExplorerScreen` 承担，其余页面覆盖在它上面。v2.2 新增 `Route.Chm(path)`（CHM 阅读器）与 `Route.Ffmpeg(paths)`（由浏览器对本地媒体的 `onOpenFfmpeg` 压入）；v2.4 新增 `Route.QuickTransfer(folder)`，由 `Route.Share` 的“文件快传”入口压入 `QuickTransferScreen`。
- 弹层：`openDialog` 统一管理 STGX 安装/替换、插件包、APK 对话框、分卷安装、打开方式、签名、音乐、导入密钥；`InstallPolicy` 由 root 模式、root 安装、安装前验签三项设置合成。
- 产出：整个应用的路由、打开策略、弹层宿主与页面装配都在这里；它本身不实现文件操作，只把动作转交给各 feature 与 ViewModel。

### `ui/Incoming.kt` · 1535 B
- 入口：`MainActivity` 按组件别名得到 `IncomingMode`，`AppShell` 在收到外部文件时交给它物化，`ExplorerViewModel` 继续用 `IncomingFiles` 定位。
- 流程：`IncomingMode` 枚举定位/图片/视频/音频/文本/Markdown 六种打开方式；`IncomingContent.viewerItem` 对 `file` Uri 直接校验可读，对 `content` Uri 先用 `contentResolver.openInputStream` 复制到 `cache/incoming`，失败再经 `IncomingFiles.locate` 取本地路径并校验。
- 产出：供内置查看器直接使用的 `FileItem`，或 null 让调用方回退到定位文件。

### `ui/RouteStack.kt` · 1739 B
- 入口：`AppShell` 创建并持有 `RouteStack`，所有页面跳转都经 `push` / `replace` / `pop` / `clear`。
- 流程：`push` 遇到 `Route.Files` 时改为清空栈，其余情况追加 `RouteEntry`；每个 `RouteEntry` 生成自增 `key`，并自带 `ViewModelStore` 与默认工厂；`replace` 先弹出栈顶再推入；`pop` 移除栈顶；`clear` 清空。
- 产出：`top` / `route` 驱动 `AppShell` 的 `AnimatedContent`；条目被弹出后，`AppShell` 在 `onDispose` 中清掉它的 ViewModel 与 saveable 状态，栈空即回到文件页。

### `ui/drawer/StrataDrawer.kt` · 29431 B
- 抽屉顶部提供文件快传悬浮窗入口。
- 入口：`AppShell` 的 `ModalNavigationDrawer` 内容，接收根路径、root 模式、书签、远程存储、抽屉盒、开合状态和 `DrawerActions`。
- 流程：进入时按“减少动态效果”决定入场动画，各区块用 stagger 依次淡入/上浮。内容自上而下为：品牌标、存储用量卡（`StatFs` 算已用比例，波浪 gauge）、`Places` 六宫格（Download/Pictures/DCIM/Movies/Music/Documents，色相伴色来自 `TemperatureCache`）、书签横排、系统目录（`/`，root 模式下另有 `/data`、`/system`）、远程存储与 WiFi 分享、抽屉工具（按 `drawerBox` 中未收纳且未被插件隐藏的组件生成链接）、插件菜单（声明式快捷入口与代码插件菜单项）、保险库卡（观察 `VaultStore.State`）、底部回收站与设置按钮。
- 产出：只做展示与点击转发；所有动作回到 `DrawerActions`，由 `AppShell` 决定是跳页、切目录还是打开保险库。

### `ui/i18n/AppLocales.kt` · 3317 B
- 入口：`Application`/`Activity` 的 `attachBaseContext`、`StrataApp.onCreate`、设置页的语言切换。
- 流程：Android 13+ 直接读写系统 `LocaleManager.applicationLocales`；更低版本把语言 tag 存在 `SharedPreferences("strata_locale"/"tag")`，`wrap` 生成带 locale 的 `ConfigurationContext`，`applyTo` 更新 Application 的 resources；`install` 把 `AndroidStrings` 设为 `L10n` 的字符串源。
- 产出：全局字符串来源与语言持久化；`current`/`set` 供设置页读取当前语言、触发切换。

### `feature/drawerbox/DrawerBoxScreen.kt` · 7463 B
- 入口：从抽屉工具进入（`Route.DrawerBox`），参数带当前设置、打开/收纳回调。
- 流程：从 `settings.drawerBox` 过滤出 `stowed` 的组件，按组件名排序（顶部按钮切换升降序）；列表为空显示收纳箱空状态；每张卡片点击打开对应页面，右侧按钮把组件放回抽屉。
- 产出：`onOpen` / `onRelease` 回调给 `AppShell`，后者跳页或调用 `settingsRepo.toggleDrawerComponent(component, false)` 持久化。

## 10.3 主题与表现力组件

### `ui/theme/Theme.kt` · 8232 B
- 入口：`MainActivity` 用 `StrataTheme(appearance)` 包住整个应用。
- 流程：读取 `PluginRuntime.revision`，用 `PluginRuntime.appearance` 合并插件主题色与壁纸色开关；再按 `ThemeMode` 与系统深浅色决定 dark；`StrataColors.scheme` 在有壁纸色且系统支持时取动态色，否则由 seed、style、contrast 经 material-kolor 生成，纯黑模式再把 surface 系列压向黑色；同时构造文字缩放后的 `Density`、按圆角缩放生成的 `Shapes`、按 `MotionStyle` 选择的 `MotionScheme`（减少动态时全部 `snap`），并在关闭触感时提供空 `HapticFeedback`。
- 产出：`MaterialExpressiveTheme` 包裹内容，提供 `LocalAppearance`；状态栏/导航栏图标明暗随 dark 切换。

### `ui/theme/KindColors.kt` · 2445 B
- 入口：文件行、图标等需要按文件类型着色的组件调用 `KindPalette.colors`。
- 流程：`FileKind` 映射到固定色相（文件夹为 `null`）；`colorful` 关闭或色相为空时回退到中性容器色；否则用 `TonalPalette` 按深浅模式生成容器/内容两色，并分别按 `FileKind`、色相缓存。
- 产出：`KindColors(container, content)`，供 `FileRow`、抽屉等统一文件类型配色。

### `ui/theme/Shape.kt` · 1453 B
- 入口：主题构建与 `IconShape` 图标底。
- 流程：`strataShapes(scale)` 把所有 Material 形状按比例缩放并保证最小 2 dp；`IconShape.toShape()` 把设置里的图标形状枚举映射到圆角、圆形或 MaterialShapes 多边形。
- 产出：全局 `Shapes` 与图标底板形状。

### `ui/theme/Type.kt` · 1294 B
- 入口：主题与需要等宽文本的界面。
- 流程：`StrataTypography` 直接使用 Material 默认排版；`MonoTextStyle` 提供 13sp 等宽样式。
- 产出：全局排版对象与代码/路径文本样式。

### `ui/expressive/ExpressiveArt.kt` · 11509 B
- 入口：空状态、对话框、权限页等调用 `ExpressiveHero` / `ExpressiveEmptyState`。
- 流程：`Art` 枚举给出插画资源，`ArtTone.colors()` 按主题色算出深浅两色与容器色；`ExpressiveHero` 先用 `MorphingShape` 画循环变形的 MaterialShapes 背景，再叠三颗脉动星星，中间放插画/位图/图标，并做入场缩放与轻微浮动；插画用 `Duotone` 颜色矩阵染成主题双色调。
- 产出：统一的表现力插画组件；`ExpressiveEmptyState` 把插画、标题、说明和可选动作组合成空状态。

### `ui/expressive/ExpressiveDialog.kt` · 5237 B
- 入口：各功能的自定义对话框。
- 流程：用 `BasicAlertDialog` 包一层 `Surface`，按动画方案做 0.88→1 的缩放入场；可选播放提示音；顶部放 `ExpressiveHero`（插画/图标/位图），下面是标题、可滚动正文和 `FlowRow` 排列的取消/确认按钮。
- 产出：统一的对话框骨架，调用方只提供标题、正文与按钮。

### `ui/expressive/ExpressiveMenu.kt` · 2862 B
- 入口：长按菜单、溢出菜单等。
- 流程：把 `MenuEntry` 按组组织成 `DropdownMenuPopup`，每组用 `DropdownMenuGroup` 的分段形状，首/中/尾项分别套用对应角形状，可带前置图标和说明文字。
- 产出：分组式下拉菜单。

### `ui/expressive/MorphShape.kt` · 7730 B
- 入口：表现力插画、加载器与图标底。
- 流程：`PolygonMorph` 用 `Morph` 在两种 `RoundedPolygon` 间插值，按边界等比缩放、旋转后画到路径；`MorphShape` 把它变成 Compose `Shape`，`MorphPainter` 供 Canvas 直接画；`MorphLoader` 在 `LoaderShapes.cycle` 的七个形状间循环变形并旋转，减少动态时停在中间帧。
- 产出：可复用的形状变形与加载动画。

### `ui/ActionIcons.kt` · 7691 B
- 入口：浏览器工具栏、选择菜单、条目动作面板。
- 流程：三个扩展属性把 `BrowseAction`（含 `EXIT`）、`SelectionAction`、`SheetAction` 枚举逐一映射为 Material 图标。
- 产出：动作到图标的唯一映射，UI 只引用枚举。

### `ui/Bidi.kt` · 1066 B
- 入口：RTL 语言下的路径、文件名、代码片段显示。
- 流程：`Bidi.isolate` 用 Unicode 隔离符包住文本；`isolated()` 仅在 RTL 布局时隔离；`TextStyle.asPath()` 强制 LTR 并把对齐改到右/左，`asName()` 让方向跟随内容。
- 产出：双向文本的显示辅助。

### `ui/TextClipboard.kt` · 1121 B
- 入口：需要复制/读取文本的界面。
- 流程：`rememberTextClipboard` 取 `LocalClipboard` 与协程作用域；`setText` 以纯文本写入剪贴板，`readText` 异步取第一条文本并回调（空则回空串）。
- 产出：Compose 友好的剪贴板封装。

### `ui/LocalUiDensity.kt` · 319 B
- 入口：`MainActivity` 在主题内提供。
- 流程：声明 `LocalUiDensity` 与 `LocalSettings` 两个 `staticCompositionLocalOf`，默认值分别为 `UiDensity.DEFAULT` 和空设置。
- 产出：全局可读取的界面密度与设置快照。

### `ui/SheetStates.kt` · 715 B
- 入口：各底部弹层。
- 流程：`rememberSheetState(skipPartiallyExpanded)` 创建初始隐藏、默认只允许 Hidden/Expanded 的 `SheetState`。
- 产出：统一的底部弹层状态。

## 10.4 应用锁与生物识别

### `core/security/AppLockPolicy.kt` · 1749 B
- 入口：`AppLock` 的所有状态变更都委托给它。
- 流程：`configure` 记录启用状态与延迟，冷启动首次启用时直接锁定；`hidden(now)` 记录离开时间（认证中、已锁或已有记录时忽略）；`shown(now)` 计算离开时长，超过延迟且不是“去系统界面拿结果后 5 分钟内返回”就锁定；`lockNow` / `turnedOn` 强制切换；`authStarted` / `authFinished` 在认证期间暂停判定，成功则清空离开记录。
- 产出：纯状态机，不依赖 Android，可单测。

### `ui/security/AppLock.kt` · 3538 B
- 入口：`StrataApp` 调用 `track`，`MainActivity` 在设置变化时调用 `apply`。
- 流程：`apply` 把启用状态、锁定延迟、保险库延迟写进策略；`track` 注册 Activity 生命周期回调，用启动中的 Activity 计数判断前后台——从 0 变 1 调 `shown()`，归 0 且非配置变更调 `hidden()`；`hidden` 同时启动保险库定时器，`shown` 取消定时器并在离开超过延迟时锁库；`leavingForResult` 标记“去外部界面”，`lockVault` 在后台线程调用 `Vault.store.lock()`。
- 产出：`locked` StateFlow 驱动 `AppLockGate`；保险库会随后台停留时间自动上锁。

### `ui/security/DeviceAuth.kt` · 4755 B
- 入口：锁屏、保险库解锁等需要认证的界面。
- 流程：`DeviceAuth.current` 可被测试/插件替换；默认 `Biometrics` 在 `attach` 时创建 `BiometricPrompt`；`lockAvailability` 用弱生物识别或设备凭据判断，`cryptoAvailability` 仅 Android 9+ 且强生物识别可用；`authenticate` 组装标题、副标题、负按钮和可选 `Cipher`，把系统回调归一成 `Success` / `Canceled` / `UsePassword` / `Failed(lockedOut)`。
- 产出：统一的认证入口与结果类型。

### `ui/security/LockScreen.kt` · 7208 B
- 入口：`AppLockGate` 包住应用内容，`AppLock.locked` 为真时覆盖锁屏。
- 流程：`LockScreen` 先查可用性；可用则在 Activity RESUMED 后自动发起认证，也可点“解锁”重试；成功调用 `AppLock.authFinished(true)` 并播放解锁音，失败显示错误并保持锁定；不可用时只提供“关闭应用锁”按钮；返回键把任务移到后台。锁定期间下层内容清空语义，避免读屏读到内容。
- 产出：全屏锁屏界面与解锁流程。

### `ui/security/VaultKeystore.kt` · 2532 B
- 入口：保险库的生物识别加密路径。
- 流程：在 AndroidKeyStore 中创建 `strata_vault` 的 AES-256-GCM 密钥，要求强生物识别且换指纹即失效，Android 11+ 用 `setUserAuthenticationParameters(0, AUTH_BIOMETRIC_STRONG)`；`encrypter()` 先删旧密钥再新建并返回加密 Cipher；`decrypter(iv)` 用现有密钥和 IV 建解密 Cipher，密钥失效则删除并返回 null。
- 产出：供保险库自动解锁使用的密钥与 Cipher。

## 10.5 界面音效

### `core/sound/UiSound.kt` · 2864 B
- 入口：各功能在成功/失败/删除/选中时调用 `UiSounds.play` 或 `UiSounds.forTask`。
- 流程：`SoundPolicy` 按开关、铃声模式、前后台、90 ms 全局间隔和 400 ms 同音间隔决定是否放行；`UiSounds.play` 只在设备存在且前台时询问策略，再把 `loud`（非正常铃声模式）交给设备；`SoundPolicy.forTask` 按任务标题关键字选择成功/删除/恢复/加密/解密/落地等音效。
- 产出：统一的音效选择与节流；具体播放由 `SoundDevice` 实现。

### `core/sound/SoundPoolDevice.kt` · 4866 B
- 入口：`StrataApp.onCreate` 创建并设为 `UiSounds.device`。
- 流程：初始化两个 `SoundPool`——`USAGE_ASSISTANCE_SONIFICATION` 与更响的 `USAGE_MEDIA`——把每种 `UiSound` 的 raw 资源各加载两份，并记录加载完成；`ringer` 综合勿扰/通话状态与铃声模式；`trackActivities` 维护前台 Activity 计数；`play` 选择普通或响亮池播放。
- 产出：真实音频输出与系统状态感知。

## 10.6 抽屉盒说明
`feature/drawerbox/DrawerBoxScreen.kt` 只负责“已收纳组件”的列表与放回动作；抽屉盒数据 `DrawerBoxEntry`/`DrawerComponent` 在 `15`，抽屉本体在本册 `10.2`，持久化入口在 `52` 的设置仓库。
