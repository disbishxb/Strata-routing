# 68 · 媒体、图像与 NinePatch

> 范围：`core/media/`、`core/image/`、`core/ninepatch/`、`feature/media/`、`feature/ffmpeg/`、`feature/chm/`、`feature/ninepatch/` 全部文件。
> 打开策略与页面装配见 `10`，文件行图标见 `22`，APK 与分卷读取见 `40`，文件访问抽象见 `30`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 68.1 媒体基础

### `core/media/ApkIcons.kt` · 1646 B
- 入口：`AppIconLoader`、`BundleIconLoader` 与 Coil 的 `ApkIconFetcher` 调用 `ApkIcons.load`，为文件行与 APK 详情页取应用图标。
- 流程：`getPackageArchiveInfo` 取出 `applicationInfo`，把 `sourceDir`/`publicSourceDir` 指回 APK 路径再 `loadIcon`，缩放到 192 px 的 ARGB_8888；`ApkIcon(path, modified)` 是 Coil 的 data 类型，`ApkIconKeyer` 用路径加修改时间做缓存键。
- 产出：可直接解码的图标位图或 `null`；失败都收敛为 `null`，由调用方回退到按文件类型着色的占位图标。

### `core/media/AudioArtwork.kt` · 2845 B
- 入口：`StrataApp.newImageLoader` 注册 `AudioArtFetcher`/`AudioArtKeyer`，`FileRow` 为每个音频条目请求 `AudioThumbnail`（列表与网格都一样）。
- 流程：先用 `MediaFiles.readable` 取得可读路径，受限存储（root、Shizuku、Dhizuku）因此可用；随后 `MediaMetadataRetriever` 读出内嵌封面，`BitmapFactory` 解码并缩小，结果以“路径+修改时间”为键缓存成 `cacheDir/audio_art` 下的文件。
- 产出：交给 Coil 的 `ImageBitmap`，失败返回 `null` 让文件行回落到类型图标；缓存目录随缓存一起清理，异常不会抛到列表里。

### `core/media/BundleIconLoader.kt` · 1347 B
- 入口：`FileRow` 处理 APK 分卷套装时调用，传入已解析成可读路径的本地文件与修改时间。
- 流程：先按 `path:modified` 查 50 项 `LruCache`；未命中则用 `SplitBundles.read` 找 base 分卷，把该分卷的 `base.apk` 条目解到 `cache/bundle_icon` 下的临时文件，交给 `ApkIcons.load`，随后删除临时文件。
- 产出：套装对应的应用图标；缓存固定 50 项，随列表滚动自然淘汰。

### `core/media/FontInfo.kt` · 4575 B
- 入口：字体查看器加载字体时调用 `FontInfoReader.read`，接受文件或 `ByteArray`。
- 流程：按大端读 sfnt 头——`ttcf` 取集合数与首个字体表偏移，`OTTO` 判为 OpenType (CFF)，`0x00010000` 或 `true` 判为 TrueType，其余抛“不是字体”；`tables` 解析表目录，`names` 扫 `name` 表，按 Windows 3/10、Unicode、Mac Roman 优先打分，同一 nameId 只留最高分；字形数取 `maxp` 字段。
- 产出：`FontInfo`——格式、family/subfamily、全名、版本、PostScript 名、版权、设计者、字形数与集合内字体数；集合里首个字体是 CFF 时格式改报 OpenType Collection。

### `core/media/ImageZoom.kt` · 3512 B
- 入口：图片查看器算缩放上下限、双击目标与顶栏百分比时调用。
- 流程：`fitScale` 取视口与内容宽高比的最小值，`baseScale` 取它与 1 的较小值（小图不放大），`maxScale` 取 8 与 fit 的 4 倍中的较大值；`doubleTapTarget` 在已放大时回到底图比例，否则在 fit 与 base×2.5 间取目标并夹到上限；`oriented` 用显示区比例判断画面是否被旋转 90°；`drawsDirectly` 读 32 字节文件头，仅 PNG/BMP/ICO 或非动图 WebP 且像素数不超过 1M 时允许整图解码。
- 产出：一组纯函数与百分比文案，不持有状态。

### `core/media/MediaFiles.kt` · 2674 B
- 入口：所有把文件交给本进程解码的组件（Coil、`BitmapFactory`、ExoPlayer、`FontInfoReader`）先经它取可读路径。
- 流程：`readable` 先试原路径；读不到就用 `FileAccess` 按 256 KB 块拷进 `cacheDir`，文件名是原名加路径哈希，已存在且非空即复用；`shareCopy` 面向分享，按路径哈希建子目录并保留原文件名，用列表给出的 `expectedSize` 校验副本。
- 产出：本进程可读的 `File`；`Android/data`、`Android/obb` 下普通用户和 root 都读不到的文件由此可预览、可分享。

### `core/media/MediaSiblings.kt` · 1217 B
- 入口：图片、视频、音乐三个查看器打开文件时，用同目录兄弟文件组成翻页或播放列表。
- 流程：`of` 取父目录，按 `showHidden` 过滤隐藏项，用 `FileKinds.of` 判定同类型且必须是普通文件，再用 `NaturalOrder` 排序；目录为空或当前文件不在结果里时把它补进去。
- 产出：`MediaList(files, start)`，`start` 是当前文件下标，`current` 直接取该文件。

## 68.2 查看器与播放

### `feature/media/ImageViewerScreen.kt` · 15051 B
- 入口：`AppShell` 在 `Opener.IMAGE_VIEWER` 下压入 `Route.Image(item)`，参数带条目、是否显示隐藏文件、返回与“打开方式”回调。
- 流程：先用 IO 线程算同目录图片列表，`HorizontalPager` 以当前下标为初始页并预取相邻一页；每页经 `MediaFiles.readable` 取本地文件，`BitmapFactory` 只读边界拿宽高，再按 `ImageZoom.drawsDirectly` 决定直接解码成 `PixelPainter` 自绘还是交给 `ZoomableAsyncImage`；`ViewerZoom` 同时实现 `DynamicZoomSpec` 与双击监听，双击在底图比例与放大 2.5 倍间切换；未停稳页用 `snap` 重置缩放；点按切换上下浮层，浮层显示文件名、`n / 总数`、分辨率与当前百分比，底部是分享、打开方式、信息。
- 产出：全屏黑底翻页查看器；缩放超过 3 倍时 `PixelPainter` 关闭过滤质量保证像素清晰；信息对话框给分辨率、大小、修改时间与路径；分享走 `IntentUtils`。

### `feature/media/VideoPlayerScreen.kt` · 11475 B
- 入口：`Opener.VIDEO_PLAYER` 压入 `Route.Video(item)`，`VideoPlayerViewModel` 随页面创建。
- 流程：`open` 在首次或路径变化时取同目录视频列表，把每个文件映射成 `MediaItem`（Uri 指向可读副本），构建 `ExoPlayer`、`setMediaItems` 定位当前项、`prepare` 后自动播放；`onMediaItemTransition` 同步标题；界面用 media3 的 Compose `Player`，顶栏是返回、标题、倍速、循环与“铺满/适应”切换。
- 流程：点画面切换控件，播放中控件 3.5 秒后自动隐藏并进入沉浸模式；`ON_STOP` 暂停，`onCleared` 释放播放器。
- 流程：播放期间发出带标题和播放状态的常驻 `MediaNotification`，暂停、播完与销毁时清除；未授予通知权限时不发通知。
- 产出：自带播放列表的视频页；`LightSystemBarIcons` 强制浅色系统栏图标，离开时恢复。

### `feature/media/MusicPlayerSheet.kt` · 18317 B
- 入口：`Opener.MUSIC_PLAYER` 不压路由，而是让 `AppShell` 打开 `OpenDialog.Music(item)` 底部弹层。
- 流程：`rememberMediaController` 用 `SessionToken` 连到 `PlaybackService`，销毁时释放；控制器就绪且当前 `mediaId` 不是本条时，取同目录音频列表、映射成 `MediaItem`、`setMediaItems` 定位并 `play`；监听 `onMediaMetadataChanged` 更新标题与内嵌封面（`artworkData` 解码成位图）。
- 产出：与应用外播放共用同一会话的面板——封面、标题、艺术家/专辑、进度与时间、随机/上一首/播放/下一首/循环、倍速，以及“停止”（`stop` 并 `clearMediaItems` 后关闭）。

### `feature/media/PlaybackService.kt` · 2569 B
- 入口：系统按 `MediaSessionService` 声明启动；音乐弹层的 `SessionToken` 连接它。
- 流程：`onCreate` 建 `ExoPlayer`（`USAGE_MEDIA` 与音乐内容类型、`setHandleAudioBecomingNoisy` 处理拔耳机），再建 `MediaSession` 把 `sessionActivity` 指向 `MainActivity`（`SINGLE_TOP`）；`onConnect` 对本应用与被信任控制器放行全部命令，其他控制器去掉 `COMMAND_SET_MEDIA_ITEM`、`COMMAND_CHANGE_MEDIA_ITEMS`，不能改写队列。
- 产出：后台音乐会话与通知/锁屏控制；`onTaskRemoved` 暂停并停止服务，`onDestroy` 释放播放器与会话。

### `feature/media/SystemBars.kt` · 925 B
- 入口：图片、视频等黑底界面进入时调用 `LightSystemBarIcons()`。
- 流程：`DisposableEffect` 记下状态栏与导航栏的浅色标记并置为 `false`（图标转白），离开时按记录恢复。
- 产出：深色全屏页上可见的系统栏图标，不改页面布局与留白。

### `feature/media/FontViewerScreen.kt` · 10298 B
- 入口：`Opener.FONT_VIEWER` 压入 `Route.Font(item)`；`AppShell` 只传条目与返回回调。
- 流程：经 `MediaFiles.readable` 取本地路径，同一 IO 任务里 `FontInfoReader.read` 解析元数据并构造 `FontFamily(Font(local))` 直接加载字体；顶部卡列 family、样式、格式（集合时带数量）、字形数、版本、设计者与版权，下面可编辑示例文本，按 12/16/20/28/36/48/64 sp 七档预览，末尾用拉丁大小写、数字符号与波斯字母展示覆盖范围。
- 产出：字体信息加实时排样预览；解析或加载失败时整页显示错误文案，标题回退到文件名。

## 68.3 FFmpeg、CHM 与媒体通知

### `core/media/FfmpegCommands.kt` · 13096 B
- 入口：`FfmpegScreen` 构造 `FfmpegRequest` 并调用 `outputExtension`、`imageSequence` 和 `arguments`；自定义命令文本由 `tokenize` 拆分。
- 流程：`FfmpegFormat` 覆盖视频、音频、图片与字幕输出以及 `KEEP`；`arguments` 把格式、流复制、分辨率、质量、倍速、旋转/翻转、裁剪、fps、抽音频、静音、音频码率/声道/音量、起止时间与时长、拼接列表和自定义参数映射成 FFmpeg argv。纯音频或图片输入会调整生成的参数（音频省略视频滤镜，图片输出单张），请求里的 `audioOnlyInput` / `imageInput` 用于该判断。
- 产出：参数列表、输出扩展名与图片序列标记；分词失败按命令错误报告。

### `core/media/FfmpegEngine.kt` · 3116 B
- 入口：`FfmpegViewModel` 调用 `supported`、`execute`、`cancelCurrent`、`probe` 与 `describe`。
- 流程：只接受 `arm64-v8a` 与 `x86_64`，把 FFmpegKit 类加载放在 ABI 判断之后；`execute` 先取消上一个会话，再异步执行并带回统计回调与结果文本；`probe` 用 FFprobeKit；`describe` 整理格式、时长、码率、大小、标签与各流信息。
- 产出：完成回调与媒体信息文本；不支持的 ABI 直接失败，不加载原生库。

### `feature/ffmpeg/FfmpegScreen.kt` · 21958 B
- 入口：`AppShell` 把 `Route.Ffmpeg(paths)` 映射到这里；系统返回由 `BackHandler(onBack)` 直接退出。
- 流程：界面提供格式、流复制、分辨率、质量、倍速、旋转/翻转、裁剪、fps、静音、音频码率/声道/音量、裁剪时段、抽音频、拼接、输出名与自定义参数，对纯音频或图片输入隐藏或禁用无关选项；同时显示已暂存输入列表、探测信息、进度、输出路径与 FFmpeg 最后输出，并提供运行与取消。
- 产出：可滚动的工具表单；只维护本地请求状态并把探测/运行/取消交给视图模型，消息用 snackbar 显示。

### `feature/ffmpeg/FfmpegViewModel.kt` · 7362 B
- 入口：由 `FfmpegScreen` 创建；`load(paths)` 暂存所选文件。
- 流程：输入经 `MediaFiles.readable` 以本地、root 或 Shizuku 访问复制到 `cache/ffmpeg-inputs`，并记录纯音频/图片标记。`run` 计算目标名和扩展名，拼接时写 concat 列表，优先写到源目录否则 Downloads，图片序列取首张，调用 `FfmpegEngine.execute` 并记录输出或本地化错误；`cancel` 与 `onCleared` 取消引擎。
- 产出：包含加载、输入、运行、输出、信息、消息与进度的 `FfmpegUiState`；完成后删除临时 concat 文件。

### `feature/chm/ChmReaderScreen.kt` · 13223 B
- 入口：`Opener.CHM_READER` 压入 `Route.Chm(path)`；`AppShell` 传入路径、root 开关与返回回调。
- 流程：阅读器用侧抽屉列出扁平化的目录树（按深度缩进），WebView 显示首页或首个主题。发往 `https://chm.local/` 的请求被拦截并由 `ChmReaderViewModel` 提供字节，按扩展名给出 MIME；文本、CSS、JS、XML 由 `charsetFor` 决定字符集（BOM、HTML meta、XML/CSS 声明、严格 UTF-8，最后才是 CHM LCID 回退），二进制资源不带字符集；不存在的对象返回 404，站外链接用 `ACTION_VIEW` 打开。
- 产出：带目录的只读 CHM 浏览器；WebView 关闭文件与内容访问。

### `feature/chm/ChmReaderViewModel.kt` · 9029 B
- 入口：`ChmReaderScreen` 调用 `load(path, rootEnabled)`，提供拦截请求时调用 `read(requestPath)`。
- 流程：在 IO 上打开 `org.jchmlib` 的 `ChmFile`，不可读文件先经 root、Shizuku 或 `FileAccess` 暂存到 `cache/chm-reader`；库内字符串解码（`ByteBufferHelper`/`TagReader`）在合法 UTF-8 时优先于 LCID 回退，因此声明为 GBK 的 CHM 中 UTF-8 标题与目录项也能正确解码。`charsetFor` 对每个被提供的对象按同样的 BOM/声明/UTF-8/回退顺序取字符集；目录树展开（上限 5000 条），对象解析与读取加锁进行。
- 产出：`ChmUiState`（标题、主页路径、编码、目录）、对象字节与逐对象字符集；`onCleared` 关闭书本。

### `feature/media/MediaNotification.kt` · 2509 B
- 入口：`VideoPlayerScreen` 在本地视频播放时显示，暂停、播完或销毁时清除。
- 流程：创建低优先级的 `strata_media` 通知渠道，Android 13+ 检查 `POST_NOTIFICATIONS`，发出带视频标题与播放状态的常驻 transport 类通知，点击时以 singleTop 标记打开 `MainActivity`。
- 产出：只负责更新/清除通知，不保存播放状态。

## 68.4 PNG 与 NinePatch

### `core/image/PngChunks.kt` · 4397 B
- 入口：NinePatch 编辑器的读取与保存都经它拆包和封装。
- 流程：`read` 校验 8 字节签名后按“长度 + 类型 + 数据 + CRC”切片，遇 `IEND` 停止，越界即报截断；`encode` 以 8 位 RGBA 写 `IHDR`，把像素铺成每行前置 0 滤波字节的原始流，用 `BEST_COMPRESSION` 压成 `IDAT`，再接额外块与 `IEND`；`write` 逐块补 CRC32。
- 流程：`hasNpTc` 与 `head` 提供不整读的流式探测——扫块先见 `IDAT`/`IEND` 即判无 `npTc`，`skipFully` 跳过块体。
- 产出：块列表、可写盘的 PNG 字节与布尔判定；`int`/`be` 提供大端读写。

### `core/ninepatch/NinePatch.kt` · 13150 B
- 入口：编辑器加载、编辑与预览都以它作为唯一模型；`NinePatchViewModel` 负责构造与写盘。
- 流程：模型存去框像素、横纵拉伸区间、内容内边距 `padding`、是否显式设置及可选 `layoutBounds`，构造校验区间成对、递增且在界内。`fromSource` 用左上角像素定“中性色”（透明或纯白），再扫四边：上/左只许黑，下/右许黑与红；黑段成为拉伸区间，底边/右边各只许一段黑当内边距，贴两端的红段解释为布局边界。`fromCompiled` 从 `npTc`/`npLb` 还原同一模型。`layout` 把横纵切成固定段与可拉伸段：目标不足时固定段按比例收缩、可拉伸段归零，否则把多余长度按比例分给可拉伸段。
- 产出：可逐块绘制的 `Piece` 列表；`npTc` 写区间与区域颜色（区域一致才保留，透明记 0），`npLb` 写布局边界，`toSource` 画回带边框源图；`NinePatchException` 带出错坐标供界面定位。

### `feature/ninepatch/NinePatchScreen.kt` · 21273 B
- 入口：`AppShell` 在 `Opener.NINE_PATCH_EDITOR` 下压入 `Route.NinePatch(path)`，传入路径、是否启用 root 与返回回调。
- 流程：`LaunchedEffect(path)` 触发加载，状态取自 `NinePatchViewModel`；标题显示文件名、形式（源图/已编译）与尺寸，操作有保存与菜单（存为另一种形式、清空拉伸、重置内容）；正文是“拉伸/内容”两段选择器、四条可拖动轨道（上/左为拉伸列/行，下/右为内容行/列）、棋盘格上叠像素图、拉伸带与内容框，下面是摘要与三种比例的预览。
- 流程：轨道按下取整到像素格，拖动把连续区间交给 `setStretch`/`setContent`；内容轨道以按下点为一端（`anchored`），拉伸轨道画新段前先清覆盖；预览按 2.6×1、1×2.2、1.8×1.8 调用 `layout` 逐块绘制。
- 产出：可编辑的 NinePatch 工作台；有未保存改动时返回先弹保存/放弃/取消，消息统一走 Snackbar。

### `feature/ninepatch/NinePatchViewModel.kt` · 9484 B
- 入口：`NinePatchScreen` 以固定 key 创建，页面进入时调用 `load`。
- 流程：`load` 按可读/可写与 root 开关选 `FileAccess`（本地或 `RootManager`），整读字节后先 `PngChunks.read` 找 `npTc`：有就按“已编译”还原，没有则 `fromSource` 解析；解析失败时保留原始像素与像素坐标错误，界面可“从边框重来”或“整图重来”。
- 流程：编辑统一走 `edit`——若内边距不再显式设置，就按拉伸区间回填默认内边距，并用结构比较维护 `dirty`；`save` 按当前形式编码，源图写加框像素，已编译写去框像素加 `npTc`/`npLb`，另存时生成 `.source.9.png`/`.compiled.9.png` 唯一边名并写回同一 `FileAccess`。
- 产出：`NinePatchUiState` 驱动界面；保存成功清脏标记并发消息，失败只发消息，不丢改动。

## 68.5 跨册说明
`MediaFiles` 的可读副本同时服务文件行、分享与搜索（`22`、`30`）；`ApkIcons`/`BundleIconLoader` 只管图标，APK 与分卷识别在 `45`；查看器由 `10` 的 `Opener` 分发。

## 68.6 歌词、音频标签与字体库（v2.3.0）

### `core/media/Lyrics.kt` · 5338 B
- 入口：`MusicPlayerSheet` 当前歌曲变化时调用 `Lyrics.load`，LRC 解析也供嵌入歌词复用。
- 流程：优先读取歌曲同目录同名 `.lrc`（上限 512 KB），否则解析内嵌歌词；支持 `[mm:ss.xx]` 多时间戳、`[offset:]`、逐字 `<mm:ss.xx>` 标签、忽略元数据标签；无时间戳行继承上一时间，同时间戳行合并为中英双语，整首无时间戳时按普通文本返回且不可点击。
- 产出：`ParsedLyrics(lines, synced)`；播放面板据此高亮当前行、拖动暂停跟随并支持点击行跳转。

### `core/media/AudioTags.kt` · 7151 B
- 入口：`AudioTagsScreen` 与 `AudioArtwork` 回退路径调用 `read`/`write`，支持 MP3、FLAC、M4A、OGG、WAV 等容器。
- 流程：基于 jaudiotagger 读取标题、艺术家、专辑、专辑艺术家、作曲、流派、年份、音轨、光盘、注释、歌词与内嵌封面；写入时逐个字段 `setField`/`deleteField`，封面先删再以 `ArtworkFactory` 写回。
- 产出：`AudioTags.Data`；读失败或容器不支持时抛错，由界面显示错误或回退。

### `core/media/FontLibrary.kt` · 1812 B
- 入口：`FontViewerScreen` 的导入按钮与 `FontsScreen` 的导入/删除操作。
- 流程：字体存放在 `files/fonts`；导入前用 `FontInfoReader` 校验并处理重名 `(1)` 后缀，删除只允许删除库目录内的文件。
- 产出：本机字体库列表与增删结果。

### `feature/media/AudioTagsScreen.kt` · 12150 B
- 入口：`AppShell` 的 `Route.AudioTags(item)`，由长按菜单/选择菜单的音频标签动作打开。
- 流程：顶部保存按钮写回标签；主体显示封面与音频时长/码率/声道/采样率信息，字段依次为标题、艺术家、专辑、专辑艺术家、作曲、流派、年份、音轨、光盘、注释、歌词；封面支持选择图片与移除；只读时禁用编辑；返回时若有未保存修改弹确认。
- 产出：编辑后的标签数据交给 `AudioTagsViewModel.save`。

### `feature/media/AudioTagsViewModel.kt` · 4569 B
- 入口：`AudioTagsScreen` 创建并调用 `load(item, rootEnabled)` 与 `save(data)`。
- 流程：不可直写的文件先经 `MediaFiles.readable` 取出并复制到 `cache/audio_tags` 工作副本，保存后通过 `FileAccess.openOutput` 写回原路径；直写文件用 jaudiotagger 原位保存。
- 产出：`AudioTagsUiState`（加载/保存/错误/只读/数据/消息）。

### `feature/media/FontsScreen.kt` · 10779 B
- 入口：抽屉“字体”入口通过 `Route.Fonts` 打开。
- 流程：列出 `FontLibrary` 中的字体，每项显示字体名、文件名、大小与实时排样预览；点击进入字体查看器，顶部导入按钮通过内置选取器选择字体文件，删除前弹出确认。
- 产出：字体库管理页面。

## 68.7 第二轮测试修正（v2.3.0）

- `feature/media/MusicPlayerSheet.kt` · 18292 B：封面与歌词改为 `HorizontalPager` 左右滑动切换，圆点指示器可点击，不再使用文字按钮；歌词页点按行跳转、拖动暂停跟随与“回到当前”保持不变。
- `feature/media/FontsScreen.kt` · 10779 B：列表顶部新增“系统字体”，每个字体带启用单选；启用后写入设置并由主题全局生效。
- `ui/theme/Theme.kt` · 8056 B：新增 `activeFont` 参数，从 `files/fonts` 加载启用字体构造 `FontFamily`，同时覆盖 `Typography` 与 `LocalTextStyle`，使应用界面文本统一使用启用字体。
- `core/media/AudioArtwork.kt` · 2845 B：先尝试系统封面，失败再经 `AudioTags` 回退读取 APIC；不再重复解码。

## 68.8 第三轮测试修正（v2.3.0）

- `feature/media/MusicPlayerSheet.kt` · 18317 B：`HorizontalPager` 关闭 overscroll 回弹，当前页改用 `settledPage` 判断，滑到歌词页结束后才触发歌词自动滚动，消除滑动后的“弹一下”。
