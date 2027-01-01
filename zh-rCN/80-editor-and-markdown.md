# 80 · 文本编辑器、语法与 Markdown

> 范围：`feature/editor/`、`feature/grammar/`、`core/text/`、`core/markdown/`、`feature/markdown/`。
> 路由与打开策略见 `10`，`FileItem` 等共享模型见 `15`，编辑器偏好 `EditorPrefs` 的持久化见 `52`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 80.1 编辑器

### `feature/editor/TextEditorScreen.kt` · 63977 B
- 更新：纵/横向进度条只在对应方向存在可滚动范围时出现；滑块可拖动滚动，指示器可见性由实时滚动状态驱动。
- 更新：统计栏位于顶栏正下方且可点击（打开文件信息对话框），文件名显示在统计栏而不是顶栏标题；保留底部符号栏、增加滚动进度条，并为 HTML 与 Markdown 都提供预览入口。
- 入口：`AppShell` 在 `Route.Editor(path)` 上装配，注入路径、root 开关、`EditorPrefs` 与写回回调；Markdown 预览页的“编辑”压入同一路由，`.md` 打开时还带一个“预览”回调。
- 流程：`vm.load` 之后，每次 `loadSeq` 变化就把 `vm.takeText()` 交给 `EditorController.setText`，随后套用行尾与待跳转行；主题、语言、自动换行、行号、空白符、字号、`EditorPrefs`、只读这八条 `LaunchedEffect` 各自只作用于已挂载的编辑器，无语法时退回 `EmptyLanguage`。
- 生命周期与离开：`LifecycleResumeEffect` 每次回前台检查外部修改；`DisposableEffect` 收起键盘并把当前文本 `stash` 回 ViewModel；返回键先关查找栏，有未保存改动则弹三键对话框（保存 / 放弃 / 取消）。
- 产出：顶栏标题只显示文件名，因此仍能容纳 undo/redo、保存（仅脏且非只读）、可运行文件才出现的运行按钮、查找开关与溢出菜单（转行、取色、文本处理、语法、主题、字号、编码、行尾、重载和十六进制）；底部统计栏拼出行列（分页时加上首页偏移）、页码、总行数、文件大小、编码与 BOM、行尾、语法和只读标记，位于页码栏与符号栏之上。内容可滚动时，右侧与底边的细进度条显示纵向与横向滚动位置。

### `feature/editor/TextEditorViewModel.kt` · 23124 B
- 入口：屏幕创建即持有；`load(path, rootEnabled, charset, force)` 是唯一加载入口，同路径重复调用只递增 `loadSeq` 重放已缓存文本，强制重载才重读磁盘。
- 流程：IO 线程先 `TextMateEngine.init`，按本地可写或 root 开关选 `LocalFileAccess` 与 `RootManager.access`，取 1 MB 头部样本；`shouldPage` 对超过 1 MB、或 128 KB 以上且最长行超 32 KB 的文件启用分页，二进制 XML 与资源表永不翻页；可翻页编码用 `TextPager.index` 建索引，否则超过 20 MB 只标 `tooLarge`，其余整读。整读路径先试 `BinaryResources` 把二进制 XML 转成可编辑文本、把 `resources.arsc` 转成只读转储，失败才走 `TextEncoding.decode` 得到字符集、BOM 与行尾；分页时只解首页并按页行数求和得到总行数。
- 产出：`EditorUiState` 驱动整个界面；`save` 依次做行尾转换、可编码校验（失败置 `encodingProblem`）、`FileBackup.beforeSave`、写入、更新 `stamp` 并复位 `EditTracker`，分页保存把改动页与转码页流式写入缓存临时文件再整体覆盖并重建索引。
- 分页缓存：最近解码的若干页保存在小型 LRU 中，打开或翻页后预取下一页/上一页，减少重复翻页时的磁盘读取与慢速解码等待。
- 外部修改：`checkExternalChange` 比对 `lastModified` 与长度同 `stamp` 是否一致，不同即置 `externallyModified`；`ignoreExternalChange` 只把当前磁盘戳记作新的比对基准，不重读内容。

### `feature/editor/EditorController.kt` · 12216 B
- 更新：每帧绘制前采样滚动位置使进度条在惯性滚动时保持同步，布局监听刷新滚动范围，`scrollToFraction` 为拖动滑块设置编辑器滚动位置。
- 更新：滚动事件更新进度条使用的滚动位置与范围；关闭 Sora 编辑器自带滚动条，只保留叠加的蓝色滑块与灰色轨道。
- 入口：屏幕 `remember` 一个实例，`CodeEditorView` 在工厂里 `attach`，视图释放时 `detach`。
- 流程：`attach` 订阅内容变更（刷新 undo/redo 与行数，非整段设置时回调 `onEdited`）、选区变更（行列、命中序号）、滚动事件（更新 `scrollX`/`scrollY` 与进度条读取的最大范围）与查找结果发布事件；查找支持普通、正则与整词，正则先自行编译以便给出错误文案，替换与全部替换委托 `EditorSearcher`。
- 扩展动作：符号插入（制表符走 `indentOrCommitTab`）、读光标处颜色并原位改写、选区快照与带内容校验的替换（原文已变则拒绝）、按行列选中并滚动到可见。
- 产出：`applyOptions` 一次性把缩进宽度、自动缩进、括号补全、粘性滚动、括号高亮、当前行、双指缩放、缩进参考线、行号固定与光标动画写进 Sora；`setLineEnding`、`setTypeface`、`setShowWhitespace` 分别同步行尾、字体与不可见字符绘制。

### `feature/editor/TextMateEngine.kt` · 9371 B
- 入口：`StrataApp.onCreate` 预载、ViewModel 首次加载、语法页与主题切换都会调 `init`；`ready` 加锁，只初始化一次。
- 流程：注册 `AssetsFileResolver` 后解析 `textmate/` 下的语言、文件类型与主题三份清单，逐个 `ThemeModel` 载入并默认第一个；接着 `StgxRegistry.load` 把声明高亮的 STGX 语法编译成 TextMate JSON 注入语法注册表，并记入已载 scope。
- 流程（按需）：`language(scope)` 用 `GrammarCatalog.closure` 展开 include 与内嵌语言依赖，只加载尚未载入的语法，先把当前主题同步给语法表，再 `TextMateLanguage.create`。
- 产出：`catalog`、`themes`、`theme(id)`、`activateTheme`、`loadDynamicGrammar`（插件注册动态语法用）与 `previewColorsFor`——后者从当前主题的 `tokenColors` 抽出关键字、字符串、注释、数字四色，给语法页做配色预览。

### `core/text/MtsxLanguages.kt` · 1407 B
- 入口：`TextEditorViewModel.resolveLanguage` 对每个打开的文件先问它，语法选择器列出 `all()`。
- 流程：把文件后缀交给 `MtsxCatalog` 匹配并返回普通 `EditorLanguage`；语法本身就是 TextMate 语法，不再另建 MT 语言。
- 产出：`languageFor(name)` 与 `all()`，作用域为 `source.mtsx.<grammar>`。

### `core/text/mtsx/MtsxCatalog.kt` · 5578 B
- 入口：`MtsxLanguages.init` / `StrataApp` 预热以及首次编辑器加载；单个 `synchronized` 守卫保证幂等。
- 流程：对 `assets/mtsx/*.mtsx` 走两趟：第一趟用 `MtsxParser`/`MtsxCompiler` 解析并建立标题、后缀两张查找表，第二趟用 `MtsxTextMate.grammar` 翻译每个语法，并借助查找表把 `childrenSyntax` 里的名称（`.js`、`PHP-Code` 等）解析成真实作用域，供内嵌语法使用；隐藏或无后缀的定义只注册、不进选择器，坏文件跳过而不抛出。
- 产出：`all()` 的 TextMate 语法项、`scopeFor`/`titleFor`/`extensions` 查询，以及按当前主题合并全部语法样式的 `styledScopes(dark)`。

### `core/text/mtsx/MtsxGrammar.kt` · 32005 B
- 更新：带继承的样式项（`child > parent, @B`）保留父样式名与标志位；块级起止模式会解析 `include` 引用，Java/PCRE 内联标志会转换为 Oniguruma 标志，块保留 `childrenStyle`，带保护的 `mustMatchEnd` 内联规则要求同一行闭合（并提供行尾回退），避免未配对的强调吞掉后续文档；主题也补上标签、属性和属性键的内置样式。
- 入口：由 `MtsxCatalog` 每个资源构建一次，文件的每一行都复用它。
- 流程：`MtsxCompiler.compile` 读取 `name`、`hide`、`ignoreCase`、`styles` 组与 `defines`/`contains` 规则树；`indexDefines` 建立名称到正则的表（重算四轮，好让前向 `include()` 引用收敛），`readDefines`/`readRules` 带环深限制地展开 `include` 与 `{include: "x"}`，`childrenSyntax` 随规则保留供内嵌语法使用，`patternOf` 先用 `compilePattern` 规范化规则（把 Java 专有的 `\p{java...}` 字符属性与 `\uXXXX` 转义改写成 Oniguruma 兼容形式），再用 `java.util.regex.Pattern` 校验（非法正则丢弃而不抛出）。
- 产出：`MtsxRule`（match/start/end 模式、样式、组样式、`fail`、`childrenStyle`、`childrenSyntax`、`lineBackground`）、`root` 规则、后缀表、给主题用的 `stylesOf`，以及带明暗两套颜色与 `@B`/`@I`/`@U`/`@S` 装饰的 `MtsxStyleTable`。

### `core/text/mtsx/MtsxTextMate.kt` · 7442 B
- 更新：为解析后的 MT 样式生成的主题 tokenColors 同时带前景/背景与 fontStyle，使加粗、斜体与下划线落到编辑器 span 上；无法解析的嵌入语法会被跳过而不是生成缺失作用域；Markdown 资源还从 URL 字符集中排除 `)` 并使用显式围栏结束模式。
- 入口：`MtsxCatalog.ensureLoaded` 翻译全部语法，`TextMateEngine.themeWithMtsx` 取颜色。
- 流程：规则转成 TextMate JSON——`match` 规则保留 `name` 与 `captures`，块规则保留 `begin`/`end` 及 `beginCaptures`/`endCaptures`、嵌套 `patterns`，`childrenSyntax` 追加一条内嵌语法的 `include`；每个 MT 样式映射到 `mtsx.<id>.<style>` 作用域，`themeTokenColors` 再把样式表转成带 `foreground`、`background` 与 `fontStyle`（`bold`、`italic`、`underline`、`strikethrough`）的 `tokenColors`；能在零字符上匹配的 `match` 规则会被跳过，避免 TextMate 分词器停滞。
- 产出：语法 JSON 字符串、`idOf`/`scopeOfGrammar`/`scopeOfStyle` 辅助函数与主题颜色列表。

### `core/text/mtsx/MtsxParser.kt` · 17727 B
- 入口：`MtsxCompiler.compile` 与 `stylesOf` 解析同一份源码；MT 导出的就是这套 DSL。
- 流程：对大括号文档做递归下降。条目间可用逗号、换行，甚至完全省略分隔符；键后接 `:` 或 `=>`；`styles` 组按行读取（一行一个样式）；数组接受 `"name": value` 形式的键值；值包括字符串、`#RRGGBB#AARRGGBB` 颜色、`/regex/` 字面量、`@BIUS` 标记、`<Marker>` 标识符、`keywordsToRegex(...)` 以及 `+`/`>`/`=> FAIL` 运算符；`include("x")` 与 `var("x")` 先保留为未解析节点，由编译器统一展开。只有 `//` 注释，因此 `/*/` 仍是正则。
- 产出：不可变的 `MtsxValue` 树（`Obj`、`Arr`、`Text`、`Regex`、`Color`、`Num`、`Ident`、`Builtin`、`Flags`、`Inherit`、`Fail`、`Concat`、`Include`、`Var`）；失败抛带字符偏移的 `MtsxParseException`。

### `feature/editor/EditorColors.kt` · 4410 B
- 入口：主题或深浅色变化时由 `TextEditorScreen` 构造配色方案。
- 流程：`EditorChrome.from` 把 M3 色板映射成背景、行号槽、当前行、选区、光标、块线、滚动条、补全窗、匹配、分隔符、不可见字符等色位，透明度按用途分级；`StrataColorScheme` 继承 `TextMateColorScheme`，在 `applyDefault` 之后再把 chrome 色覆盖上去，使 TextMate 主题与界面材质一致。
- 产出：自动主题模式下的编辑器骨架配色；`autoThemeId` 按明暗给出 `light-plus` 或 `dark-plus`，`isDarkBackground` 用亮度加权判断底色深浅。

### `feature/editor/CodeEditorView.kt` · 1920 B
- 更新：关闭 Sora 自带滚动条，仅保留组件层的纵向/横向滚动进度条；编辑器加载期间也禁止拖动。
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

### `core/text/StgxRegistry.kt` · 5182 B
- 入口：`StrataApp.onCreate` 的 `reload`、`TextMateEngine.init` 的 `load`、语法页与插件仓库在增删后触发重载。
- 流程：先读 `assets/grammars/*.stgx` 记为内置，再读 `files/stgx_extensions/*.stgx` 记为导入；每个包经 `StgxParser.parse` 校验，由 `StgxCompiler` 生成 scope 与 TextMate JSON；同 id 冲突时用户包覆盖内置，其余冲突与解析失败都落进失败表。
- 产出：`allEntries`、`importedGrammars`、`builtInGrammars`、`failedEntries` 四个查询面，以及扩展名到条目的索引——文件列表据此取 `iconForExtension`、`tintOfExtension`、`hueOfExtension` 与三色 `colorsOfExtension`。
- 产出（容错）：任何包出错都不抛出，只记 `StgxFailure` 并写日志；`isLoaded` 让调用方跳过重复加载。

### `core/text/StgxParser.kt` · 4569 B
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

### `core/text/TextEncoding.kt` · 9805 B
- 更新：批处理类脚本仅在字节为纯 ASCII 时默认 ASCII；能按 GB18030 解码的旧中文批处理文件保留 GB18030，避免破坏中文路径。
- 入口：编辑器与 Markdown 阅读器的全部解码，以及保存时的编码和行尾转换。
- 流程：`detect` 先看 UTF-8/UTF-16 BOM，再严格验证 UTF-8，然后用高位字节与双字节对的比例排除或确认 windows-1252，最后交给 juniversalchardet 探测（不足 256 字节时改用 GB2312 严格解码）。`prefersAscii` 标出批处理类脚本（`.bat`、`.cmd`、`.reg`、`.inf`、`.vbs`、`.vbe`、`.wsf`、`.wsh`）；这类文件的纯 ASCII 内容（无论是否带 UTF-8 BOM）报告为 US-ASCII 并清除 BOM 标记，保存时不再写出 BOM。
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

### `feature/markdown/MarkdownScreen.kt` · 13749 B
- 入口：`Route.Markdown(path)`，来自文件打开器、编辑器里的预览按钮或其他预览页的跳转；参数带 root 开关、编辑回调与本地文件打开回调。
- 流程：进入即 `vm.load(path, rootEnabled, dark)`，主题切换时重载，产出的 HTML 交给 `PreviewWebView` 在 WebView 中渲染而不是 Compose 列表；大纲抽屉用转换出的标题表，点击标题调用 `controller.scrollToAnchor("h<行号>")`，字号菜单把 `textZoom` 在 50%–200% 之间调节。
- 交互：WebView 客户端把每次 `http`/`https` 跳转交给 `onExternalUrl`，由 `MarkdownLinks.resolve` 区分网页（外部 Activity）与本地文件（先判存在、root 回落，再 `onOpenLocal`）；返回键先关大纲抽屉再退出；顶部提供目录、字号与编辑。
- 产出：失败时给出错误与“在编辑器中打开”按钮，不会静默空白；预览用 WebView 的 `localStorage` 按文档路径记住滚动位置。

### `feature/markdown/MarkdownViewModel.kt` · 2869 B
- 入口：`MarkdownScreen` 以固定 key `markdown` 取用，路径或主题变化即重载。
- 流程：IO 线程按本地可读或 root 选择 `FileAccess`，超过 8 MB 抛 `TooLarge`，否则整读后 `TextEncoding.decode`，再在 Default 线程 `MarkdownHtml.render(text, dark)`；回写前用路径比对丢弃过期请求。
- 产出：`MarkdownUiState(path, loading, html, title, outline, error)`；同路径重载保留旧 HTML，避免刷新时闪白。

### `core/markdown/MarkdownHtml.kt` · 22919 B
- 入口：`MarkdownViewModel` 转换文档，`PreviewWebView` 用它的 `ASSET_BASE` 取内置 CSS/JS，链接策略与 `MarkdownLinks.safeUrl` 共用。
- 流程：逐行游标产出块级元素——带语言 class 的围栏代码、行首 front matter、带 `id="h<行号>"` 的 ATX/setext 标题、分隔线、递归渲染的引用块、带复选框的有序/无序嵌套列表、带对齐的表格与段落；每个块都带 `data-source-start`/`data-source-end`，供预览把元素映射回源码行并恢复滚动。
- 流程（行内）：代码、图片、链接、自动链接、加粗、斜体、删除线与反斜杠转义由同一个扫描器渲染；插入前统一转义 HTML，`safeUrl` 只放行 `#`、相对路径、`http`、`https`、`mailto` 与 `data`，其他协议一律替换为 `https://markdown.invalid/`。
- 产出：`Rendered(html, outline, title)`，HTML 是完整文档（`data-theme`、viewport、`preview.css` 与 `preview.js`），大纲驱动抽屉，title 填进顶栏。

### `feature/markdown/PreviewWebView.kt` · 13305 B
- 更新：HTML 主文档重新通过 `strata.file` URL 加载（恢复正常渲染）；`openPreviewFile` 仍会为主文档及受限目录中的相对资源回退到 root 与 Shizuku 访问。
- 入口：两个预览页都以 `AndroidView` 挂载它；`PreviewController` 暴露 `scrollToLine`、`scrollToAnchor`、`find`。
- 流程：开启 JavaScript 与 DOM 存储，同时关闭网络加载、文件访问与内容访问；`shouldInterceptRequest` 响应两个伪主机——`_assets_` 映射到 `assets/preview/preview.css|preview.js`，`strata.file` 经 `Uri.encode(path, "/")` 映射回文件系统，只服务 GET/HEAD，其余返回 405/403/404。因此相对图片按文档目录解析；调用方可传 `allowedRoot` 限定子目录，但随应用发布的预览故意不限制。
- 流程（两种模式）：Markdown 传 `html` 与 `baseDir`，用 `loadDataWithBaseURL` 加载；HTML 页传 `filePath` 与 `baseDir`，实现通过 `openPreviewFile` 读取主文档并以 base64 data 加载、以原目录 URL 作为 base，让 WebView 继续嗅探 meta 字符集，同时让相对脚本/样式/图片按原目录解析。`openPreviewFile` 依次尝试普通读取、root、Shizuku 访问，使受限目录的主文档与相对资源都能工作；文件读不到时退回 `strata.file` URL。`shouldOverrideUrlLoading` 把网页交给 `onExternalUrl`、本地文件交给 `onLocalFile`。
- 产出：`mimeOf(file)` 供资源响应使用，`textZoom` 在每次重组时生效，字号菜单无需重载即可生效。

### `feature/markdown/HtmlPreviewScreen.kt` · 5284 B
- 更新：直接把原始文档路径交给预览；受限目录改由拦截器的特权访问回退读取，不再复制主文件到缓存。
- 入口：HTML 打开器与预览内的本地链接会压入 `Route.HtmlPreview(path)`。
- 流程：文件不可直接读时依次尝试 root 与 Shizuku 访问，经 `MediaFiles.readable` 复制，再由 `PreviewWebView` 以原始文档目录为基准供给；目录内的脚本、样式与图片可用，指向另一个 `.html` 的链接打开新预览，其他链接沿用 Markdown 的链接策略。
- 产出：顶栏含文件名、返回与编辑；不限制预览目录，与需求要求的 MT 行为一致。

## 80.4 多文件编辑与分页标准（v2.3.0）

### `feature/editor/EditorWorkspace.kt` · 1500 B
- 入口：`TextEditorScreen` 打开文件时调用 `open`，文件面板据此列出已打开文件。
- 流程：按路径保存 `EditorSession`（`TextEditorViewModel`、最小化、保留标记）；关闭时释放 ViewModel；离开编辑器时清理既未最小化也未保留且不脏的会话。
- 产出：跨屏幕保留多文件编辑状态，支持最小化、保留、切换与关闭。

### `feature/editor/TextEditorScreen.kt` · 63977 B
- 更新：顶部新增“已打开的文件”入口，打开左侧文件面板；面板列出全部会话并显示脏标记、最小化标记与保留图钉，支持选择其他文件、最小化当前文件、关闭会话与通过内置选择器打开更多文件；切换文件时暂存当前文本并恢复目标会话文本。
- 更新：`onOpenHex` 与预览回调改为接收活动文件路径，分页阈值对齐 MT（超过 20,000,000 字符才分页）。

### `feature/hex/HexWorkspace.kt` · 1227 B
- 入口：`HexEditorScreen` 打开文件时调用 `open`。
- 流程：按路径保存 `HexEditorViewModel` 会话及其最小化/保留标记；关闭时先关闭文档再取消 ViewModel 作用域。
- 产出：十六进制编辑器多文件会话；切换文件保留各自的修改、撤销与选区。

### `feature/hex/HexEditorScreen.kt` · 37266 B
- 更新：顶部新增文件面板入口；面板支持切换、最小化、保留、关闭会话与打开更多文件；切换文件直接使用对应 ViewModel 的文档状态；离开或放弃修改时按最小化/保留标记清理会话。

## 80.5 第二轮测试修正（v2.3.0）

- `feature/editor/TextEditorScreen.kt` · 63957 B：打开文件面板增加关闭按钮与当前会话选中底色；切换/最小化/离开时把当前文本同时写入会话草稿与 ViewModel，离开时仅在编辑器未脱管时暂存，避免 `stash("")` 覆盖导致切回文件空白；新增 `LaunchedEffect(activePath)` 恢复会话草稿。
- `feature/hex/HexEditorScreen.kt` · 37246 B：文件面板同样增加关闭按钮与选中底色。
- `feature/explorer/ExplorerScreen.kt` · 67702 B：顶栏新增文本编辑器按钮，可直接进入已有编辑器会话或选择文件；快捷方式动作改为选项对话框。

## 80.6 第三轮测试修正（v2.3.0）

- `feature/editor/TextEditorScreen.kt` 与 `feature/hex/HexEditorScreen.kt`：打开文件面板的选中行增加左右内边距，选中底色不再贴住文件名。

## 80.7 字体跟随（v2.3.0）

- `ui/theme/Theme.kt`：新增 `LocalActiveFontFile`，向编辑器提供启用字体的文件路径。
- `feature/editor/CodeEditorView.kt` · 1920 B：编辑器文本与行号使用启用字体（未启用时回退等宽字体），并在字体变化时更新。
- `feature/markdown/PreviewWebView.kt` · 13305 B：拦截 `strata.preview/_font_/` 提供启用字体文件，并在页面加载完成后注入 `@font-face` 与全局字体样式；Markdown 预览在字体变化时重新加载。
