# 15 · 全局模型与工具

> 范围：`core/model/`、`core/util/`、`core/i18n/`、`core/permission/`、`core/open/`、`feature/open/`、`core/color/`、`feature/color/`、`core/art/`。
> 设置仓库的键名见 `52`，列表渲染见 `20`，查看器见 `68`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 15.1 共享模型

### `core/model/FileItem.kt` · 1535 B
- 入口：目录列表、选择集与动作面板的行数据，统一由 `FileItem.of(file)` 构造。
- 流程：取名称、绝对路径、是否目录、大小、修改时间、隐藏、读写权限（root 即可读写）、软链标记与 `FileAccess`；`extension` 小写，目录空串。
- 产出：`FileKinds`、排序比较器与 `OpenResolver` 的输入；`access` 决定后续读文件走本地、root 还是远程。

### `core/model/Prefs.kt` · 3330 B
- 入口：设置仓库按分区读写，共列表、行为、操作、备份、安全、阅读器六组。
- 流程：`ListPrefs` 管视图模式、缩略图、APK 图标、日期与大小显示、24 小时制、单位与波斯历；`BehaviorPrefs` 管起始目录（左、中、右窗格可分别覆盖）、双击退出、点图标即选中；其余分管理冲突、备份、安全与阅读。
- 产出：设置页每分区只改写自己那组，仓库负责落盘。

### `core/model/Pane.kt` · 1283 B
- 入口：文件浏览器的状态、ViewModel、底栏与设置都用这套词汇；`SettingsRepository` 把模式名存进 DataStore。
- 流程：`Pane` 是三列——`LEFT`、`CENTER`、`RIGHT`，`isEdge` 区分边缘窗格与中间窗格，`counterpart` 给出双窗格动作的目标（中间窗格回落到右侧）。`PaneMode` 为 `SINGLE`/`DUAL`/`TRIPLE`，`panes(active)` 按屏幕顺序给出要画的列（单窗格只画活动列），扩展函数 `Pane.visibleIn(mode)` 把当前模式无法显示的窗格映射到左窗格，保证用户切回双窗格时活动窗格仍然有效。
- 产出：一个无依赖的小模型，使设置层不必引用 explorer 特性即可描述窗格模式。

### `core/model/Sort.kt` · 2610 B
- 入口：`ExplorerState` 与文件选择器排列表，设置页改排序项。
- 流程：`SortOrder.comparator` 按名称（忽略大小写）/大小/时间/类型生成比较器，`descending` 反转、`dirsFirst` 再包一层目录优先；`FolderSorts` 用规范化路径作键保存目录覆盖，上限 500 条并淘汰最早的，`encode`/`decode` 走 JSON。`SortScope`（`ALL`、`PANE`、`FOLDER`）表示排序面板可编辑的三种作用域。
- 产出：`StrataSettings.sortFor(path, pane)` 先取该窗格的保存排序（没有则用全局排序），再叠加目录覆盖。

### `core/model/ActionLayout.kt` · 16484 B
- 入口：`actions` 从 `ACTION_LAYOUT` 键经 `ActionLayout.decode` 还原，设置页 `ToolbarPage` 改完经 `editActions` 存回。
- 流程：`BrowseAction`（浏览工具栏，含 `EXIT`）、`SelectionAction`（多选栏，`asks` 标记需二次确认）、`SheetAction`（条目面板，带 `SheetGroup`）三套枚举各配一个 `Zoned<T>` 保存分区与区内顺序；`encode` 拼成 `b=…|s=…|q=…`，`decode` 按名字解析、丢弃未知项并补回缺失项；`moveTo`/`dropAt` 拖动改位，`spill` 在首区超过 6/5/4 槽位时把溢出项挤进下一区；`available` 依上下文判定可点性，`hint` 说明原因。
- 产出：`DEFAULT_BROWSE`/`DEFAULT_SELECTION`/`DEFAULT_SHEET` 三份出厂布局，供 `ExplorerBottomBar`、`ItemActionSheet` 与长按菜单渲染；`EXIT` 默认位于底栏“更多”区。
- 更新：v2.2 的出厂布局在 `SelectionAction` 与 `SheetAction` 中加入 `FFMPEG`；它位于长按菜单的第二区（默认可见）和选择栏的第三区（“更多”，默认隐藏），`available` 只对本地媒体开放。

### `core/model/Appearance.kt` · 3796 B
- 入口：`StrataTheme` 与外观设置页。
- 流程：`ThemeMode`、`ThemeStyle`（九种）、`ContrastLevel`、`CornerStyle`（带缩放）、`IconShape`、`MotionStyle` 六组枚举，加 `ThemeSeeds` 十一个种子（默认 `STRATA`，`named` 反查）与 `AppearancePrefs`。
- 产出：主题构建读取的整套参数；`textScale` 把文字缩放夹在 0.85–1.3 并按 0.05 取整。

### `core/model/DrawerBox.kt` · 1751 B
- 入口：抽屉工具区、收纳箱页面与设置项，仓库用 `DRAWER_BOX` 键持久化。
- 流程：`DrawerComponent` 八个条目按声明顺序显示；`decode` 解析 `名称:0|1` 串，丢弃未知组件并补回缺失项，`encode` 写回。
- 产出：`DrawerBoxEntry` 列表；`StrataDrawer` 只展示未收纳且未被插件隐藏的项，`DrawerBoxPage` 用 `toZoned` 拖动整理。

### `core/model/ActionMenu.kt` · 637 B
- 入口与产出：长按菜单的十九个固定动作（选择、打开、重命名、分享、压缩、加密等），标签硬编码；`SettingsRepository.longPressMenu` 按名字存取，`decodeActionMenu` 过滤未知名字。

### `core/model/UiDensity.kt` · 794 B
- 入口与产出：`LocalUiDensity` 与设置页共读三档 `COMPACT`/`COMFORTABLE`/`LARGE`，各带图标尺寸、行内边距、字号与最多行数；`fromName` 失败回落 `COMPACT`。

## 15.2 工具与格式化

### `core/util/Formatters.kt` · 7263 B
- 入口：文件行、属性页与对话框里的尺寸与日期文本；启动时写入 `locale` 与波斯历开关。
- 流程：`size` 按二进制或十进制底数选单位再取资源模板；`date`/`listDate` 先判断波斯历（语言为 `fa` 且开关打开），是则用 `Jalali` 折算年月日与月份名，否则走系统 `DateFormat`；`DateStyle` 决定紧凑、ISO、长格式或相对时间。
- 产出：纯字符串；`displayName` 按设置隐去扩展名，`isoTime` 输出带时区偏移的 ISO 串。

### `core/util/Jalali.kt` · 2915 B
- 入口：`Formatters` 的波斯历分支，唯一调用方。
- 流程：以断点表推算闰年与儒略日，`fromGregorian` 得波斯年月日，`toGregorian` 反向，`isLeap`、`monthLength` 提供月长。
- 产出：`Jalali.Date(year, month, day)`。

### `core/util/DateTimeText.kt` · 818 B
- 入口：属性页显示与编辑“修改时间”。
- 流程：固定 `yyyy-MM-dd HH:mm:ss`，`format` 按给定时区输出；`parse` 先校验长度，再以非宽松模式要求整串消费完。
- 产出：可往返的绝对时间文本。

### `core/util/NaturalOrder.kt` · 1258 B
- 入口：`MediaSiblings` 与分卷工具的兄弟文件排序。
- 流程：逐字符比较，同为数字时取连续数字段、去前导零后先比长度再比值，其余按小写字符比，末了用长度与原始串打破平局。
- 产出：`file_2` 排在 `file_10` 之前的比较器。

### `core/util/FileKind.kt` · 8452 B
- 更新：`FileKind` 现有二十个值，新增 `DB`（数据库图标与标签）用于 `.db`、`.sqlite`、`.sqlite3`、`.db3`，`PLUGIN`（拼图图标与插件标签）用于 `.strp` 插件包，以及 `CHM`（书本图标与 CHM 标签）用于 `.chm` 帮助文件。
- 入口：文件行图标、拖拽层、动作面板、回收站与 `OpenResolver`。
- 流程：`FileKind` 二十个枚举各带 Material 图标与标签；`FileKinds.of` 按扩展名集合加特例（`.apk.1`、`strp`、`db`/`sqlite`/`sqlite3`/`db3`、`.chm`、`senc`、密钥文件、数字分卷、插件声明的归档后缀）判定，未命中落 `BINARY`；`getCustomIcon` 先查 `customFileIcons` 再查 STGX。
- 产出：`isImage`/`isVideo`/`isThumbnailable`/`isTextEditable`/`isArchive` 决定是否加载缩略图、能否进编辑器。

### `core/util/AppIconLoader.kt` · 2703 B
- 入口：`FileRow` 给 APK 与应用数据目录行加载图标，挂起调用。
- 流程：先查 `LruCache`；APK 用 `getPackageArchiveInfo` 补 `sourceDir` 取图标；其他路径用三条正则从 `/Android/data|obb|media`、`/data/data|user`、`/data/app-*` 抠包名，再要图标并画成 128×128。
- 产出：`Bitmap?`；失败返回 null，行内回落到类型图标。

### `core/util/HomeDir.kt` · 1047 B
- 入口：`StrataApp.onCreate` 与各处的“主目录”。
- 流程：在 `files/home` 建目录（本身是软链则先删），再用 `Os.symlink` 把外部存储挂成 `home/sdcard`。
- 产出：`ensure` 返回 home 目录，`path` 返回规范路径，作为默认落地目录。

### `core/util/IntentUtils.kt` · 4275 B
- 入口：分享、外部打开与“打开方式”的调用点。
- 流程：先用 `SharePolicy` 判断能否外发，可发时经 `FileProvider` 换 Uri；`openWith` 弹选择器，`openIn` 指定组件直发；`share` 先把不可直读的文件复制进 `cache/share`，再发 `ACTION_SEND` 或 `SEND_MULTIPLE`。
- 产出：成功标志或直接拉起系统界面；`mimeType` 未知回落 `*/*`。

### `core/util/QrCode.kt` · 2403 B
- 入口：WiFi 分享页与支持页的二维码。
- 流程：ZXing 以 H 级纠错编成矩阵再逐像素画位图；保存走 `MediaStore`，Android 10+ 写 `Pictures/Strata` 并用 `IS_PENDING` 两段提交，失败删除草稿行。
- 产出：`Bitmap?` 与写入相册的布尔结果。

### `core/util/SharePolicy.kt` · 331 B
- 入口与产出：`IntentUtils.mayShare` 判定文件不在私有目录下、或虽在私有目录但属缓存时允许分享，其余拒绝。

### `core/util/LocaleCompat.kt` · 294 B
- 入口与产出：`StrataApp`、`MainActivity`、`PickerActivity`、`AppLocales` 与弹层调用 `Configuration.primaryLocale()`，locale 列表为空时退回 `Locale.getDefault()`。

## 15.3 本地化与存储权限

### `core/i18n/L10n.kt` · 1126 B
- 入口：所有非 Compose 文案 `tr` 与复数 `trPlural`。
- 流程：`L10n.source` 由 `AppLocales.install` 注入 `AndroidStrings`；未注入时用 `ServiceLoader` 找实现，仍无则输出 `#十六进制 id`。
- 产出：文案来源与 Android 资源解耦；`separator()` 取公共分隔符。

### `core/i18n/AppLanguage.kt` · 1135 B
- 入口：语言设置页与 `AppLocales` 的读写。
- 流程：`SYSTEM` 之外有英、波斯、俄、中、日；`of(tag)` 归一化系统 tag（下划线转连字符、取主语言），`zh` 遇繁体地区跟随系统；波斯语标 RTL。
- 产出：语言枚举与 BCP 47 tag；`choices` 去掉“跟随系统”，标签用原生名。

### `core/permission/StorageAccess.kt` · 2990 B
- 入口：`AppShell` 的权限门。
- 流程：`hasStorageAccess` 在 Android 11+ 查 `isExternalStorageManager()`，更低版本查读外部存储权限；`rememberStorageAccessState` 记住状态并注册两个 launcher——新版跳“所有文件访问”应用页（失败退总列表）、旧版请求读写——并在 `ON_RESUME` 复检。
- 产出：`StorageAccessState(granted, request)`；授权后 `AppShell` 从权限页切到文件页。

## 15.4 打开方式

### `core/open/Opener.kt` · 5470 B
- 入口：文件列表决定内置打开器、插件后端解析打开器名、`OpenWithDialog` 列候选。
- 流程：`builtIn` 优先按扩展名判定（`apk`/`.apk.1`、分卷、`dex`、`arsc`、归档及插件声明的归档后缀（含 `.gshz`）、字体、Markdown、PDF、`.9.png`、密钥，以及 `.chm` → `CHM_READER`），其余借 `FileKinds` 落到编辑器、图片、音乐或视频；`resolve` 先查默认项再退回内置；`candidates` 给出内置在前的去重全集。
- 产出：`OpenTarget.BuiltIn` 或 `OpenTarget.App(packageName, activity)`，可编解码为 `builtin:`/`app:`；`NO_EXTENSION`（`*`）作无扩展名键；`OpenAs` 把“作为文本／图片／音频／视频／任意”映射成 MIME。

### `core/open/IncomingFiles.kt` · 3804 B
- 入口：外部 `VIEW`/`SEND` 传入的 Uri，`ExplorerViewModel` 用它定位与导入。
- 流程：`file` 直接取路径；`content` 依次试文档 id 解析、`openFileDescriptor` 读 `/proc/self/fd` 软链（校验长度）、`_data` 列，再从 Uri 路径段中的常见根目录（storage/sdcard/mnt/data 等）拼出绝对路径（兼容 QQ FileProvider 的 `external_files` 形式）；路径段中的 `Android` 按主外部存储根解析。每步结果都过 `IncomingPaths.normalize`，第一个通过调用方 `exists` 判断的路径获胜，否则留第一个候选，因此 ViewModel 可传入带 root 或 Shizuku 权限的存在性检查。
- 产出：绝对路径或 null；`displayName`/`size` 供导入对话框取名与大小。

### `core/open/IncomingPaths.kt` · 3471 B
- 入口：`IncomingFiles` 的三条解析路径与导入流程。
- 流程：`normalize` 拒绝相对路径、`(deleted)`、`/dev` 等伪路径与含 `.`/`..` 的路径，合并重复斜杠，再把 `/mnt/…/emulated/<user>`、`/data/media/<user>` 折成 `/storage/emulated/<user>`；`fromDocumentId` 还原 `primary:`/`home:`/卷名加相对路径，Downloads 的 `raw:` 直接规范化。
- 产出：可读绝对路径；`safeName` 清控制字符与 FAT 非法字符、空名或纯点号回落 `file`、超 255 字节按码点裁剪。

### `core/open/OpenDefaults.kt` · 1129 B
- 入口：用户在打开方式里长按设默认，`OpenResolver.resolve` 查表。
- 流程：以扩展名（去点、小写，空则 `*`）为键、`OpenTarget.encode` 为值存 JSON，坏数据整体退回空表；`set`/`remove` 返回新表。
- 产出：扩展名到打开目标的映射，落盘走 `OPEN_DEFAULTS` 键。

### `feature/open/OpenWithDialog.kt` · 16206 B
- 入口：`AppShell` 打开失败时兜底，或用户主动选“打开方式”。
- 流程：头部图标优先 STGX 自定义图标、再落 `FileKind`，配文件名；上半是 `Strata` 内置打开器瓦片（来自 `OpenResolver.candidates`，长按设默认）；下半“其他应用”用 `OpenAs` 筛选片切 MIME 后重查能处理该 Uri 的 Activity，排除自身并按包名去重排序。
- 产出：`onBuiltIn`、`onApp(target, mime)`、`onSetDefault(target)` 三个回调，由 `AppShell` 拉起目标或持久化默认项；`Opener.icon` 提供图标映射。

## 15.5 颜色与双色调

### `core/color/ColorCodec.kt` · 8823 B
- 入口：颜色选择器、文本编辑器的高亮取色与 ARSC 编辑器改色值。
- 流程：ARGB 与 HSV 互转、`onColor` 按亮度给黑或白前景；`format` 出五种写法（`#AARRGGBB`、`#RRGGBB`、`0x…`、`Color(0x…)`、`rgb()`），`parse` 反向接受；`literalAt` 在光标前后 80 字符窗口用一条总正则找字面量，识别 3/4/6/8 位十六进制、`0x` 与 CSS 函数，排除被词字符包围的假匹配。
- 产出：`Literal(start, end, argb, style)`，`render` 按原写法与原大小写回写，透明度出现时自动升位；编辑器据此原地替换色值。

### `core/color/RecentColors.kt` · 497 B
- 入口与产出：仓库的 `recentColors` 流与 `pushRecentColor` 维护至多 16 个 ARGB，重复项置顶去重；`encode` 为 8 位大写十六进制逗号串，`decode` 丢弃坏项并去重。

### `feature/color/ColorPicker.kt` · 20420 B
- 入口：外观页的种子色、文本编辑器与 ARSC 编辑器的取色对话框；抽屉里的独立取色页。
- 流程：`ColorPickerState` 持 HSV 加透明度并可保存恢复；面板是 SV 方块、色相与透明度滑条、新旧对比块、十六进制输入（即时解析，非法标红）、最近使用与二十二色调色板，控件带无障碍描述。
- 产出：`ColorPickerDialog` 点应用时先以不可取消的协程写进最近使用，再回调 `onPick(argb)`；`ColorPickerScreen` 另按五种格式列出供复制，并记录最近使用。

### `core/art/Duotone.kt` · 1287 B
- 入口：`ExpressiveArt` 给插画上色。
- 流程：按亮度权重把通道映射到深、浅两色间生成 4×5 矩阵；`apply` 对单个 ARGB 套用并夹取。
- 产出：`ColorMatrix` 用的 `FloatArray`，插画整体被染成主题双色调。
