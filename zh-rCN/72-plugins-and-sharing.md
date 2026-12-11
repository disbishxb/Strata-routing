# 72 · 插件与局域网分享

> 范围：`core/plugin/`、`feature/plugin/`、`core/share/`、`feature/share/`。
> 插件覆写在抽屉、设置页与主题中的消费见 `10`，`pluginPins` 见 `52`，`FileItem` 见 `15`，远程存储见 `30`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 72.1 插件核心

### `core/plugin/PluginContext.kt` · 1106 B
- 入口：`StrataApp`、`MainActivity`、`PickerActivity` 的 `attachBaseContext`，在存在文本覆盖时把 base 包进 `PluginContext`。
- 流程：`PluginResources` 覆写 `getString`/`getText`，先查 `PluginRuntime.textFor`，未命中才回落系统资源；带格式参数时按当前 locale 调 `String.format`。
- 产出：全进程字符串读取被插件替换，无覆盖时不额外包装。

### `core/plugin/PluginFiles.kt` · 1327 B
- 入口：插件结果落盘（`save`）与外部数据的有上限拷贝（`copyCapped`）。
- 流程：`copyCapped` 用 64 KiB 缓冲累加，超限抛 `IOException`；`save` 替换时写回原文件，否则用 `FsUtil.uniqueSibling` 生成不重名兄弟名。
- 产出：目标 `File`；读写走传入的 `FileAccess`，root/Shizuku 目录同样可用。

### `core/plugin/PluginManifest.kt` · 3163 B
- 入口：`.strp` 包内的 `manifest.json`、`ui.json`、`actions.json`、`strings.json`。
- 流程：`parse` 反序列化后校验 id、credential、名称 ≤80、版本 ≤32、`api` 在 1..2，credential 以 `strata.official.` 开头即官方；`PluginUi` 描述强调色、启动画面、隐藏项与快捷方式，`PluginActions.open` 把扩展名映射到内置 `opener` 或 `intent`。
- 产出：强类型清单；`PluginJson` 宽松解析，坏段返回 null 或空表，校验失败转 `INVALID_MANIFEST`。

### `core/plugin/PluginPins.kt` · 1518 B
- 入口：`SettingsRepository.pluginPins` 流与 `pinPlugin` 写入，`PluginRunViewModel.choose` 读取判断信任。
- 流程：包名到签名摘要的不可变映射，`trust` 三态——未登记 `NEW`，命中当前或历史签名 `TRUSTED`，其余 `CHANGED`。
- 产出：可持久化的 pin 表与信任判定。

### `core/plugin/PluginProtocol.kt` · 3698 B
- 入口：`Plugins.discover` 读清单 meta，`PluginRunViewModel.start` 组 Intent，返回时 `interpret` 解析。
- 流程：约定 FILE action、API/扩展名/描述 meta 与 API/文件名/结果 extra（API 为 1）；扩展名去点小写化，空表或含 `*` 表示接受全部；`interpret` 把失败回执归为取消，文本（≤512 KiB）或 `content` Uri 归为结果，Uri 必须是 `content` scheme 且 authority 不是本应用 provider。
- 产出：`PluginOutcome`（取消/消息/文本/内容/拒绝）与 `PluginInfo`；拒绝理由已本地化。

### `core/plugin/PluginRuntime.kt` · 6035 B
- 入口：`StrataApp.onCreate` 与 `PluginStore` 的安装、卸载、启停都调 `reload`；主题、抽屉、设置页读快照。
- 流程：只取启用插件，合并各层 `strings.json`（后者覆盖前者），取第一个外观强调色、壁纸开关与启动画面，累积隐藏的抽屉组件、设置页与快捷方式，并把 `actions.open` 汇成后端表。
- 产出：volatile 快照提供 `textFor`、`appearance`、`openFor`、`splash`、隐藏判定与 `shortcuts`；`hasTextOverrides` 只扫目录看有无非空 `strings.json`。

### `core/plugin/PluginShare.kt` · 2175 B
- 入口：`PluginRunViewModel` 把文件交给外部插件前 stage，收回结果时 receive。
- 流程：`stage` 在 cache 下按 uuid 建目录并复制，经 `PluginShareProvider`（authority `<包名>.pluginshare`）取可授权 Uri；`receive` 把回传 Uri 拷进结果目录，超过 1 GiB 拒绝。
- 产出：`StagedFile` 与结果文件；`release`、`cleanUp` 撤销授权并删目录。

### `core/plugin/PluginStore.kt` · 11740 B
- 入口：`PluginsScreen` 的增删启停、`PluginPackageSheet` 的预览安装与 `PluginRuntime` 的目录扫描。
- 流程：目录为 `filesDir/plugins/<id>`，`.disabled` 表示停用、`.installed` 存时间戳；`preview` 只读 zip 里的清单（包 ≤64 MiB，可在根或唯一子目录），再查同名目录与 credential 占用；`install` 解压到 `.staging-<uuid>`（≤2000 条目、拒绝 `..` 与空段），旧目录先改名以便回滚，成功后清 `.disabled`、把包内 `.stgx` 复制成 `stgx_extensions/<id>__<名>` 并刷新语法注册表与运行时。
- 产出：`InstalledPlugin`（清单、目录、启用状态、texts/ui/actions、语法与安装时间）；失败抛带 `PluginError` 的 `PluginException`。

### `core/plugin/Plugins.kt` · 4742 B
- 入口：`discover` 找能处理该文件的 Activity，`textApps` 供编辑器列 `ACTION_PROCESS_TEXT` 应用。
- 流程：按 MIME 查询后过滤未导出与本包自身，取签名（API 28+ 含历史签名，SHA-256 后拼接），再读扩展名、API 与描述，去重并按标签排序。
- 产出：`PluginInfo` 列表；`reply` 把结果 Intent 拆成 `PluginReply`，`ownsAuthority` 判断回传 Uri 是否属于本应用。

## 72.2 插件界面

### `feature/plugin/PluginBackend.kt` · 1612 B
- 入口：`AppShell.openFile` 在解析打开方式前先问 `handlerFor`。
- 流程：`open` 按 `type` 分派——`builtin` 映射回 `Opener` 交宿主，`intent` 用 `IntentUtils.contentUri` 换授权 Uri，按 action/mime/package 启动外部应用。
- 产出：布尔值表示是否接管；映射失败或启动异常返回假。

### `feature/plugin/PluginPackageSheet.kt` · 8414 B
- 入口：`AppShell` 遇到 `.strp` 以 `OpenDialog.PluginPackage` 弹出，参数是包路径。
- 流程：先在 IO 线程 `PluginStore.preview`，拿到结果的下一帧才 `show`；展示名称、版本与作者、官方或第三方、credential、描述与已装版本，credential 被别的插件占用时显示占用者并禁用安装。
- 产出：按钮按是否已装在「替换」与「安装」间切换；`onManage` 跳管理页，错误码映射成文案。

### `feature/plugin/PluginRunViewModel.kt` · 7508 B
- 入口：`begin(item, open)` 接收文件与可重读输入流，`PluginRunner` 收集 `step` 与 `launch`。
- 流程：先给空列表的 `Choose`，IO 线程发现插件并按扩展名过滤；`choose` 读 `pluginPins` 判信任，`TRUSTED` 直接跑，其余进 `Confirm`（`CHANGED` 附旧摘要）；`start` 等清理完成后 stage 文件，组 `ACTION_FILE` Intent（显式组件、API 与文件名 extra、读权限）交给 Compose 启动。
- 结果：取消回 `Idle`、拒绝回 `Failed`、纯消息回 `Said`；文本或内容 Uri（≤1 GiB）落成临时文件后进 `Ready`，附 4 KiB 预览。
- 产出：分步状态机与一次性启动 Intent；`handOff` 交出结果后清状态，`onCleared` 兜底释放暂存。

### `feature/plugin/PluginRunner.kt` · 11861 B
- 入口：接收 `PluginRunViewModel` 与 `onSave(ready, replace)`，注册 `StartActivityForResult`，启动异常交回 VM 记为失败。
- 流程：`Choose` 是底部弹层（加载/无匹配/列表三态）；`Confirm` 展示包名与签名摘要（强制 LTR 等宽），`CHANGED` 红字警告并回显旧摘要；`Running` 不可取消；`Said` 只读可复制。
- 产出：`Ready` 显示消息、文件名与大小、可选预览，提供「替换原文件」（二次确认）与「另存新文件」，由 `onSave` 交宿主保存。

### `feature/plugin/PluginSplash.kt` · 3844 B
- 入口：`MainActivity` 在 `setContent` 中把 `PluginSplashHost` 叠在 `AppShell` 之上。
- 流程：`PluginRuntime.splash()` 为空时不渲染；否则铺满全屏，用自定义色或 `primaryContainer` 作底，可选图片、标题与副标题。
- 产出：一次性启动画面，先播声音再按 `durationMs` 淡出，退出时释放播放器。

### `feature/plugin/PluginsScreen.kt` · 15090 B
- 入口：抽屉工具或 `Route.Plugins` 进入，顶部加号用 `*/*` 选择器挑 `.strp`。
- 流程：进入时在 IO 线程 `PluginStore.list`；空列表给表现力空状态，否则每插件一卡（名称、版本作者、官方标记、启用开关、描述、能力 chip、credential 与操作）；启停走 `setEnabled` 后刷新，安装报 `EXISTS` 时转成替换确认。
- 产出：详情列出 id、版本、作者、能力、重启提示、可复制的 credential、包内语法与接管的扩展名。

## 72.3 局域网分享

### `core/share/LanFtpServer.kt` · 3461 B
- 入口：`ShareService` 组装 `FtpShareConfig`（目录、端口、账号、密码、匿名、只读与绑定地址）后调 `start()`。
- 流程：要求账号非空且不是 `anonymous`、密码非空；监听器绑地址并设空闲超时，`SessionFilter` 只放行局域网对端，数据连接关主动模式并校验被动 IP（默认 `50000-50100`）；连接配置允许匿名、连错 3 次延时 1 s；文件系统用只读标记包住 `ShareFs`，账号带并发限制与写权限。
- 产出：实际监听端口；`stop` 停服务，`isRunning` 反映存活。

### `core/share/LanGuards.kt` · 1955 B
- 入口：HTTP 的路径与上传名清洗、登录限流，以及插件协议的结果名清洗。
- 流程：`safeChildName` 拒绝空串、`.`、`..`、超 255 字符与含分隔符或空字节者，`uploadName` 先取最后一段路径；`isIpLiteralHost` 只认 IPv4 字面量、`localhost` 与方括号 IPv6，挡 DNS 重绑定；`isLanPeer` 放行回环、链路本地、站点本地、100.64/10 与 fc00::/7。
- 产出：`LoginThrottle` 按 IP 指数退避封禁（上限 5 分钟），成功即清零。

### `core/share/LanHttpServer.kt` · 14092 B
- 入口：`ShareService` 用 `ShareFs`、密码、`page()`（打包的 `strata-web/index.html`）与缓存目录构造，`start(host, port)` 起 Ktor CIO。
- 流程：拦截器先判——非局域网对端 403、`Host` 非 IP 字面量 421、写请求缺 `X-Strata` 或 Origin 与 Host 不符 403、除登录外的 `/api/*` 未登录 401、只读下的写 403，统一加安全头；`/api/login` 常量时间比对密码，失败计入限流，成功发随机 `sid` 的 HttpOnly Cookie 并存入内存会话。
- 接口：`/api/info`、`/api/list`（目录优先）、`/api/download`（ETag、单区间 Range 与 206）、`/api/upload`（multipart 逐片写临时文件，同名 409）及 `mkdir`/`rename`/`delete`。
- 产出：`stop` 带 500 ms 宽限与 3 s 超时并清会话。

### `core/share/ShareFs.kt` · 6507 B
- 入口：FTP 与 HTTP 共用，`ShareService` 按目录构造。
- 流程：`resolveVirtual` 按段解析、`..` 逐段回退，越界返回 null，再经 `access.child` 拼路径并用 canonical 前缀确认仍在根内；`virtualPath` 反向映射。
- FTP 视图：`ShareFtpFile` 只读时拒绝建目录、删除、移动与写入，读流按 offset 跳过，列表直接走 `File.listFiles`，故 root/Shizuku 目录也能列。
- 产出：视图维护每会话工作目录，越界即抛 `FtpException`。

### `feature/share/ShareScreen.kt` · 14962 B
- 入口：`Route.Share`（抽屉的 WiFi 分享入口），参数为当前窗格目录与 `privileged`（root、Shizuku 或已授权）。
- 流程：订阅 `ShareService.state` 并每 3 秒刷新 IP；HTTP 卡配目录、端口（默认 8080）与是否允许上传，网页口令默认随机生成、可在启动前修改；FTP 卡配目录、端口（默认 2121）、用户名（默认 `strata`、不许 `anonymous`）、随机 8 位密码、访客与只读开关；端口限 1024–65535，非特权时目录须存在可读。
- 运行态：显示可复制的地址、用户名、口令与分享目录；HTTP 另给居中的二维码与停止按钮，FTP 地址单行显示。
- 产出：发出 `ShareRequest.Web` 或 `ShareRequest.Ftp`；错误由服务写回 `status.error`。

### `feature/share/ShareService.kt` · 12044 B
- 入口：`start(context, request)` 把请求存进静态 `pending` 再 `startForegroundService`；停止走 `stopFtp`/`stopWeb`/`stopAll`，只在确有服务时发 Intent。
- 流程：`onStartCommand` 先 `startForeground`（`specialUse`，通知列出地址并带停止动作），再交给单线程执行器；`start` 取 WiFi 或以太网 IPv4，取不到报未连 WiFi，再为目录选 `FileAccess`——本机可读用 `LocalFileAccess`，否则依次试 root、Shizuku；随后先停旧再起新，把地址、目录、只读与账号口令写进 `ShareStatus`。
- 生命周期：有服务在跑就持 `PARTIAL_WAKE_LOCK` 并刷新通知，全停则释放并 `stopSelf`。
- 产出：绑定或占用异常映射成「端口被占用」；`state` 是全局 `StateFlow`。

## 72.4 边界说明
`.strp` 包经 `PluginStore` 安装、由 `PluginRuntime` 重载文本与外观，与外部 APK 插件的 `PluginProtocol` 链路互不相交。`PluginRunner` 与 `PluginRunViewModel` 已按协议实现，但 `AppShell` 未挂载，文件打开只覆盖安装弹层与 `actions.json` 后端；局域网服务只面向局域网对端。
