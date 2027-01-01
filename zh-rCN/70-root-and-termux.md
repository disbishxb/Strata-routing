# 70 · root 与 Termux

> 范围：`core/root/`、`core/shizuku/`、`core/termux/`、`feature/termux/`。
> 本册只写授权、命令执行与 Termux 会话；文件浏览器的页面装配不在其中。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 70.1 root

### `core/root/RootManager.kt` · 8817 B
- 入口：`StrataApp.onCreate` 调 `init`；设置页、安装后端、浏览器与 `FileOperations` 读 `state` 或调 `request`。
- 流程：`init` 设 libsu 默认 builder（`FLAG_MOUNT_MASTER`、20 秒超时）；`request` 先看 `Shell.getShell().isRoot`，失败再 `su -c id` 探一次（3 秒），成功即 GRANTED，否则 DENIED；风味按 `/data/adb` 下 ksud/apd/magisk 判 KernelSU、APatch、Magisk。
- 文件系统：`access` 返回 `RootFileAccess`，远端 `FileSystemManager` 经 `RootService.bind` 绑到 `StrataRootService`（20 秒超时、`bindMutex` 防并发、断开即清缓存）。
- 产出：`state`/`isGranted`/`flavor` 给设置页；`exec` 跑原始命令行，`copyFileToCache` 供需要把特权文件取到缓存的调用方。

### `core/root/StrataRootService.kt` · 320 B
- 入口：libsu 的 `RootService` 在 root 进程实例化，`RootManager.bind` 发起绑定。
- 产出：`onBind` 只返回 `FileSystemManager.getService()`，把 root 进程的文件系统服务暴露成 binder。

### `core/root/RootShell.kt` · 3591 B
- 入口：`ExplorerViewModel` 的 root 目录列表优先调用它，在 libsu 文件服务绑定失败时仍可浏览受限目录。
- 流程：通过 `su -c` 执行一次 `stat -c '%n|%F|%s|%Y' -- * .[!.]* ..?*` 覆盖整个目录（不再逐项起子进程），从右侧解析名字/类型/大小/mtime 三个尾字段并跳过 `.`/`..`；调用方传入的 `FileAccess` 写入每个 `FileItem`，受限目录里的图标、缩略图与打开操作因此可以走 root 读取。
- 产出：带特权 `access` 的 `FileItem` 列表供目录导航；无 root 或路径不存在时返回 null。

### `core/root/RootCommands.kt` · 1376 B
- 入口：`RootPosixApi` 拼命令时调用，`quote` 也供其他转义路径处复用。
- 流程：`stat` 取十六进制类型与权限、属主、大小、mtime；`chmod` 把模式与 `PERMISSION_MASK` 相与后输出四位八进制；`chown`、`readlink` 直接拼路径。
- 产出：`parseStat` 把单行输出解析成 `PosixStat`，按 `0xF000` 判目录与软链，mtime 换毫秒，字段不合法返回 null。

### `core/root/RootFileAccess.kt` · 2153 B
- 入口：`RootManager.access` 与 `ShizukuManager.access` 都构造它，两个通道共用同一套 `FileAccess` 实现。
- 流程：`file`/`child` 用 `getFile` 造远端 `File`，流与读写 channel 全走远端文件系统（写 channel 带 CREATE 与 TRUNCATE）；软链用 `isSymlink` 与 `createNewSymlink`，重名或失败抛本地化 IO 异常。
- 产出：`list` 把远端目录列成 `FileItem`，`openChannel` 给随机读写；`isRoot` 恒为 true，上层据此决定是否提示提权。

### `core/root/RootPosixApi.kt` · 1411 B
- 入口：属性面板、权限编辑等需要 POSIX 元数据的界面。
- 流程：`lstat` 跑 `RootCommands.stat` 并解析；`chmod`/`chown` 非零退出码把 stderr 首行抛成 `IOException`；`readlink` 失败只返回 null。
- 产出：`PosixApi` 的 root 实现，uid/gid 显示名交给 `AndroidIds` 查表。

### `core/root/RootPaths.kt` · 525 B
- 入口：`ExplorerViewModel` 判断某目录是否必须提权。
- 流程与产出：`isRestrictedShared` 把共享存储下的 `Android/data`、`Android/obb`（含子路径）判为受限；`needsRoot` 再加“不可读”与“要写但不可写”，结果决定走普通 `FileAccess` 还是特权通道。

## 70.2 Shizuku

### `core/shizuku/ShizukuManager.kt` · 5898 B
- 入口：`StrataApp.onCreate` 在 `runCatching` 里调 `init`；设置页、浏览器、安装后端与 `AppControlBridge` 读 `state` 或调 `ensurePermission`/`access`/`exec`。
- 流程：`init` 注册 binder 到达（sticky）与死亡监听后立即 `refresh`；`refresh` 用 `pingBinder` 与 `checkSelfPermission` 归成 NOT_RUNNING / NEEDS_PERMISSION / READY；`isInstalled` 只查包名。
- 授权与文件服务：`ensurePermission` 在可申请时发 `requestPermission(4211)` 等回调；授权后经 `bindUserService` 绑 `ShizukuFsService`（`daemon(false)`、后缀 `fs`），把 `fileSystemService` 转成 `FileSystemManager` 再包成 `RootFileAccess`。
- 产出：`exec` 复用同一服务跑短命令；binder 死亡或服务断开把状态打回 NOT_RUNNING，下次调用重新授权并绑定。

### `core/shizuku/ShizukuFsService.kt` · 635 B
- 入口：Shizuku 在授权身份下拉起这个用户服务。
- 流程与产出：`getFileSystemService` 返回 `FileSystemManager.getService()`；`exec` 用 `sh -c` 执行并合并 stdout/stderr 后 trim，异常返回空串；`destroy` 直接退出进程。

## 70.3 Termux 核心

### `core/termux/TermuxApi.kt` · 5519 B
- 入口：所有 Termux 交互的常量与数据模型都出自这里。
- 流程：固定 `com.termux` 包、`RunCommandService` 与 `RUN_COMMAND` 动作，列出命令路径、参数、workdir、label、回执 PendingIntent 等 extra 与 stdout/stderr、exitCode 等回执键；成功码 -1。
- 模型与判定：`TermuxCommand.extras()` 生成附加项，前台命令带 session action `2`，`bash` 工厂用 `bash -c <script> strata <args>`；`issue` 归成 ExternalAppsDisabled、StorageNotGranted（stderr 的 /storage 权限拒绝）、CommandNotFound、ExitCode 或 Failed。
- 产出：`ENABLE_EXTERNAL_APPS`、`SETUP_STORAGE` 两条修复命令与 F-Droid/GitHub 下载地址。

### `core/termux/TermuxBridge.kt` · 5760 B
- 入口：`AndroidTermux` 实现 `TermuxPort` 并委托给 `TermuxBridge`，会话层只依赖端口接口。
- 流程：`run` 先查安装与 `RUN_COMMAND` 权限，再生成自增 id 与指向 `RunCommandService` 的 intent；后台命令附带一次性（31+ 可变）回执 PendingIntent，`startService` 抛 `IllegalStateException` 时改前台服务。
- 等待与回执：后台命令在 `TermuxEvents` 的 SharedFlow（复用 16）上等该 id 的回执，超时即 `TimedOut`；`TermuxResultReceiver` 缺 bundle 时合成 err=2 的失败；前台命令延迟 300 ms 拉起 Termux 并返回 `Opened`。
- 产出：`TermuxRun` 六态，`SecurityException` 归无权限；`launchDisplayId` 让 Termux 开在当前屏。

### `core/termux/TermuxSession.kt` · 13087 B
- 入口：`TermuxViewModel` 用 `AndroidTermux` 构造它；编辑器运行面板、浏览器、命令运行器、语言页与新建项目面板都订阅它的 `state`。
- 状态与探测：`TermuxUiState` 汇总安装、授权、语言版本、运行中、输出、issue 与终端等待；`reachable` 要求安装且授权，`canRun` 再加“无 issue 且语言已装”，输出按 `target` 归属；`refresh` 刷授权后跑 `detectionCommand`（20 秒），失败挂 issue，否则解析版本表。
- 运行：`run` 与 `runProject` 用语言模板、项目模板或自定义命令组装 `TermuxCommand`，非交互跑后台折成 `RunOutput`（输出、退出码、耗时、截断），交互式只回 `Opened`；`programMissing` 命中时移出已装表；`createProject` 校验后跑脚手架（180 秒）。
- 终端与降级：`install`、`setupStorage`、`installSsh` 都是前台命令；`openTerminal`/`openSsh` 先登记 `PendingTerminal` 并置 `terminalWaiting`，探测通过才执行，SSH 失败置 `sshMissing`；`settle` 把失败态统一降级成状态与 issue。

### `core/termux/TermuxProjects.kt` · 7053 B
- 入口：会话运行、新建项目面板、运行命令模板。
- 流程：`kinds` 定义 cargo、go、deno、npm、dart、zig、python 七类项目（标记文件与运行脚本），`detect` 先看当前目录再向上最多 4 层，python 不向上搜；`templates` 给六套脚手架与名字规则，`validate` 判空名、违规与重名。
- 运行与产出：非交互直接跑 runScript，交互式用 `preloaded`，并对 cargo/npm/deno/zig 现场判断走 `cargo run`、`npm start` 还是 `node .`、`main.ts` 还是 `deno task start`；`terminalCommand` 起一条切目录的交互 bash，进不去时提示 `termux-setup-storage`。

### `core/termux/TermuxLanguages.kt` · 11273 B
- 入口：按扩展名找语言（`forFile`）、语言页列表（`all`）、运行、安装与库安装。
- 流程：`all` 收录 22 种语言与运行时，每种带扩展名、`pkg` 包名、可执行文件、版本探测脚本、运行脚本、可选库管理器与项目标记；`byExtension` 建表供 `forFile` 做大小写无关查找。
- 运行：`runCommand` 在文件属于某项目且该语言有 `projectRunScript` 时跑项目脚本，否则在文件目录跑 `cd … && <binary> <file>`；交互式走 `PRELOAD_INTERACTIVE`——打印预填命令，`read -e -i` 让用户改，回车执行后 `exec bash -i`。
- 安装与产出：`projectDir` 向上找项目标记，`commandTemplate`/`projectTemplate` 还原可编辑模板；`installCommand` 是 `pkg install -y`，`libraryCommand` 按 `LibraryManager` 拼命令（npm 在 sdcard 加 `--no-bin-links`）；`detectionCommand` 与 `parseDetection` 成对读写探测输出。

### `core/termux/RunCommands.kt` · 5899 B
- 入口：运行命令对话框、编辑器运行面板、设置里的 `runCommands` 映射。
- 模型：`RunTarget` 描述“某个文件”或“某个项目”（目录、扩展名、可用作用域）；`RunScope` 分 ONCE/FILE/PROJECT/TYPE，键分别是 `file:`、`project:`、`type:` 前缀。
- 流程：`saved` 按 FILE → PROJECT → TYPE 找已存命令，`defaultCommand` 无存值时给默认模板（项目内加 `cd "$PROJECT" &&`），`remember` 保存时清掉更高优先级的键、输入等于默认模板视为删除。
- 执行与产出：`command` 用 `BACKGROUND` 或 `PRELOAD` 包装，导出 `$DIR/$FILE/$NAME/$BASE/$PROJECT/$OUT` 与构建缓存变量；`encode`/`decode` 把映射存成 JSON。

### `core/termux/TermuxSsh.kt` · 1316 B
- 入口：文件浏览器与远程页的“在此 SSH”，经 `openSsh` 调用。
- 流程与产出：校验 host 非空且不以 `-` 开头、端口 1–65535，用户名空则用 root，远端目录只接受纯 ASCII 路径且不等于 `/`，满足时拼 `cd <dir> && exec $SHELL -l` 并用 `ssh -t`；另给 `detection` 与 `install` 供会话预检。

### `core/termux/CommandFavoriteRepository.kt` · 2864 B
- 入口：命令运行器的收藏菜单，界面按需创建仓库。
- 流程：`FavoriteCommand` 含 id、名字、命令与“打开即运行”开关；纯函数 `add`/`update`/`remove` 做不可变增删改，解码时丢掉名字或命令为空的条目。
- 产出：DataStore（`strata_command_favorites` 的 `commands` 键）里的 JSON 列表，以冷流暴露；`edit` 在同一事务里读改写并返回新列表。

## 70.4 Termux 界面

### `feature/termux/TermuxUi.kt` · 29506 B
- 入口：编辑器运行面板、浏览器、语言页、新建项目面板与命令运行器共用这组组件。
- 授权与修复：`TermuxSetupStep` 给四类卡片——未安装（F-Droid/GitHub）、未授权（申请 `RUN_COMMAND`，永久拒绝时跳设置）、`allow-external-apps` 未开（复制修复命令）、存储未授权（`termux-setup-storage`），外加 Failed 重试。
- 运行面板：`RunSheet`/`ProjectRunSheet` 共用 `ModalBottomSheet`，依次是语言与版本、安装包按钮、当前命令（带作用域标签）、运行与“在 Termux 中运行”、输出与库安装框；`RunCommandDialog` 有等宽输入、变量芯片、作用域单选与“恢复默认”。
- 终端门与产出：`TerminalGate` 在终端或 SSH 启动被阻塞时弹说明框（复用 `TermuxSetupStep`），`sshMissing` 时提示装 openssh；`TrackTermuxLaunchDisplay` 把当前 display 写进 `launchDisplayId`。

### `feature/termux/CommandRunnerScreen.kt` · 28834 B
- 入口：抽屉“运行命令”进入（`Route.CommandRunner`），参数带 `TermuxViewModel` 与浏览器状态。
- 流程：未就绪时整页只放 `TermuxSetupStep`；就绪后依次是工作目录（默认 Termux HOME，可按当前模式切到可见窗格——单窗格为当前窗格、双窗格为左/右、三窗格为左/中/右——或自定义，远端路径被排除）、多行等宽命令输入、运行/取消按钮与深色终端面板。
- 输出与交互：面板最多显示 200 行，超出部分写入日志文件并给出路径；`su`、`sudo`、`tsu` 只允许“在 Termux 中运行”，该按钮把 `cd <cwd> && <cmd>` 复制到剪贴板再拉起 Termux。
- 收藏与产出：星标菜单可新增、编辑、删除、点击填入，开启 autoRun 且已就绪、非交互时直接执行；命令经 `TermuxViewModel.runCommand` 走后台 60 秒超时，返回时 `onBack` 清掉上一次结果。

### `feature/termux/NewProjectSheet.kt` · 8286 B
- 入口：文件浏览器的“新建项目”，传父目录、会话与创建成功回调。
- 流程：顶部先放 `TermuxSetupStep`；模板用单选框展示，已装可选中、未装给安装按钮、状态未知提示“检查中”；选中后输入名字，实时用 `validate` 判空、规则与重名，并预览生成器命令。
- 产出：`session.createProject` 成功后消费 `createdProject` 回调路径；面板关闭时清掉创建错误。

### `feature/termux/LanguagesScreen.kt` · 6476 B
- 入口：抽屉“语言包”（`Route.Languages`）。
- 流程与产出：标题副行显示 Termux 状态或已装数量，每项显示语言名、扩展名与版本（或“未安装”），右侧是已装对勾或安装按钮；安装与刷新都委派给会话。

### `feature/termux/TermuxViewModel.kt` · 4132 B
- 入口：`AppShell` 以 `viewModel()` 创建单个实例，跨页面共享同一份会话，命令运行器、语言页、编辑器与浏览器都复用它。
- 流程：内部用 `AndroidTermux` 构造 `TermuxSession`；`runCommand` 先取消上一个 job，把命令包成后台 `TermuxCommand`（工作目录、60 秒超时），再把 `TermuxRun` 六态翻译成结果或本地化错误。
- 产出：`CommandRunState`（运行中、已取消、结果、错误、日志路径、行数）；超过 200 行写入 `cacheDir/cmdlogs` 下的日志；`cancelCommand` 与 `clearCommandResult` 分别中止与复位。

## 70.5 三条通道的边界
root 与 Shizuku 都产出 `RootFileAccess`，上层只按“是否已授权”挑来源；Termux 不碰应用文件系统，只经 `RUN_COMMAND` 跑脚本，结果走广播回执。

## 70.6 自定义 su 命令（v2.3.0）

### `core/root/RootManager.kt` · 8817 B
- 更新：新增 `suCommand` 与 `setSuCommand`；`tokens` 解析带引号的命令前缀，`suProcess` 在未显式包含 `-c` 时补 `-c <脚本>`；`request`/`probeSuExec`/`exec`/`execSync` 优先使用该命令，默认 `su` 时仍走 libsu；`RootShell` 回退与 `RootPosixApi` 也复用同一入口。
