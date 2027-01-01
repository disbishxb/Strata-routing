# 52 · 数据、更新与捐赠

> 范围：`core/data/`、`core/donate/`、`core/update/`、`feature/update/`。
> 设置各分组的字段含义见 `15`，设置页与备份页界面见 `50`，安装后端见 `40`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 52.1 设置模型与仓库

### `core/data/SettingsRepository.kt` · 48026 B
- 入口：`MainActivity` 创建并收集 `settings` 流，`AppShell`、各 ViewModel、设置页与选择器 `PickerActivity` 拿到的是同一个仓库实例。
- 存储：只有一份 Preferences DataStore（`strata_settings`）。`Keys` 用 `string/boolean/int/floatPreferencesKey` 定义全部键名，再登记进 `BOOLEANS`、`INTS`、`FLOATS`、`STRINGS` 四张清单，供备份按名反查类型；`PRIVATE`（插件固定、上次目录、阅读位置、应用锁与锁定延迟等）决定哪些键不导出，`HISTORY` 在 `PRIVATE` 基础上再加重命名历史、最近颜色、阅读书签，决定重置时保留哪些键。
- 流程（读）：`read` 把 Preferences 逐键映射成 `StrataSettings`，缺失一律走兜底——排序按名称升序、目录优先、显示隐藏项、双窗格开启、回收站默认开启、安装前验签开、APK 命名 `{A}_{V}`、编辑器 14sp/4 空格、控制后端 AUTO；外观为 `SYSTEM`、动态色开、`TONAL_SPOT`、标准对比、文本 1f、圆角、圆角图标、触感开而音效关；列表为列表视图、缩略图与 APK 图标开、显示日期与大小、24 小时制、二进制单位、波斯历开；安全为空屏保护关、应用锁关、锁定立即、保险库 1 分钟。窗格排序从 `PANE_SORTS` 解码进 `paneSorts`。
- 流程（写）：分组级 `editAppearance` / `editList` / `editBehavior` / `editOperations` / `editSecurity` / `editEditor` / `editReader` / `editBackup` 接收 `(旧) -> 新` 变换，在 `dataStore.edit` 事务里先 `read*` 再 `write*` 整组回写；单项 setter（`setShowHidden`、`setRootAccess`、`setUiDensity`、`setLastFolders`、`setDrawerBox`…）只写一个键，`setFolderSort` / `setPaneSort` 重写编码后的目录或窗格映射。复合结构以字符串落盘：`openDefaults`、`folderSorts`、`paneSorts`、`actionLayout`、`longPressMenu`、`runCommands`、`drawerBox`、阅读位置与书签；`installPriority` 存逗号分隔的 `InstallBackend` 名字，读回时与内置优先级合并去重；`controlBackends` 存 `包名,后端|…`。
- 产出：`edit*` 落盘后 DataStore 重发 `settings`，主题、安全标志、浏览器与设置页开关在下一帧一致，不需要额外广播；`lastFolders`、`renameHistory`、`recentColors`、`pluginPins`、`readerSpots`、`readerMarks`、`controlBackends` 是独立小流；`exportBackup` 取当前值集剔除 `PRIVATE` 交给 `SettingsBackup`，`importBackup` 解码后逐键校验写入并返回生效条数，`resetToDefaults` 删掉除 `HISTORY` 外的所有键。

### `core/data/SettingsBackup.kt` · 4389 B
- 入口：`SettingsRepository.exportBackup` / `importBackup`，备份页的导入确认。
- 流程（导出）：`encode` 把 `Map<String, Any>` 按名排序，只保留 Boolean/Int/Long/Float/Double/String（其他类型静默丢弃），包成 `format`、`version`、`settings` 三个字段的缩进 JSON，格式常量 `strata-settings`、版本 1。
- 流程（导入）：`decode` 先解析成 `JsonObject`，不是对象或 `format` 不符即报“不是 Strata 备份”，`version` 不在 1..1 报“备份来自更新版本”，缺 `settings` 报空备份；`put` 按四张清单找同名键，用 `booleanOrNull` / `longOrNull` / `doubleOrNull` 校验类型，整数还要落在 Int 范围，字符串键要求值本身是字符串，名字未知或类型不符返回 false。
- 产出：`fileName(epoch)` 生成 `strata-settings-yyyyMMdd-HHmmss.json`；`known(name)` 供界面判断键是否存在；生效条数由调用方拼成“已恢复 N 项”。

### `core/data/BackupLocations.kt` · 892 B
- 入口：备份页决定导出目录、列出可导入文件、限制导入大小。
- 流程：`exportFolder` 取当前浏览目录，非空、非远程且可写才用它，否则退回 `Download/Strata`；`isBackup` 只认 `strata-settings` 前缀加 `.json` 后缀。
- 产出：`find` 按规范路径去重目录后，列出 1 B–1 MiB 的备份文件并按修改时间倒序；`MAX_BYTES` 同时是读取上限。

### `core/data/StartFolders.kt` · 1305 B
- 入口：`ExplorerViewModel` 启动时结合 `behavior` 与 `lastFolders` 求左右窗格起始目录。
- 流程：`resolve` 对每个窗格先看专属设置（`leftStart` / `rightStart`），为空才落到全局 `startFolder`；`HOME` 用根路径，`LAST` 用上次记录，`CUSTOM` 用配置路径；`usable` 只接受 `/` 开头且不含 NUL 的路径，去掉尾部斜杠，空串归为 `/`，不合格回退根路径。
- 产出：`Pair(left, right)`；`ExplorerViewModel` 用它做初次导航，再以 800 ms 防抖把实际路径写回 `setLastFolders`。

### `core/data/PasswordStore.kt` · 2038 B
- 入口：归档解压与 APK 签名在用户勾选“记住密码”时读写；`StrataApp` 用私有目录调 `init`。
- 流程：整个存储是一个制表符分隔的文本文件 `remembered_passwords`，键与值都按 base64（NO_WRAP）编码；`remember` 先滤掉同键旧行再追加，`get` 取首条前缀匹配并解码，`forget` 只删该键；`forgetForFile` 同时清主密码与 `::key` 键密码。
- 产出：跨会话的单文件密码记忆，磁盘上没有明文；删除文件或清空回收站时由调用方触发 `forgetForFile`。

## 52.2 更新

### `core/update/UpdateRepository.kt` · 6893 B
- 更新：下载改由 `UpdateDownloader` 单流完成并支持 Range 断点续传；`history` 拉取发布列表供更新历史页使用。
- 更新：镜像请求失败会回退到 GitHub 直连地址；设置中默认开启 `DEFAULT_MIRROR`；下载按浏览器/API 多来源重试，使用 256 KiB 复制缓冲。
- 入口：`UpdateViewModel` 的检查与下载，`UpdatePage` 的“打开发布页”读 `releasesUrl`。
- 流程（检查）：`latest(mirror)` 带 GitHub JSON 头与 `Strata/<版本名>` User-Agent 请求 `repos/disbishxb/Strata/releases/latest`，可选经 `proxied` 拼接镜像前缀；404 抛 `NoReleaseException`，其余非 2xx 抛带状态码的 `IOException`；响应按内部 `GitHubRelease` 反序列化（忽略未知键），过滤掉无名字或无任何下载地址的资产，映射为 `UpdateRelease` / `UpdateAsset`，标题为空时用 tag 兜底。
- 流程（下载）：`download(asset, directory, mirror, onProgress)` 在目标目录建 `<名字>.part`；启用镜像时用镜像前缀拼浏览器下载地址，否则优先走 API 地址（`Accept: application/octet-stream`）并在为空时退回浏览器地址；64 KiB 缓冲读流，百分比变化才回调；结束后按资产大小校验长度、再校验 `PK` 文件头，最后删旧文件并改名。
- 产出：`isNewer` 剥离 `v` 前缀与 `-`、`+` 后缀后按点分整数逐段比较，解析失败退回字符串不等判断；`pickAsset` 按设备 ABI 顺序挑 APK，其次挑不含 ABI 标记的通用包，最后取第一个；检查客户端连接/读取/整体超时为 15/30/60 秒，下载客户端允许读取与整体 10 分钟；`DEFAULT_MIRROR` 为 `https://cdn.gh-proxy.org/`，`normalizeMirror` 保证末尾斜杠。

### `core/update/UpdateInstaller.kt` · 656 B
- 入口：`AppShell` 对每个非空 `updateUi.installFile` 调用；`UpdatePage` 不再自行唤起安装器。
- 流程：用 `${packageName}.fileprovider` 把文件换成 content Uri，套 `ACTION_VIEW`、APK 的 MIME、读权限与新任务标志，交给系统安装器。
- 产出：`Boolean` 表示能否唤起安装界面；真正的安装确认由系统完成，失败静默返回 false。

### `feature/update/UpdateViewModel.kt` · 6768 B
- 更新：自动更新提示使用进入 app 的检查并支持关闭；检查与下载调用都会传入镜像地址。
- 入口：自动检查开启时 `AppShell` 每个进程调用一次 `autoCheck(mirror)`；`UpdatePage` 与手动刷新调用 `check(mirror)`。
- 流程（检查）：`autoCheck` 忽略重复调用，再以 `auto = true` 执行检查；`check` 在检查或下载进行中直接返回，否则取消旧任务并重置状态；成功后用 `isNewer` 判定保留哪个 release，`autoCheck` 发现更新版本时把 `autoPrompt` 置真，供 `AppShell` 显示 `UpdateDialog`；`NoReleaseException` 映射为无发布，其余错误存 `message` 或异常类名。
- 流程（下载）：`download(mirror)` 以 `Build.SUPPORTED_ABIS` 选资产，没有 APK 直接给 `update_no_apk`；文件落在 `cacheDir/updates`，进度写入 `progress`，成功后置 `installFile`；`claimAutoDownload` 保证同一版本在一个进程内只自动下载一次。
- 产出：`UpdateUiState`（checking、release、upToDate、noRelease、checkError、downloading、progress、installFile、downloadError、autoPrompt）驱动页面与弹窗；`dismissPrompt` 关闭提示；`consumeInstall` 清掉安装文件，`installFailed` 换成安装失败文案。

### `feature/update/UpdatePage.kt` · 24492 B
- 更新：更新说明改用共享的 `ReleaseNotes` 组件，使用原生 Markdown、蓝色语言选择器和较小的标题；设置页固定语言行，并将内容放在 360 dp 高的框内独立滚动。
- 更新：镜像开关默认开启；检查与下载镜像选择器沿用新的默认值与镜像回退行为。
- 入口：设置页的 `SettingsPage.UPDATE` 路由，带返回回调。
- 流程：`SettingsPageScaffold` 内先显示当前版本名与版本号，再用一张卡片按状态切换（检查中、检查失败、无发布、已最新或新版本及 tag/日期/说明/下载状态）。更新说明通过 `ReleaseNotes` 以原生 Markdown 和语言选择器渲染，不再显示原文。手动检查与下载会传入已启用的检查/下载镜像地址。卡片下方是自动检查/自动下载开关和两组镜像设置（下载镜像与检测更新镜像）：每组含开关、显示当前镜像并用下拉菜单选择默认镜像/已添加镜像/添加入口的组件，以及校验 `http(s)://` 并规范化的添加镜像对话框。
- 产出：只读状态、只发命令的页面；`openReleases` 用 `ACTION_VIEW` 打开 `releasesUrl`，失败静默忽略；安装由 `AppShell` 统一触发。

### `feature/update/ReleaseNotes.kt` · 7127 B
- 入口：`UpdatePage` 与 `UpdateDialog` 把 release 正文传进来。
- 流程：解析 release 正文中的 `<a id="...">` 锚点和顶部语言链接，显示蓝色横向语言选择器，只用原生 Markdown 渲染当前语言段落；标题使用收窄的 Material 3 字号，链接使用蓝色下划线样式，没有语言锚点时回退为渲染全文。
- 产出：不自行滚动的发行说明内容，由父页面或弹窗负责滚动。

### `feature/update/UpdateDialog.kt` · 5623 B
- 更新：弹窗改为自定义全宽 Dialog、高度占屏幕 88%，使用 `ReleaseNotes` 原生 Markdown 滚动、蓝色语言切换且操作按钮始终可见；移除 WebView。
- 入口：进入 app 检查完成后，`AppShell` 在 `updateUi.autoPrompt` 为真且存在 release 时渲染。
- 流程：弹窗显示新 tag、发行标题与带语言切换的 `ReleaseNotes` Markdown 说明，以及下载进度或错误；确认按钮使用已配置的下载镜像开始下载，取消按钮调用 `dismissPrompt`。
- 产出：自动检查更新的模态提示；下载与安装生命周期仍由 `UpdateViewModel` 与 `AppShell` 负责。

## 52.3 捐赠

### `core/donate/Donation.kt` · 1366 B
- 入口：`SupportPage` 读取两个钱包清单，渲染“原作者钱包”和“维护者”两个区块。
- 流程：`Wallet` 是数据类，字段为 id、网络名（`@StringRes`）、地址、是否链接、说明文案与二维码内容；`originalWallets` 给出 TRON、BNB、TON 三个链上地址，`forkWallets` 给出一条支付宝链接项，地址为空、`isLink` 为真，并带说明与 `qrContent` 链接。
- 产出：纯数据清单；复制地址、显示二维码、打开链接都由 `SupportPage` 完成，本册不做任何网络请求。

## 52.4 边界说明
`core/data/` 只负责键名、默认值、编解码与落盘，界面一律经 `edit*` 与单项 setter 改动设置，不直接持有 DataStore。更新与捐赠都面向只读外部数据（GitHub 发布、钱包地址），失败只影响当页状态，不写设置。

## 52.4 自定义 su 命令设置（v2.3.0）

### `core/data/SettingsRepository.kt` · 48026 B
- 更新：新增 `rootSuCommand` 字段、`root_su_command` 键、`setRootSuCommand` 与读回归一化（空值回退为 `su`）；该键进入备份字符串列表。

## 52.5 启用字体设置（v2.3.0）

- `core/data/SettingsRepository.kt`：新增 `activeFont` 字段、`active_font` 键与 `setActiveFont`；空值表示系统字体，备份字符串列表已包含该键。
