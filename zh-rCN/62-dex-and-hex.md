# 62 · DEX、十六进制与数据库

> 范围：`core/dex/`、`feature/dex/`、`core/hex/`、`feature/hex/`、`core/db/`、`feature/db/`。
> DEX 与 Hex 页面的打开策略、路由分发见 `10`；构建日志与 `runBuild` 见 `45`；代码编辑器组件（`CodeEditorView`、`FindBar`）见 `80`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 62.1 DEX 核心（索引、树、搜索、转换、反编译、smali）

### `core/dex/DexIndex.kt` · 4437 B
- 入口：`DexViewModel` 每次打开文件调用 `load`；`DexTools.listClasses`、`classToSmali` 与所有引用跳转都经它。
- 流程：`DexFileFactory.loadDexContainer` 读 dex/apk/jar，收集各 `DexBackedDexFile`，同名类型用 `putIfAbsent` 合并成一张类表，类列表按小写全限定名排序。`smali` 用 baksmali 的 `BaksmaliOptions`（参数寄存器、`.local`、顺序标签、调试信息，API 取 `maxOf(24, dex.opcodes.api)`）写进 `StringWriter`，默认再经 `SmaliText.readable` 还原可读字符串。
- 解析：`resolveMethod`/`resolveField` 先沿 `superclass` 上溯，再按接口广度优先展开，命中即返回声明类；`target` 把类型/方法/字段引用变成 `DexTarget`，方法字段再用 `SmaliOutline` 定位到行与列。
- 产出：一份可跨类解析的索引，是类树、搜索、跳转与回写共同的数据底座。

### `core/dex/DexTree.kt` · 2852 B
- 入口：`DexViewModel` 加载成功后用类列表构造，类树页逐层取 `children`。
- 流程：初始化一次遍历统计每包的直属类、直接子包与含子包的总类数；`children` 先 `compact` 掉「无直属类且只有一个子包」的中间层，再按标签排子包、按简单名排类。`shown`/`landing` 决定压缩后落在哪个可见路径，`parent`/`crumbs` 生成可点击面包屑。
- 产出：包树节点（`Package` 带计数、`Class`）与导航路径；过滤为空时退化成扁平类列表。

### `core/dex/DexSearch.kt` · 11689 B
- 入口：`DexViewModel.runSearch`；查询是 `DexSearchQuery`，含五种 `DexSearchMode` 与大小写、整词、正则、限定包开关。
- 流程：`TextMatcher` 统一匹配——正则走编译后的 `Regex` 并跳过空匹配，字面量走 `indexOf`，整词按字母数字下划线判边界。`CLASSES` 只比全限定名；`STRINGS` 先扫每个 dex 的 `stringSection` 得到命中字符串集合，再只保留真正引用它们的类（注解、字段初值、指令里的 `StringReference`）；`METHODS`/`FIELDS` 只认 `SmaliOutline.member` 认出的声明行。
- 并发：候选类分给至多四线程，结果按提交顺序发布、经回调增量抛出；命中达 2000 或类扫完即停。
- 产出：`DexSearchResult(hits, truncated, searched, total)`；`hit` 把上下文裁到 240 字符并给出高亮区间，调试行（`.param`、`.local`、`.source` 等）不参与字符串匹配。

### `core/dex/DexTools.kt` · 11427 B
- 更新：dex→jar 逐个处理归档中的 dex，并按每批 1000 个类分批翻译且跳过调试信息，同时把意外错误（含 OOM）转为可报告的构建错误，以限制峰值内存、避免大型 APK OOM。
- 入口：`DexViewModel` 的转换菜单、保存流程与 `DexScreen` 成员表。
- 流程：`dexToJar` 用 dex2jar 翻译到临时目录再压 zip（`topoLogicalSort`、保留调试信息），结束删临时目录；`disassemble` 用 baksmali 多线程反汇编，多 dex 时按条目建子目录；`replaceClassSmali` 把编辑后的 smali 汇编成类，与原 dex 的类合并（同名替换、新类追加）后写回；`replaceClassInApk` 先定位含该类的 dex 条目，抽出、重建、再 `ZipEditor.put` 换回原包。
- 辅助：`extractDexContaining` 供 Java 反编译单独抽出目标 dex，`assembleSmali`/`writeDex` 按 API 建 opcodes，`DexClass` 提供 fqcn、简单名、包名与 smali 相对路径。
- 产出：dex↔jar、dex→smali、单类改写的落盘操作，步骤与字节数都经 `BuildListener` 上报。

### `core/dex/DexConvert.kt` · 10197 B
- 入口：构建入口调用，方向是 smali 目录 → dex 与 jar → dex。
- 流程：`smaliGroups` 只在存在两个以上 `classes`/`classesN` 目录且全部文件都在其中时才分组，否则并成一组；`smaliToDex` 逐组用 `SmaliAssembler` 汇编，`apiFor` 报出更高 API 就整体提档重来；`jarToDex` 从 zip 取 `.class`（跳过 `META-INF/` 与 `module-info.class`），交给 R8 的 `D8`（`CompilationMode.DEBUG`、`DexIndexedConsumer` 收集字节、告警最多 40 条）。
- 产出：只产出一个 dex 时写成 `base.dex`，多个时写成 `base-dex/classes*.dex`；全程走 `FileAccess` 并用 `FsUtil.uniqueSibling` 避让同名。

### `core/dex/JavaDecompiler.kt` · 5529 B
- 更新：反编译为 Java 时提取并分别反编译 APK 中的每个 dex，jadx 使用单线程；dex 之间执行 GC 以降低峰值内存。
- 入口：`DexViewModel` 的 Java 视图与「反编译为 Java」菜单。
- 流程：jadx 的 `JadxArgs` 关资源、关调试信息，线程数取 CPU 数（1–4），安全策略放开除 XML 解析器外的限制；`decompileToDir` 先 `load` 再 `saveSources` 到目录；`decompile` 用 `classFilter` 只保留目标类（含 `$` 内部类），按全名、`defpackage.` 前缀、再退到简单名匹配。
- 产出：单类 Java 源码加成员表——`members` 按 jadx 的 `defPos` 二分查行号，生成字段、构造器、方法条目（类型去包名，构造器写成 `类名(参数)`），供成员弹层跳转；或整份 Java 源码目录。

### `core/dex/SmaliAssembler.kt` · 5439 B
- 入口：`DexConvert.smaliToDex`、`DexTools.assembleSmali` 与 `replaceClassSmali`。
- 流程：内部持一个 dexlib2 `DexBuilder`；`add(source, text)` 先跑 smali 的 flex 词法，把 ERROR 通道的 token 记成 `SmaliError`，再解析成 AST 由 tree walker 写入 builder；两级的识别错误都带源文件名与行列，出错返回 false 但保留已处理类。
- API：`apiFor` 检测 `invoke-polymorphic`、`invoke-custom`、`const-method-handle`、`const-method-type`，出现则至少提到 28。
- 产出：无错时 `build()` 把 builder 写进 `MemoryDataStore` 得到 dex 字节；有错抛 `SmaliSyntaxException`（单错带行列、多错给条数），保存失败时据此把光标跳到首个带行号的错误。

### `core/dex/SmaliOutline.kt` · 3819 B
- 入口：成员弹层、`DexSearch` 的方法/字段模式、`DexIndex.target` 的成员定位。
- 流程：逐行判断 `.method` 与 `.field`；方法在 `(` 前取名字、按描述符切参数与返回、从标志里读 `static`，`<init>`/`<clinit>` 归为构造器；字段从最后一个 `:` 切出名字与类型。`readable` 把描述符翻成 `int`、`String`、`byte[]`，`params` 借 `SmaliRefs.descriptorEnd` 拆参数。
- 产出：`ClassMember(kind, name, descriptor, label, line, isStatic, nameColumn)`；`nameColumn` 让编辑器精确选中成员名，`findMethod`/`findField` 供跳转使用。

### `core/dex/SmaliRefs.kt` · 5407 B
- 入口：编辑器点击与「跳转到定义」按钮把光标行列交给 `at`。
- 流程：先算注释起点与字符串字面量区间，字面量内的字符一律不认；随后扫每个 `->` 解析「所属类 → 成员」（`(` 是方法、`:` 是字段），`.method` 行额外解析整个原型；最后按分隔符边界补扫裸露的类型描述符。`descriptorEnd` 支持数组前缀、基本类型与 `L…;` 形式，遇非法字符即放弃。
- 产出：`RefSpan(start, end, ref)` 列表与列号到 `SmaliRef` 的映射；解析不到时 ViewModel 区分「不在文件里」与「未在该类定义」。

### `core/dex/SmaliText.kt` · 5276 B
- 入口：`DexIndex.smali(readable = true)`、搜索的字符串模式、引用扫描。
- 流程：`readable` 逐字符前进，只在字符串内部遇到 `\uXXXX` 时尝试解码——代理对拼成码点，`visible` 过滤控制、格式、私用区、未定义与各类分隔符，不满足就保留原转义；`literals` 与 `commentStart` 给出行内字符串与注释边界，`unescape` 处理 `\n`、`\t`、`\uXXXX` 等常见转义。
- 产出：更易读的 smali 文本，以及搜索与引用解析共用的「哪里是字符串、哪里是注释」判断。

## 62.2 DEX 界面

### `feature/dex/DexScreen.kt` · 36310 B
- 入口：`AppShell` 的 `Route.Dex`，传入 `path`、`originalPath`、`onBack`、`onLocate` 与 `onSignApk`，ViewModel 由 `viewModel()` 取得。
- 三态：有打开的类时显示类页，搜索打开时显示搜索页，否则显示类树页；返回键依次退搜索、清过滤词、回上级包、退出。类树页顶栏给出文件名与类数量（不可编辑时标只读），下面是类名过滤框、面包屑、包/类行与转换菜单；搜索页是查询框、模式 chip、大小写/整词/正则/限包 chip、进度条与命中列表，命中区间用 `AnnotatedString` 高亮。
- 类页：Smali/Java 分段按钮切换，代码由 sora 编辑器承载，`TextMateEngine` 按 `source.smali`/`source.java` 挂语法高亮并按背景明暗选主题。只读时点击 smali 引用即跳转，编辑时出现保存与跳转按钮，`FindBar` 做类内查找，成员表用底部弹层展示并可定位到成员名。
- 产出：`BuildDialog` 显示构建进度；有未保存改动离开时按 `DexLeave` 弹保存/放弃/取消；APK 改写完成后提示去签名并回调 `onSignApk`。

### `feature/dex/DexViewModel.kt` · 23031 B
- 入口：`DexScreen` 以 `open` 启动，全部状态收在一个 `DexUiState` 里。
- 打开：只有 `.dex`、`.apk`、`.jar` 可编辑；文件不可读时借 root 或 Shizuku 的 `FileAccess` 物化到 `cache/dex-view`，索引在 `Dispatchers.Default` 建好后同时生成类树，失败落到 `error`。
- 编辑与保存：`openClass` 在已有未保存改动时先置 `leave` 交界面裁决；smali 走索引反汇编，Java 视图先抽出所在 dex 再交 jadx，并缓存成员表；`dirty` 由编辑文本与 `savedSmali` 比对得出。`save` 按裸 dex、apk、jar 选择步骤序列，经 `runBuild` 执行 `replaceClassSmali` 或 `replaceClassInApk`，再物化写回，最后重载索引与类树。
- 产出：`DexUiState` 统一驱动类树、搜索与编辑；搜索先过 `TextMatcher.check`，命中以 150 ms 节流增量上屏且可中止，点命中带 `fromSearch` 打开类并把匹配位置作为 `find` 交给编辑器；`toJar`/`toSmali`/`toJava` 经 `fileTask` 输出，目录不可写时走 root/Shizuku。

## 62.3 十六进制文档、编解码与搜索

### `core/hex/ByteSource.kt` · 3683 B
- 入口：`HexEditorViewModel.open` 调 `ByteSources.openAny`，`HexDocument` 只面对 `ByteSource` 接口。
- 流程：接口给出尺寸、可写标记、按段读写与前后向查找。`open` 在原生桥可用时选 `NativeByteSource`（尺寸、读写、查找交给 `NativeBridge`），否则用 `FileChannelByteSource`（`RandomAccessFile`，写完 `fd.sync`）。`openAny` 先试本地，仅当 root 打开而本地不可写时改走 `RootManager.openChannel` 包成 `ChannelByteSource`：先试可写，失败降级只读。
- 产出：统一的分段读取与查找入口以及可写判定；越界或只读写入都抛带本地化文案的 `IOException`。

### `core/hex/ChannelByteSource.kt` · 1832 B
- 入口：`ByteSources.openAny` 走 root 通道时用它包住 `FileChannel`。
- 流程：读按位置循环 `channel.read` 直到填满或读到末尾，短读时收窄返回数组；写同样按位置推进后 `force(false)`；查找委托 `ChunkedSearch`；所有访问都在 channel 上加锁。
- 产出：root 通道下的随机读写实现，尺寸与越界判断与本地实现一致。

### `core/hex/ChunkedSearch.kt` · 2844 B
- 入口：三种字节源与 `HexDocument` 的查找都落到这里。
- 流程：默认 64 KB 分块；向前查找每块多读「模式长度减一」字节作重叠，命中即返回绝对偏移；向后查找从目标末尾向前切块，同样带重叠。块内用首字节筛选加逐字节比较（`indexIn`/`lastIndexIn`），不把整文件读进内存。
- 产出：字节串的绝对偏移；空模式、越界或过短文件一律返回 -1。

### `core/hex/HexDocument.kt` · 5726 B
- 入口：`HexEditorViewModel` 用已打开的字节源构造，页大小默认 4 KB、页面缓存上限 512 页。
- 流程：读按页拼装后再叠加 overlay（偏移到新字节）；`write` 先记原值，与原文相同的字节从 overlay 移除、不同的才写入，同时压撤销栈并清空重做栈；`undo`/`redo` 用 `applyRaw` 重放差量。`isDirty`、`modifiedCount`、`modifiedOffsets` 让界面标出已改字节。
- 保存：`save` 把 overlay 中连续的偏移合并成连续段逐段写回源，成功后清空 overlay 与页面缓存并返回写入字节数；`find` 在 overlay 为空时直接委托源，否则经分块搜索读取，因此能搜到未保存的修改。
- 产出：只改内存、按需落盘的编辑模型；`replaceAll` 仅支持等长覆盖。

### `core/hex/HexCodec.kt` · 10413 B
- 入口：编辑器渲染、检查器、查找替换、复制粘贴与偏移对话框。
- 流程：`toHex`/`parseHex` 做字节与十六进制互转（接受空格/逗号/冒号/分号与 `0x` 前缀，位数成双）；`formatOffset` 按文件大小至少 8 位大写十六进制，`parseOffset` 支持两种进制并拒绝负数；`byteToHex` 与 `asciiChar` 供单元格与 ASCII 预览。
- 类型与字节序：`HexDataType` 覆盖十六进制、ASCII、UTF-8、UTF-16、GBK 与全部有符号/无符号定宽整数及浮点，`endianSensitive` 标出受字节序影响的类型；`encode` 按给定字节序打包，整数用 `BigInteger` 校验范围（`UInt64` 单独处理上下界）。
- 产出：`copyAs` 支持十六进制、十进制、二进制、ASCII、Base64、SHA-1、MD5、CRC32，`pasteFrom` 支持五种输入并逐项校验，`inspect` 把光标处最多 8 字节解释成二进制、各宽度整数与浮点，字节不足显示破折号。

## 62.4 十六进制编辑器

### `feature/hex/HexEditorScreen.kt` · 37266 B
- 入口：`AppShell` 的 `Route.Hex`，传入 `path`、`rootEnabled`（取设置里的 root 开关）与 `onBack`。
- 分页与定位：按可用宽度与每字节约 33.5 dp 决定每行 4、8 或 16 字节；`LazyColumn` 每行渲染一个 `HexRow`——行首偏移、逐字节十六进制、行尾 ASCII，游标、选区、已修改字节各用不同底色与字色，等待第二位的半字节显示成 `X_`；`snapshotFlow` 把首个可见行与可见行数交给 ViewModel 决定加载窗口，`scrollSeq` 变化时滚到目标行附近。
- 交互：点击选中、长按起选区；返回键依次退搜索、取消半字节、清选区、离开。顶栏有撤销、重做、保存、搜索与菜单（跳转、选范围、复制为、粘贴自、清零、字节序、检查器）；未保存离开时弹保存/放弃/取消。`SearchPanel` 可选查找类型与字节序、按前后方向查找、替换与全部替换；`InspectorPanel` 两列列出各宽度解释并可切字节序；`HexKeypad` 是两行 16 键半字节键盘，只读文件不出现。
- 产出：滚动即加载、可直接改字节的编辑器；消息走 Snackbar，未保存提示复用表达力组件。

### `feature/hex/HexEditorViewModel.kt` · 15898 B
- 入口：`HexEditorScreen` 以 `open` 启动，`rootEnabled` 决定能否走 root 通道。
- 窗口：记录首个可见行与可见行数，向前后各留 96 行余量读入不超过 1 MB 的窗口，视口未被覆盖时才重载；`byteAt` 从窗口取字节，窗口外显示占位点。磁盘访问统一由 `Mutex` 串行，自增序号丢弃过期结果。
- 编辑与定位：`tap` 有锚点时扩成选区，`longPress` 设锚点，`goto` 与 `selectRange` 校验范围后请求滚动；`typeNibble` 两次拼成一个字节并前移游标，`fillSelection` 与 `pasteFrom` 受 4 MB 上限约束、超出文件末尾时截断；`undo`/`redo` 复用文档栈并跟随游标。
- 产出：`HexUiState` 驱动窗口、选区、检查器与键盘；`find` 从光标或上次命中处起找、到尽头回绕，`replace` 要求与原模式等长并可替换一处或全部，`save` 落盘后刷新脏标记与撤销状态，`copyAs` 与检查器在 IO 线程读字节。

## 62.5 数据库编辑器

### `core/db/DatabaseEditor.kt` · 12947 B
- 更新：DB 表在可用时带 rowid 列浏览，SQL 写结果会触发调用方写回路径。
- 入口：`DbViewModel` 打开本地 `.db`/`.sqlite` 文件，所有表与 SQL 操作在 IO 线程执行。
- 流程：`open` 按可写性选择读写或只读标志；`tables` 读 `sqlite_master`；`columns` 执行 `PRAGMA table_info`；`readTable` 先尝试 `SELECT rowid AS _rowid_, *`，WITHOUT ROWID 表退回普通 `SELECT *`；`query`/`execute` 返回最多 500 行或执行 `execSQL`；`updateRow`/`deleteRow` 按列名与 rowid 绑定值。
- 产出：供数据库界面使用的 `DbTableInfo`、`DbColumn` 与 `DbResult`；标识符统一加引号。

### `feature/db/DbViewModel.kt` · 15235 B
- 更新：受限或只读位置的数据库经 root/Shizuku 访问复制为可写缓存副本；行编辑、删除与写 SQL 通过特权访问写回原文件。
- 入口：`DbEditorScreen` 在路由打开时调用 `load(path, rootEnabled)`。
- 流程：不可读的数据库经 root 或 Shizuku 访问复制到 `cacheDir/db-editor` 并以只读打开；选中表后加载列与 200 行；`runSql` 执行 SQL 编辑框内容；`updateRow`/`deleteRow` 后重新加载当前表。
- 产出：含表列表、当前表、结果网格、SQL 模式、只读标志与临时消息的 `DbUiState`。

### `feature/db/DbEditorScreen.kt` · 39778 B
- 更新：DB 文件使用 `FileKind.DB` 数据库图标；编辑界面不变，仅在没有可写特权路径时标记只读。
- 入口：`AppShell` 的 `Route.Db`；`OpenResolver` 将 `.db`、`.sqlite`、`.sqlite3`、`.db3` 文件交给它。
- 流程：顶栏切换 SQL 模式与刷新；表列表使用 Expressive `ListItem` 行；结果网格为等宽字体表格并支持逐行横向滚动；点击含 rowid 的行打开编辑对话框并可删除；SQL 模式提供多行编辑、执行与结果网格。
- 产出：Expressive Material 3 风格的数据库浏览与编辑界面；错误与保存/删除提示显示在页内或 snackbar。

## 62.6 与相邻册的分工
`Route.Dex` 与 `Route.Hex` 的打开器、扩展名判定与入栈在 `10`；归档内 dex 条目与签名不在本册。`core/dex` 只处理单个 dex 容器，`core/hex` 不感知格式，路径与权限由各自 ViewModel 注入。

## 62.7 十六进制多文件与数据库界面优化（v2.3.0）

### `feature/hex/HexWorkspace.kt` · 1227 B
- 见 `80` 的多文件说明；`HexEditorScreen` 通过它按路径保留多个 `HexEditorViewModel`。

### `core/db/DatabaseEditor.kt` · 12947 B
- 更新：`DbColumn` 带非空、默认值与主键标记；新增 `DbFilterKind`（包含/等于/大于/大于等于/小于/小于等于/开头/结尾）、`indexes` 与 `triggers` 查询；`readTable`/`countRows` 改按过滤类型构建 WHERE。

### `feature/db/DbViewModel.kt` · 15235 B
- 更新：表结构（列、索引、触发器、建表 SQL）随数据页一起加载；筛选状态改为 `filterKind` 并新增 `clearFilter`；SQL 执行记录耗时。

### `feature/db/DbEditorScreen.kt` · 39778 B
- 更新：选中表后提供“结构/数据表”页签；结构页显示基本信息、字段（主键/非空/默认值）、索引与触发器；数据页过滤栏增加条件类型下拉与清除；SQL 面板提供示例语句、执行耗时与结果统计。

## 62.8 第二轮测试修正（v2.3.0）

- `core/db/DatabaseEditor.kt` · 12904 B：`query` 按游标类型读取单元格，BLOB 以 `x'HEX'` 文本显示，写入时把该格式还原为字节，修复“Unable to convert BLOB to string”；`tables` 附带字段数与表行数，并新增全局 `allIndexes`/`allTriggers`。
- `feature/db/DbEditorScreen.kt` · 39778 B：数据库首页增加表/视图/索引/触发器页签；表项显示“字段数 · 记录数”；索引与触发器页直接列出名称、所属表与内容。
- `feature/db/DbViewModel.kt` · 15235 B：打开数据库时一并加载全局索引与触发器列表。
