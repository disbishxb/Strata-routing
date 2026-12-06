# 80 · 文本编辑器、语法与 Markdown

> 范围：`feature/editor/`、`feature/grammar/`、`core/text/`、`core/markdown/`、`feature/markdown/`。
> 路由与打开策略见 `10`，`FileItem` 等共享模型见 `15`，编辑器偏好 `EditorPrefs` 的持久化见 `52`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 80.1 编辑器

### `feature/editor/TextEditorScreen.kt` · 45948 B
- 入口：`AppShell` 在 `Route.Editor(path)` 上装配，注入路径、root 开关、`EditorPrefs` 与写回回调；Markdown 预览页的“编辑”压入同一路由，`.md` 打开时还带一个“预览”回调。
- 流程：`vm.load` 之后，每次 `loadSeq` 变化就把 `vm.takeText()` 交给 `EditorController.setText`，随后套用行尾与待跳转行；主题、语言、自动换行、行号、空白符、字号、`EditorPrefs`、只读这八条 `LaunchedEffect` 各自只作用于已挂载的编辑器，无语法时退回 `EmptyLanguage`。
- 生命周期与离开：`LifecycleResumeEffect` 每次回前台检查外部修改；`DisposableEffect` 收起键盘并把当前文本 `stash` 回 ViewModel；返回键先关查找栏，有未保存改动则弹三键对话框（保存 / 放弃 / 取消）。
- 产出：顶栏给出 undo/redo、保存（仅脏且非只读）、可运行文件才出现的运行按钮、查找开关与溢出菜单；菜单分发到转行、取色、文本处理、语法、主题、字号、编码、行尾、重载和十六进制；状态行拼出行列（分页时加上首页偏移）、页码、编码与 BOM、行尾、语法和只读标记。

### `feature/editor/TextEditorViewModel.kt` · 21657 B
- 入口：屏幕创建即持有；`load(path, rootEnabled, charset, force)` 是唯一加载入口，同路径重复调用只递增 `loadSeq` 重放已缓存文本，强制重载才重读磁盘。
- 流程：IO 线程先 `TextMateEngine.init`，按本地可写或 root 开关选 `LocalFileAccess` 与 `RootManager.access`，取 1 MB 头部样本；`shouldPage` 对超过 1 MB、或 128 KB 以上且最长行超 32 KB 的文件启用分页，二进制 XML 与资源表永不翻页；可翻页编码用 `TextPager.index` 建索引，否则超过 20 MB 只标 `tooLarge`，其余整读。整读路径先试 `BinaryResources` 把二进制 XML 转成可编辑文本、把 `resources.arsc` 转成只读转储，失败才走 `TextEncoding.decode` 得到字符集、BOM 与行尾；分页时只解首页并按页行数求和得到总行数。
- 产出：`EditorUiState` 驱动整个界面；`save` 依次做行尾转换、可编码校验（失败置 `encodingProblem`）、`FileBackup.beforeSave`、写入、更新 `stamp` 并复位 `EditTracker`，分页保存把改动页与转码页流式写入缓存临时文件再整体覆盖并重建索引。
- 外部修改：`checkExternalChange` 比对 `lastModified` 与长度同 `stamp` 是否一致，不同即置 `externallyModified`；`ignoreExternalChange` 只把当前磁盘戳记作新的比对基准，不重读内容。

### `feature/editor/EditorController.kt` · 9521 B
- 入口：屏幕 `remember` 一个实例，`CodeEditorView` 在工厂里 `attach`，视图释放时 `detach`。
- 流程：`attach` 订阅内容变更（刷新 undo/redo 与行数，非整段设置时回调 `onEdited`）、选区变更（行列、命中序号）与查找结果发布三类事件；查找支持普通、正则与整词，正则先自行编译以便给出错误文案，替换与全部替换委托 `EditorSearcher`。
- 扩展动作：符号插入（制表符走 `indentOrCommitTab`）、读光标处颜色并原位改写、选区快照与带内容校验的替换（原文已变则拒绝）、按行列选中并滚动到可见。
- 产出：`applyOptions` 一次性把缩进宽度、自动缩进、括号补全、粘性滚动、括号高亮、当前行、双指缩放、缩进参考线、行号固定与光标动画写进 Sora；`setLineEnding`、`setTypeface`、`setShowWhitespace` 分别同步行尾、字体与不可见字符绘制。

### `feature/editor/TextMateEngine.kt` · 7621 B
- 入口：`StrataApp.onCreate` 预载、ViewModel 首次加载、语法页与主题切换都会调 `init`；`ready` 加锁，只初始化一次。
- 流程：注册 `AssetsFileResolver` 后解析 `textmate/` 下的语言、文件类型与主题三份清单，逐个 `ThemeModel` 载入并默认第一个；接着 `StgxRegistry.load` 把声明高亮的 STGX 语法编译成 TextMate JSON 注入语法注册表，并记入已载 scope。
- 流程（按需）：`language(scope)` 用 `GrammarCatalog.closure` 展开 include 与内嵌语言依赖，只加载尚未载入的语法，先把当前主题同步给语法表，再 `TextMateLanguage.create`。
- 产出：`catalog`、`themes`、`theme(id)`、`activateTheme`、`loadDynamicGrammar`（插件注册动态语法用）与 `previewColorsFor`——后者从当前主题的 `tokenColors` 抽出关键字、字符串、注释、数字四色，给语法页做配色预览。

### `feature/editor/EditorColors.kt` · 4410 B
- 入口：主题或深浅色变化时由 `TextEditorScreen` 构造配色方案。
- 流程：`EditorChrome.from` 把 M3 色板映射成背景、行号槽、当前行、选区、光标、块线、滚动条、补全窗、匹配、分隔符、不可见字符等色位，透明度按用途分级；`StrataColorScheme` 继承 `TextMateColorScheme`，在 `applyDefault` 之后再把 chrome 色覆盖上去，使 TextMate 主题与界面材质一致。
- 产出：自动主题模式下的编辑器骨架配色；`autoThemeId` 按明暗给出 `light-plus` 或 `dark-plus`，`isDarkBackground` 用亮度加权判断底色深浅。

### `feature/editor/CodeEditorView.kt` · 1294 B
- 入口：`TextEditorScreen` 编辑区的唯一实现，用 `AndroidView` 承载 Sora。
- 流程：工厂里创建 `CodeEditor`，固定 LTR 布局与文本方向、等宽字体、当前行高亮、光标动画、双指缩放、粘性滚动、自动缩进、括号补全与匹配高亮，然后交给 `controller.attach`；`onRelease` 里 `detach` 并 `release()` 释放原生资源。
- 产出：带 `strata-code-editor` tag 的原生视图，供测试与界面定位使用。

## 80.2 语法

### `feature/grammar/GrammarScreen.kt` · 30616 B
- 入口：`Route.Grammar` 由 `AppShell` 分发，也可从 `.stgx` 打开面板进入；`refreshKey` 递增即重载 `StgxRegistry`。
- 流程：两个分段页签“扩展 / 内置”，各带搜索框与独立排序枚举（导入按名称、扩展名或来源，内置按名称或扩展数）；导入走 `rememberStrataPicker` 选文件，复制进 `files/stgx_extensions` 后 reload 并刷新列表。
- 卡片与动作：`GrammarCardShell` 统一图标、标题、副标题、扩展名徽标与四色预览行；导入卡可导出（`StgxParser.toJson` 写进 Download）或删除（按 id 匹配文件删除后 reload），内置卡只能导出 `.tmLanguage.json`。
- 产出：解析失败的文件折叠在错误色卡片里，显示原因并支持逐个删除；列表为空时回落到 `ExpressiveEmptyState`，加载中用 `MorphLoader`。

### `core/text/GrammarCatalog.kt` · 4612 B
- 入口：`TextMateEngine.init` 解析 assets 内的语言、文件类型与主题清单。
- 流程：语言条目记录名称、scope、语法路径、可选语言配置与内嵌语言映射；文件类型清单给出扩展名、完整文件名与名称到 scope 三张表，`EditorLanguage` 负责把 jsonc 与一批常见语言名换成显示名。
- 流程（查找）：`languageFor` 先匹配完整文件名再取扩展名；`closure` 用带访问标记的深度优先，把 include 依赖与内嵌语言展开成有序、去重的加载序列。
- 产出：按显示名排序的 `languages` 候选表、`extensionsOf(scope)` 反查、`includedScopes` 同时支持 JSON 与 plist 两种 include 写法。

### `core/text/StgxRegistry.kt` · 4764 B
- 入口：`StrataApp.onCreate` 的 `reload`、`TextMateEngine.init` 的 `load`、语法页与插件仓库在增删后触发重载。
- 流程：先读 `assets/grammars/*.stgx` 记为内置，再读 `files/stgx_extensions/*.stgx` 记为导入；每个包经 `StgxParser.parse` 校验，由 `StgxCompiler` 生成 scope 与 TextMate JSON；同 id 冲突时用户包覆盖内置，其余冲突与解析失败都落进失败表。
- 产出：`allEntries`、`importedGrammars`、`builtInGrammars`、`failedEntries` 四个查询面，以及扩展名到条目的索引——文件列表据此取 `iconForExtension`、`tintOfExtension`、`hueOfExtension` 与三色 `colorsOfExtension`。
- 产出（容错）：任何包出错都不抛出，只记 `StgxFailure` 并写日志；`isLoaded` 让调用方跳过重复加载。

### `core/text/StgxParser.kt` · 3932 B
- 入口：`StgxRegistry` 解析内置与用户包；语法页导出时反向序列化。
- 流程：JSON 解析关闭未知键容忍，逐项校验 id 只含字母数字与 `-`、`_`，扩展名非空且不带点，规则非空，色相限于 0–360，`iconTint` 必须是 16 个文件类别之一；规则要求 `match` 与 `begin+end` 恰好其一，子模式只能挂在 begin/end 规则上并递归校验。
- 产出：`StgxGrammar`（图标前景/背景/暗色背景、id、名称、扩展名、图标规格、色调、色相、高亮开关、注释配置、规则树、可选 scope），`toJson` 供导出；`StgxCompiler.compile` 把规则树编译成 `name`/`scopeName`/`fileTypes`/`patterns` 的 TextMate 语法，scope 缺省为 `source.stgx.ext.<id>`。

### `core/text/StgxIcons.kt` · 3011 B
- 入口：文件列表、语法卡片等按扩展名或规格字符串取图标。
- 流程：内置 `ImageVector` 表把 terminal、json、description、code、image、video、audio、pdf、font、apk 等别名映射到 Material 图标，Python 单独走 drawable；其余规格只在判定为 base64 数据时才当位图解码。
- 产出：`vectorOf`、`drawableOf`、`bitmapOf` 三个解析入口与 `defaultVector` 兜底，`*OfExtension`、`drawableOfFile` 直接查 `StgxRegistry`。

### `core/text/StgxIconLoader.kt` · 1246 B
- 入口：`StgxIcons.bitmapOf` 遇到非内置规格时调用。
- 流程：先查 32 项 `LruCache`；`isBase64Spec` 接受 `data:image/` 前缀，或长度超过 64 且只含 base64 字符的串；解码后超过 1 MB 直接放弃，失败只写日志。
- 产出：`ImageBitmap?`；成功与失败都写入缓存，避免对同一坏规格反复解码。

## 80.3 文本与 Markdown

### `core/text/TextPager.kt` · 5594 B
- 入口：`TextEditorViewModel.shouldPage` 判定后建索引，翻页读取与保存重组都回到这里。
- 流程：按字符集选单字节、UTF-8、UTF-16LE/BE 或“仅按换行”模式，顺序扫 64 KB 块，累计到约 256 KB 且在换行处切页；超过 512 KB 仍未遇换行时，在不切断多字节序列和代理对的位置强制切页；每页记录起止偏移、首行号与行数。
- 流程（读写）：`readPage` 按偏移读整页，`decode` 用替换策略解码并用回编码比对判断是否无损，`assemble` 逐页写入替换内容或原样拷贝未改页。
- 产出：`pageOfLine` 把全局行号定位到页，`pageable` 让不支持分页的编码退回整读。

### `core/text/TextEncoding.kt` · 7718 B
- 入口：编辑器与 Markdown 阅读器的全部解码，以及保存时的编码和行尾转换。
- 流程：`detect` 先看 UTF-8/UTF-16 BOM，再严格验证 UTF-8，然后用高位字节与双字节对的比例排除或确认 windows-1252，最后交给 juniversalchardet 探测（不足 256 字节时改用 GB2312 严格解码）。
- 流程（保存）：`encode` 按字符集补 BOM，`canEncode` 判断目标编码能否表示全文，`convertLineEndings` 统一行尾；`lineEnding` 统计 CRLF 与单独 LF、CR 的数量取多数。
- 产出：15 种可选编码的 `choices` 与稳定标签 `labelOf`；`looksBinary` 用 BOM 例外加 8 KB 内 NUL 判定二进制；`detectSample` 为只有头部样本的场景提供前缀版校验。

### `core/text/EditTracker.kt` · 1403 B
- 入口：ViewModel 在加载、改文案、翻页与保存处调用。
- 流程：`reset` 记住当前页的干净文本、磁盘格式与页码；`changed` 只比长度与内容来置脏；`leave` 离页时把改动存进页表（无改动则移除），`enter` 进页时取回并恢复脏标记。
- 产出：`dirty(format)` 综合“当前页有改动、其他页有改动、格式与磁盘不同”三件事；`edits(current)` 汇总含当前页的改动表，分页保存据此只重写改动页。

### `core/markdown/MarkdownOutline.kt` · 1275 B
- 入口：`MarkdownScreen` 在文档解析成功后调用，结果供大纲抽屉使用。
- 流程：只遍历文档根节点的直接子节点，把 ATX 1–6 与 setext 1–2 映射成层级，其余节点跳过；标题取首个非空行并去掉首尾 `#`。
- 产出：`MarkdownHeading(title, level, index)` 列表，`index` 是节点在子节点中的序号，供列表滚动精确定位。

### `core/markdown/MarkdownLinks.kt` · 2909 B
- 入口：Markdown 正文的链接点击与图片加载。
- 流程：空串与陌生命名 scheme 归为不支持，`#` 开头视为页内锚点，http、https、mailto 交给外部应用；`file:` 与相对路径按文档所在目录拼接，去掉查询串、解百分号转义、规范化 `.` 与 `..`，带片段时保留 fragment。
- 产出：`MarkdownLink` 四态（Web、LocalFile、Anchor、Unsupported）；`imagePath` 只在解析成本地文件时返回路径，供图片渲染取图。

### `feature/markdown/MarkdownScreen.kt` · 17232 B
- 入口：`Route.Markdown(path)`，来自文件打开器、编辑器里的预览按钮或其他预览页的跳转；参数带 root 开关、编辑回调与本地文件打开回调。
- 流程：进入即 `vm.load`，成功后用 mikepenz Markdown 的 `LazyColumn` 按节点分段渲染（偏移作 key）；排版取 M3 六级标题与正文样式，整体在 0.5–2.0 倍之间缩放；代码块与代码围栏走高亮版本，任务列表用 `MarkdownCheckBox`。
- 交互：`LocalUriHandler` 换成自定义解析器——网页起外部 Activity，本地文件先判存在（root 模式下经 `RootManager` 再看一次）再交给 `onOpenLocal`，锚点提示不支持；返回键先关大纲抽屉再退出；顶部提供目录、字号与编辑。
- 产出：本地图片经 `LocalImages` 用 Coil 加载，远程地址显示破图占位；失败时给出错误与“在编辑器中打开”按钮，不会静默空白。

### `feature/markdown/MarkdownViewModel.kt` · 2594 B
- 入口：`MarkdownScreen` 以固定 key `markdown` 取用，路径变化即重载。
- 流程：IO 线程按本地可读或 root 选择 `FileAccess`，超过 8 MB 抛 `TooLarge`，否则整读后 `TextEncoding.decode`，再在 Default 线程 `parseMarkdown`；回写前用路径比对丢弃过期请求。
- 产出：`MarkdownUiState(path, loading, document, error)`；同路径重载保留旧文档，避免刷新时闪白。
