# 30 · 文件系统与远程

> 范围：`core/fs/`、`core/remote/`、`feature/remote/`、`core/net/`。
> 浏览器的窗格与页面装配见 `10`、`20`，保险库文件系统见 `90`，远程连接的持久化见 `50`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 30.1 本地文件系统（core/fs）

### `core/fs/DirectoryLister.kt` · 1596 B
- 入口：`ExplorerViewModel` 构造时装配，五个回调分别接本地、特权通道、缺失判定、`/` 探测与远程。
- 流程与产出：`remote://` 直接交远程；受限共享目录先试特权通道再退回本地，都失败才报错；返回 `Listing(items, viaRoot)` 决定后续写走不走特权通道。

### `core/fs/DropRules.kt` · 1823 B
- 入口：拖放层（`FileDrag.kt`）登记落点并调 `pick`，`PaneColumn` 用 `parentOf` 取上一级。
- 流程与产出：`verdict` 判 MOVE / SAME_FOLDER / INTO_ITSELF，`pick` 取面积最小的非整窗格落点且只放行 MOVE；给出 `DropSpot` 供高亮与松手。

### `core/fs/FileAccess.kt` · 2734 B
- 入口：本地动作从这里取流；`LocalFileAccess` 是默认实现，root 与 Shizuku 各有一份，由 `ExplorerViewModel` 挑选。
- 流程：接口只有取 `File`、判软链、开流、读写通道、建软链；`materialize` 先试普通 `File`，受限目录才拷进 cache。
- 产出：字节流与可读副本；`sameProcessAs` 比 `isRoot`，决定 `FsUtil.move` 能否直接改名。

### `core/fs/FileBackup.kt` · 4259 B
- 入口：`TextEditorViewModel` 保存前调 `beforeSave`，浏览器的恢复流程调 `restore`，列表用 `isBackup` 标备份。
- 流程：跳过无扩展名、`.txt` 与备份自身；按设置写成 `<名>.bak` 或带时间戳的后缀，经 `FileAccess` 复制并沿用修改时间。
- 产出：备份文件或 null；`restore` 用临时名换回原名，把当前文件留成新备份。

### `core/fs/FileOperations.kt` · 11860 B
- 入口：浏览器的建目录、新建、改名、删除、复制、移动，改时间与各对话框的名称校验都调这里。
- 流程：`validateName` 拦空名、`.`/`..`、`/`、NUL 与超 255 字节；`delete` 在 root 下合并成一次 `rm -rf`；`copy`/`move` 共用 `transfer` 处理冲突。
- 产出：`Flow<OpProgress>` 的 `Running`（当前名、字节、项数）与 `Finished`（成功、失败、跳过、新建）。

### `core/fs/FsUtil.kt` · 8068 B
- 入口：`FileOperations`、`FileBackup`、`RemoteTransfers` 与各功能的复制逻辑都用这组纯文件工具。
- 流程：`copyTree` 按 256 KiB 缓冲递归复制，两个本地通道间用 `FileChannel.transferTo` 不让字节过堆；`move` 同进程先改名；建软链退回 `Os.symlink`。
- 产出：`uniqueName`/`uniqueSibling` 生成 `名字 (1).ext`，`isSameOrDescendant` 判嵌套，`exists` 兼容悬空软链。

### `core/fs/Mounts.kt` · 2052 B
- 入口：`ExplorerViewModel` 解析 `/proc/mounts` 并缓存，`ExplorerScreen` 据此判断系统分区能否 remount。
- 流程与产出：按行拆设备、挂载点、类型与选项，`mountOf` 取最长匹配，ro 且类型不是 fuse/sdcardfs 时判只读；`canRemountRw` 只放行系统分区。

### `core/fs/RestrictedDirs.kt` · 922 B
- 入口：`ExplorerViewModel.openPath` 拦下 `Android/data` 与 `Android/obb`，分享与 `PaneColumn` 也据此提示。
- 流程与产出：只匹配这两个目录结尾或其中的子路径，`ownAppDirsInRestricted` 取本应用的外部目录；给出受限标记与可列的自身目录。

### `core/fs/SplitChannel.kt` · 2747 B
- 入口：`ArchiveReader` 读分卷包时把 `name.001`、`name.002`… 拼成一个通道。
- 流程与产出：按编号找分卷直到缺号，逐卷开通道累计偏移，`read` 定位后只读到本卷末尾再跳卷；产出只读通道，解压器可当单一流用。

### `core/fs/TopLevel.kt` · 2476 B
- 入口：`DirectoryLister` 的 `fallback`：浏览 `/` 且本地列举失败时调 `probe()`。
- 流程与产出：按固定名单探测根目录条目，不存在也不是软链就跳过，目录读不到属性也补成大小 0；产出 `/` 的静态列表，非 root 也能看顶层。

## 30.2 远程抽象与协议（core/remote）

### `core/remote/CryptoProviders.kt` · 484 B
- 入口：`SftpFileSystem.connect` 建 SSH 前调用。
- 流程与产出：同步检查是否已注册 BouncyCastle，旧实例先移除再添加；给出 SSH 需要的算法提供者，重复调用无副作用。

### `core/remote/FtpFileSystem.kt` · 7008 B
- 入口：`RemoteFileSystems.create` 对 FTP/FTPS 返回它，FTPS 走显式 TLS。
- 流程：连接设 15 秒超时与 UTF-8，登录失败抛认证异常；FTPS 登录后发 `PBSZ 0`/`PROT P`，再进被动模式与二进制。
- 产出：`list`/`stat`/`mkdir`/`delete`/`rename`；上传下载用计数包装把累计字节交给 `onBytes`。

### `core/remote/LocalRemoteFileSystem.kt` · 4403 B
- 入口：`RemoteFileSystems.create` 遇到 `SAF` 连接且 host 是绝对路径（或旧版 Strata 文档树 URI）时返回它；远程页的「添加本地文件夹」写入绝对路径。
- 流程：以 host 为根，`resolve` 规范化并校验路径不能逃出根；列表目录优先，上传、建目录、删除与改名都映射到 `File`。
- 产出：本地文件夹完整实现；读取受限目录的能力仍与普通本地访问一致。

### `core/remote/RemoteConnectionRepository.kt` · 1316 B
- 入口：`ExplorerViewModel` 与 `RemoteViewModel` 各建一个实例，抽屉与远程页据此列存储。
- 流程与产出：DataStore（`strata_remotes`）存一个 `connections` 键，`edit` 在事务里读-改-写；产出 `Flow<List<RemoteConnection>>` 与保存、删除入口。

### `core/remote/RemoteConnections.kt` · 1217 B
- 入口：连接仓库的保存路径与远程页的编辑动作。
- 流程与产出：`upsert` 给空 id 生成 UUID，关掉保存密码时先清空密码，按 id 替换或追加；产出新列表、JSON 文本与按 id 的 `find`。

### `core/remote/RemoteFileSystem.kt` · 2789 B
- 入口：`RemoteSessions` 的默认工厂与 `RemoteViewModel` 都经 `RemoteFileSystems.create` 拿实现。
- 流程：接口约定 connect/list/stat/流/增删改与 `newlyTrustedHostKey`；工厂按协议分派到 FTP、SFTP、SMB、WebDAV、SAF 与保险库；SAF 的 host 是绝对路径或旧版本地文档树 URI 时交给 `LocalRemoteFileSystem`，否则交给 `SafFileSystem`。
- 产出：统一接口与四类异常：认证失败、连接失败、需要密码、主机指纹变化。

### `core/remote/RemoteModel.kt` · 2916 B
- 入口：连接编辑、存储列表与全部协议实现共用这些模型。
- 流程与产出：`RemoteProtocol` 给默认端口（21/22/445/80/443），`displayAddress` 拼成 `ftp://用户@主机:端口`；产出 `RemoteEntry` 与 `RemotePaths`。

### `core/remote/RemoteSessions.kt` · 3205 B
- 入口：`ExplorerViewModel` 建实例，`lookup` 按 id 取连接（保险库走 `Vault.connection()`），`onTrusted` 存指纹。
- 流程：每连接一个会话（连接、可空实现、Mutex）；`use` 在锁内复用或新建，断线异常就重连重试，缺密码抛 `RemotePasswordNeededException`。
- 产出：串行化的会话复用；`unlock`/`trust` 改完即断开，`forget`/`closeAll` 负责释放。

### `core/remote/RemoteTransfers.kt` · 10729 B
- 入口：`ExplorerViewModel` 的跨本地与远程复制、移动、拖放、删除都调 `transfer`/`delete`。
- 流程：先 `measure` 汇总字节与文件数，再逐项上传下载；同连接的远程到远程直接改名，否则经临时目录中转；每 256 KiB 上报。
- 产出：`Flow<OpProgress>`；`Place` 表示目标在本地还是某个连接上，`Source` 由路径是否 `remote://` 判定。

### `core/remote/RemoteUri.kt` · 1594 B
- 入口：浏览器、选择器、保险库与 `RemoteTransfers` 用 `remote://<连接 id>/<路径>` 定位远程位置。
- 流程与产出：`of` 校验 id 后拼归一化路径，`parse` 取第一段为 id；产出 `isRemote` 判定与 `display` 的 `名称:/路径` 文本。

### `core/remote/SafFileSystem.kt` · 8988 B
- 入口：`RemoteFileSystems.create` 对非本地路径的 `SAF` 返回它，`appContext` 由 `StrataApp.onCreate` 注入。
- 流程：以 tree Uri 为根，`connect` 查根文档验证授权并缓存“路径到 document id”；上传已存在就覆盖，跨目录改名先移动。
- 产出：完整实现；静态工具 `termuxHome`、`label`（文档名优先）、`release`（删存储时释放授权）。

### `core/remote/SftpFileSystem.kt` · 6971 B
- 入口：`RemoteFileSystems.create` 对 SFTP 返回它。
- 流程：先装 BouncyCastle 再用 sshj 连接；主机密钥按 SHA-256 指纹校验，没存过就记下，不符抛指纹变化，随后密码认证开 SFTP。
- 产出：`newlyTrustedHostKey` 交出首见指纹；下载上传按 64 KiB 缓冲回调字节；删目录逐项删后再 rmdir。

### `core/remote/SmbFileSystem.kt` · 9830 B
- 入口：`RemoteFileSystems.create` 对 SMB 返回它。
- 流程：连接设 30/60 秒超时，匿名走 guest，账号支持 `域\用户`；路径拆成共享名与共享内路径并缓存；错误译成无权限、不存在、被占用。
- 产出：`list`/`stat`/`openInput`/`upload`/`mkdir`/`delete`/`rename`，改名不允许跨共享。

### `core/remote/WebDavFileSystem.kt` · 12891 B
- 入口：`RemoteFileSystems.create` 对 WebDAV/WebDAVS 返回它。
- 流程：建 OkHttp 客户端，非匿名时注册 Basic/Digest 认证并缓存；HTTPS 用 `PinningTrust`，系统验证不过再比指纹；连上后 PROPFIND 探测初始路径。
- 产出：`list`（depth 1）、流式 PUT、MKCOL、MOVE、DELETE；multistatus 解析出目录标记、大小与修改时间。

## 30.3 远程屏幕（feature/remote）

### `feature/remote/RemoteDialogs.kt` · 4101 B
- 入口：`RemoteScreen` 在缺密码或主机指纹变化时弹这两个对话框。
- 流程与产出：密码框是普通对话框；指纹框用表现力对话框，错误色调加提示音，等宽 LTR 列出新旧指纹；确认后回传密码或信任。

### `feature/remote/RemoteScreen.kt` · 30357 B
- 入口：`AppShell` 在 `Route.Remote` 创建，由抽屉网络入口进入，传入返回、打开文件、定位与当前本地目录。
- 流程：无会话时列连接（点击连接、SFTP 进终端、编辑删除）；有会话时是面包屑加条目，点目录进入、点文件下到 cache 再外部打开。
- 弹层与生命周期：编辑器按协议切默认端口与占位提示；回前台调 `checkModified` 弹上传或放弃；`onLocate` 参数未被使用。
- 产出：连接管理与单会话浏览的完整界面，重活交给 `RemoteViewModel`。

### `feature/remote/RemoteViewModel.kt` · 13349 B
- 入口：`RemoteScreen` 用 `viewModel()` 取得，一个页面一个实例。
- 流程：`connect` 缺密码置 `needsPassword`，否则在单并发 IO 上建实现类并列出初始路径；新指纹写回仓库，冲突转成 `hostKeyChange`。
- 打开与回传：打开文件下到 `cacheDir/remote/<连接 id>` 并记下时间戳与长度；改过的副本进 `pendingUploads`，上传后刷新。
- 产出：`RemoteUiState`（连接、会话、忙碌标签、待输密码、待上传、指纹、消息）驱动页面，`onCleared` 关闭连接。

## 30.4 网络工具（core/net）

本节十件工具当前都没有调用方：除包内互相引用外，仓库里找不到使用入口。

### `core/net/DnsLookup.kt` · 1548 B
- 入口：当前没有调用方。
- 流程与产出：`lookup` 在 IO 线程建 `SimpleResolver` 发单条查询，PTR 输入是地址时先反向映射；产出 ANSWER 段的 `DnsRecord`。

### `core/net/HttpTool.kt` · 2162 B
- 入口：当前没有调用方。
- 流程与产出：每次请求新建不跟随重定向的客户端，正文用 `peekBody` 最多取 1 MiB；产出 `HttpResult`，含状态码、协议、响应头、耗时与 TLS 套件。

### `core/net/IcmpEcho.kt` · 1746 B
- 入口：当前没有调用方。
- 流程与产出：`request` 组 IPv4/IPv6 回显包，IPv4 算校验和、IPv6 交给内核；产出 `Reply` 与 `isEchoReply`，只组包解包不持套接字。

### `core/net/MagicPacket.kt` · 999 B
- 入口：当前没有调用方。
- 流程与产出：`build` 生成 6 字节 `FF` 后重复 16 次 MAC 的唤醒包（`parseMac` 兼容 `:` 与 `-`）；`send` 广播 UDP 到 `255.255.255.255:9`。

### `core/net/Nbns.kt` · 1862 B
- 入口：当前没有调用方。
- 流程与产出：`nodeStatusRequest` 组节点状态查询，`parseNodeStatus` 跳过报头与问答段后读 18 字节记录；产出 `NbName(名, 后缀, 是否组)`。

### `core/net/PortScanner.kt` · 1363 B
- 入口：当前没有调用方。
- 流程与产出：`scan` 用信号量限并发（默认 256），逐端口 `Socket.connect` 探测，600 毫秒超时；产出 `PortResult(端口, 是否开放, 服务名)`。

### `core/net/ServiceNames.kt` · 1945 B
- 入口：`PortScanner` 的默认扫描表与服务名来源，包外没有调用方。
- 流程与产出：内置七十余个常见端口到服务名的映射；产出 `COMMON_PORTS` 与 `of(port)`。

### `core/net/Subnet.kt` · 2007 B
- 入口：只有 `DnsLookup` 借 `ipToInt` 判 IPv4，自身没有界面入口。
- 流程与产出：点分十进制与整数互转，`parse` 接受 `a.b.c.d/长度` 或单地址，`hosts` 跳过网络与广播地址；产出掩码、网络、广播与主机列表。

### `core/net/TlsInspector.kt` · 3540 B
- 入口：当前没有调用方。
- 流程与产出：用放行全部证书的 `SSLContext` 带 SNI 握手后抽证书字段；产出 `TlsReport`（协议、套件、证书链），含 SAN、有效期与指纹，只展示不判信任。

### `core/net/Whois.kt` · 1369 B
- 入口：当前没有调用方。
- 流程与产出：从 `whois.iana.org` 起查，按 `refer`、`whois server` 等行找下一跳，最多三次并去重；产出 `List<Hop>(服务器, 原始文本)`。

## 30.5 调用关系说明
本地动作只有一个落点：`ExplorerViewModel` 选通道，`FileOperations` 只认 `FileAccess`，跨通道由 `FsUtil` 兜底。远程由 `RemoteSessions` 持连接、`RemoteTransfers` 搬运，`remote://` URI 让浏览器、选择器与保险库共用同一套模型。

### `core/fs/LocalStat.kt` · 1230 B
- 入口：`FileItem.of` 在本地访问时调用。
- 流程：用一次 `Os.lstat` 取文件类型、大小和修改时间，符号链接再跟一次 stat；失败时回退到通用 `File` 路径。
- 产出：供目录列表使用的 `FileItem`，减少每个条目多次系统调用。
