# 72 · 插件与局域网分享

> 范围：`core/plugin/`、`plugin/api/`、`feature/plugin/`、`core/share/`、`feature/share/`。
> 插件覆写在抽屉、设置页与主题中的消费见 `10`，`pluginPins` 见 `52`，`FileItem` 见 `15`，远程存储见 `30`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 72.1 插件核心

可安装的 `.strp` 插件包层在 `core/plugin/`；外部 APK 文件协议继续供独立应用使用，代码插件 API 在 `plugin/api/`。

### `core/plugin/PluginManifest.kt` · 9273 B
- 入口：`PluginManifest.parse`、`PluginJson.strings/ui/actions` 与清单/界面/动作/卸载操作模型。
- 流程：校验 id、name、version、api、必填 minApp（至少 20000 且不超过当前版本）、可选 entry 与每条 `preUninstall` 操作（`delete`/`broadcast`/`start`）；检查可选 `icon`、`previewImages`（最多 20 张）与 `previewVideos`（最多 5 个）为包内安全相对路径，同时把文本键规范为资源名并检查颜色、长度上限、快捷入口目标和打开处理类型；未知 JSON 字段忽略。
- 产出：供存储、运行时和界面使用的可序列化模型。

### `core/plugin/PluginSignature.kt` · 5239 B
- 入口：预览/安装时调用 `PluginSignature.verify(root)`，签名工具使用 `digest(root)`。
- 流程：把除 `signature.json` 外的每个文件按路径排序生成 `<sha256>  <path>\n`；用 BouncyCastle 验证 Ed25519 签名，按内置官方公钥判定官方或第三方；缺少签名文件视为未签名。
- 产出：`PluginSigner(kind/publicKey/fingerprint)`；应用只内置官方公钥，不含任何密钥。

### `core/plugin/PluginStore.kt` · 20839 B
- 入口：`preview`、`install`、`uninstall`、`setEnabled`、`list`、`find` 与 `grammarsOwnedBy`。
- 流程：带路径/条目/大小限制地解压 ZIP，在根目录或单个顶层目录中定位清单，安装前读取清单/配置并验证签名；替换时固定签名公钥，公钥变化直接拒绝；写入 `.plugin-meta`，把插件 id 注入自带的 `.stgx` 后复制到 `stgx_extensions`，停用/卸载时删除归属该插件的语法；卸载先调用代码钩子和声明的操作，再删除插件目录与 plugin-data 目录。
- 流程：`preview` 不安装只收集图标与预览媒体——图标取 `manifest.icon` 或顶层 `icon.*` 图片，预览优先用清单列表，否则回退到 `preview/` 下（或文件名以 `preview` 开头）的图片/视频，并暂存到 `cache/plugin-preview`；`resolveAsset` 拒绝跳出插件根目录的路径。
- 产出：`InstalledPlugin` 列表/预览与插件变更；失败以 `PluginException(PluginError)` 返回。

### `core/plugin/PluginIconLoader.kt` · 3258 B
- 入口：`FileRow` 在列表与网格中为 `.strp` 文件调用，未安装也能显示插件包内置图标。
- 流程：打开 ZIP，在根目录或下一层找 `manifest.json`（上限 256 KiB）并解析清单，取 `manifest.icon` 或顶层 `icon.png/webp/jpg/jpeg/bmp/gif`，以 2 MiB 上限读取后用 `BitmapFactory` 解码；结果按路径、长度与修改时间戳缓存在 48 项 LRU 中。
- 产出：解码后的图标位图；包无效或没有图标时为 null。

### `core/plugin/PluginRuntime.kt` · 22933 B
- 入口：应用启动与插件变更后调用 `reload`；界面读取外观、开屏、文本、菜单、打开处理、归档后缀、界面与文件处理器；`runUninstallHook` 调用代码清理。
- 流程：按安装顺序合并已启用插件（后装覆盖先装），用 `DexClassLoader` 以应用 API 为父加载器加载 `classes.jar`，按安装令牌缓存实例，捕获加载/打开/卸载异常；暴露共享事件流（打开界面、消息、选取器请求、通知权限请求）与 Compose 可观察的 revision；`requestPick`/`resolvePick` 与 `requestNotificationPermission`/`resolveNotificationPermission` 维护挂起回调并在主线程回传。
- 产出：不可变快照与代码插件贡献表；`PluginHost` 实现收集文本/主题色/界面/菜单/处理器注册，提供内置文件选取器请求、基于 `TaskBoard`/`TaskNotifier` 的 `PluginTask`，以及通知权限查询与请求。

### `core/plugin/PluginContext.kt` · 2071 B
- 入口：存在文本覆写或代码插件时，用 `PluginContext`/`PluginResources` 包裹 Activity/Application 基础上下文。
- 流程：按资源的 entry 名在运行时文本表查找，覆写 `getString`/`getText`/数量文本；格式化失败回退为未格式化文本；复数覆写用数量格式化。
- 产出：带运行时文本覆写的资源上下文。

### `core/plugin/PluginActions.kt` · 5044 B
- 入口：处理 `actions.open` 的 `PluginActionExecutor.open` 与 `runUninstallOperations`。
- 流程：支持内置打开器、content URI Intent 与插件界面；卸载操作把 `delete` 限制在 `filesDir` 内、发送广播或带 extras 启动 Activity；收集失败项。
- 产出：是否已处理的布尔值、文件参数 Bundle 与操作失败文本。

### `plugin/api/PluginApi.kt` · 3448 B
- 入口：代码插件编译使用的公开类型（`StrataPlugin`、`PluginHost`、`PluginScreen`、`PluginFileOpener`、`PluginMenuEntry`、`PluginFile`、`PluginPickMode`、`PluginPickResult`、`PluginTask`）。
- 流程：宿主提供注册、文本/主题色覆写、界面跳转、消息事件与 `dataDir`/`pluginDir`；`pick`/`pickFile`/`pickFiles`/`pickDirectory`/`saveFile` 请求内置文件选取器，`startTask` 创建任务，`hasNotificationPermission`/`requestNotificationPermission` 处理通知权限；加载后调用 `onLoad`，删除前调用 `onUninstall`。
- 产出：稳定的插件 ABI；`pluginApiJar` 任务只把该包打成 `strata-plugin-api.jar`。

### `core/plugin/PluginFiles.kt` · 1327 B
- 入口：插件结果落盘（`save`）与受限复制（`copyCapped`）。
- 流程：`copyCapped` 用 64 KiB 缓冲累计，超过上限抛 `IOException`；`save` 替换时覆盖原文件，否则用 `FsUtil.uniqueSibling` 生成不冲突的兄弟名。
- 产出：目标 `File`；读写都走传入的 `FileAccess`，所以 root/Shizuku 目录也可用。

### `core/plugin/PluginPins.kt` · 1518 B
- 入口：`SettingsRepository.pluginPins` 流与 `pinPlugin` 写入；`PluginRunViewModel.choose` 读取它判断信任。
- 流程：不可变的包名 → 签名摘要表，`trust` 有三态——未记录为 `NEW`，当前或历史签名匹配为 `TRUSTED`，否则为 `CHANGED`。
- 产出：可持久化的信任表与信任结论。

### `core/plugin/PluginProtocol.kt` · 3698 B
- 入口：`Plugins.discover` 读清单 meta，`PluginRunViewModel.start` 构造 Intent，`interpret` 解析回执。
- 流程：协议固定 FILE action、API/扩展名/说明 meta 与 API/文件名/结果 extra（API 为 1）；扩展名列表去点转小写，空列表或 `*` 表示全部；`interpret` 把失败回执映射为取消，文本（≤512 KiB）或 `content` Uri 映射为结果，且 Uri 必须是 `content` scheme 且不属于本应用自己。
- 产出：`PluginOutcome`（取消/消息/文本/内容/拒绝）与 `PluginInfo`；拒绝原因已本地化。

### `core/plugin/PluginShare.kt` · 2175 B
- 入口：`PluginRunViewModel` 交给外部插件前暂存文件，并接收结果。
- 流程：`stage` 复制到 cache 下的 uuid 目录并通过 `PluginShareProvider`（authority 为 `<package>.pluginshare`）取得可授权 Uri；`receive` 把返回的 Uri 复制到结果目录，超过 1 GiB 拒绝。
- 产出：`StagedFile` 与落盘结果文件；`release`/`cleanUp` 撤销授权并删除目录。

### `core/plugin/Plugins.kt` · 4742 B
- 入口：`discover` 查找可处理文件的 Activity；`textApps` 列出编辑器的 `ACTION_PROCESS_TEXT` 应用。
- 流程：按 MIME 查询，过滤未导出与本包 Activity，读取签名（API 28+ 含历史签名，SHA-256 后拼接），再读扩展名、API 与说明，去重按名称排序。
- 产出：`PluginInfo` 列表；`reply` 将结果 Intent 转为 `PluginReply`，`ownsAuthority` 判断返回 Uri 是否属于本应用。

## 72.2 插件界面

### `feature/plugin/PluginRunViewModel.kt` · 7508 B
- 入口：`begin(item, open)` 接收文件与可重读输入流；`PluginRunner` 收集 `step` 与 `launch` 流。
- 流程：先发出空的 `Choose`，在 IO 线程发现插件并按扩展名过滤；`choose` 读取 `pluginPins` 判信任，`TRUSTED` 直接运行，否则进入 `Confirm`（`CHANGED` 带旧摘要）；`start` 等清理完成后暂存文件并构造 `ACTION_FILE` Intent（显式组件、API 与文件名 extra、读授权）交给 Compose 启动。
- 结果：取消回 `Idle`，拒绝进 `Failed`，只有消息进 `Said`；文本或内容 Uri（≤1 GiB）落成临时文件并带 4 KiB 预览进入 `Ready`。
- 产出：步骤状态机与一次性启动 Intent；`handOff` 释放结果，`onCleared` 释放暂存副本。

### `feature/plugin/PluginRunner.kt` · 11861 B
- 入口：接收 `PluginRunViewModel` 与 `onSave(ready, replace)`，注册 `StartActivityForResult` 启动器并把启动异常交回 view model。
- 流程：`Choose` 是底部弹层（加载/无匹配/列表）；`Confirm` 显示包名与签名摘要（强制 LTR 等宽），`CHANGED` 时用红字并显示上次信任的摘要；`Running` 不可关闭；`Said` 只读可复制。
- 产出：`Ready` 显示消息、文件名与大小、可选预览，并提供“替换原文件”（二次确认）与“另存为新文件”，都交给 `onSave`。

### `feature/plugin/PluginPackageSheet.kt` · 14245 B
- 入口：文件列表点击 `.strp` 后的操作菜单、或插件页的选择器进入。
- 流程：在 IO 线程预览插件包，显示签名类别/指纹、能力、卸载步骤数量与签名变化警告；签名变化时禁用安装；安装/替换调用 `PluginStore.install` 并显示本地化错误。
- 流程：预览提供时同时显示内置图标、预览图缩略图与预览视频，点击视频打开 `VideoPlayerScreen`。
- 产出：安装弹层，安装后刷新管理页，文本覆写变化时重建 Activity。

### `feature/plugin/PluginScreenHost.kt` · 2383 B
- 入口：菜单、打开处理或代码事件压入 `Route.PluginScreen(pluginId, screenId, title, args)`。
- 流程：从运行时快照查找已注册界面，用 `AndroidView` 承载插件的 Android View，插件被停用时显示不可用提示，并处理返回。
- 产出：应用内的插件界面宿主。

### `feature/plugin/PluginSplash.kt` · 4274 B
- 入口：在 `MainActivity` 内容中作为覆盖层组合。
- 流程：读取运行时开屏配置，启动可选的 `MediaPlayer`，等待限制后的时长后淡出，绘制可选背景/标志图与标题/副标题。
- 产出：跟随插件变化的临时开屏覆盖层。

### `feature/plugin/PluginsScreen.kt` · 17389 B
- 入口：抽屉工具或 `Route.Plugins` 打开；顶栏添加按钮打开文件选择器。
- 流程：列出已安装插件及签名类别、能力标签、启用开关、详情对话框与卸载确认；卸载确认展示声明的操作与代码清理提示；变更后刷新，文本覆写变化时重建 Activity。
- 产出：插件管理界面与文本覆写的运行时刷新。

## 72.3 局域网分享

### `core/share/LanFtpServer.kt` · 3461 B
- 入口：`ShareService` 组装 `FtpShareConfig`（目录、端口、账号、密码、匿名、只读与绑定地址）后调 `start()`。
- 流程：要求账号非空且不是 `anonymous`、密码非空；监听器绑地址并设空闲超时，`SessionFilter` 只放行局域网对端，数据连接关主动模式并校验被动 IP（默认 `50000-50100`）；连接配置允许匿名、连错 3 次延时 1 s；文件系统用只读标记包住 `ShareFs`，账号带并发限制与写权限。
- 产出：实际监听端口；`stop` 停服务，`isRunning` 反映存活。

### `core/share/LanGuards.kt` · 1955 B
- 入口：HTTP 的路径与上传名清洗、登录限流，以及插件协议的结果名清洗。
- 流程：`safeChildName` 拒绝空串、`.`、`..`、超 255 字符与含分隔符或空字节者，`uploadName` 先取最后一段路径；`isIpLiteralHost` 只认 IPv4 字面量、`localhost` 与方括号 IPv6，挡 DNS 重绑定；`isLanPeer` 放行回环、链路本地、站点本地、100.64/10 与 fc00::/7。
- 产出：`LoginThrottle` 按 IP 指数退避封禁（上限 5 分钟），成功即清零。

### `feature/share/DeviceName.kt` · 2600 B
- 快传从本地偏好读取设备别名。编辑时去掉控制字符，最长 48 字符，恢复默认时使用机型。

### `feature/share/TransferService.kt` · 7591 B
- 页面和悬浮窗共享传输对象、选择列表与暂存目录。前台服务发布通知，活动任务登记到 TaskBoard。接收目录持久化，离开页面后直至传输结束且小窗关闭才释放连接与缓存。

### `feature/share/TransferWindow.kt` · 7253 B
- 快传工具栏、主抽屉和活动任务行发起悬浮权限请求。授权后显示可拖动窗口并回到文件主界面，窗口显示进度、取消任务或返回快传。

### `core/share/QuickTransfer.kt` · 10274 B
- 广播及发送清单使用共享设备别名。
- 入口：快传页启动监听，选择设备或输入私网 IPv4 后发送文件。
- 流程：UDP 广播发现，TCP 45328 明文传输。接收方有 60 秒确认清单，逐文件校验长度，重名时加序号。
- 产出：状态流报告进度，取消时删除当前未完成文件，关闭页面释放套接字。 当前会话最多保留 20 条收发记录，收发的非空 TXT 文件在 64 KiB 以内时缓存文本用于预览。

### `core/share/LanHttpServer.kt` · 13842 B
- 更新：下载以 1 MiB 块直接写入 Ktor ByteWriteChannel；上传直接把 multipart 通道复制到目标 FileAccess 写通道（重名时丢弃），不再经 InputStream 适配。
- 入口：`ShareService` 用 `ShareFs`、密码、`page()`（打包的 `strata-web/index.html`）与缓存目录构造，`start(host, port)` 起 Ktor CIO。
- 流程：拦截器先判——非局域网对端 403、`Host` 非 IP 字面量 421、写请求缺 `X-Strata` 或 Origin 与 Host 不符 403、除登录外的 `/api/*` 未登录 401、只读下的写 403，统一加安全头；`/api/login` 常量时间比对密码，失败计入限流，成功发随机 `sid` 的 HttpOnly Cookie 并存入内存会话。
- 接口：`/api/info`、`/api/list`（目录优先）、`/api/download`（ETag、单区间 Range 与 206，1 MiB 复制缓冲）、`/api/upload`（multipart 通过 `FileAccess` 直接流式写入目标，1 MiB 复制缓冲，同名 409）及 `mkdir`/`rename`/`delete`。
- 产出：`stop` 带 500 ms 宽限与 3 s 超时并清会话。

### `core/share/ShareFs.kt` · 6645 B
- 更新：FTP 读写继续用 256 KiB 缓冲流包裹，服务大文件传输。
- 入口：FTP 与 HTTP 共用，`ShareService` 按目录构造。
- 流程：`resolveVirtual` 按段解析、`..` 逐段回退，越界返回 null，再经 `access.child` 拼路径并用 canonical 前缀确认仍在根内；`virtualPath` 反向映射。
- FTP 视图：`ShareFtpFile` 只读时拒绝建目录、删除、移动与写入，读写用 256 KiB 缓冲流包裹（FTP 复制循环自身按 4 KiB 读），读流按 offset 跳过，列表直接走 `File.listFiles`，故 root/Shizuku 目录也能列。
- 产出：视图维护每会话工作目录，越界即抛 `FtpException`。

### `feature/share/ShareScreen.kt` · 15748 B
- 入口：`Route.Share`（抽屉的 WiFi 分享入口），参数为当前窗格目录、`privileged`（root、Shizuku 或已授权）与打开文件快传的回调。
- 流程：订阅 `ShareService.state` 并每 3 秒刷新 IP；顶部文件快传卡片说明用途并提供“打开”按钮，点击回调压入快传路由；HTTP 卡配目录、端口（默认 8080）与是否允许上传，网页口令默认随机生成、可在启动前修改；FTP 卡配目录、端口（默认 2121）、用户名（默认 `strata`、不许 `anonymous`）、随机 8 位密码、访客与只读开关；端口限 1024–65535，非特权时目录须存在可读。
- 运行态：显示可复制的地址、用户名、口令与分享目录；HTTP 另给居中的二维码与停止按钮，FTP 地址单行显示。
- 产出：发出 `ShareRequest.Web` 或 `ShareRequest.Ftp`，并把文件快传入口的点击交给 `AppShell`；错误由服务写回 `status.error`。

### `feature/share/TransferSources.kt` · 12869 B
- 暂存目录归快传会话所有，后台发送时保留。
- 入口：文件快传页的选择文件下拉菜单。
- 流程：内置选择器返回原文件。系统选择器支持多选文档、图片视频和音频。应用可按名称或包名筛选，普通应用导出 APK，拆分应用打包为 APKS。目录递归压缩为 ZIP 并跳过符号链接。手动文本与剪贴板文本经编辑后保存为 UTF-8 文本，剪贴板内容 URI 读取为文件。
- 产出：后台准备完成后追加到发送列表。取消或失败清理该批缓存，移除项目或结束会话时清理临时文件。

### `feature/share/QuickTransferScreen.kt` · 22512 B
- 连接共享会话，申请通知权限，编辑设备名称，选择或恢复默认接收目录，并可切换悬浮窗。
- 入口：`AppShell` 的 `Route.QuickTransfer(folder)`，由 WiFi 共享页的文件快传入口进入，初始选文件目录取当前窗格目录。
- 流程：以 `QuickTransfer` 建立监听与发现，订阅 `peers`/`incoming`/`status`/`progress`；显示本机名称、局域网地址与接收目录（可用内置目录选择器切换，默认 `Download/Strata/QuickTransfer`，传输中禁用切换）；列出附近设备并逐设备发送，也可输入私有 IPv4 手动发送；通过来源菜单追加多种文件，显示总大小并支持移除和清空；收到 `Offer` 时用 `ExpressiveDialog` 展示发送方、文件名与总大小，可接收或拒绝；发送、接收与等待期间显示进度条并提供取消。
- 产出：`QuickTransfer` 的 `start`/`send`/`answer`/`cancel` 界面装配；空闲时切换接收目录保留当前会话和历史，离开页面后由会话管理后台任务与套接字。 确认时可滚动查看全部名称。会话记录支持复制收发的短文本，清空记录不会删除接收文件。

### `feature/share/ShareService.kt` · 12044 B
- 入口：`start(context, request)` 把请求存进静态 `pending` 再 `startForegroundService`；停止走 `stopFtp`/`stopWeb`/`stopAll`，只在确有服务时发 Intent。
- 流程：`onStartCommand` 先 `startForeground`（`specialUse`，通知列出地址并带停止动作），再交给单线程执行器；`start` 取 WiFi 或以太网 IPv4，取不到报未连 WiFi，再为目录选 `FileAccess`——本机可读用 `LocalFileAccess`，否则依次试 root、Shizuku；随后先停旧再起新，把地址、目录、只读与账号口令写进 `ShareStatus`。
- 生命周期：有服务在跑就持 `PARTIAL_WAKE_LOCK` 并刷新通知，全停则释放并 `stopSelf`。
- 产出：绑定或占用异常映射成「端口被占用」；`state` 是全局 `StateFlow`。

## 72.4 边界说明

外部 APK 插件协议（`PluginProtocol`、`PluginPins`、`PluginShare`、`Plugins`、`PluginRunner`、`PluginRunViewModel`）继续保留但未挂载到 `AppShell`；可安装的 `.strp` 包由上面的存储/运行时界面处理。只有插件包带有 `classes.dex` 或 `classes.jar` 且清单有 `entry` 时才会在应用进程内运行代码；ProGuard 保留 API 包。应用只内置官方公钥。局域网服务仍只面向局域网对端。
