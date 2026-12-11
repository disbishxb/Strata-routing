# 52 · 数据、更新与捐赠

> 范围：`core/data/`、`core/donate/`、`core/update/`、`feature/update/`。
> 设置各分组的字段含义见 `15`，设置页与备份页界面见 `50`，安装后端见 `40`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 52.1 设置模型与仓库

### `core/data/SettingsRepository.kt` · 37214 B
- 入口：`MainActivity` 创建并收集 `settings` 流，`AppShell`、各 ViewModel、设置页与选择器 `PickerActivity` 拿到的是同一个仓库实例。
- 存储：只有一份 Preferences DataStore（`strata_settings`）。`Keys` 用 `string/boolean/int/floatPreferencesKey` 定义全部键名，再登记进 `BOOLEANS`、`INTS`、`FLOATS`、`STRINGS` 四张清单，供备份按名反查类型；`PRIVATE`（插件固定、上次目录、阅读位置、应用锁与锁定延迟等）决定哪些键不导出，`HISTORY` 在 `PRIVATE` 基础上再加重命名历史、最近颜色、阅读书签，决定重置时保留哪些键。
- 流程（读）：`read` 把 Preferences 逐键映射成 `StrataSettings`，缺失一律走兜底——排序按名称升序、目录优先、显示隐藏项、双窗格开启、回收站默认开启、安装前验签开、APK 命名 `{A}_{V}`、编辑器 14sp/4 空格、控制后端 AUTO；外观为 `SYSTEM`、动态色开、`TONAL_SPOT`、标准对比、文本 1f、圆角、圆角图标、触感开而音效关；列表为列表视图、缩略图与 APK 图标开、显示日期与大小、24 小时制、二进制单位、波斯历开；安全为空屏保护关、应用锁关、锁定立即、保险库 1 分钟。
- 流程（写）：分组级 `editAppearance` / `editList` / `editBehavior` / `editOperations` / `editSecurity` / `editEditor` / `editReader` / `editBackup` 接收 `(旧) -> 新` 变换，在 `dataStore.edit` 事务里先 `read*` 再 `write*` 整组回写；单项 setter（`setShowHidden`、`setRootAccess`、`setUiDensity`、`setLastFolders`、`setDrawerBox`…）只写一个键。复合结构以字符串落盘：`openDefaults`、`folderSorts`、`actionLayout`、`longPressMenu`、`runCommands`、`drawerBox`、阅读位置与书签；`installPriority` 存逗号分隔的 `InstallBackend` 名字，读回时与内置优先级合并去重；`controlBackends` 存 `包名,后端|…`。
- 产出：`edit*` 落盘后 DataStore 重发 `settings`，主题、安全标志、浏览器与设置页开关在下一帧一致，不需要额外广播；`lastFolders`、`renameHistory`、`recentColors`、`pluginPins`、`readerSpots`、`readerMarks`、`controlBackends` 是独立小流；`exportBackup` 取当前值集剔除 `PRIVATE` 交给 `SettingsBackup`，`importBackup` 解码后逐键校验写入并返回生效条数，`resetToDefaults` 删掉除 `HISTORY` 外的所有键。

### `core/data/SettingsBackup.kt` · 3847 B
- 入口：`SettingsRepository.exportBackup` / `importBackup`，备份页的导入确认。
- 流程（导出）：`encode` 把 `Map<String, Any>` 按名排序，只保留 Boolean/Int/Long/Float/Double/String（其他类型静默丢弃），包成 `format`、`version`、`settings` 三个字段的缩进 JSON，格式常量 `strata-settings`、版本 1。
- 流程（导入）：`decode` 先解析成 `JsonObject`，不是对象或 `format` 不符即报“不是 Strata 备份”，`version` 不在 1..1 报“备份来自更新版本”，缺 `settings` 报空备份；`put` 按四张清单找同名键，用 `booleanOrNull` / `longOrNull` / `doubleOrNull` 校验类型，整数还要落在 Int 范围，字符串键要求值本身是字符串，名字未知或类型不符返回 false。
- 产出：`fileName(epoch)` 生成 `strata-settings-yyyyMMdd-HHmmss.json`；`known(name)` 供界面判断键是否存在；生效条数由调用方拼成“已恢复 N 项”。

### `core/data/BackupLocations.kt` · 892 B
- 入口：备份页决定导出目录、列出可导入文件、限制导入大小。
- 流程：`exportFolder` 取当前浏览目录，非空、非远程且可写才用它，否则退回 `Download/Strata`；`isBackup` 只认 `strata-settings` 前缀加 `.json` 后缀。
- 产出：`find` 按规范路径去重目录后，列出 1 B–1 MiB 的备份文件并按修改时间倒序；`MAX_BYTES` 同时是读取上限。

### `core/data/StartFolders.kt` · 935 B
- 入口：`ExplorerViewModel` 启动时结合 `behavior` 与 `lastFolders` 求左右窗格起始目录。
- 流程：`resolve` 对每个窗格先看专属设置（`leftStart` / `rightStart`），为空才落到全局 `startFolder`；`HOME` 用根路径，`LAST` 用上次记录，`CUSTOM` 用配置路径；`usable` 只接受 `/` 开头且不含 NUL 的路径，去掉尾部斜杠，空串归为 `/`，不合格回退根路径。
- 产出：`Pair(left, right)`；`ExplorerViewModel` 用它做初次导航，再以 800 ms 防抖把实际路径写回 `setLastFolders`。

### `core/data/PasswordStore.kt` · 2038 B
- 入口：归档解压与 APK 签名在用户勾选“记住密码”时读写；`StrataApp` 用私有目录调 `init`。
- 流程：整个存储是一个制表符分隔的文本文件 `remembered_passwords`，键与值都按 base64（NO_WRAP）编码；`remember` 先滤掉同键旧行再追加，`get` 取首条前缀匹配并解码，`forget` 只删该键；`forgetForFile` 同时清主密码与 `::key` 键密码。
- 产出：跨会话的单文件密码记忆，磁盘上没有明文；删除文件或清空回收站时由调用方触发 `forgetForFile`。

## 52.2 更新

### `core/update/UpdateRepository.kt` · 6717 B
- 入口：`UpdateViewModel` 的检查与下载，`UpdatePage` 的“打开发布页”读 `releasesUrl`。
- 流程（检查）：`latest` 带 GitHub JSON 头与 `Strata/<版本名>` User-Agent 请求 `repos/disbishxb/Strata/releases/latest`，404 抛 `NoReleaseException`，其余非 2xx 抛带状态码的 `IOException`；响应按内部 `GitHubRelease` 反序列化（忽略未知键），过滤掉无名字或无下载地址的资产，映射为 `UpdateRelease` / `UpdateAsset`，标题为空时用 tag 兜底。
- 流程（下载）：`download` 在目标目录建 `<名字>.part`，优先走 API 地址（`Accept: application/octet-stream`），为空才走浏览器下载地址；64 KiB 缓冲读流，百分比变化才回调；结束后按资产大小校验长度，再校验文件头是否为 `PK`（不是 APK 就删掉并抛错），最后删旧文件并改名。
- 产出：`isNewer` 剥离 `v` 前缀与 `-`、`+` 后缀后按点分整数逐段比较，解析失败退回字符串不等判断；`pickAsset` 按设备 ABI 顺序挑 APK，其次挑不含 ABI 标记的通用包，最后取第一个；连接/读取/整体超时为 15/30/60 秒。

### `core/update/UpdateInstaller.kt` · 656 B
- 入口：`UpdatePage` 在拿到下载文件后调用。
- 流程：用 `${packageName}.fileprovider` 把文件换成 content Uri，套 `ACTION_VIEW`、APK 的 MIME、读权限与新任务标志，交给系统安装器。
- 产出：`Boolean` 表示能否唤起安装界面；真正的安装确认由系统完成，失败静默返回 false。

### `feature/update/UpdateViewModel.kt` · 4371 B
- 入口：`UpdatePage` 用 `viewModel()` 取得，页面首次组合时按“自动检查”设置决定是否调 `check`。
- 流程（检查）：检查或下载进行中直接返回，否则取消旧任务并重置状态（清空 release、upToDate、noRelease、两类错误与安装文件）；成功后用 `isNewer` 判定，只有更新版本才保留 release，否则标已最新；`NoReleaseException` 单独映射为无发布，其余错误存 `message` 或异常类名。
- 流程（下载）：`download` 以 `Build.SUPPORTED_ABIS` 选资产，没有 APK 直接给 `update_no_apk`；文件落在 `cacheDir/updates`，进度写入 `progress`，成功后置 `installFile`；`claimAutoDownload` 保证同一版本在一次页面生命周期内只自动下载一次。
- 产出：`UpdateUiState`（checking、release、upToDate、noRelease、checkError、downloading、progress、installFile、downloadError）驱动页面；`consumeInstall` 清掉安装文件避免重复唤起，`installFailed` 换成安装失败文案。

### `feature/update/UpdatePage.kt` · 16916 B
- 入口：设置页的 `SettingsPage.UPDATE` 路由，带返回回调。
- 流程：`SettingsPageScaffold` 内先显示当前版本名与版本号，再用一张卡片按状态切换——检查中转圈；检查失败给重试与打开发布页；无发布给发布页入口；已最新显示勾与文案；有新版显示 tag、发布日期（截前 10 位）、更新说明、下载错误，下载中显示线性进度与百分比，否则给下载与发布页按钮；未开始时给检查按钮；底部“更新设置”可开关自动检查与自动下载。
- 流程（安装）：`LaunchedEffect(installFile)` 调 `UpdateInstaller.install`，成功即 `consumeInstall`，失败调 `installFailed`。
- 产出：只读状态、只发命令的页面；`openReleases` 用 `ACTION_VIEW` 打开 `releasesUrl`，失败静默忽略。

## 52.3 捐赠

### `core/donate/Donation.kt` · 1052 B
- 入口：`SupportPage` 读取两个钱包清单，渲染“原作者钱包”和“维护者”两个区块。
- 流程：`Wallet` 是数据类，字段为 id、网络名（`@StringRes`）、地址、是否链接、说明文案与二维码内容；`originalWallets` 给出 TRON、BNB、TON 三个链上地址，`forkWallets` 给出一条支付宝链接项，地址为空、`isLink` 为真，并带说明与 `qrContent` 链接。
- 产出：纯数据清单；复制地址、显示二维码、打开链接都由 `SupportPage` 完成，本册不做任何网络请求。

## 52.4 边界说明
`core/data/` 只负责键名、默认值、编解码与落盘，界面一律经 `edit*` 与单项 setter 改动设置，不直接持有 DataStore。更新与捐赠都面向只读外部数据（GitHub 发布、钱包地址），失败只影响当页状态，不写设置。
