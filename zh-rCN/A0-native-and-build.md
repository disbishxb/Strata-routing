# A0 · native 与构建资源

> 范围：`native/`、仓库根与 `app` 的 Gradle 配置、`AndroidManifest.xml`、`res/`、`assets/`、`aidl/`、`jniLibs/`、`.github/workflows/build.yml`、`.github/scripts/`；Kotlin 侧的 `core/nativebridge/` 也在此册。
> 元规则：改源码或资源后同步本册字节数（`stat -c '%s %n' <path>`）。

## A0.1 Rust 原生核心

### `native/src/lib.rs` · 14677 B
- 入口：Java 层 `core/nativebridge/NativeBridge` 的 `external` 方法经 JNI 调入；库名为 `strata_native`（cdylib）。
- 流程：声明 `crypt`、`hexio`、`pdfium`、`rar` 四个模块；实现版本查询、文件哈希（CRC32/MD5/SHA-1/SHA-256，流式读取）、文件大小、区间读取、前向/后向字节搜索、区间写入；加密相关转 `crypt`，RAR 相关转 `rar`。
- 产出：12 个 `Java_dev_cluvex_strata_core_nativebridge_NativeBridge_*` 符号；失败时返回 null / -1 或抛 Java 异常。

### `native/src/crypt.rs` · 6177 B
- 入口：`lib.rs` 的 `encDeriveKey`、`encSeal`、`encOpen`。
- 流程：`derive_key` 用 Argon2id（v0x13）派生 32 字节密钥，并限制 salt 长度与 m/t/p 参数上限；`seal` / `open` 用 XChaCha20-Poly1305（24 字节 nonce、16 字节 tag）加解密，支持 AAD；密钥副本用后清零。
- 产出：`CryptError::BadParams/BadLength/Auth` 映射为 JNI 层失败；测试覆盖 libsodium 已知向量与篡改检测。

### `native/src/hexio.rs` · 8388 B
- 入口：`lib.rs` 的文件大小、读区间、搜索与写区间调用。
- 流程：`read_range` 按偏移与长度读取并截断到文件尾；`index_of` / `last_index_of` 用 `memmem` 在 1 MiB 块上搜索并保留 `pattern-1` 重叠，避免跨块漏匹配；`write_bytes` 以读写方式打开并定位写入。
- 产出：面向十六进制编辑器与按需读取的底层 I/O；错误以 `io::Result` 返回。

### `native/src/rar.rs` · 12473 B
- 入口：`lib.rs` 的 `rarList` / `rarExtract`，对应 Kotlin 的 RAR 浏览与解压。
- 流程：用 `unrar_sys` 打开归档并注册回调：需要密码时从 C 字符串转宽字符填入，换卷时接受通知，数据回调把字节流交给 `Sink`（`begin`/`data`/`end`）；全局 `Mutex` 串行化 unrar 调用；`list` 返回条目头（名称、标志、大小、打包大小、时间、CRC），`extract` 通过 sink 流式输出。
- 产出：目录/链接标志、取消码 100、sink 错误 101、路径错误 102；Kotlin 的 `RarSink` 实现负责落盘或取消。

### `native/src/pdfium.rs` · 36403 B
- 入口：`core/pdf/view/Pdfium` 的 JNI 方法。
- 流程：按 C ABI 声明 pdfium 的库配置、文件访问、矩阵、暂停、表单等结构；打开路径或文件描述符，缓存文档与页面句柄；提供页面尺寸、渲染到字节缓冲、页面变换、文本、链接、大纲、页面标签与元数据读取，并用原子标志支持取消。
- 产出：13 个 `Java_dev_cluvex_strata_core_pdf_view_Pdfium_*` 符号；句柄在关闭时释放，渲染结果以 Java 数组/缓冲返回。

### `native/build.rs` · 498 B
- 入口：cargo 构建时执行。
- 流程：仅当目标系统是 Android 时生效：在 `OUT_DIR` 写一个空的 `libpthread.a`，加入链接搜索路径，并链接 `c++_static` 与 `c++abi`（unrar/pdfium 需要 C++ 运行库）。
- 产出：Android 交叉编译可用的链接参数；其他平台不做处理。

### `native/Cargo.toml` · 682 B
- 入口：cargo 读取。
- 流程：包名 `strata_native`，`cdylib`；依赖 `jni`、`memchr`、`crc32fast`、`md-5`、`sha1`、`sha2`、`argon2`、`chacha20poly1305`、`zeroize`、`unrar_sys`（固定 0.5.8）、`libc`；release 配置 `opt-level="z"`、LTO、单 codegen 单元、strip、panic=abort。
- 产出：体积优先的原生库构建配置。

### `native/Cargo.lock` · 16088 B
- 入口：cargo 解析依赖时读取。
- 流程：锁定上述依赖及其传递依赖的精确版本。
- 产出：可复现的原生构建依赖图。

### `native/build.sh` · 694 B
- 入口：开发者或 CI 手动执行。
- 流程：若未设置 `ANDROID_NDK_HOME`，从 `ANDROID_HOME`/`ANDROID_SDK_ROOT` 下取最新 NDK；为三个 target 设置 `_POSIX_C_SOURCE`；用 `cargo ndk` 交叉编译 arm64-v8a、armeabi-v7a、x86_64，输出到 `app/src/main/jniLibs`。
- 产出：每个 ABI 一份 `libstrata_native.so`。

### `native/fetch-pdfium.sh` · 1933 B
- 入口：首次构建或 CI 准备阶段。
- 流程：从 pdfium-binaries 的固定 release 下载 Android arm64/arm/x64 与 Linux x64 包，逐个校验 SHA-256 后解压；把 Android 库放入 `jniLibs` 对应 ABI，把 Linux 库放入 `native/third_party/pdfium/linux-x64` 供 JVM 测试，许可证复制到 `native/third_party/pdfium` 与 `assets/licenses/pdfium`。
- 产出：预编译的 `libpdfium.so` 与许可证文件。

## A0.2 Kotlin 与 native 的桥

### `core/nativebridge/NativeBridge.kt` · 4180 B
- 入口：校验和、十六进制编辑、保险库加密、RAR 浏览等功能调用。
- 流程：`ensureLoaded` 懒加载 `strata_native`，失败则 `available=false`；包装版本、哈希、大小、区间读写、前后向搜索、Argon2 派生、seal/open、RAR 列表/流式解压；`find` / `findLast` / `seal` / `open` 在库不可用时抛带本地化文案的异常，其余返回 null/false。
- 产出：全应用唯一的 JNI 门面；`HashAlgo` 枚举把算法编号传给原生层。

### `core/nativebridge/RarSink.kt` · 210 B
- 入口：`NativeBridge.rarStream` 的回调接收者。
- 流程：`begin(name, size, flags)` 决定是否接收条目，`write(buffer, length)` 接收流式数据，`end(ok)` 收尾。
- 产出：把原生 RAR 解压接到 Kotlin 的落盘或取消逻辑。

## A0.3 Gradle 与构建配置

### `build.gradle.kts` · 176 B
- 入口：Gradle 根项目。
- 流程：只声明 Android application、Kotlin Compose、Kotlin serialization 三个插件并 `apply false`。
- 产出：子模块共用的插件版本入口。

### `settings.gradle.kts` · 734 B
- 入口：Gradle 初始化。
- 流程：插件仓库限定 google（按 group 过滤）、mavenCentral、gradlePluginPortal；启用 foojay 工具链解析；依赖仓库限定 google、mavenCentral、jitpack（仅 libsu）；根项目名 `Strata`，只包含 `:app`。
- 产出：模块与仓库布局。

### `gradle.properties` · 402 B
- 入口：Gradle 与 Android 插件读取。
- 流程：设置 JVM 参数、配置缓存与构建缓存、AndroidX、非传递 R 类、R8 full mode、Kotlin 代码风格，并用 `android.sync.suppressAgpWarnings=UNSUPPORTED_PROJECT_OPTION_USE` 抑制实验性项目选项警告；`strata.versionName` / `strata.versionCode` 供 `app/build.gradle.kts` 读取。`android.aapt2FromMavenOverride`、JDK 路径等本机覆盖不写在这个文件里；若本地检出额外添加过，CI 步骤会先删掉。
- 产出：构建行为与版本号来源。

### `local.properties` · 26 B
- 入口：Android Gradle 插件读取。
- 流程：只写 `sdk.dir` 指向本机 Android SDK。
- 产出：本机 SDK 路径（不入库的本地配置）。

### `app/build.gradle.kts` · 10649 B
- 入口：`app` 模块构建。
- 流程：配置 `namespace` / `applicationId` 为 `dev.cluvex.strata`，`compileSdk 37`、`minSdk 24`、`targetSdk 36`，版本号取 gradle.properties；若存在 `keystore.properties` 则创建 release 签名配置（否则 release 回退 debug 签名）；定义 debug、release（压缩混淆并裁剪资源）与 minified 三种构建类型；按 `strata.splitApks` 决定 ABI 分包；Java 17 与 desugaring；启用 Compose、BuildConfig、AIDL；设置打包排除项；注册 `cargoHostBuild` 供 JVM 测试构建宿主原生库，并给测试传 `java.library.path` 与 pdfium 路径；最后声明 Compose、Coil、SMB/SFTP/FTP/WebDAV、媒体播放（含 FFmpegKit full）、jadx/smali/apksig、BouncyCastle、编辑器、libsu/Shizuku/Dhizuku/Ackpine 等依赖。
- 产出：APK 构建、签名、分包、测试与依赖组合。

### `gradle/libs.versions.toml` · 10964 B
- 入口：Gradle 版本目录。
- 流程：集中声明 AGP、Kotlin、Compose BOM/Material3 Expressive、AndroidX、协程、序列化、Coil、压缩与网络库、Media3、FFmpegKit full、apksig/BouncyCastle、Sora 编辑器、jadx/smali、libsu/Shizuku 等版本与坐标。
- 产出：全模块共享的依赖版本来源。

### `app/proguard-rules.pro` · 3284 B
- 入口：release/minified 构建的 R8。
- 流程：关闭第三方库缺失警告；保留序列化 Companion 与 serializer；保留 libsu root 服务、7z 编码器映射、apksig、BouncyCastle、jadx 插件、smali、dex2jar 等反射入口。
- 产出：混淆后仍能运行的反射/序列化类。

### `app/proguard-minified-test.pro` · 373 B
- 入口：`minified` 测试构建。
- 流程：在正式规则之外追加测试专用保留项。
- 产出：可安装并验证混淆结果的测试包。

## A0.4 Manifest 与组件

### `AndroidManifest.xml` · 14960 B
- 快传使用非导出的 dataSync 前台服务。
- 入口：安装与系统组件解析。
- 流程：声明存储、媒体读取、安装/卸载包、查询全部应用、网络与 Wi-Fi 状态、前台服务（specialUse / mediaPlayback）、通知、振动、唤醒锁、Termux 命令、组件启用/强停/挂起应用、已安装应用等权限；`queries` 声明 Termux、插件文件意图与文本处理；`application` 使用 `StrataApp`，开启大堆、RTL、语言列表、返回回调与新式主题，并保留 legacy 外部存储开关。
- 别名：`OpenFileActivity`（标签“定位所在位置”）承接 `VIEW`/`EDIT`/`SEND`/`SEND_MULTIPLE`；`ImageViewerActivity`、`VideoPlayerActivity`、`MusicPlayerActivity`、`TextEditorActivity`、`MarkdownPreviewActivity`、`PdfViewerActivity` 按 MIME 注册打开方式，在系统选择器里与定位入口一起形成下拉选项。
- 组件：`MainActivity` 承担 LAUNCHER；外部文件入口由上述 activity-alias 承担；`PickerActivity` 不导出；`ApiPermissionActivity` 不导出、不进最近任务且 taskAffinity 为空，使其回退卡片不并入调用方任务；`PlaybackService` 导出为媒体会话服务；`ShareService` 为 specialUse 前台服务并带用途说明；注册安装结果与 Termux 结果接收器；提供 Shizuku、插件分享、FileProvider 三个 provider（各自权限与 authority）。
- 产出：应用的权限面、入口点与对外暴露的组件集合。

### `app/src/main/aidl/dev/cluvex/strata/core/shizuku/IShizukuFileService.aidl` · 179 B
- 入口：Shizuku 文件服务的跨进程接口。
- 流程：声明文件服务需要暴露给客户端的方法签名。
- 产出：编译期生成 Stub/Proxy，供 `ShizukuFsService` 实现与调用方绑定。

## A0.5 资源与资产索引

### `app/src/main/res/` · 见各目录
- `values/`：20 个 XML 文件——17 个按功能拆分的字符串文件（common、explorer、files、apk、pdf、editor、grammar、network、security、settings、export、format、model、devtools、ffmpeg 等）加 `colors.xml`、`colors_python.xml`、`themes.xml`。
- `values-zh-rCN/`、`values-ru/`、`values-fa/`、`values-ja/`：各 17 个字符串文件（含 `strings_ffmpeg.xml`），与默认语言逐项对应。
- `values-night/`：2 个文件，夜间配色。
- `xml/`：`backup_rules.xml`、`data_extraction_rules.xml`、`file_paths.xml`、`locales_config.xml`（en/fa/ru/zh-CN/ja）、`network_security_config.xml`（允许明文流量以便局域网服务）、`plugin_share_paths.xml`。
- `drawable/`：启动图标前景/单色、Python 图标、分享通知图标 4 个矢量；`drawable-nodpi/`：6 张插画（welcome、空文件夹、空回收站、未知、警告、赞赏码）；`mipmap-anydpi-v26/`：自适应图标 2 个；`raw/`：11 个界面音效 ogg。
- 产出：全应用的文案、颜色、主题、图标、插画、音效与 XML 配置来源。

### `app/src/main/assets/` · 186 个文件
- `textmate/`：40 种语言目录、104 个 TextMate 语法与语言配置文件（含主题），供编辑器语法高亮加载。
- `mtsx/`：52 个 `.mtsx` 语法文件；`preview/`：`preview.css` 与 `preview.js`。
- `licenses/`：24 个文件，含 pdfium 与 R8 许可目录，以及 GSHZ 内置 Zstd 编解码所改编的 Aircompressor LICENSE/NOTICE。
- `github_contributors.json` 与 `github_contributors/avatars/`：关于页贡献者名单与 3 张本地头像。
- 产出：运行时可读的语法定义与许可声明。

### `app/src/main/jniLibs/` · 6 个 .so
- 每个 ABI（arm64-v8a、armeabi-v7a、x86_64）各一份 `libstrata_native.so` 与 `libpdfium.so`。
- 产出：随 APK 打包的原生库。

## A0.6 CI 构建

### `.github/scripts/update_contributors.py` · 6540 B
- 入口：工作流在 Gradle 之前执行“刷新贡献者名单、贡献次数与头像”步骤。
- 流程：带 `GITHUB_TOKEN`/`GH_TOKEN` 请求仓库贡献者 API 与默认分支提交列表（默认 `disbishxb/Strata`），去掉机器人账号，用提交列表重新统计每位贡献者的贡献次数并补齐遗漏的贡献者，按贡献数排序，最多为 100 位贡献者读取资料与 160 px 头像，对 403/429/5xx 重试，随后重写 `app/src/main/assets/github_contributors.json` 与 `github_contributors/avatars/`。
- 产出：构建工作区内更新的名单资源（不回写提交）；API 返回空时保留原资源。

### `.github/workflows/build.yml` · 5317 B
- 入口：仅 push 到 `main` 或打 `v*` 标签时触发（没有 workflow_dispatch 或 pull_request 触发）；同一 ref 的非标签构建会被并发组取消。
- 流程：检出代码、刷新贡献者名单、贡献次数与头像、调整 Gradle 属性，装 JDK 17 与 Gradle 缓存、Rust 三个 Android target 及 cargo-ndk，执行 `fetch-pdfium.sh` 与 `build.sh`；非标签 push 构建并上传 debug APK；标签 push 从 secrets 还原 `release.jks` 与 `keystore.properties`，校验标签等于 `v${strata.versionName}`，执行 `:app:assembleRelease -Pstrata.splitApks=true`，把四个 APK（arm64-v8a、armeabi-v7a、x86_64、universal）复制成 `dist/Strata-v{version}-{abi}.apk` 并生成 `SHA256SUMS.md`，上传 release 产物与 mapping，再创建或更新 GitHub Release（标题 `Strata v...`，正文取 `docs/release-notes/{version}/RELEASE_NOTES.md`）；最后总是删除签名文件。
- 产出：main 上为 debug APK；标签上为签名 release APK、校验和与正式 GitHub Release。
