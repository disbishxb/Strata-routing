# 65 · PDF

> 范围：`core/pdf/`、`feature/pdf/`。
> 解析与写入是纯 Kotlin 的独立栈，渲染与文本提取走 pdfium JNI；阅读器的路由入口在 `10`，阅读记忆与设置的持久化在 `52`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 65.1 解析与对象模型

### `core/pdf/PdfObjects.kt` · 4518 B
- 入口：解析器产出的每个值都实现 `PdfObject`；`PdfFile` 只通过 `PdfSource` 的随机读访问字节。
- 流程：类型覆盖空值、布尔、数字、字符串、名字、数组、字典、引用与流；`PdfNumber` 保留原始文本，`long` 解析失败时回退到有限 double 截断；`PdfDictionary` 用 `LinkedHashMap` 保持键序；`PdfStream` 的数据要么是内存字节，要么是文件区间加所属引用（供按对象解密）。
- 读取：`BytesSource` 包内存数组，`ChannelSource` 以 64 KiB 块加 64 块 LRU 包装 `SeekableByteChannel`；`readFully` 循环补齐短读。
- 产出：`PdfException` / `PdfPasswordException` 作为统一错误类型，由上层映射成界面文案。

### `core/pdf/PdfLexer.kt` · 10384 B
- 入口：`PdfFile` 在任意偏移新建词法器，从该处顺序取记号或直接构造对象。
- 流程：8 KiB 缓冲按需重填；`skipSpace` 跳过空白与 `%` 注释；`nextToken` 识别名字（含 `#XX` 转义）、字面串（括号嵌套、转义换行、三位八进制）、十六进制串、`<<`/`>>`、`[`/`]` 与裸词，裸词匹配数字正则则为 `Num`，否则为 `Word`。
- 对象：`readObject` 递归组装，数字后紧跟“数字 再 R”时回退位置改判引用；数组与字典遇到 `endobj`/`stream`/`xref`/`trailer` 等停止词时回退并闭合；嵌套超过 200 层抛错。
- 产出：`Token` 序列与 `PdfObject` 树；空白、分隔符与十六进制判定被写入器复用。

### `core/pdf/PdfFile.kt` · 21487 B
- 入口：调用方用 `PdfFile.open(source, password)` 打开，`header` 先在前 1 KiB 找 `%PDF-` 取版本，找不到即判为非 PDF。
- 交叉引用与取对象：`readXref` 从尾部 4 KiB 找 `startxref`，沿 `Prev`/`XRefStm` 读表或流，首节成为 trailer、后续节只补缺键；`readIndirect` 校验“编号 世代 obj”头，读到字典后再看是否跟 `stream`，长度优先信任 `/Length`，否则扫描 `endstream`；偏移不符时重建表后重试一次。
- 修复：`repair` 以 4 MiB 分块带重叠扫描 `N G obj` 重建偏移表，收集所有 `trailer` 合并成新字典，再从 `ObjStm` 补压缩对象偏移、从 `XRef` 流补 `Root`/`Info`/`ID`/`Encrypt`，仍无 `Root` 时倒序找 `Type/Catalog`。
- 页面与流：`pages()` 从 `Root/Pages` 深度优先遍历，继承 `Resources`/`MediaBox`/`CropBox`/`Rotate`，中间节点记进 `pageTreeNodes`，空树时按 `Type/Page` 兜底并为缺省页补 A4；`streamBytes` 按所属引用解密区间流，`decoded` 再走滤镜，`copyRaw` 与 `rawLength` 让未加密流零拷贝直传。

### `core/pdf/PdfFilters.kt` · 6593 B
- 入口：`PdfFile.decoded` 与读取交叉引用流时调用 `decode`，`/Filter` 数组按顺序逐层解。
- 流程：`FlateDecode` 先用带 zlib 头的 `Inflater`，失败时退回 nowrap 原始 deflate；再按 `DecodeParms` 应用 predictor——`2` 做 TIFF 逐字节累加，≥10 做 PNG 行过滤（None/Sub/Up/Average/Paeth）。
- 其他：`ASCIIHexDecode` 读到 `>` 或结尾，奇数位左移补齐；`ASCII85Decode` 支持 `<~ ~>` 包裹、`z` 表示四个零、末组补 84；`Crypt` 原样返回。
- 产出：解码字节；未知滤镜抛 `PdfException`，失败不回写对象缓存。

## 65.2 写入、合并与安全

### `core/pdf/PdfWriter.kt` · 4725 B
- 入口：`PdfMerger` 为输出流建一个写入器，构造时套 64 KiB 缓冲并逐字节计数。
- 流程：`header` 写 `%PDF-版本` 与二进制标记行；`write` 记录偏移后写“编号 0 obj / 值 / endobj”，同一编号写两次直接报错；`writeStream` 把 `/Length` 交给回调写入的正文并核对实际字节数，不符即抛错；`value` 序列化各类型，名字把越界字符与分隔符转 `#XX`，字面串转义括号、反斜杠与换行。
- 产出：`finish(root, size, id)` 写 xref 表（10 位偏移加世代与 `n`/`f` 标记）、含 `Size`/`Root`/双份 `ID` 的 trailer，再写 `startxref` 与 `%%EOF`。

### `core/pdf/PdfMerger.kt` · 10597 B
- 入口：资源管理器的多选与分卷“合并”动作调用 `merge`，返回 `Flow<OpProgress>`；输入少于两个、输出已存在、输出与输入同文件都直接拒绝。
- 流程：先读各文件头取最高版本（低于 1.4 用 1.4），固定 1 号 catalog、2 号 pages、3 号 outlines，其余从 4 号递增；逐文件 `PdfFile.open` 后由 `Copier` 保留页面编号、复制页字典（丢弃 `Parent`/`StructParents`/`B`）并重映射全部引用，流重算 `/Length`，加密流先解密再写出并剥掉 `/Crypt`；进度按输入长度累计。
- 书签：为每个来源文件在 `Outlines` 下建一个条目，标题为 ASCII 或 `FEFF` 前导的 UTF-16BE，`Dest` 指向该文件首页的 `Fit`。
- 产出：catalog 带 `Pages` 与可选 `Outlines`、随机 `ID`；异常时删掉半成品再抛出。`isPdf` 读前 1 KiB 判魔数，`outputName` 生成 `-merged.pdf`。

### `core/pdf/PdfSecurity.kt` · 10758 B
- 入口：`PdfFile.setupSecurity` 发现 `/Encrypt` 时调用 `open(dict, 首个 ID, 密码)`；只接受 `Filter` 为 `Standard`。
- 流程：V≥5 或 R≥5 走 AES-256——UTF-8 口令（截断到 127 字节）与 `U`/`O` 中的盐做 SHA-256，解 `UE`/`OE` 得到文件密钥；旧版按 `R` 与 `Length` 推密钥长度，用补位常量做 MD5 派生并校验 `U`，失败后用 `O` 反推用户口令重试，仍失败抛 `PdfPasswordException`。
- 加密方式：`/CF` 中的 `V2`/`AESV2`/`AESV3`/`None` 对应 RC4、AES-128、AES-256 与不加密，字符串与流各有独立方法；RC4 与 AES-128 的对象密钥由“文件密钥 + 对象号/世代 + `sAlT`”MD5 派生，AES 取前 16 字节为 IV，补位不合法时保留原文。
- 产出：`decryptString`/`decryptStream`/`encryptsStreams`；`P` 权限位只参与密钥派生，不额外拦截操作。

## 65.3 渲染层

### `core/pdf/view/Pdfium.kt` · 1674 B
- 入口：全应用唯一的 native 桥，`PdfDocument` 先 `ensure()` 再调各 `external` 函数。
- 流程：`ensure` 同步且只尝试一次，优先加载系统属性 `strata.pdfium` 指定的宿主库，否则 `loadLibrary("pdfium")`，再加载 `strata_native` 并 `nInit`；任何一步失败即永久标记不可用。
- 线程与取消：`dispatcher` 是名为 `pdfium` 的守护单线程调度器，所有 native 调用串行在其上；`cancelRender` 用 `nCancel` 打断正在进行的渲染。
- 产出：打开（路径或 fd）、页尺寸、按矩形渲染到直接缓冲、页变换、字符数据、链接、大纲、页标签与元数据的 JNI 入口。

### `core/pdf/view/PdfDocument.kt` · 8540 B
- 入口：`PdfDocument.open(file|fd, password)`；native 返回非正数时把负码映射成 `PdfError`（文件、格式、口令、安全、页、引擎、未知）。
- 流程：打开成功后一次性取全部页尺寸，`pageCount`/`pageWidth`/`pageHeight` 都来自该数组；`render` 传目标缓冲、整页宽高与裁剪矩形，返回 `DONE`/`CANCELLED`/`FAILED`；`transform` 给出页面坐标矩阵，`displayTarget` 据此换算显示坐标。
- 数据结构：`chars` 把 `nPageText` 的定长数组包成 `PageChars`（步长 12：码点、标志、四边界、原点、字号、方向），`links` 解 9 字段记录（0 为内部跳转，1/2 为外链与文本链），`outline` 解 5 字段（深度、页、有无 y、y、展开）。
- 产出：`PdfMeta` 汇总标题、作者、主题、关键字、生成器、版本、权限位、加密 revision 与是否标记 PDF；`close` 幂等。

### `core/pdf/view/DocLayout.kt` · 5109 B
- 入口：阅读器在视口尺寸或内边距变化时，用页尺寸数组与视口宽度新建布局。
- 流程：以“最宽页加左右边距”算出基础缩放，逐页累加高度与页间距得到页顶坐标并左右居中；`pageAt` 二分定位，`visible` 给出可见页区间，`pointAt` 把内容坐标反算成页内坐标。
- 视口：`clamp` 限制缩放 0.5–12、内容小于视口时居中；`zoomAround` 以焦点保持不动换缩放；`position` 与 `viewportFor` 互换滚动位置与“页 + 页内比例 + 缩放”；`reveal` 把某个框滚进可视区。
- 产出：`tileLevel` 在缩放大于 1.15 时给出 1.5/2/3/4/6/8/12 中第一个够用的瓦片档位。

### `core/pdf/view/PdfTextLayout.kt` · 21773 B
- 入口：阅读器在 pdfium 线程取到 `PageChars`，再在 Default 调度器上 `build` 成 `PageText`。
- 流程：按字符方向向量算角度与基线，丢弃生成字符、控制符与双向标记；空格只按宽度生成“此处可能有空格”的提示点而不成字；字形投影到行方向坐标后按基线容差（0.6 倍字号）与角度容差（±2°）聚成行。
- 行内与方向：用左右边距投票判断整页的 RTL/LTR 风格，据此决定每行方向；同位置重复字形按重叠比例合并，附加符号挂到最近的基字；字距过大或落在空格提示内就补空格；再按简化双向算法算层级并反转，RTL 行镜像成对括号。
- 产出：`PageText`——文本串、逐字包围盒、行首索引、每行是否 RTL、软连字符位置；提供 `rects`（按行合并字框做高亮）与 `indexAt`（先按行距再按水平距离取最近字符）。

### `core/pdf/view/PdfSearch.kt` · 7201 B
- 入口：视图模型先把查询折叠，再对每页文本折叠后匹配；`snippet` 供结果列表。
- 流程：`fold` 逐码点处理——丢弃零宽与双向控制符、连续空白压成单空格、NFKD 分解后去掉组合符号、把阿拉伯/波斯字母变体与数字、标点归一到通用形，`matchCase` 时不转小写。
- 命中：`find` 在折叠串上滑窗检索并回映射到原文起点，向后吞掉尾随附加符号与连字符，`wholeWords` 才校验两侧边界；`snippet` 取前后 36 字符并对齐词边界。
- 产出：`SearchHit(page, start, end)` 与 `Snippet`；分解结果按码点缓存。

### `core/pdf/view/ReaderMemory.kt` · 3051 B
- 入口：设置仓库读写阅读位置与书签时调用，键是 `ReaderSource.key`（路径或 Uri）。
- 流程：`ReadingSpot` 编成 `页码:比例:缩放` 字符串，解码时校验并夹紧范围；`remember` 复制成有序表、把键移到末尾并裁剪最旧项；`toggle` 切换某页书签并保持升序。
- 产出：整表以 JSON 对象持久化，位置上限 300、书签上限 200；解码失败一律回空表。

## 65.4 阅读器

### `feature/pdf/PdfReaderViewModel.kt` · 13029 B
- 入口：阅读器用 `viewModel()` 取得，`open(source, rootEnabled, password)` 幂等；进度分加载中、要口令、失败、就绪四相。
- 流程：标题取路径名或 `OpenableColumns.DISPLAY_NAME`；Uri 走 `openFileDescriptor`，可读路径直接交给 pdfium，不可读且开了 root 时先复制到 `cache/reader` 再打开；成功后组装 `ReaderDoc`（页尺寸、页标签、大纲、元数据、上次位置）并建 `PageImages`。
- 文本与搜索：`text(page)` 缓存 40 页的 `PageText` 与纯文本；搜索先 220 ms 防抖，再从当前页起绕圈扫全文，逐页折叠匹配并增量发布结果（命中或每 8 页刷一次），同时尽量保住当前选中项。
- 产出：`phase`/`doc`/`search`/`title`/`marks` 五个状态流；`saveSpot` 防抖 600 ms 后在 `NonCancellable` 中落盘，`onCleared` 先取消渲染再关闭文档并删临时副本。

### `feature/pdf/ReaderViewport.kt` · 17536 B
- 入口：阅读器用页尺寸建 `ReaderViewportState`，把尺寸、内边距、缩放与滚动位置都交给它。
- 流程：`resize` 记下当前“页 + 比例”后用新布局还原，`restore` 在布局未就绪时先挂起；`panBy`/`zoomBy`/`set` 都过 `clamp`，手势结束 `settle` 固定清晰缩放；`fling` 用衰减动画平移、到边界即取消；`animateTo` 以弹簧插值同时过渡缩放与位置。
- 手势：`readerGestures` 自建手势环——先等长按超时，期间移动超过阈值转拖动、双指以质心为焦点缩放、命中选择手柄则拖手柄，否则进入选词；松手按速度滑行，单击与双击靠双击超时区分。
- 绘制与预取：`drawPages` 逐可见页画阴影与纸面、贴整页图（纸色与夜间/米黄滤镜），缩放稳定时再叠 512 像素瓦片，最后画命中、选区与闪烁框；`wanted` 按离屏幕中心的距离排序并预取上下各一页。

### `feature/pdf/PageImages.kt` · 6458 B
- 入口：阅读器与缩略图网格用 `wantView`/`wantThumbs` 声明想要的图，靠 `version` 通知重绘。
- 流程：单协程在 pdfium 线程循环，取“想要列表”里第一个未缓存且未失败的键渲染，无活时阻塞在合并通道上；新需求进来而正在渲染的图已不需要时就 `cancelRender`。
- 缓存：三档按字节计数的 LRU（整页一半、瓦片 7/20、缩略图 3/20，总预算为 `memoryClass/3` 夹在 48–192 MB）；整页与缩略图按宽度请求并限长边 4096，瓦片固定 512 像素按档位切网格；失败键入黑名单不再重试。
- 产出：`ImageBitmap` 与 `bestWhole`；复用一块直接 `ByteBuffer` 做渲染副本。

### `feature/pdf/PdfReaderScreen.kt` · 44732 B
- 入口：`AppShell` 在 `Route.Pdf` 或外部 PDF 直接打开时挂载，参数是 `ReaderSource`、root 开关、返回与“用其他应用打开”回调；`BackHandler` 接管返回。
- 流程：按相位渲染——加载中转圈、要口令叠口令框、失败页给“用其他应用打开”、就绪进内容；内容把系统栏内边距各加 64 dp 作为上下留白并恢复上次位置；视口与尺寸变化经 `snapshotFlow` 转成图片需求，位置变化防抖 700 ms 后保存；点按切换沉浸，`keepScreenOn` 随设置并在销毁时复位。
- 交互与搜索：点链接先闪命中框再跳页或弹链接框；长按选词、拖手柄扩选，工具条提供复制、分享、以选中文字搜索、整页选择；底部胶囊显示页码并打开跳页，页数大于 3 时有滚动条，另有“回到上次位置”；搜索栏含上下项、结果计数与结果弹层；菜单管主题、常亮屏、存文本、存页图、分享、打印与文档信息。
- 产出：整册阅读器的装配点；它只持界面状态，文档、搜索与持久化分别落在视图模型与设置仓库。

### `feature/pdf/ReaderSheets.kt` · 24439 B
- 入口：阅读器按 `sheet`/`dialog` 状态挂载——目录/页面/书签弹层、搜索结果弹层、口令/跳页/信息/链接对话框。
- 流程：`ContentsSheet` 顶部分三页签，目录按深度缩进并按折叠状态生成可见列表、定位到当前项最近的目标；缩略图网格按宽度请求缩略图，滚动时只预取可见项与其后两项。
- 表单：口令框自动聚焦、错误态提示、软键盘“完成”即提交；`PageInput` 接受波斯/阿拉伯数字，先按页标签精确匹配再退化为页码；`InfoDialog` 把元数据排成键值行并本地化 PDF 日期。
- 产出：`SearchResultsSheet` 按页标签显示页码，片段异步生成并对命中区间加粗；弹层销毁时清空缩略图需求。

### `feature/pdf/ReaderActions.kt` · 4873 B
- 入口：阅读器菜单的分享、打印、存文本、存页图，以及选区分享与链接打开。
- 流程：输出目录优先取源文件同目录（可写时），否则用公共下载目录；文件名去扩展名后加后缀，冲突时交给 `FsUtil.uniqueName`；文本按 UTF-8 写出，页面图按 PNG 最高质量保存。
- 打印：`PrintManager` 配一个 `PrintDocumentAdapter`，布局阶段回报整份文档，写入阶段把源文件（路径或 Uri 流）原样拷进目标描述符。
- 产出：`File` 供调用方提示保存位置；`safeLink` 只放行 http、https、mailto、tel，避免 `intent:` 之类的危险 scheme。
