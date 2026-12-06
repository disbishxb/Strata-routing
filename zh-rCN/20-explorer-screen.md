# 20 · 文件浏览器：屏幕与状态

> 范围：`feature/explorer/ExplorerScreen.kt`、`ExplorerViewModel.kt`、`ExplorerState.kt`。
> 单项文件操作的算法见 `30` 与 `60`，远程会话与保险库存储见 `30` 与 `90`，屏幕外壳与路由见 `10`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 20.1 状态模型

### `feature/explorer/ExplorerState.kt` · 6827 B
- 入口：`ExplorerViewModel` 把 `ExplorerUiState` 作为 `StateFlow` 的值类型，屏幕只读它渲染，所有交互都折回一次 copy；`PaneState` 描述单侧窗格，其余 data class 各自承载一类待决提示或进行中任务；状态还带设置快照、过滤词与搜索开关、书签、远程连接表、重命名历史，以及 `build`（`BuildRun`，供构建对话框读取）、`undo`、`incoming` 这类一次性信号。
- 流程：`Pane`（LEFT/RIGHT，`other` 取对侧）与 `NavHistory` 构成导航骨架——`visit` 把旧路径压入 back 并清空 forward，`afterBack` / `afterForward` 在两条栈间搬运，两者都以 `MAX = 64` 截断；`outsideStorages` 先滤掉远程路径、倒序后补上 home，供远程目录向上退回本地时挑选落点。`PaneState` 聚合 path、items、loading、error、selected、direction、cameFrom、viaRoot、history，以及 reveal/revealSeq（新条目定位与滚动）和 mount/readOnly（挂载点与只读判定），`error` 承载受限目录或列目录失败的原因，`hasSelection`、`canBack`、`canForward` 供界面直接判断可用性。
- 流程：`visibleItems` 是唯一的列表推导——先按 `showHidden` 滤掉隐藏项，再按 `query` 不区分大小写匹配名称，最后用 `settings.sortFor(path)` 的比较器排序，因此“显示的文件数”与点击命中的条目始终同源；`directionOf` 比较前后路径得出 FORWARD/BACK/JUMP 三种过场方向，`childTowards` 取祖先到后代的第一级子目录，供返回时把滚动恢复到离开的那一层；跳到 `/` 一律判为 BACK，`reveal` 命中时由窗格滚动到对应行。
- 流程：`ClipboardState` 记录条目、移动标志、来源目录与是否经 root；`TransferPrompt` 携带冲突名单，`pastePane` 或 `DropRequest` 区分“粘贴到窗格”与“拖放落点”两种来源，`confirmTransfer` 据此分流。`PasswordPrompt`（区分解压与解密）、`RenamePrompt`（`SWAP` 换名、`DELETE` 覆盖、`BACKUP` 先备份）、`MoveUndo`（带自增 seq 防重复撤销）、`IncomingCopy`、`RemoteEdit` 分别支撑密码重试、重命名冲突、移动撤销、外部文件落盘和远程回写提示；`ClipboardState` 的来源目录未显式给出时默认取第一条的父路径。
- 流程：`TaskState` 与顶层 `taskState` 函数把 `OpProgress.Running` 折算成进度条——有总字节按字节、否则按文件数，两者皆无时标记为不确定进度，任务刚开始也先以不确定状态显示；`StoragePrompt` 是密封接口，`Password`、`HostKey`、`Vault`（带 `setup` 与待迁入的 `moving`）由 ViewModel 在列目录失败时写入，屏幕按子类型装不同的解锁对话框。
- 产出：`ExplorerUiState` 以 `isRemote` / `isVault` / `displayPath` / `pane` / `inactive` 把路径判断与展示名收敛到一处——远程路径显示连接名或主机名，保险库显示协议名；`pane(p)` 按左右取窗格，`activePane` 与 `inactive` 供双窗格操作复用。整份状态是不可变快照，屏幕与 ViewModel 之间没有第二套模型。

## 20.2 ViewModel

### `feature/explorer/ExplorerViewModel.kt` · 75274 B
- 入口与初始化：`AppShell` 通过 `ExplorerViewModel.factory` 创建 `AndroidViewModel`，默认注入设置、书签、远程连接三个仓库，构造时确定 `rootPath`、回收站（`RecycleBin.forStorage`）、`RemoteSessions`（按 id 查找保险库或普通连接，信任后写回仓库）、`DirectoryLister`（本地、root、远程、`/` 顶层探测四条取数通道，并以 `isMissing` 判断目录是否消失），左右窗格初始都为根目录；`renameInfo` 提供 Android 存储的重命名约束，root 与 Shizuku 的可用性由 `privilegedAccess` 依次探测。`init` 并行订阅设置流（root 开关翻转时 `onRootModeChanged` 让经 root 打开的窗格退回 home、其余刷新）、书签、连接（同一 id 的主机或配置变化即 `sessions.forget`，连接表增删也即时反映到状态）、重命名历史、保险库状态（非 UNLOCKED 即 `leaveVault`）与回收站清理天数（命中即后台清理并提示条数）；随后用 `StartFolders.resolve` 解析两个起始目录，分别以 `initial = true`、`HistoryOp.NONE` 导航，等两个 `navJobs` 结束后以 800 ms 防抖把左右路径写入 `lastFolders`；`onCleared` 关闭全部远程会话。
- 流程（导航入口）：`setActive` 只切活动窗格；`open` 仅对目录生效，`openPath` 负责去掉尾部斜杠、把相对路径接到当前目录、并在无 root/Shizuku 时把受限的 `Android/data` 等目录直接置成错误窗格；`navigateUp` 对远程先取协议父级、失败则用 `outsideStorages` 回退，对本地的应用私有目录同样提前拦截，其余用祖先链加 `fallbacks` 逐级上溯；`goBack` / `goForward` 消费历史栈，`goHome`、`refresh`、`refreshAll`、`swapPanes` 与 `showInFolder` 都最终落回 `navigate`；`listFirst` 全部候选失败时抛第一个异常，避免后续提示被末次失败覆盖。
- 流程（目录加载）：`navigate` 先取消该窗格在跑的 `navJobs[pane]` 并置 loading，再在协程中用 `listFirst` 依次尝试目标与回退项，把成功的那一项回写为实际打开路径；成功后统一更新 path/items/viaRoot，同路径时保留并按现存条目裁剪选择，换目录则清空选择；`direction`、`cameFrom`、`history` 依 `HistoryOp` 推演，reveal 序号自增以触发新条目定位，随后 `refreshMountState` 读 `/proc/self/mounts`（root 时经 `RootManager.exec`，缓存 3 秒）算出挂载点与只读。初次导航失败只记 error，常规导航先 `askAboutStorage` 弹密码、主机密钥或保险库提示，再对本地路径报“无法打开”。
- 流程（选择与剪贴板）：`toggleSelect`、`selectAll`、`invertSelection`、`clearSelection` 只改选择集，首次选中播 SELECT 音；`copySelectionToClipboard` 把选中项连同来源目录、移动标志写入剪贴板并清空选择；`paste` 先看冲突策略——`conflictPolicy` 把设置映射成 `Conflict`，非 ASK 时直接执行，ASK 时用 `conflictsIn` 探测目标重名，只有冲突才打开 `TransferPrompt`；过滤状态由 `setQuery` 与 `setSearchActive` 维护，关闭搜索即清空查询；`beginTransfer` 与 `transferToOther` 走双窗格互传，`dropInto` 先用 `DropRules.verdict` 拒绝非法落点，再把移动成功的结果包成 `MoveUndo` 交给撤销提示；`deleteSelection` 对远程走 `RemoteTransfers.delete`，本地按 `canRecycle` 决定回收站还是永久删除。
- 流程（任务管线）：所有本地文件操作先经 `access` 按 `RootPaths.needsRoot` 取本地或特权访问，`viaRootFor` 从窗格状态反查是否经 root；耗时操作统一经 `runTask`——置不确定进度的 `TaskState`、在 IO 上收集 `OpProgress` 流、Running 时更新比例与当前文件名、Finished 时清任务，并按传入音效（失败改播 ERROR）或 `UiSounds.forTask` 发声，汇总失败与跳过条数后执行 `onDone`；异常交给 `onError` 钩子（压缩包缺密码、解密密码错误据此重开密码框），`finally` 清任务，密码数组由调用方的 `onFinally` 擦除。删除、移动、重命名、压缩解压、加解密、拆分合并、签名与批量重命名都复用这条管线；归档密码先查 `PasswordStore`，成功后再按用户选择记忆或遗忘，`build` 则改走 `runBuild`，把步骤与日志写进 `build` 供构建对话框展示；远程搬运由 `transferTemp()` 提供临时目录，`RemoteTransfers.transfer` 负责会话与冲突。`signApk` 在动手前先检查是否已有未完成的构建，四种密钥来源与 JKS 导出都记进构建日志。
- 流程（远程与保险库）：远程路径由 `listRemote` 经 `sessions.use` 列目录并转成 `FileItem`，增删改走 `remoteCreate` / `remoteRename` / `RemoteTransfers`；`openRemote` 把文件下载到 `cache/remote-panes/<id>` 并登记时间戳与长度，`checkRemoteEdits` 比对后产出 `remoteEdits`，`uploadRemoteEdits` 回传或 `keepRemoteEdits` 接受本地版。保险库按特殊远程处理：`openVault`、`moveToVault`、`vaultReady` 先要求解锁，迁入与还原走 `VaultTransfers`；锁定或状态切换时 `leaveVault` 把窗格退回最近的非保险库路径并清空选择；密码解锁与主机密钥信任分别由 `unlockStorage`、`trustStorageKey` 处理后重试原路径。产出是 `state: StateFlow<ExplorerUiState>`，文件副作用一律以 `refreshAllRevealing` 刷新双窗格并定位新条目收尾，提示经 `message` 交给屏幕。

## 20.3 屏幕

### `feature/explorer/ExplorerScreen.kt` · 47470 B
- 入口：`AppShell` 常驻装配，传入 ViewModel、打开/打开方式/比较/高级搜索/抽屉回调与可选的全局 Snackbar；屏幕内部再取 `TermuxViewModel` 的会话，用 `produceState` 随活动目录探测 Termux 工程、随单选目录探测是否含 smali，并单独推导 SFTP 连接供“在此打开 SSH”；工程探测只对本地目录执行，远程一律为空。`appSnackbar` 在文件页为空、在其他页面由外壳提供，避免提示被覆盖层遮住。
- 流程（骨架）：`Scaffold` 顶栏在搜索态换成 `FilterBar`，否则是 `TopAppBar`——抽屉按钮、`ExplorerTitle`（标题加文件夹/文件计数）、过滤、高级搜索、溢出菜单；溢出菜单提供双窗格刷新、跳转路径、排序（全局或仅本文件夹、按名称/大小/时间/类型、升降序、文件夹优先）、显示隐藏、root 下系统挂载点的读写切换与“在此打开 SSH”。底栏 `ExplorerBottomBar` 按选择数、历史可前后、双窗格、剪贴板、远程/保险库/工程/smali 等条件渲染动作集，动作全部回传 `BottomBarActions`；双窗格时左右各一列，否则只渲染活动窗格，任一窗格加载都显示顶部进度条。`FilterBar` 使用强制 LTR 的单行输入框，关闭按钮退出过滤；`ExplorerTitle` 的文件夹/文件计数取自同一份可见列表；浏览与选择两类底栏动作随选择数切换，由设置中的动作配置决定，并可由 `onCustomize` 跳到定制页。
- 流程（手势与返回）：根 `Box` 挂 `dragHost` 与 `DragLayer`，`FileDragState` 的 `onDrop` 调 `dropInto`，`onSpring`（悬停停留）切活动窗格并打开目标目录；`BackHandler` 仅在抽屉关闭时启用，依次处理“清选择 → 退出搜索 → 上一级 → 退出应用”，开启双击退出时以 2 秒窗口加提示确认。拖拽会话可跨窗格，落点由 `DropSpot` 描述的目标目录决定。三个 `LaunchedEffect` 把 `message` 转成 Snackbar、把 `undo` 转成带“撤销”的 Snackbar（按用户选择 `undoMove` 或丢弃）、把 `incoming` 转成带“保存到下载”的 Snackbar。
- 流程（打开与分流）：`handleOpen` 先拦截 `FileBackup.isBackup` 认出的备份文件（转重命名面板，可恢复备份）与分卷首卷（`isSplitStart` 经 `ArchiveVolumes` 判定后命中则 `mergeSplitAndOpen` 在外部缓存拼接后交给打开器），再按目录、加密文件、普通文件分流——目录交给 `vm.open`，加密文件开解密框，其余经 `withLocal` 交给父级 `onOpenFile`。`localOnly` 对远程条目直接提示“不在本地存储”，条目动作面板里的文本、十六进制、APK 信息、归档查看器都经 `onOpenWithOpener` 指定 `Opener`。
- 流程（弹层装配）：屏幕用私有 `Dialog` 密封接口集中管理二十余种弹层（新建文件夹/文件、删除、排序、书签、压缩、批量重命名、建链、拆分、合并、加密、解密、签名、跳转、重命名、条目动作、导出、校验和、属性、Termux 工程），在 `when` 中逐个装配组件并回填回调；状态驱动的提示——存储密码、主机密钥变更、保险库设置/解锁、重命名冲突、传输冲突、密码、任务浮层、构建对话框、远程回写确认——直接读 `ui.*` 渲染，其中远程回写只在没有其他弹层时出现，取消即接受本地版；属性面板改动后经 `onChanged` 刷新双窗格，`pendingProperties` 则等当前弹层关闭再打开属性面板。
- 产出：一个不含业务实现的装配层；动作全部转交 ViewModel 或父级回调，屏幕自身的副作用限于弹层与 Snackbar 状态、拖拽反馈、`TerminalGate`，以及任务或构建进行中按设置让窗口保持亮屏；本地弹层由 `dialog` 驱动，一次性信号由 `ui.*` 驱动，两者互斥；`Dialog.Transfer` 只留占位，真实传输弹层由 `ui.transferPrompt` 承担。

## 20.4 其他入口与边界
书签（增删改、分组、跳转）与外部文件（`locateIncoming` 定位，找不到可打开位置时降级为 `IncomingCopy`）由 ViewModel 处理、屏幕只负责弹层与 Snackbar，保存副本时以 256 KB 缓冲流式拷贝并按 100 ms 节流上报进度；导出对话框借助 `listForExport` 与 `archiveAccessForExport` 取目录与归档内容，签名与 DEX 转换同样走构建管线；`countsLine` 的统计同样复用这份可见列表，避免与列表内容不一致。`30` 覆盖文件系统访问、远程会话与传输细节，`60` 覆盖归档、DEX 与 PDF 的处理，`90` 覆盖保险库和回收站；本册只讲浏览器如何组织状态、调度这些操作并把结果映射成界面。列表行、窗格、底栏与各弹层组件都在 `feature/explorer/components/`，不属本册范围。
