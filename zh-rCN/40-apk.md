# 40 · APK：解析、签名与安装

> 范围：`core/apk/`（含 `install/`）与 `feature/apk/`。
> 打开方式与弹层宿主见 `10`，签名动作的编排见 `20`，安装后端与第三方安装器的设置见 `50`，root/Shizuku 通道见 `70`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 40.1 解析与已安装应用

### `core/apk/ApkManifestInfo.kt` · 1759 B
- 入口：`ApkDialogViewModel.load`、`ApkInfoScreen` 都调 `ApkManifestReader(pm).read(path)`。
- 流程：`getPackageArchiveInfo` 带 `GET_PERMISSIONS`，先把 `sourceDir`/`publicSourceDir` 指回文件，`loadLabel` 才出标签；版本号 API 28+ 用 `longVersionCode`。
- 产出：`ApkManifestInfo`（包名、标签、版本、SDK 三项、`debuggable`、`installLocation`、权限、`splitNames`）；null 即“不是 APK”。

### `core/apk/ApkExtractor.kt` · 2625 B
- 入口：`AppsViewModel.extract` 批量导出时逐个调 `ApkExtractor.extract(app, destDir, pattern)`。
- 流程：`fileName` 展开 `{A}`/`{P}`/`{V}`/`{C}` 并清洗非法字符；单 APK 直接复制，split 应用走 `bundle` 把分片以 STORED 写入 `.apks`，目标名由 `FsUtil.uniqueSibling` 去重。

### `core/apk/InstalledApps.kt` · 3332 B
- 入口：APK 对话框判“已安装/可升级”、分片安装比对版本、应用列表列举。
- 流程：`list(includeSystem)` 以 `0x2000` 连带挂起应用取全部包并按标签排序；`toInstalled` 汇总主 APK、`splitSourceDirs`、数据目录、UID、首装与更新时间。
- 产出：`InstalledApp`；`apkPaths` 拼主包与分片、`isSplit` 定形态，`VersionRelation.of` 给未安装/升级/同版/降级。

### `core/apk/InstalledSigners.kt` · 2437 B
- 入口：应用列表的签章摘要与详情（`AppsViewModel.signerSummary`）。
- 流程：API 28+ 读 `GET_SIGNING_CERTIFICATES`——多签名取 `apkContentsSigners`，否则 `signingCertificateHistory` 末项为当前、其余为历史；更低版本用 `GET_SIGNATURES`。
- 产出：`AppSigners(current, past, multipleSigners)` 与 `label`（CN 退化到 O）、`shortHash`、`sha256`、`isDebugKey`。

### `core/apk/ProtectionDetector.kt` · 1444 B
- 入口：`ApkDialogViewModel.load` 在 IO 并行 `detect(File)`，结果显示在对话框“加固”一行。
- 流程：按 zip 条目名匹配标记表——`lib/` 下 `libjiagu`、`libDexHelper`、`libSecShell`、`libshell*`、`libmobisec`、`libnesec`、`libAPKProtect` 等前缀，加 `assets/ijiami.dat`。
- 产出：按表序去重的厂商名（360 加固、Bangcle、爱加密、腾讯乐固等），空列表即“未检测到”。

### `core/apk/AppIntents.kt` · 1022 B
- 入口：APK 对话框、安装结果弹窗与应用页的启动、信息、卸载。
- 流程：`launch` 加 `NEW_TASK` 启应用并返回成败；`details` 发 `ACTION_APPLICATION_DETAILS_SETTINGS`，`uninstall` 发 `ACTION_DELETE`。

## 40.2 签名与密钥库

### `core/apk/ApkSignature.kt` · 2319 B
- 入口：验签模型，`ApkSignatureInspector`、`ApkSigning`、APK 对话框与信息屏共用。
- 流程：`ApkSignature` 记 `verified` 与 v1/v2/v3/v3.1/v4 五个方案位、证书、错误与警告，`schemes` 按序拼实际方案；`toApkCertificate()` 取主体、签发者、序列号、有效期与算法。
- 产出：`Hashing` 出冒号分隔的三档指纹；`selfSigned` 比对主体与签发者，`failure()` 兜底。

### `core/apk/ApkSignatureInspector.kt` · 977 B
- 入口：`ApkDialogViewModel.load` 的并行验签、`ApkSigning.sign` 收尾校验、`ApkInfoScreen`。
- 流程：`ApkVerifier.Builder(apk).build().verify()`，把 `isVerifiedUsingV1/V2/V3/V31/V4Scheme` 逐位映射，错误与警告转字符串。
- 产出：完整 `ApkSignature`；抛异常降级 `failure`，界面显示“签名无法读取”。

### `core/apk/ApkSigning.kt` · 2939 B
- 入口：`ExplorerViewModel.signApk`（签名对话框确认后）、`cloneAndInstall` 的克隆后重签。
- 流程：校验输入是文件、输出与输入不同路径，用 `ApkSigner.SignerConfig.Builder` 配 `KeyConfig.Jca(key.privateKey)`，按 `SignOptions` 开关 v1/v2/v3/v4、强制 `setAlignFileSize(true)`。
- 产出：签名 APK；`verify` 为真则立刻 `inspect`，未过抛 `IOException`，通过记“Verified with v1 + v2 + v3”。

### `core/apk/KeystoreFile.kt` · 7610 B
- 入口：`KeyStoreFactory`、`SavedKeys`、导入密钥对话框与密钥管理页。
- 流程：`detect` 按魔数分流——`0xFEEDFEED` 为 JKS、`0xCECECECE` 报 JCEKS 不支持、`0x30` 为 PKCS12、`1`/`2` 为 BKS；JKS 走自带 `JksFormat`，其余交 BouncyCastle `KeyStore`。
- 流程：`export` 反向写三种格式；`fromPk8` 先按 PKCS#8 解析，失败再当加密 PKCS#8 要密码，`pk8Pair` 按 `.pk8`/`.x509.pem` 同名配对。
- 产出：`OpenedKeystore`（格式、条目、`keyAliases`、`key(alias, keyPassword)`），JKS 用 `recoverKey` 现解。

### `core/apk/JksFormat.kt` · 8439 B
- 入口：`KeystoreFile` 的 JKS 分支，不经 JCE 的 `KeyStore`。
- 流程：`read` 校验魔数与版本 1/2，逐条读私钥条目（别名、时间、受保护私钥 DER、证书链）与受信证书；有库密码就用 `SHA-1(UTF-16 密码 + "Mighty Aphrodite" + 已读字节)` 比对尾部摘要。
- 流程：`write` 反向组装，私钥套 OID `1.3.6.1.4.1.42.2.17.1.1` 的保护算法——20 字节盐、SHA-1 链式密钥流异或、明文摘要块。
- 产出：`Entry` 列表与 `privateKey(pkcs8)`（按 OID 选 RSA/EC/DSA）。

### `core/apk/KeyStoreFactory.kt` · 4077 B
- 入口：`SigningKeys.default`、`SavedKeys`、签名对话框的“新密钥”与“已有密钥库”。
- 流程：`generate` 按 `KeystoreSpec.type` 选 JKS/BKS/PKCS12（默认 PKCS12）并把 `export` 字节落盘；`generateKey` 用 BouncyCastle 造自签名 X509v3，`notBefore` 回拨一天。
- 产出：`SigningKey(privateKey, certificates)`；`load`/`aliases` 转交 `KeystoreFile`，别名留空取库里第一个。

### `core/apk/SigningKeys.kt` · 1148 B
- 入口：未指定密钥的签名路径（`defaultSigningKey`、克隆后重签）。
- 流程：`files/keystores/default.p12` 存在就 `cached` 读，否则以 CN=`Android`、密码 `android` 生成并登记；缓存戳为 `长度:修改时间`。
- 产出：默认 `SigningKey`；`remember`/`forget` 供 `SavedKeys` 同步缓存。

### `core/apk/SavedKeys.kt` · 3949 B
- 入口：签名对话框的“已保存密钥”、密钥管理页、导入密钥后的落库。
- 流程：目录 `files/keystores`，每个密钥是 `<十六进制>.p12` 加同名 `.crt` 与 `.name`；`load` 用 BC 的 PKCS12、别名 `key`、密码 `android`。
- 流程：`save` 取不重复 id 写三件套；`rename`/`delete` 校验 id 为纯十六进制且 `default` 不可改删。

## 40.3 克隆与 split

### `core/apk/ApkCloner.kt` · 10471 B
- 入口：`ApkDialog` 的“克隆共存”确认后，`ApkDialogViewModel.cloneAndInstall` 调 `ApkCloner.clone`。
- 流程：`validatePackage` 只放行至少两段的合法包名；`loadApkFile` 后先 `absolutizeComponents` 把 `.Foo`、`Foo` 组件名补成绝对类名，再把 provider `authorities` 与自有权限按前缀换新包名，最后 `setPackageName`。
- 流程：`replaceIcon` 在 `mipmap`/`drawable` 找空闲名，写 legacy、前景、背景三组 PNG，再生成 `anydpi-v26` 自适应图标 XML 并强制共用同一 resource id，最后刷新 `icon`/`roundIcon`。
- 产出：未签名 APK 与 `CloneResult`（旧/新包名、标签、图标资源），写盘失败删输出。

### `core/apk/CloneIcon.kt` · 1646 B
- 入口：`CloneIconRenderer.render` 产出，`ApkCloner.replaceIcon` 消费。
- 流程：`IconDensity` 覆盖 mdpi 至 xxxhdpi 并给缩放比；`CloneIcon` 持 legacy、foreground、background 三组密度图。
- 产出：`LEGACY_DP=48`、`LAYER_DP=108`、`VIEWPORT_DP=72`；`edgeColor` 采样四边按 alpha 求均色，透明过半退白。

### `core/apk/CloneIconRenderer.kt` · 2785 B
- 入口：克隆弹窗选了新图后，`cloneAndInstall` 把 Uri 字节交 `decode` 再 `render`。
- 流程：`decode` 先只读边界，按长边采样到不超过 1024 再解 ARGB_8888；`render` 居中裁正方形，出各密度 legacy 图、108dp 图层内的 72dp 视口前景图与纯色背景图。

### `core/apk/SplitBundle.kt` · 5862 B
- 入口：`SplitInstallViewModel.load` 解析分发包，`SplitBundles.select` 定默认勾选。
- 流程：`read` 列 zip 内 `.apk` 与 `.obb`，`kindOf` 归成 Base、Abi、Density、Language、Feature；`readBaseInfo` 在内存解出 base 的二进制清单，用 apksig `ApkUtils` 读包名、版本号与 minSdk。
- 流程：`select` 取首个匹配 ABI、不小于设备 dpi 的最接近密度档、系统语言子集（保底 `en`），Base 与 Feature 恒选。
- 产出：`SplitBundle`、`BaseInfo`、`DeviceConfig`；`obbTarget` 只收含 `Android/obb/` 且无 `..` 的条目。

## 40.4 安装后端

### `core/apk/install/InstallBackend.kt` · 4096 B
- 入口：`InstallAccess.probe()` 每次安装前探测，`policyOf(settings)` 把三项特权开关与 `installPriority` 合成策略。
- 流程：`InstallPolicy.resolve` 按优先级遍历启用项，命中首个 `available` 后端，全不可用回落 `Session`；`PRIVILEGED_BACKENDS` 给默认序 root→Shizuku→Dhizuku。
- 流程：`probe` 读 `RootManager.isGranted`、`ShizukuManager.isReady`、`DhizukuBridge.isReady`，为不可用项注明原因。
- 产出：`BackendAvailability` 映射与 `ThirdPartyInstaller`；其 `active` 为真时第三方接管。

### `core/apk/install/ApkInstaller.kt` · 15754 B
- 入口：`ApkDialogViewModel.runInstall` 与 `SplitInstallViewModel.install` 探后端后调 `install(parts, packageName, backend, allowDowngrade)`，或直接 `installByPolicy`。
- 流程：Root 分支把 `ApkSource` 物化到 `cache/install`，经 `PmInstall.stage` 复制到 `/data/local/tmp/strata-install-*`，再 `install-create -r -t -g --bypass-low-target-sdk-block [-d]`、逐片 `install-write`、`install-commit`，`finally` 清暂存。
- 流程：Session 分支建 `SessionParams(MODE_FULL_INSTALL)`（26+ 记 `INSTALL_REASON_USER`、31+ 设 `USER_ACTION_NOT_REQUIRED`、33+ 标 `PACKAGE_SOURCE_LOCAL_FILE`），逐片 `openWrite` 后 `commit`，结果等 `InstallEvents`。
- 流程：Dhizuku 分支用 Ackpine `createSession(uri){ dhizuku() }` 后 `await()`，只提交首片；第三方分支把首片拷进 `cache/thirdparty`，经 `FileProvider` 以 `ACTION_VIEW` 指定包名发出。

### `core/apk/install/PmInstall.kt` · 2457 B
- 入口：`ApkInstaller` 的 Root 与 Shizuku 两条 shell 路径。
- 流程：`create` 拼 `pm install-create -r -t -g --bypass-low-target-sdk-block`，降级补 `-d`、总大小用 `-S`；`write` 每片生成 `install-write` 命令，路径经 `RootCommands.quote`。
- 流程：`stage` 生成 `mkdir`+`chmod`+逐片 `cp` 的复合命令，以 `strata-staged` 为成功标记；`unstage` 只删带 `strata-install-` 前缀且无 `..` 的目录。

### `core/apk/install/InstallResult.kt` · 4466 B
- 入口：三条安装路径与 `PmInstall` 的输出都交到这里判读。
- 流程：`fromSession` 按 `PackageInstaller` 状态码映射，先以消息里的 `INSTALL_*FAILED_*` 代码细分类；`fromPm` 以输出行以 `Success` 开头为成功。
- 流程：`classify` 覆盖降级、签名冲突、SDK 高低、ABI 不匹配、未签名、test-only、存储不足、冲突、被拦截、超时，余下解析失败归无效包。
- 产出：`Success`、`Failure(reason, detail)`、`ThirdPartyDispatched`。

### `core/apk/install/InstallResultReceiver.kt` · 2186 B
- 入口：`ApkInstaller.statusReceiver` 为 session 建的 `PendingIntent`，动作 `dev.cluvex.strata.action.INSTALL_STATUS`。
- 流程：`STATUS_PENDING_USER_ACTION` 时取 `EXTRA_INTENT` 以 `NEW_TASK` 拉起系统确认界面，取不到或失败发 `BLOCKED`；其余状态交 `InstallStatus.fromSession`。
- 产出：`InstallEvents.events`（replay 16），`installWithSystem` 用 `first { sessionId }` 等自己那条。

## 40.5 APK 界面

### `feature/apk/ApkDialog.kt` · 30484 B
- 入口：`AppShell` 在 `OpenDialog.Apk` 时弹 `ApkDialog(path, policy, actions)`，`policy` 由 root 模式、root 安装、安装前验签三项设置合成；`ApkDialogActions` 的回调为（可读路径, 原始路径）。
- 流程：`LaunchedEffect(path)` 加载，`LifecycleResumeEffect` 回前台 `refreshInstalled`；正文给包名、版本、大小、SDK、签名、加固、已安装版本与可跳转路径。
- 流程：底部“功能”菜单给克隆共存、签名、应用信息、DEX 工具、提取图标，已安装再加启动/信息/卸载；主按钮按 `VersionRelation` 在安装/更新/重新安装间切换；结果交 `InstallResultDialog`，失败时可按 `viaRoot` 降级重试。
- 产出：`CloneApkDialog`（建议包名 `原包名.clone`、选图走 `rememberStrataPicker`）与 `BuildDialog`；点击或长按图标会弹出 PNG / WEBP / ZIP 导出菜单，功能菜单的“提取图标”默认保存 PNG。

### `core/apk/ApkIconExtractor.kt` · 3512 B
- 入口：`ApkDialogViewModel.loadIcon` 加载 APK 图标时先调用它，失败才退回系统 `loadIcon`。
- 流程：用 `PackageManager.getPackageArchiveInfo` 取 `applicationInfo.icon` 的资源 id，经 `ArscDocument` 解析 APK 内 `resources.arsc` 找到该资源各配置的文件路径，筛出 png/webp/jpg 并按密度（xxxhdpi 到 ldpi）降序，从 zip 读取并解码。
- 产出：APK 内打包的原始位图（无系统圆角/遮罩），供对话框显示与 PNG/WEBP 导出；`writeIconZip` 把 APK 内全部原始图标图（各密度）打进 ZIP，找不到时退回 PNG 位图。

### `feature/apk/ApkDialogViewModel.kt` · 16349 B
- 入口：`ApkDialog` 与 `SplitInstallDialog` 共用其 `ApkDialogState`、`InstallPhase`。
- 流程：`load` 先判可读，不可读时按 `RootManager.access()`（不可用时退回 `ShizukuManager.access()`）/`LocalFileAccess` 物化到 `cache/apk_view` 并在 `onCleared` 清理；清单与图标同步取（图标优先由 `ApkIconExtractor.rawIcon` 读取 APK 内原始位图，失败再退回系统 `loadIcon`），验签丢 `async(Default)`，加固检测并行 IO。
- 流程：`extractIcon` 在 APK 同目录写 PNG 或 WEBP（Android 11+ 用无损 WEBP），目录不可写时回退 Downloads，并用 `uniqueSibling` 避开重名；ZIP 选项调用 `ApkIconExtractor.writeIconZip`，包内没有图标图片时退回 PNG 位图。
- 流程：`install` 在 `verifyFirst` 且未强制时先验签，不通过进 `NeedsSignature`；`runInstall` 先给 `.apk.1` 改名，第三方生效则移交，否则 `probe()` + `policyOf` 解析后端再调 `ApkInstaller`。
- 流程：`cloneAndInstall` 用 `runBuild` 串七步（读、改名、换包名、图标、写盘、签名、校验），克隆到 `cache/clones` 后安装并另存 `<名>-clone.apk`。

### `feature/apk/ApkInfoScreen.kt` · 11290 B
- 入口：`AppShell` 的 `Route.ApkInfo(path, originalPath)`，由 APK 对话框“应用信息”进入，归档与 DEX 页也能跳来。
- 流程：`produceState` 在 IO 一次取清单、`inspect` 结果、图标与长度；正文为清单卡（版本/大小/SDK/安装位置/`debuggable`/split）、签名卡（状态、方案 chips、证书主体、签发者、有效期、可复制指纹）、权限卡。
- 产出：只读信息页；底部“签名 APK”把路径交回 `actions.signApk`。

### `feature/apk/SignApkDialog.kt` · 13428 B
- 入口：`AppShell` 的 `OpenDialog.SignApk`（来自 APK 对话框、信息屏、归档与 DEX 页），确认后回 `ExplorerViewModel.signApk`。
- 流程：四模式——`QUICK` 用默认密钥、`SAVED` 列 `SavedKeys` 非默认项、`CUSTOM` 填 CN/别名/密码并可另存 JKS、`KEYSTORE` 填路径/库密码/别名/密钥密码；`PasswordStore` 记忆库密码，`keystoreType` 按扩展名判格式。
- 产出：`SignRequest` 四型加 `SignOptions`；带密码的型别用 `wipe()` 清零 `CharArray`；界面只给 v1/v2/v3 开关。

### `feature/apk/SplitInstallDialog.kt` · 13726 B
- 入口：`AppShell` 的 `OpenDialog.SplitInstall`（`Opener.SPLIT_APK_INSTALLER` 命中时），带 `policy`、`onView`。
- 流程：`BasicAlertDialog` 先显示包名与版本，再逐个列分片——`SplitRow` 用 ABI/密度/语言/Feature 标签说明类型与大小，Base 不可取消，忙时禁用；有 `.obb` 时提示一并复制。
- 产出：成功弹窗给分片数与 OBB 复制数并可启动，失败弹窗对签名冲突与降级提供卸载，第三方移交改提示已交 installer。

### `feature/apk/SplitInstallViewModel.kt` · 7810 B
- 入口：`SplitInstallDialog` 的 `load(path)`、`toggle(entry)`、`install(policy)`。
- 流程：`load` 在 IO 上 `SplitBundles.read` + `readBaseInfo` + `InstalledApps.find`，再用 `deviceConfig()` 的 ABI、densityDpi 与系统语言算默认勾选；无 base 置错误。
- 流程：`install` 把所选分片按 base 优先包成 `ApkSource.BundleEntry`，第三方生效则整包移交 `installBundleWithThirdParty`，否则探后端调 `ApkInstaller`；成功后按 `obbTarget` 复制 OBB。

## 40.6 归属说明
`InstallPolicy` 有两处定义：`InstallBackend.kt` 的后端策略决定用哪个后端，`ApkDialogViewModel.kt` 的只承载界面设置；`KeystoreFile`、`SavedKeys`、`JksFormat` 与 `feature/keys/` 共用，`ApkExtractor`、`InstalledSigners` 的调用方在 `feature/apps/`。
