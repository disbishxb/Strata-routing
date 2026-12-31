# 95 · 文件 API、任务与 SO 编辑器

> 范围：`core/api/`、`core/elf/`、`core/task/`、`core/text/Base64Tool.kt`、`core/update/UpdateDownloader.kt`、`feature/api/`、`feature/so/`、`feature/update/UpdateHistoryPage.kt`、`feature/update/UpdateHistoryViewModel.kt`、`feature/explorer/components/Base64Dialog.kt`、`feature/settings/ApiPage.kt`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 95.1 文件 API 与任务

### `core/api/ApiFileOps.kt` · 11314 B
- 入口：`StrataApiProvider.call` 把方法与 extras 转给 `handle(context, method, arg, extras)`；方法有 `ping`、`list`、`stat`、`exists`、`read`、`write`、`mkdir`、`delete`、`rename`、`copy` 与 `move`。
- 流程：路径按外部存储根目录规范化，经 `FileAccess` 选择访问方式（写目标需要时走 root），各方法在 IO 上执行；`read` 与 `write` 的载荷上限 512 KiB，list/stat 返回文件元数据，失败时返回 `ok=false` 与错误信息而不向 provider 抛出。
- 产出：带 `ok` 与结果/错误字段的 `Bundle`；不经过 shell。

### `core/api/ApiPermissionBroker.kt` · 1173 B
- 入口：`StrataApiProvider` 为每次调用创建待决请求；浮层、Activity 或超时负责完成它。
- 流程：`Pending` 持有一个 `CountDownLatch`、`allow` 与 `remember`，`resolve`/`cancel` 只完成一次；`await(id, request, timeoutSeconds)` 等待超时后移除待决项，超时返回 `(false, false)`。
- 产出：回传给 provider 的允许/记住对。

### `core/api/StrataApiProvider.kt` · 4730 B
- 入口：外部应用通过 `call` 调用导出的 `ContentProvider`；`query`/`insert`/`delete`/`update` 均为空实现。
- 流程：总开关关闭时拒绝；把调用方 UID 映射到包名（否则用 `uid:`），读取每应用策略或默认策略（`DENY` / `ALLOW` / 询问）；询问时优先弹 `ApiPermissionOverlay`，不可用则回退 `ApiPermissionActivity`，通过 broker 最多等 90 秒，用户选择记住后写入 `ALLOW`，随后才分发到 `ApiFileOps`；本应用自身调用跳过询问。未知方法返回带 `version` 的错误 `Bundle`。
- 产出：带 `ok`、`error` 与 `version` 的结果 `Bundle`。

### `core/elf/ElfParser.kt` · 14655 B
- 入口：`SoEditorViewModel` 以及 SO 编辑器的搜索与动态链接页通过 `parse(file)`/`parse(RandomAccessFile)` 解析文件。
- 流程：读取 ELF 头与节表，收集节、`SHT_SYMTAB`/`SHT_DYNSYM` 中的归一化符号（含 bind/type/section/value/size 与未定义导入标记）、字符串以及 `SHT_DYNAMIC` 项；`DT_NEEDED`、`DT_SONAME`、`DT_RPATH`、`DT_RUNPATH` 从 dynstr 表取值，其它标签用标准名或 `DT_0x…`。
- 产出：含头、节、符号、字符串与动态项的 `ElfInfo`；解析只读。

### `core/task/TaskBoard.kt` · 3703 B
- 入口：`ArchiveViewModel` 等非浏览器视图模型调用 `register`，浏览器把 `tasks` 合并到任务侧栏/浮层。
- 流程：维护共享的 `StateFlow<List<TaskState>>`，取消回调按从 1,000,000 开始的 id 保存；`progress` 转换 `OpProgress.Running`，`hide`/`show` 切换可见性，`finish` 移除任务并清通知，`cancel` 标记 `cancelling`、调用回调并同步通知。
- 产出：共享任务列表；隐藏的任务仍可在 `TaskNotifier` 通知中取消。

### `core/task/TaskState.kt` · 963 B
- 入口：`TaskBoard`、`TaskNotifier` 与浏览器任务界面共用。
- 流程：`TaskState` 带标题、详情、进度、indeterminate、id、cancellable、visible、notified 与 cancelling；`taskState(title, progress, id, cancellable)` 按字节或文件数计算进度、把详情设为当前条目名，并在总量为零时标为不确定。
- 产出：所有任务界面共用的状态模型。

### `core/task/TaskNotifier.kt` · 6669 B
- 入口：`TaskBoard` 与 `ExplorerViewModel` 通过它显示/清除通知；`TaskCancelReceiver` 接收通知上的取消。
- 流程：使用低优先级的 `strata_tasks` 渠道，每任务一条通知（id 4201 + id mod 1000），汇总通知 id 4200，前台 `TaskService` 更新通知，取消操作带任务 id；对外提供 `show`/`clear`/`triggerCancel`/`activeCount`。
- 产出：分组进度通知，取消时回调到任务板/浏览器。

## 95.2 API 界面、SO 编辑器与更新

### `feature/api/ApiPermissionUi.kt` · 8638 B
- 入口：`StrataApiProvider.requestPermission` 调 `ApiPermissionOverlay.show`；Activity 回退复用 `buildPermissionCard`。
- 流程：构造深色圆角卡片，含标题、应用标签/包名/操作文本、90 秒倒计时与只允许一次 / 始终允许 / 取消按钮，并从底部上滑、遮罩淡入；浮层用 `WindowManager` 的 `TYPE_APPLICATION_OVERLAY`（旧系统用 `TYPE_PHONE`）添加，缺少悬浮窗权限时返回 false；`dismiss` 移除视图并释放 handler。
- 产出：允许/记住回调与浮层是否可用。

### `feature/api/ApiPermissionActivity.kt` · 1705 B
- 入口：浮层不可用时 `StrataApiProvider` 以 `NEW_TASK | NO_HISTORY` 启动；空的 taskAffinity 使其不并入调用方任务。
- 流程：包装语言上下文，用同一卡片与 90 秒超时展示，把允许/记住结果交给 broker 后结束；`onDestroy` 取消未完成的请求。
- 产出：回退授权界面与一次 broker 决议。

### `feature/settings/ApiPage.kt` · 31300 B
- 入口：`AppShell` 在设置的文件 API 页渲染；页面接收设置、`SettingsActions` 与返回回调。
- 流程：显示 API 总开关，所有文件访问、悬浮窗、电池/后台、应用列表（申请与设置回退）的权限行，小米/OPPO/vivo/华为上额外的“后台弹出界面”行，以及 authority、ADB/应用用法示例与自检；`ApiAppPoliciesPage` 在 IO 上加载已安装应用，用搜索框按标签或包名过滤，提供默认策略下拉与每个应用的策略下拉，写入走 `setApiEnabled`/`setApiDefaultPolicy`/`setApiPolicy`；返回先退出子页再退出本页。
- 产出：API 设置界面；回到前台时重读权限状态。

### `feature/so/SoEditorScreen.kt` · 17590 B
- 入口：`AppShell` 压入 SO 编辑器并传路径、root 开关与返回；可选十六进制按钮打开十六进制编辑器。
- 流程：概览、节、符号、导入、导出、字符串、动态链接与搜索八个标签；节/符号/字符串/动态各页带搜索框，搜索页用范围 chip（`ALL`/`SECTIONS`/`SYMBOLS`/`STRINGS`/`DYNAMIC`）跨全部内容检索并限制命中数；符号行显示 bind/type/value/size 与动态标记。
- 产出：只读 ELF 查看器，带全局搜索与动态链接页。

### `feature/so/SoEditorViewModel.kt` · 2535 B
- 入口：`SoEditorScreen` 调 `load(path, rootEnabled)`。
- 流程：在 IO 上读取文件，不可读时先经 root 或 Shizuku 暂存到 `cache/so-editor`，再用 `ElfParser` 解析；暴露加载、错误、路径、大小与 `ElfInfo`。
- 产出：`SoUiState`；失败时落到本地化的无效 SO 提示。

### `feature/update/UpdateHistoryPage.kt` · 4787 B
- 入口：更新历史设置页；`UpdateHistoryViewModel` 加载 release，页面支持刷新。
- 流程：使用带刷新按钮的 `SettingsPageScaffold`；区分加载、错误、空列表与卡片列表；每张卡片显示 tag、不同的标题、日期前十个字符与 `ReleaseNotes` 的 Markdown。
- 产出：只读更新日志列表；出错时不清掉已加载的卡片。

### `feature/update/UpdateHistoryViewModel.kt` · 1529 B
- 入口：`UpdateHistoryPage` 创建并调用 `load(mirror, force)`。
- 流程：除非强制，只调用一次 `UpdateRepository.history(mirror)`；状态记录加载、release 与错误，失败时重置已加载标记以便重试。
- 产出：`UpdateHistoryUiState`。

### `core/update/UpdateDownloader.kt` · 6801 B
- 入口：`UpdateViewModel` 用 `download(resume, onProgress)` 与 `cancel` 驱动下载和暂停/续传。
- 流程：生成镜像/api/资源三种候选地址，写入 `<name>.part`，需要时带 `Range` 续传，遇到 416 或非法 `Content-Range` 时清空分片重试，失败后切换来源；已知大小则校验 `asset.size`，改名为目标文件，并拒绝非 APK 的 ZIP 头；进度按百分比变化节流。
- 产出：下载完成的文件或取消；大小不符/非 APK 会删掉目标。

### `core/text/Base64Tool.kt` · 913 B
- 入口：浏览器的 Base64 动作与 `.base64` 打开流程。
- 流程：识别 `.base64` 后缀，给出原名/编码名，用 `NO_WRAP` 编码、去空白后解码，空输入或格式错误抛 `IOException`。
- 产出：编码文本或解码字节。

### `feature/explorer/components/Base64Dialog.kt` · 4489 B
- 入口：浏览器以 `List<Base64Entry>` 与保存/关闭回调显示。
- 流程：逐条列出文件名与可横向滚动的一行等宽 Base64 文本，提供复制与保存按钮；复制写入剪贴板并在该行给出确认。
- 产出：只有复制/保存回调，对话框内不访问文件。
