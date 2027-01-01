# 25 · 浏览工具

> 范围：`feature/picker/`、`feature/search/`、`feature/compare/`、`feature/export/`、`feature/props/`，以及 `core/` 下的 `bookmarks/`、`checksum/`、`documents/`、`search/`、`compare/`、`export/`、`props/`、`rename/`、`tools/`、`crypto/FileCipher.kt`。
> 文件读写与根/远端访问见 `20`，设置持久化见 `50`，保险库对加密实现的复用见 `90`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 25.1 选取器

### `feature/picker/PickerContract.kt` · 3144 B
- 入口：APK、归档、语法、签名密钥、插件、远端与设置页需要用户挑文件或目录时调用 `rememberStrataPicker`。
- 流程：`StrataPickerLauncher` 的 `open`/`openMultiple`/`directory`/`save` 组装 `PickerMode`、MIME 与起始路径后启动 `PickerActivity`；返回时 `PickerResult.from` 解析模式与路径。
- 产出：`PickerResult(mode, paths, uris)`；模式非法或路径与 Uri 皆空视为取消，`uri` 取首个 Uri。

### `feature/picker/PickerBridgeActivity.kt` · 3034 B
- 入口：其他应用通过 `ACTION_GET_CONTENT` 或 `ACTION_OPEN_DOCUMENT` 选择器启动；只接受这两个 action，按 `EXTRA_ALLOW_MULTIPLE` 决定单选或多选。
- 流程：把请求转成内部 `PickerActivity` 的 FILE/FILES 模式并带上 MIME，取回 `PickerResult` 的内容 URI；多选时把 URI 全放进 `ClipData`，结果只保留 URI，不暴露文件路径。
- 产出：`RESULT_OK` 加一个或一组带读权限的 `content://` URI（打开文档另带可持久化标志）；取消或异常返回 `RESULT_CANCELED`。

### `feature/picker/PickerActivity.kt` · 5418 B
- 入口：清单里非导出的 Activity，由内部契约或 `PickerBridgeActivity` 启动；`attachBaseContext` 先套应用语言与插件文本上下文。
- 流程：读 `EXTRA_MODE`/`EXTRA_MIME`/`EXTRA_INITIAL_PATH`/`EXTRA_SUGGESTED_NAME`，用 500 ms 超时取首帧设置，在 `StrataTheme` 内提供密度与设置并挂载复用 `ExplorerViewModel` 的 `PickerScreen`；无起始路径时退回外部存储根，再退回 `filesDir`。
- 产出：`finishWith` 过滤空串回传 `EXTRA_PATHS`；非目录模式再用 `FileProvider` 生成 `EXTRA_URIS`，附带读写授权与 `ClipData`。

### `feature/picker/PickerScreen.kt` · 26086 B
- 入口：`PickerActivity` 的 `setContent`，参数为模式、起始路径、建议名、MIME 过滤与取消/选中回调。
- 流程：沿用浏览器的可见项过滤、排序、书签、新建与前进后退，并按请求的 MIME（支持 `type/*`）隐藏不匹配文件；进入时把左右窗格都定位到起始目录（远端路径原样保留）。排序弹层只提供 `ALL` 与 `FOLDER` 作用域，因为选择器不保存窗格排序。点击文件按模式分流：单文件直接回传、多选切换选中、目录与保存模式忽略。
- 流程：底栏主按钮随模式变化——`FILES` 给选中数与列表、`DIRECTORY` 回传当前目录、`SAVE` 打开 `SaveFileDialog`，后者校验空名、`.`、`..` 与分隔符，已存在时先确认覆盖，远端目录直接报错。
- 产出：`onPicked(paths)`；保存模式会先 `createNewFile()` 建好空文件再返回绝对路径。

## 25.2 搜索

### `core/search/SearchQuery.kt` · 1367 B
- 入口：`SearchViewModel.start` 把界面状态翻译成查询。
- 流程：字段覆盖根目录、`NameMatchMode` 五种名称模式、大小写、子目录与最大深度、隐藏项、只文件/只目录、大小与日期过滤、正文关键词及正则开关、排除路径、结果与每文件命中上限。
- 产出：`SearchQuery`，以及 `ContentHit`、`SearchResult` 与 `SearchEvent.Progress`/`Found`/`Finished`。

### `core/search/SearchEngine.kt` · 6204 B
- 入口：`SearchViewModel` 传入查询与 `listDir`、`readFile` 两个挂起函数（都走文件访问层）。
- 流程：显式栈深度优先，先跳过排除路径与隐藏项；`matchesName` 按模式比较（GLOB 经 `globToRegex` 转义成锚定正则），`passesFilters` 校验大小与时间；正文搜索限制 25 MB，先做 8000 字节二进制嗅探，再逐行取列号并截 200 字符预览。
- 产出：`Flow<SearchEvent>`，每 64 项报一次进度，命中即发 `Found`，达到结果上限提前结束并标记 `stoppedEarly`。

### `feature/search/SearchViewModel.kt` · 4384 B
- 入口：`SearchScreen` 组合时先 `configure` 注入两个数据函数，再 `initRoot` 定根。
- 流程：`setXxx` 系列更新 `SearchUiState`；`start` 取消旧任务、清空结果并收集引擎事件，命中先累积、每 20 条或前 20 条才刷新列表。
- 产出：`StateFlow<SearchUiState>`；`stop` 与 `onCleared` 都取消任务。

### `feature/search/SearchScreen.kt` · 13401 B
- 入口：`AppShell` 的 `Route.Search`，传入根目录、打开条目回调与两个数据函数。
- 流程：查询卡给出名称输入、名称匹配分段按钮（包含/通配符/正则）、第二行左侧的“其他”下拉（完全匹配/纯文本）、正文输入与四个过滤片（其中隐藏文件默认开启），再加 ALL/FILES/DIRS；状态条运行时给「停止」与扫描计数，空闲时给「搜索」与结果汇总。
- 产出：结果以路径为 key，显示名称、父路径与首条正文命中；打开回调把目录交 `locate`、文件交 `openFile`，空结果用 `ExpressiveEmptyState`。

## 25.3 比较

### `core/compare/FileCompare.kt` · 4722 B
- 入口：`CompareViewModel.compute` 按文件类型选择这里的具体比较。
- 流程：`bytesEqual` 用 64 KB 双缓冲逐块比对，`sha256` 流式摘要；`textDiff` 统一换行后建 LCS 表回溯，产出带左右行号的 `DiffLine`，`stats` 汇总增删同；`archiveDiff` 用 `ZipFile` 读每项大小与 CRC，合并两侧名字判定增/删/改/同。
- 产出：`DiffLine`、`DiffStats`、`ArchiveEntryDiff`；`isArchivePair` 用 `ArchiveReader.isZip` 决定是否走压缩包比较。

### `feature/compare/CompareViewModel.kt` · 5113 B
- 入口：`CompareScreen` 首帧调用一次 `start`，用 `started` 防重入。
- 流程：在 IO 上 `resolve` 两侧——可读就用原文件，否则按 root 开关取 `FileAccess` 复制进 `cacheDir/compare`；随后分流：双压缩包走 `archiveDiff`，≤4 MB 且非二进制走 `TextEncoding.decode` 加 `textDiff`，其余走字节比较加双 SHA-256。
- 产出：`CompareUiState` 中的 `CompareResult.Text`/`Archive`/`Binary` 或错误消息；临时文件在 `finally` 删除。

### `feature/compare/CompareScreen.kt` · 12051 B
- 入口：`AppShell` 的 `Route.Compare`，由浏览器选中两项后推入。
- 流程：文本视图在 LTR 环境渲染等宽行号、+/− 标记与横向滚动，汇总行在完全相同时显示「文件相同」，否则给增删计数；压缩包视图只列有差异的条目；二进制视图给两侧大小与 SHA-256，同大小不同内容时额外提示。
- 产出：纯展示层，颜色跟随深浅主题；返回键交给 `onBack` 出栈。

## 25.4 导出

### `core/export/FileListExport.kt` · 17152 B
- 入口：`ExportListDialog` 调用 `collectDirectory`、`collectArchive` 或 `collectSelection`。
- 流程：目录递归用 `visited` 去重、上限 300000 项、每 512 项报进度，读不到的目录记进 `skipped`；选择模式另处理分卷（`.001` 起连号才合并）与压缩包展开；`renderTo` 写头部后把行还原成树形文本。
- 产出：`FileListExport(rows, skipped, notes, sourceRoot)`；`preview` 截前 400 行，`renderCsvTo` 输出 `path,is_directory,size,modified` 并转义引号逗号。

### `feature/export/ExportListDialog.kt` · 16831 B
- 入口：浏览器条目动作与多选菜单的「导出列表」，即 `Dialog.ExportList` / `Dialog.ExportSelection`。
- 流程：第一步收集选项（绝对/相对路径、仅一层或递归、目录补斜杠、展开压缩包与合并分卷、Markdown/CSV、UTF-8/GBK、BOM），确认后在 IO 上收集并用 `TaskState` 显示扫描数，再渲染预览。
- 流程：第二步用 `rememberStrataPicker` 选目标，`writeTo` 按编码与 BOM 写入 Uri；也可写进 `cacheDir` 交给 `IntentUtils.share`。
- 产出：`.md`/`.csv` 文件；文件名取目录名或去扩展名的文件名加 `-list`。

## 25.5 属性

### `core/props/PosixApi.kt` · 485 B
- 入口：属性页读取 uid/gid/权限/软链时经此接口。
- 流程：声明 `lstat`、`chmod`、`chown`、`readlink`、`userName`、`groupName`，并定义 `PosixStat`（模式、uid、gid、大小、毫秒时间、目录与软链标志）。
- 产出：本地与 root 实现的公共契约。

### `core/props/OsPosixApi.kt` · 1069 B
- 入口：`PropertiesViewModel` 默认持有，root 不可用时也回退到它。
- 流程：全部走 `android.system.Os`；`chmod` 先与 `PERMISSION_MASK` 相与，`readlink` 捕获 `ErrnoException` 返回 null，用户名/组名交给 `AndroidIds.name`。
- 产出：普通应用权限下的 POSIX 读写封装。

### `core/props/AndroidIds.kt` · 3911 B
- 入口：属性页、所有者选择器与两种 `PosixApi` 的名字查询。
- 流程：内置 well-known id 表；`name` 按 100000 的每用户基数拆段，10k/20k/30k/40k 段映射为 `uX_aN`（含 cache/ext/ext_cache），50k 与 99k 段分别映射 `all_aN` 与隔离用户；`idOf` 反向解析数字、符号名与上述模式。
- 产出：数字 id 与 Android 风格名字双向转换，`suggestions()` 给出排序后的常用项。

### `core/props/PermissionMode.kt` · 3292 B
- 入口：权限编辑对话框与属性页的权限显示。
- 流程：常量覆盖 setuid/setgid/sticky 与九位权限；`toSymbolic` 处理 s/S/t/T 大小写规则，`toOctal` 输出四位八进制，`parseOctal`/`parseSymbolic` 做解析校验，`typeChar` 由 S_IFMT 判目录与软链。
- 产出：纯函数集，`has`/`with` 供复选框逐位开关。

### `core/props/DirectoryStats.kt` · 2570 B
- 入口：属性页需要目录体积与文件/目录数量时调用。
- 流程：`compute` 一次返回，`stream` 用 `Flow` 边算边发；`walk` 迭代遍历，软链只计一个文件不跟随，每 256 项回调快照。
- 产出：`DirStats(bytes, files, folders)`，运行在 IO 上并响应取消。

### `core/props/PermissionApplier.kt` · 2100 B
- 入口：`PropertiesViewModel.applyPermissions` 与 `applyOwner` 各新建一个实例。
- 流程：按「是否作用于子文件/子目录」展开目标（跳过软链），再逆序执行，使父级最后落地；失败项收集成带文件名的消息。
- 产出：`Result(changed, failed)` 供视图模型拼装提示。

### `feature/props/PropertiesViewModel.kt` · 6308 B
- 入口：`PropertiesSheet` 在目标或 root 开关变化时调用 `load`。
- 流程：先判断是否需要 root（不可读或 `RootPaths.needsRoot`），需要且已授权就切到 `RootManager.access()` 与 `RootPosixApi`；单项时 `refreshStat` 取模式、所有者、组与软链目标，再用 `DirectoryStats.stream` 更新体积。
- 流程：改权限/所有者/时间经 `applyTree` 或 `FileOperations.setModified`，完成后刷新条目并 `changes + 1`。
- 产出：`PropertiesUiState`（条目、统计、stat、所有者名、忙碌、消息、是否走 root），`changes` 递增驱动上层刷新。

### `feature/props/PropertiesSheet.kt` · 25057 B
- 入口：浏览器条目动作与多选菜单的「属性」，即 `Dialog.Properties`。
- 流程：底部弹层按单项/多项显示位置、类型、大小（含千分位）、包含项数、修改时间，以及符号权限与八进制、所有者/组（附应用标签）。
- 流程：按钮打开权限编辑器（勾选 + 八进制 + 特殊位 + 递归）、所有者编辑器（`AndroidIds.idOf` 校验，选择器合并系统 id 与已装应用）与时间编辑器（`DateTimeText` 解析）。
- 产出：路径按钮把全部路径写入剪贴板；`onChanged` 通知上层刷新，修改最终落到 `chmod`/`chown`/`setLastModified`。

## 25.6 批量重命名

### `core/rename/BatchRename.kt` · 10449 B
- 入口：`ExplorerViewModel` 的预览与应用，参数为条目、`RenameRule` 与目录内已有文件名。
- 流程：`ordered` 先按当前顺序/名称/日期/大小排序；`plan` 编译日期格式与可选正则，`expand` 把 `{P}`、`{S}`、`{T}`、`{E}`、`{AN}/{AP}/{AV}/{AC}` 与 `{001}` 计数器替换进模板，再标出非法名、未变化、重复与已存在。
- 流程：`apply` 把新名与旧名相撞的条目先改为 `.strata-rename-` 临时名，再落到目标名；任一步失败就回滚已改的临时名。
- 产出：`RenamePlan`（`changes`/`conflicts`/`canApply`）与 `Flow<OpProgress>`。

### `core/rename/ExifDate.kt` · 650 B
- 入口：`AndroidRenameInfo` 读到 EXIF 时间字符串后调用。
- 流程：只接受长度 19 的 `yyyy:MM:dd HH:mm:ss`，用非宽松 `SimpleDateFormat` 按给定时区解析并要求消费整个串。
- 产出：毫秒时间戳或 null。

### `core/rename/AndroidRenameInfo.kt` · 1646 B
- 入口：`ExplorerViewModel` 建一个实例作为 `RenameInfo` 传给批量重命名。
- 流程：`exifTime` 依次读 `TAG_DATETIME_ORIGINAL`、`TAG_DATETIME` 再交 `ExifDate.parse`；`apk` 用 `getPackageArchiveInfo` 取标签、包名、版本名与版本号，两者都按路径缓存。
- 产出：`{E}` 与 `{AN}` 等占位符所需的元数据。

## 25.7 分割与合并

### `core/tools/FileSplitter.kt` · 7979 B
- 入口：`ExplorerViewModel` 的分割/合并任务；`ToolDialogs` 用同一组换算函数做预估值。
- 流程：`parseSize` 解析 `1.5g` 这类文本，`partSize`/`partCount` 换算每份大小与份数（上限 10000，少于两份报错），`partNames` 复用 `BatchRename.expand` 展开 `{P}{S}.{z001}` 并查重；`split` 逐份精确复制，收尾再读一字节确认源未变大，`merge` 按给定顺序拼接。
- 产出：`Flow<OpProgress>`，结束给出全部新路径；出错时删除已写文件。

## 25.8 文件加密

### `core/crypto/FileCipher.kt` · 10881 B
- 入口：`ExplorerViewModel` 的加密/解密任务（口令来自对话框），保险库另用其口令派生与参数校验。
- 流程：64 字节头写魔术字 `STRATENC`、版本、Argon2id 与 XChaCha20-Poly1305 标识、分块位数、KDF 参数、盐与前缀；口令先 NFC 归一化再 `NativeBridge.deriveKey`。
- 流程：正文按块 `seal`，nonce 由前缀、块序号与末块标志拼成，末块标记可识别截断；解密逐块 `open`，首块失败判密码错误、后续失败判文件损坏，头部字段先做范围校验。
- 产出：`.senc` 文件或还原文件，进度按 4 MB 步长发 `OpProgress`；异常时清理半成品，密钥与明文缓冲在 `finally` 清零。

## 25.9 书签、校验和与文档提供者

### `core/bookmarks/Bookmarks.kt` · 4357 B
- 入口：`ExplorerViewModel` 的书签增删改移与分组操作，全为纯函数。
- 流程：`normalize` 去尾斜杠、空串归一成 `/`；`add` 跳过已存在路径；`update` 校验空名与撞路径，换组时把条目移到末尾；`move` 只在同组换位，`deleteGroup` 把成员退回默认组。`encode`/`decode` 用宽松 JSON，解码后归一化并按路径去重。
- 产出：新列表与错误 `Result`；`Bookmark(name, path, group, treeUri)` 是持久化单元，编辑时保留 `treeUri`。

### `core/bookmarks/BookmarkTrees.kt` · 4499 B
- 入口：书签行授权检查、带加号文件夹的目录树选择、备份还原的书签以及 `ExplorerViewModel.openBookmark`。
- 流程：`isAuthorized` 检查 `ContentResolver.persistedUriPermissions` 是否拥有读权限；`takePermission` 持久化读写权限（失败时退回只读）；`connectionFor` 按目录树 URI 复用 SAF 连接，否则更新或新建连接并取默认名称；`bookmarkFor` 返回 `path` 为连接根路径、`treeUri` 为目录树 URI 的书签。
- 产出：保存的 SAF 连接与带 `treeUri` 的 `Bookmark`；权限缺失时书签仍显示，并提示重新授权。

### `core/bookmarks/BookmarkRepository.kt` · 1209 B
- 入口：`ExplorerViewModel` 构造时创建并收集 `bookmarks`。
- 流程：DataStore（`strata_bookmarks`）只存一个 JSON 字符串键；`edit` 在事务里解码、变换、再编码，`replaceAll` 直接写入还原列表。
- 产出：`Flow<List<Bookmark>>` 与写回后的最新列表。

### `core/checksum/Checksums.kt` · 2644 B
- 入口：条目动作的「校验和」，`ChecksumDialog` 调用 `compute`。
- 流程：经 `FileAccess` 打开寻址读通道，一次读 1 MiB 直接缓冲，同一块依次喂给 CRC32、MD5、SHA-1、SHA-256，避免每个算法各读一遍；异常返回 null。
- 产出：`Result`，`rows()` 给出四行「算法—摘要」，CRC32 补足 8 位十六进制、其余小写。

## 25.10 交叉说明
对话框与列表壳不在本册：`ExplorerScreen` 的 `Dialog` 枚举持有属性、导出与校验和弹层，`ToolDialogs`、`BookmarksSheet` 属浏览器册。所有读写都经 `FileAccess`，root、Shizuku 与远端的差异由 `20` 统一处理。
