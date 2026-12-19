# 45 · 应用、密钥、资源与构建

> 范围：`feature/apps/`、`feature/keys/`、`core/control/`、`core/dhizuku/`、`core/res/`、`feature/arsc/`、`core/build/`、`feature/build/`。
> APK 安装、签名与提取的底层实现在 `40`，设置页在 `50`，持久化在 `52`，路由与弹层宿主在 `10`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 45.1 应用管理

### `feature/apps/AppsViewModel.kt` · 21384 B
- 入口：`AppsScreen` 用 `viewModel()` 取实例；构造时写入 `selfPackage`、持续收集 `DhizukuBridge.state`，再调 `checkAppsPermissionAndRefresh`。
- 流程：`reload` 先检查 `com.android.permission.GET_INSTALLED_APPS` 是否声明并被授予，未授予就置 `showPermissionDialog` 返回；通过后 `InstalledApps(pm).list(includeSystem = true)`。可见列表由 `AppsUiState.visible` 计算：`filters`（ALL/USER/SYSTEM/LAUNCHABLE/RESTRICTED/DEBUG_SIGNED，RESTRICTED 再看 `restrictedKinds` 的 DISABLED/HIDDEN/SUSPENDED）与 `query`（标签或包名）取交集，再按 `AppSort` 排序并受 `ascending` 反转。
- 流程：首次勾选 `DEBUG_SIGNED` 时 `loadSigners` 逐包生成 `SignerSummary`（platform/debug/rotated/multiple），选 `SIZE` 排序时 `loadSizes` 求和 `apkPaths` 长度；`reloadAndSync` 在控制操作后重取列表并重算隐藏/挂起集合。
- 产出：`extract` 用 `ApkExtractor.extract` 逐个导出并用 `TaskState` 推进度，结束时给出成功数与失败名单；`control` 组后端、执行四类操作并回 `message`；图标缓存在 256 条 `LruCache`。

### `feature/apps/AppsScreen.kt` · 35539 B
- 入口：`AppShell` 的 `Route.Apps`，传入 `settings.apkExtractDir`、`apkNamePattern` 和 `AppsActions`（返回、打开 APK、定位、保存提取设置）。
- 流程：顶栏两态——有选中时显示数量、全选与提取；常态显示标题加应用数、搜索框切换与溢出菜单（提取设置、刷新）。`AppFilterBar` 横滚展示筛选 chip，选中 RESTRICTED 时再展开三个受限类型；右侧排序菜单选 NAME/PACKAGE/INSTALL_TIME/UPDATE_TIME/SIZE 并切换升降序。
- 流程：列表为 `LazyColumn`（`apps-list`），`AppRow` 显示图标、标签、自身徽标、包名、版本/大小/split/系统标记；签名摘要行给出哈希与 platform/debug/rotated 徽标，点开 `SignatureSheet` 用 `CertificateDetails` 列出当前与历史证书。`BackHandler` 依次清选中、关搜索、返回。
- 产出：`AppSheet` 提供提取 APK、APK 信息、签名、启动、应用信息、在文件中显示、数据目录、应用控制、复制包名、卸载（非系统）；权限用 `rememberLauncherForActivityResult` 申请、回前台静默复查；提取结果 Snackbar 可跳目录，`ExtractSettingsDialog` 回写目录与命名模板。

### `feature/apps/AppControlSheet.kt` · 7524 B
- 入口：`AppsScreen` 点「应用控制」后置 `controlOf` 并调 `vm.loadControl(context)`，加载完成前只显示转圈。
- 流程：后端 chips 列出 AUTO/ROOT/PRIVILEGED/DHIZUKU/SHIZUKU，不在 `availableBackends` 里的置灰；正文按当前后端能力与「非自身」决定每行可用性，PRIVILEGED 与自我控制各有提示。
- 产出：强制停止、禁用/启用、隐藏/取消隐藏、挂起/取消挂起四行，点击只回调 `onForceStop`/`onSetEnabled`/`onSetHidden`/`onSetSuspended`，执行交给 ViewModel 与桥接。

## 45.2 设备控制

### `core/control/AppControlBridge.kt` · 10050 B
- 入口：`AppsViewModel` 的 `loadControl`/`control` 调 `available`、`resolve`、`capabilities` 与四个写操作；后端枚举 AUTO/ROOT/SHIZUKU/DHIZUKU/PRIVILEGED，能力枚举 FORCE_STOP/DISABLE/HIDE/SUSPEND。
- 流程：`available` 由 `rootAccess`、`shizukuAccess && isReady`、`dhizukuAccess && isReady` 加 AUTO 与 PRIVILEGED 组成；`resolve(AUTO)` 依次偏好 ROOT、PRIVILEGED、DHIZUKU、SHIZUKU，`resolveFor` 先复用该包上次成功的后端；`privileged` 要求自身是未更新的系统应用且持有 `CHANGE_COMPONENT_ENABLED_STATE` 或 `FORCE_STOP_PACKAGES`。
- 流程：`capabilities` 给 ROOT 全四项、SHIZUKU 停止/禁用/挂起、DHIZUKU 隐藏/挂起、PRIVILEGED 停止/禁用；写入分别落到 `am force-stop`、`pm enable`/`disable-user --user 0`、`pm hide`/`unhide`、`pm suspend`/`unsuspend`，PRIVILEGED 走 `setApplicationEnabledSetting` 与反射 `forceStopPackage`。
- 产出：`hiddenPackages` 用 `pm list packages` 与 `-u` 差集（DHIZUKU 走 DPM 逐个 `isApplicationHidden`），`suspendedPackages` 读 `isPackageSuspended`；`autoLiftLimit` 按操作优先级轮试后端，300 ms 后 `isStillRestricted` 复核，失败返回最后一条错误。

### `core/dhizuku/DhizukuBridge.kt` · 4886 B
- 入口：`StrataApp.onCreate` 调 `init`；界面订阅 `state` 判断 READY，`AppControlBridge` 用 `isReady`。
- 流程：`init` 缓存 application context，SDK < 26 直接标 UNAVAILABLE，否则 `Dhizuku.init` 后由 `refresh` 在 READY/NEEDS_PERMISSION/DENIED 间切换，拒绝后保留 DENIED 直到清除；`ensurePermission` 用 `suspendCancellableCoroutine` 等 `requestPermission` 回调；`ensurePackageDelegation` 要求版本 ≥ 5 并申请 `DELEGATION_PACKAGE_ACCESS`。
- 产出：`setApplicationHidden`/`setPackagesSuspended` 经 `DevicePolicyManager` 执行并返回错误串，`isApplicationHidden`/`isSuspended` 供读回；调用都包 `runCatching`，失败不抛。

## 45.3 签名密钥界面

### `feature/keys/SigningKeysViewModel.kt` · 6330 B
- 入口：`SigningKeysScreen` 以 `viewModel(key = "signing-keys")` 创建；仓库是 `SavedKeys(File(filesDir, "keystores"))`。
- 流程：`refresh` 在 IO 读 `vault.list()`；`work` 统一包 busy、错误消息与刷新，`generate`/`rename`/`delete` 直接改仓库；`export` 交给 `KeystoreFile.export`，`exportPk8` 成对产出 `.pk8` 与 `.x509.pem`。
- 流程：写盘前 `accessFor` 用 `RootPaths.needsRoot` 判断是否需要 root/Shizuku，取不到就回退 `LocalFileAccess`；输出名经 `safe()` 去非法字符，用 `FsUtil.uniqueSibling` 或序号避让重名；密码数组在 finally 清零。
- 产出：`created` 记录最近写出路径供「显示」跳转；`importFrom` 把 Uri 拷进 `cacheDir/import-key` 并置 `importing`，`importDone` 清缓存再刷新。

### `feature/keys/SigningKeysScreen.kt` · 16698 B
- 入口：`AppShell` 的 `Route.SigningKeys`，`exportDir` 取当前窗格，远程目录退回 Download；出口是 `onLocate`。
- 流程：顶栏两键——`rememberStrataPicker` 选任意文件导入、加号生成；列表 `ListItem` 显示名称、CN · 算法 · 到期日，默认密钥带「快速签名」chip；点开底部弹层给 `CertificateDetails` 与导出 chips（各 `KeystoreFormat` 的扩展名与 `pk8 + x509.pem`），非默认密钥可重命名或删除。
- 流程：`GenerateKeyDialog` 收 CN、组织、有效年数与算法（RSA 2048/4096、EC P-256），组成 `KeyIdentity`；`ExportKeyDialog` 收 alias、库密码与确认、可选 key 密码，PKCS12 强制同密码、至少 6 位，并提示指纹；`ImportKeyDialog` 跟随 `importing` 出现。
- 产出：成功后 Snackbar 带「显示」直接定位导出文件；所有写操作都走 ViewModel，屏幕只负责对话框状态。

### `feature/keys/ImportKeyDialog.kt` · 12527 B
- 入口：`SigningKeysViewModel.importing` 非空时渲染，`path` 是缓存里的临时副本；`KeyFiles` 按扩展名区分 keystore 与 pk8/pem。
- 流程：`open()` 在需要时用 `FileAccess.materialize` 取到本地，pk8 分支要求同名 `.x509.pem`（缺失即报错），keystore 分支 `KeystoreFile.open` 得 `OpenedKeystore` 并默认选第一个 alias；库密码可交给 `PasswordStore.remember`。
- 流程：pk8 直接展示证书；keystore 列出 alias 单选（只有含私钥项可选）、选中项详情与「与库同密码」开关；名称可改，确认时 `SavedKeys.save` 入仓。
- 产出：`onDone(message)` 回传结果，失败就地显示错误；`importDone` 清掉缓存目录并刷新列表。

### `feature/keys/CertificateDetails.kt` · 2939 B
- 入口：签名弹层、密钥详情与导入对话框。
- 流程：`keyDescription` 从 `RSAKey` 取模长、`ECKey` 取曲线阶位数；`commonName` 用正则从 DN 提取 CN；正文逐行给所有者、签发者、序列号、有效期（过期时换成过期文案）、密钥、签名算法与 SHA-256/SHA-1/MD5 指纹。
- 产出：等宽显示指纹与序列号，整体包在 `SelectionContainer` 里可复制。

## 45.4 资源编辑

### `core/res/ArscDocument.kt` · 8745 B
- 入口：`ArscEditorViewModel.load` 用 `read`/`readFromZip` 打开 `.arsc` 或 APK 内的 `resources.arsc`，先 `AxmlCodec.linkFramework` 挂框架表。
- 流程：`index()` 惰性遍历所有包与资源，生成 `ArscResource`（id/type/name 与逐配置 `ArscValue`，COMPLEX 标只读）；`types`、`resources(type, query)`、`search` 与 `matches`（名称、`0x` id、值文本）供界面查询。
- 流程：`setValue` 按 qualifiers 找 Entry 并拒绝 complex；STRING 走 `setValueAsString`，`@null` 写 NULL，`@`/`?` 走 `encodeReference`（兼容 `@0x…` 与 `ValueCoder.encodeReference`），BOOLEAN 只认 true/false，其余交给 `ValueCoder.encode` 并按类型给错误文案；成功后置 dirty 并替换缓存项。
- 产出：`encode` 先 `refreshFull` 再取字节；`writeInto` 写临时文件后 `ZipEditor.put` 回 APK，用 `log.step/info` 汇报编码大小与写入结果。

### `core/res/AxmlCodec.kt` · 2605 B
- 入口：AXML 文本回写，以及 ARSC 读取时的框架表链接。
- 流程：`encodeForApk` 用 `ApkModule.loadApkFile` 打开目标 APK，建 `ResXmlDocument` 并 `setApkFile`，有资源表就链接框架并 `setPackageBlock(pickOne())`，否则用 `standalonePackage()`（0x7f、「app」）；`encodeStandalone` 只走后者。
- 产出：`parse` 用 `XMLFactory` 解析文本，`XmlPullParserException` 转成带行号的 `AxmlEncodeException`，其他异常归一后抛出；`refreshFull` 之后返回二进制 XML 字节。

### `core/res/BinaryResources.kt` · 4360 B
- 入口：打开器与 APK/ARSC 详情判断文件种类；也是 `AxmlCodec` 的上层。
- 流程：`isBinaryXml`/`isResourceTable` 比对头部魔数（03 00 08 00 / 02 00 0C 00），文件版只读前 4 字节；`decodeXml` 读成 `ResXmlDocument` 再 `serializeToXml`。
- 流程：`decodeXmlInApk` 优先用 `ApkModule` 带资源表解码，失败回退到 zip 条目裸解；`dumpResources`/`dumpResourcesFromArsc` 按包列 `hexId type/name` 与资源总数。
- 产出：纯文本 XML 与资源清单文本，供查看器显示。

### `feature/arsc/ArscEditorViewModel.kt` · 7741 B
- 入口：`ArscEditorScreen` 在 `path`/`entry` 变化时调 `load`；`entry` 非空表示编辑 APK 内条目。
- 流程：同路径同条目且已加载就跳过，避免重进丢状态；否则清空 `originals`/`changed`，在 `Dispatchers.IO.limitedParallelism(1)` 上读表。`openType`/`setQuery` 触发 `refreshList`，上一个任务先取消。
- 流程：`setValue` 在 IO 调 `ArscDocument.setValue`，用 `originals` 记住首次值、`changed` 记录与原文不同的键，`dirty` 取 `changed` 非空；`save` 用 `runBuild` 包住编码与写回，zip 走 `writeInto`、裸 `.arsc` 走 `writeBytes`，`publish` 推进 `build`。
- 产出：成功后清脏；写进 `.apk` 时置 `apkNeedsSigning` 提醒重签；`build` 与 `message` 各自可关。

### `feature/arsc/ArscEditorScreen.kt` · 20576 B
- 入口：`AppShell` 的 `Route.Arsc(path, entry)`，带 `rootEnabled` 与 `onSignApk`。
- 流程：未选类型且无查询时显示 `TypeList`（类型、数量、按类型配图标），否则 `ResourceList`（等宽 id、名称、默认值预览、颜色块、配置数）；搜索框在类型内过滤或全表搜索。`BackHandler` 逐级退：清类型、清查询、有脏才确认离开。
- 流程：点资源开 `ValuesSheet` 列各 qualifier 的值，可编辑项带笔图标；`EditValueDialog` 用 LTR 等宽输入，字符串多行，颜色类型带 `ColorPickerDialog` 与色块，保存失败把错误写进 supporting text。
- 产出：脏状态时顶栏出现保存按钮；离开弹 `ExpressiveDialog`（保存/丢弃/取消），保存后弹 `BuildDialog`，写入 APK 再弹「需要重签」可直接跳签名；`message` 走 Snackbar。

## 45.5 构建日志

### `core/build/BuildLog.kt` · 9806 B
- 入口：`runBuild` 构造 `BuildTracker`；要上报进度的实现都实现 `BuildListener`（`step`/`info`/`warn`/`progress`），不需要时用 `BuildListener.NONE`。
- 流程：`BuildRun` 保存标题、主题、`BuildStep` 列表、日志行、起止时间、失败串、摘要、警告数与丢弃行数；`progress` 把 DONE/SKIPPED 记 1、RUNNING 按 `done/total` 记 0.9、其余记 0 再取平均；`elapsed` 按是否结束选择时间源。
- 流程：`step` 结束上一个 RUNNING、跳过前序 WAITING、把命名步骤置 RUNNING 并追加 `▸` 行，计划外步骤追加到末尾；`progress` 只更新当前步骤；`info`/`warn`/`error` 写日志行，warn 计数、info 兼作步骤 detail；`finish` 收尾并写摘要，`fail` 把当前（否则第一个 WAITING）步骤标 FAILED。
- 产出：`synchronized` 保护状态，80 ms 节流（force 与 finished 除外）回调 `onChange`；行数超过 `maxLines`（2000）从头部丢弃并累加 `dropped`；`text()` 输出可复制的纯文本报告。

### `feature/build/BuildRunner.kt` · 1508 B
- 入口：ARSC 保存等需要展示进度的操作调用 `runBuild(title, subject, plan, publish, summary, work)`。
- 流程：先建 `BuildTracker` 并把 `onChange` 接到 `publish`，在 `Dispatchers.Default` 上执行 `work(tracker)`；取消时先 `fail` 再抛出，其他异常收成 `Result.failure`（`VirtualMachineError` 除外）。
- 产出：成功 `finish(summary(result))` 并播放成功音；失败用 `BuildTracker.describe` 汇总最多 5 层 cause，`SmaliSyntaxException` 展开逐条错误，播放错误音。

### `feature/build/BuildDialog.kt` · 18946 B
- 入口：各功能把 `BuildRun` 交给 `BuildDialog(run, onClose)`，`BUILD_DIALOG_TAG` 供测试。
- 流程：`Header` 按失败/完成/进行中切换容器色与 `MaterialShapes` 形状，显示标题、状态行（第 N/M 步或摘要加已用时间）与主题；进度条失败或完成时满格，进行中用 `LinearWavyProgressIndicator`；`StepRow` 逐条给 RUNNING 转圈、完成/失败/跳过/等待图标、detail、步骤内进度与耗时。
- 流程：进行中每 100 ms 刷新 `now` 重算耗时；错误用 `errorContainer` 卡片展示；日志区可折叠，`Console` 以等宽 LTR 渲染 `+秒` 时间戳与 INFO/WARN/ERROR 配色，行被丢弃时先显示「更早 N 行」，并自动滚到底部。
- 产出：完成后出现复制（`run.text()`）与关闭按钮；未失败且未被触碰时 1400 ms 自动关闭；未完成时屏蔽返回与外部点击。

## 45.6 关联说明
`core/res/` 只做字节层读写，`feature/arsc/` 承担界面与保存流程；`core/build/` 是模型与跟踪器，`feature/build/` 是执行壳与对话框。应用控制能否生效取决于 `40` 的 APK 与权限语境、`70` 的 root/Shizuku 通道与 `50` 的开关。
