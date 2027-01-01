# 60 · 归档

> 范围：`core/archive/`、`feature/archive/`。
> 归档的打开方式与压缩入口见 `10`、`20`；进度与冲突模型见 `15`；冲突偏好设置见 `50`、`52`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 60.1 创建与格式

### `core/archive/ArchiveCreator.kt` · 21042 B
- 入口：浏览器的压缩与「逐个压缩」把 `FileItem` 列表连同 `ArchiveOptions(format, level, password, encryptNames, splitSize)` 交给 `create` / `createEach`；目标已存在时直接抛错。
- 流程：`ArchiveFormat` 十五种——ZIP、7Z、TAR 及其 gz/bz2/xz/zst/lz4 变体、单流 gzip/bzip2/xz/lz4/zstd、DSHZ 与 GSHZ；`singleStream` 只接受单个非目录项，否则报错；只有 ZIP、7Z 与 DSHZ 支持密码，单流格式与 GSHZ 不支持分卷（DSHZ 自己写分卷）。`defaultName` / `fileName` 先剥掉已知扩展名再补目标扩展名。写入前 `collectWork` 递归展开目录（按名字排序、跳过符号链接、空目录也写成条目），随后按格式分派：ZIP 无密码走 commons-compress，有密码改走 zip4j 的 AES-256，7Z 用 LZMA2 或 STORE 对应的 COPY，TAR 先套对应压缩器再灌 tar 流，单流只做裸压缩，DSHZ 交 `DshzArchive.create`，GSHZ 用 `GshzArchive.Writer` 写官方索引格式，不支持密码、恢复记录或压缩级别。
- 流程：`CompressionLevel` 六档统一折算成各算法参数——deflate 0/1/3/6/8/9、zip4j 的 NO_COMPRESSION 到 ULTRA、LZMA2 预设与 niceLen/depthLimit、bzip2 块大小 1–9、zstd 1–19；`supportsLevel = false` 的格式忽略该选择，GSHZ 始终使用官方 Writer 的固定默认级别。写出目标改用 256 KiB 缓冲而非默认缓冲，gzip 也使用同样大小的内部缓冲；分卷在写完整个文件后按 `splitSize` 切片，片名由 `ArchiveVolumes.partName` 生成，原档最后删除；DSHZ 自行处理分卷。
- 产出：成品归档与 `OpProgress.Finished`；写入中途异常会先递归删掉半成品再抛出；`createEach` 用 `uniqueSibling` 逐项避开重名，成功与失败分别计数回传。

### `core/archive/ArchiveVolumes.kt` · 2008 B
- 入口：归档列表、文件类型着色、导出与创建分卷时判断一个名字是否属于分卷组。
- 流程：以 `^(.+)\.(\d{3})$` 抽出基名与序号；`baseName` 只在基名本身是可读归档名时才算分卷，`anyBaseName` 不做这个限制，因此用户自己的 `notes.001` 仍按普通文件对待；`partName` 负责 001 递增命名。
- 产出：分卷基名、卷号与 `isSplitMember` 判定——首卷看下一卷是否存在，后续卷看首卷是否存在，因此最后一卷也能进入合并预览；该判定还决定 `FileKind.ARCHIVE` 与后续分卷是否隐藏。

### `core/archive/DshzArchive.kt` · 7662 B
- 入口：`ArchiveReader.list`、`ArchiveManager.extract`、`ArchiveCreator` 以及归档页的修复动作调用此桥接层；容器格式由 vendored 的纯 Java 库 `io.github.disbishxb.dshz`（位于 `app/src/main/java`）负责。
- 流程：`Archive.open` 读取单卷、`.dshz.NNN` 分卷组或无卷头的流模式文件，用 xxh3 校验 footer 与中央目录，从流头派生 Argon2id 密钥并用 XChaCha20-Poly1305 解密帧。任一分卷不可读时把整个分卷组暂存到同一临时目录，兼顾 root 受限文件与同级分卷发现；缺密码或密码错误映射为 `PasswordRequiredException` / `WrongPasswordException`。
- 流程：创建时把所选文件树镜像到临时目录，以选定的 zstd/store 方法、密码、分卷大小与可选的恢复记录百分比 / 恢复卷数量调用 `Dshz.create`，再经目标 `FileAccess` 逐个发布产物，受限目录由 root 写入。
- 流程：`repair` 在 IO 调度器上执行库里的 Reed–Solomon 修复——恢复卷重建缺失或损坏的分卷，恢复记录修补损坏的数据块，完成后界面重新加载条目列表。
- 产出：通过 `Sink` 返回 `ArchiveEntry` 列表或解压流。

### `core/archive/GshzArchive.kt` · 2478 B
- 入口：`ArchiveReader.list`、`ArchiveManager.extract` 与 `ArchiveCreator` 的 GSHZ 写入调用此桥；不可读的来源先经 `FileAccess` 暂存到临时目录。
- 流程：只使用官方 GSHZ 1.0 索引读取器（`io.github.disbishxb.gshz.GshzArchive.Reader`，魔数 `GSHZ1IDX`），不读取旧实验版的流式格式。`list` 返回各索引项名字与大小（负大小视为目录），`extract` 遍历索引，把目录与文件映射到 `Sink`、传递取消并返回解出的文件数。`ArchiveCreator` 以官方 `Writer` 且 `protect = false` 写出。
- 产出：归档条目或解出的文件数；损坏或旧格式输入由官方 Reader 直接报错，不再回退到第二套解析器。

### `core/archive/ChmArchive.kt` · 3840 B
- 入口：`ArchiveReader.supports`/`list` 与 `ArchiveManager.isExtractable`/`extract` 把 CHM 交给此桥，压缩预览器和长按「查看内容」/「解压」因此都支持 CHM；默认打开方式仍是 CHM 阅读器。
- 流程：不可读来源经 `FileAccess` 暂存到临时目录；`ChmFile` 打开书本，`enumerate` 只收集 NORMAL 文件与目录，`/#SYSTEM` 和辅助映射等隐藏元数据不进入列表。`list` 返回规范化条目，`extract` 逐条把普通对象经 `Sink` 写出，并在条目之间检查 `isActive`。
- 产出：归档条目或解出的文件数；CHM 只读（不可编辑），不需要密码，也不支持分卷或创建。

## vendored DSHZ 库

`app/src/main/java/io/github/disbishxb/dshz/` 存放纯 Java 的 DSHZ 容器实现：头与中央目录（`Fmt`、`LE`、`Xxh3`）、流式读取（`StreamReader`、`SegReader`）、帧压缩（`ZstdCodec`，Android 侧使用 zstd-jni）、加密（`Crypto`）以及分卷写入（`VolWriter`）。恢复能力在 `Ecc`（恢复记录）、`Galois16` / `ReedSolomon`（GF(2^16) 纠删码）与 `Recovery` / `Repair`；`Dshz` 暴露 `open`、`create`、`extract`、`test` 与 `repair`。此副本需与 `dshz` 仓库的 `java/` 源码保持一致，例外是 `ZstdCodec`：本侧使用 Android 原生 zstd。

## vendored GSHZ 库

`app/src/main/java/io/github/disbishxb/gshz/` 是官方 GSHZ 1.0 Java 实现：`GshzArchive` 提供索引格式 `GSHZ1IDX` 的读写器，`Gshz` 保留共享的路径校验辅助（其旧流式 API 已不再被 Strata 使用），`internal/zstd/` 内含改编自 Aircompressor 的纯 Java Zstd 编解码器。GSHZ 代码采用 MIT 许可，Zstd 编解码器采用 Apache-2.0；Aircompressor 的 LICENSE/NOTICE 随 `app/src/main/assets/licenses/` 发布，各语言 README 也致谢了 gshz-java 与 gshz-archive。


## 60.2 读取与解压

### `core/archive/ArchiveReader.kt` · 10473 B
- 入口：归档界面、导出清单、归档比较与动作面板用 `supports` / `isZip` / `canUpdate` 判断能力，再调用 `list` 取条目。
- 流程：DSHZ 首先交给 `DshzArchive.list`，GSHZ 交给 `GshzArchive.list`（只接受索引格式），CHM 交给 `ChmArchive.list`；其余先识别分卷并用 `SplitChannel` 把各卷拼成一个可寻址通道，普通文件优先本地读取，不可读且已授予 root 时改走 root 通道。按扩展名分派：ZIP 系（含 jar/apk/apks/xapk/apkm/war/aar/mtz/strp 及插件 `actions.archives` 声明的后缀）用 `ZipFile` 逐条给出大小、压缩后大小、时间、加密标志与是否 STORED；7z 用 `SevenZFile` 并在结束后清空 `SevenZKeys`；tar 系先解压再逐条读头；单流格式合成一条以去扩展名为名的虚拟条目；RAR 不支持随机读取，明确报错让调用方改走文件路径。
- 流程：`ArchiveTree` 用规范化路径建索引，为缺失的父目录补合成目录项，真实条目与合成项互相顶替；`normalize` 统一反斜杠、去掉空段与 `.`。
- 产出：`ArchiveEntry` 列表与树；树提供 `list` / `files` / `sizeOf` 供界面按目录分页、整目录解压与大小统计，`canUpdate` 只对 ZIP 系为真，界面据此决定是否给出编辑动作。

### `core/archive/ArchiveManager.kt` · 20087 B
- 入口：浏览器「解压」与归档界面「解压到」把归档路径、目标目录、可选密码、`ArchiveSelection` 与 `Conflict` 交给 `extract`；`ArchiveSelection(paths, base)` 里空 `paths` 表示整个归档，`base` 让解压落到当前目录而不带上层路径；`isExtractable` / `extractionFolderName` 供动作面板与默认目录名使用；`createZip` 是旧调用的薄封装。
- 流程：按扩展名分派到 DSHZ / GSHZ / CHM / zip / 7z / rar / tar / 单流。DSHZ（含其分卷）带可选密码走 `DshzArchive.extract`；GSHZ 通过接到 `Output` 的 `Sink` 走 `GshzArchive.extract`，回报字节进度且不接受密码；CHM 经同一个 sink 走 `ChmArchive.extract`，只读。zip 先用 commons-compress 无密码扫描，发现条目带加密标志才要求密码并改用 zip4j 流式读；7z 把 commons-compress 的 `PasswordRequiredException` 与 IO 错误归一成 `PasswordRequiredException` / `WrongPasswordException`，结束时清空密钥缓存；rar 先经 `RarArchive.readable` 把不可读的分卷暂存到临时目录，再用 `NativeBridge.rarStream` 逐条回调写入（`RarSink` 的 begin/write/end），错误码交 `RarArchive.failure` 翻译；tar 与单流按后缀套 gzip/bzip2/xz/zstd/lz4，7z 与 rar 的进度总量未知时不报总数。
- 流程：`Output` 是唯一写出口——先按选中规则映射条目名，再拼路径并校验规范路径仍在目标目录内，越界抛 `SecurityException` 挡住 zip-slip；冲突按 SKIP 跳过、KEEP_BOTH 取 `uniqueSibling`、OVERWRITE 直接覆盖，父目录按需创建；写目标失败包成 `DestinationException`，避免被误判成密码错误。
- 产出：解压目录与条目数；仅当密码缺失、密码错误或协程取消且目标目录是本次新建时才整体回滚，其它失败保留已解出的内容。

### `core/archive/RarArchive.kt` · 4723 B
- 入口：`ArchiveManager` 解 RAR 前先 `readable` 取可读路径，`list` 取头部，失败时用 `failure` 翻译错误码；`isRar` / `baseName` / `firstVolume` 也供读取与命名复用。
- 流程：分卷名按 `name.partN.rar` 识别，`firstVolume` 把任意一卷拉回第一卷，`volumes` 收集同基名的全部卷并按名排序；首卷可读就直接交给原生桥，不可读（如 SAF 来源）时先把各卷复制到 `java.io.tmpdir/rar-stage-*`，用完 `cleanup` 删除临时目录。
- 流程：原生桥返回以 `\0` 分隔的头部行，`parseHeader` 解出名字、标志、大小、压缩后大小与修改时间，`FLAG_ENCRYPTED` / `FLAG_DIRECTORY` / `FLAG_LINK` 分别决定加密、目录与跳过符号链接。
- 产出：`Header` 列表与 `ArchiveEntry`；缺密码、错密码、坏数据、打不开、非 RAR、字典过大、内存不足与取消各自映射成对应异常，原生桥不可用时给出「解压器不可用」。

### `core/archive/SevenZHeaderCrypto.kt` · 5261 B
- 入口：`ArchiveCreator` 写 7z 且勾选「加密文件名」时，在 `finish` 之后对成品调用 `encryptHeader`。
- 流程：读 32 字节起始头校验 7z 签名，取出 NextHeaderOffset 与 NextHeaderSize，定位并读入未编码头；用随机 IV 与 `SevenZKeys` 派生的密钥做 AES-CBC 加密，密钥用完清零。
- 流程：手工拼出 EncodedHeader——AES 编码器标识、cycles=19 与 IV、解压后大小、原头 CRC32；把密文写到原头位置并截断文件，再重写起始头的 NextHeaderOffset/Size 与 EncodedHeader 的 CRC，并补上起始头前 8 字节的 CRC。
- 产出：条目名也需密码才能列出的 7z；头部结构不合法（非 7z、头为空、头已编码）时抛错，由 `ArchiveCreator` 的清理逻辑删除目标。

### `core/archive/SevenZKeys.kt` · 2566 B
- 入口：7z 读写路径里由 `SevenZHeaderCrypto` 与 commons-compress 的 AES 解码器调用 `key` / `derive`。
- 流程：`derive` 实现 7z 密钥派生——不哈希时直接取 salt 加 UTF-16 密码的前 32 字节，否则把 salt、密码与 8 字节计数器拼成块，反复 SHA-256，轮数为 `1 shl power`，power 上限 24；`utf16` 生成小端 UTF-16 字节。
- 产出：32 字节密钥；`key` 以密码、盐与轮数的 SHA-256 为键做 8 项 LRU 缓存，`clear` 清零缓存，`derivations` 记录真实派生次数，用于判断是否复用了缓存。

## 60.3 编辑

### `core/archive/ZipEditor.kt` · 4060 B
- 入口：归档界面的改名/删除/加文件、编辑回写（`ArchiveViewModel.applyUpdates`）、以及 ARSC 与 DEX 工具回写 APK 时调用 `put` / `putAll` / `add` / `delete` / `rename`。
- 流程：`checkEditable` 先拒绝分卷归档与加密归档；改名把整棵子树一起改并保留目录斜杠，目标已存在或找不到条目都报错；删除按「路径相等或以 `路径/` 开头」匹配，返回实际删除条数；`add` 把源目录树展开成条目名，可挂到目标目录前缀下。
- 流程：写入尽量沿用条目原有压缩方式（跳过 AES_INTERNAL_ONLY），新增条目里 `resources.arsc` 与 `.so` 用 STORE、其余 DEFLATE；同名条目先 `removeFiles` 再 `addFile`，避免出现重复条目。
- 产出：原地修改后的 zip 或 apk；分卷与加密归档只读，因此只有 ZIP 系且未加密时才允许编辑。

## 60.4 归档界面

### `feature/archive/ArchiveScreen.kt` · 31392 B
- 更新：归档路径卡片回旋动画、全内容遮罩与路径上方线性加载条随加载立即出现；嵌套条目物化也使用同一加载状态。归档条目列表在内容溢出时显示可拖动纵向滚动条，加载期间禁用拖动。
- 更新：加载遮罩覆盖整个归档内容区（包括圆角路径卡片外侧），路径卡片在遮罩上方重绘并在归档或嵌套条目准备期间显示圆形加载指示器；物化嵌套归档也会触发延迟加载动画。
- 入口：`AppShell` 把 `Route.Archive` 映射到这里，传入路径、原始路径、另一窗格目录、`ArchiveActions`（返回、打开文件、签名、定位、打开 ARSC）与设置里的冲突策略；`LaunchedEffect(path)` 打开归档，`LifecycleResumeEffect` 回前台时检查条目是否被外部改过。
- 加载：`ArchiveViewModel` 加载点击的归档或压缩包内嵌套归档时，`s.loading` 触发一秒延迟；延迟前保留上一层条目列表，延迟后用带遮罩的 `LoadingIndicator` 覆盖内容。
- 流程：顶栏两态——选中态显示条目数、全选、解压、改名（仅单条）与删除（`canUpdate` 才出现）；常态显示归档名、条目数与只读标注，右侧是解压全部和溢出菜单（加文件、签名 APK、导出清单、在文件里定位）。列表用 `FileRow` 渲染，含回退行、空目录空状态与当前内路径卡片；点目录进入，点 `resources.arsc` 且可写时交给 ARSC 编辑器，其余条目先 `materialize` 到缓存再交给打开器。
- 流程：弹层集中在 `ArchiveDialog`——解压（新建目录、与归档同级、另一窗格三选一，路径可改，加密时带密码框）、改名、删除、密码（可记住，密码错误回填提示，成功后继续打开原条目）、APK 已改动的离开提示；解压冲突走 `TransferDialog`，回写失败弹编码错误并提供「再次编辑」或「丢弃修改」。
- 产出：整屏归档浏览器；`rememberStrataPicker` 多选的文件先复制到 `cache/archive-add/*` 再 `vm.add`；返回键依次清选择、回上级、离开，本身不做文件操作，动作全部落到 ViewModel。

### `feature/archive/ArchiveViewModel.kt` · 24087 B
- 入口：`ArchiveScreen` 通过 `viewModel()` 取得；`open(path, originalPath)` 重置状态并从 `PasswordStore` 取已记住的密码，路径未变且无错误时不重建。
- 流程：`reload` 在 IO 线程 `ArchiveReader.list` 建树，按「目录在前、忽略大小写」排序并尽量保留当前目录；缺密码时再查一次密码库，错密码则忘掉密码并置 `passwordNeeded` / `wrongPassword`；`submitPassword` 按「记住」写入或清除密码库；本地读不到的归档改用 root 通道。
- 流程：`materialize` 只解出单个条目到 `cache/archive/<路径摘要>`，二进制 XML 自动解码成文本（APK 内的走 `decodeXmlInApk`），`resources.arsc` 另存一份资源清单；`checkModified` 比对时间戳与长度找出被外部编辑的条目，`applyUpdates` 走 `runBuild` 记录步骤，二进制 XML 重新编码后由 `ZipEditor.putAll` 回写，编码失败置 `EncodeError` 并保留缓存副本。
- 产出：`ArchiveUiState`（条目、目录、选择、修改列表、任务、弹层）驱动界面；解压前先按选中路径与当前目录挑出目标里已存在的文件，`ConflictChoice` 的询问/保留两者/覆盖/跳过映射到 `Conflict`；删除、改名、加文件共用 `runTask`，成功放音效、失败提示；APK 被改动后置 `apkChanged` 供离开时提示重新签名，`onCleared` 清零密码并删缓存。

## 60.5 边界说明
RAR 完全依赖原生桥，本册只做分卷归位、头部解析与错误码翻译；7z 的 AES 解码器由 `ArchiveManager` 初始化时 `StrataAesDecoder.install()` 打补丁装入。归档一旦超过 ZIP 能力（7z 头加密、RAR、tar 系、单流、分卷、CHM）即为只读，界面上的编辑动作随之隐藏。

## 60.5 插件归档的后缀识别（v2.3.0）

### `core/archive/ArchiveManager.kt` · 20087 B
- 更新：`isExtractable`、`extract` 与 `extractionFolderName` 把 `PluginRuntime.isArchive` 声明的后缀按 ZIP 系容器处理，与 `ArchiveReader` 保持一致；插件声明的归档在浏览界面点击内容物时不再报“不支持的压缩包”。

## 60.6 第二轮测试修正（v2.3.0）

- `core/archive/ArchiveManager.kt`：`zipSuffixes` 补入 `.strp` 与 `.aar`，插件包作为压缩包查看时点击内容物不再因外层后缀未识别而报“不支持的压缩包”；插件 `actions.archives` 后缀继续按 ZIP 容器处理。
