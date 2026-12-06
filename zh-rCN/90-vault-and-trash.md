# 90 · 保险库与回收站

> 范围：`core/vault/`、`core/trash/`、`feature/vault/`、`feature/trash/`。
> 锁屏与生物识别入口见 `10`，浏览器的保险库入口见 `20`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 90.1 保险库核心

### `core/vault/Vault.kt` · 1437 B
- 入口：`StrataApp.onCreate` 调 `Vault.init(filesDir, cacheDir)` 建立进程内单例；浏览器与设置页通过 `Vault.ready` / `store` / `connection()` / `root` / `isVault()` 访问。
- 流程：`init` 用 `File(filesDir, "vault")` 构造 `VaultStore`，注册 `onLock` 回调清空 `cacheDir/remote-panes/vault` 并先清一次；`store` 在未初始化时抛 `IOException`；`isVault` 判断 `RemoteUri` 的协议段是否为 `vault`。
- 产出：唯一 `VaultStore`；`connection()` 生成 `RemoteProtocol.VAULT` 的匿名连接，由 `RemoteFileSystems.create` 映射为 `VaultFileSystem`；锁定时缓存目录被清，浏览器借此丢弃已打开的远端副本。

### `core/vault/VaultCipher.kt` · 6971 B
- 入口：`VaultStore.write` 调 `encrypt`，`openInput` 构造 `DecryptingStream`，`saveIndex` / `wrap` 调 `seal`，`loadIndex` / `unwrap` 调 `open`。
- 流程：加密先写入 64 字节头（`STRAVLT1`、版本、chunkLog2、16 字节文件 id、19 字节随机 prefix），按块读取并用 `NativeBridge.seal` 生成密文与 tag，nonce 由 prefix、块序号和末块标志组成；`atEnd` 用 mark/reset 预探末块。解密流在 init 校验魔数、版本、块大小范围和 id，逐块 `NativeBridge.open`，关闭时清零明文与密文缓冲。
- 产出：写路径把密文直接落到 `.part`；读路径是 `InputStream`，由 store 包成关闭时清零会话密钥的流；`seal`/`open` 的 nonce 布局同时服务文件、索引和密钥包装。

### `core/vault/VaultFileSystem.kt` · 1442 B
- 入口：`RemoteFileSystems.create` 在 `VAULT` 分支用 `Vault.store` 构造，浏览器把保险库当普通远端存储调用。
- 流程：`connect` 只校验 `store.isUnlocked`，否则抛 `VaultLockedException`；`list`/`stat`/`mkdir`/`delete`/`rename` 直接转发；`download`/`upload` 走带进度的 `store.read`/`store.write`；`openInput` 返回 `store.openInput`。
- 产出：`entry()` 把 `VaultEntry` 转成 `RemoteEntry`（根名为空、目录大小 0）；`isConnected` 跟随解锁状态，`close()` 为空实现，生命周期由 store 会话决定。

### `core/vault/VaultModel.kt` · 1727 B
- 入口：被 `VaultStore`、`VaultCipher`、`VaultFileSystem`、`VaultTransfers` 引用。
- 流程：`VaultEntry` 是一条索引记录（路径、是否目录、blob 名、大小、时间、来源路径）；`VaultIndexFile` 是 `index.bin` 解密后的 JSON 根；`VaultKeyFile` 保存 KDF 参数、salt、密码包装与可选生物识别 iv/key。
- 产出：异常类型 `VaultLockedException`、`WrongVaultPasswordException`、`VaultDamagedException` 把错误语义传给 UI；内部 `Hex` 编解码 blob 名，`isBlobName` 供垃圾回收识别孤儿文件。

### `core/vault/VaultStore.kt` · 19305 B
- 入口：`Vault.init` 构造；`VaultAccess` 调创建/解锁/锁定/销毁；`VaultFileSystem` 与 `VaultTransfers` 调文件操作；浏览器收集 `state` 并调用 `trackOpened`/`saveOpened`/`summary`。
- 流程（创建与解锁）：`create` 生成 32 字节数据密钥和 salt，`NativeBridge.deriveKey` 得包装密钥，`VaultCipher.seal` 写入 `vault.json`，索引经临时文件 + rename 落盘后切 `UNLOCKED`；`unlock` 校验 KDF 参数、解开包装、先读 `index.bin` 再回退 `index.bin.bak`，成功后清理无引用的 blob。
- 流程（读写）：`write` 生成随机 blob 名，先写 `.part` 再 rename，同步更新 `TreeMap` 并 `saveIndex`；索引失败则回滚条目并删新 blob，旧 blob 最后删除。`delete`/`rename` 先改内存再落盘，失败回滚；目录重命名整体改写子孙前缀。
- 流程（锁定与凭据）：`lock` 先 `saveOpened` 回写本地编辑副本，清空条目、会话与密钥，切 `LOCKED`/`NONE` 并触发监听；`changePassword` 用旧密码解出数据密钥再重新包装；`setBiometric`/`clearBiometric` 只改 `vault.json` 的两个字段。
- 产出：`state: StateFlow<State>` 驱动浏览器离开保险库与设置页状态；`summary()` 给设置页文件/目录/总字节；`openInput` 用 `session === s` 判定存活，锁定后继续读会抛异常。

### `core/vault/VaultTransfers.kt` · 8501 B
- 入口：浏览器 `runVaultMove` 调 `moveIn`，`restoreFromVault` 调 `restore`，均在 IO 线程用 `channelFlow` 返回 `Flow<OpProgress>`。
- 流程（移入）：先统计源大小与文件数，按 `Conflict` 计算目标名（跳过 / 覆盖 / 保留两者）；递归 `store.mkdir` 与 `store.write`（带来源路径和修改时间），全部成功后才递归删除源。
- 流程（还原）：每个顶层路径用 `store.tree` 展开，优先恢复到 `origin`，缺失时落到 `fallback` 并保留相对路径；逐文件写 `.part`、rename、复原时间，再从库内删除，整棵成功才删目录。
- 产出：进度每 256 KiB 发一次，结束发 `Finished(ok, failed, skipped, created)`；`created` 中的 `vault:/…` 或本地路径供浏览器刷新面板并提示数量。

## 90.2 保险库界面

### `feature/vault/VaultAccess.kt` · 5828 B
- 入口：`VaultDialogs` 的四个对话框与设置页保险库项调用；`biometricReady` 决定是否显示指纹入口。
- 流程：创建/解锁/锁定/销毁都切到 IO，密码用 `CharArray` 并在 `finally` 清零；`unlockWithBiometric` 取 `biometricWrap`，用 `VaultKeystore` 的 decrypter 建 Cipher，经 `DeviceAuth` 认证后 `doFinal` 得数据密钥并解锁；构建失败或数据损坏时清掉生物识别记录与 Keystore。
- 产出：`Outcome`（完成/改用密码/取消/错误）驱动对话框；`MIN_PASSWORD = 6` 是创建与改密共用下限。

### `feature/vault/VaultDialogs.kt` · 15853 B
- 入口：浏览器按“需要创建还是解锁”打开对应对话框，设置页另开改密与销毁对话框。
- 流程（创建）：本地校验密码长度与两次一致，成功后创建保险库、播放锁定音，若勾选指纹则启用并在回调里通知 `onReady`。
- 流程（解锁）：有生物识别记录且设备可用时，等 Lifecycle `RESUMED` 自动发起指纹；密码错误映射为固定文案并播错误音，成功后播解锁音。
- 流程（改密/销毁）：改密直接调 `store.changePassword`；销毁先用 `checkPassword` 验证，再 `VaultAccess.destroy()` 并播删除音。四个对话框在忙碌时禁用按钮并屏蔽外部关闭。

## 90.3 回收站

### `core/trash/RecycleBin.kt` · 7173 B
- 入口：浏览器删除文件时调 `moveToTrash`，设置变化时调 `purgeOlderThan`；回收站界面调用 `list`/`restore`/`purge`/`empty`。
- 流程（移入）：`ensureDirs` 建数据目录与 `.nomedia`，拦截回收站自身与不存在路径，生成“时间戳 + 短 UUID”id，把文件移到 `files/<id>` 后写 `info/<id>.json`；元数据写失败会把文件移回并记失败。
- 流程（还原/清除）：还原按原路径重建父目录，冲突按跳过/保留两者/覆盖处理，成功后删元数据；彻底删除同时删除实体、元数据并调用 `PasswordStore.forgetForFile`；自动清理只处理早于阈值的条目。
- 产出：`list()` 返回按删除时间倒序的条目（孤儿元数据顺手清掉），`totalSize()` 汇总大小；移入/还原/清除都输出 `Flow<OpProgress>`，`contains()` 供上层判断路径是否已在回收站。

### `feature/trash/RecycleBinViewModel.kt` · 4406 B
- 入口：`RecycleBinScreen` 用 `viewModel()` 构造，默认指向外部存储根；`init` 立即 `load()`。
- 流程：`load` 在 IO 上取列表并清空不存在的选中项；选中操作只改集合；还原/清除/清空统一进 `run`——先设不定进度任务，收到 `Running` 换算文件比例，收到 `Finished` 播放对应音效、拼接提示、清空选择并重新加载。
- 产出：`RecycleBinUiState`（条目、选中、加载、任务、提示及派生总大小）；提示由界面消费后调用 `consumeMessage()` 清空。

### `feature/trash/RecycleBinScreen.kt` · 12146 B
- 入口：`AppShell` 在 `Route.RecycleBin` 渲染，传入返回与“已变更”回调。
- 流程：进入时加载；顶栏显示条目数与总大小，非空时提供全选与清空；行用 `combinedClickable` 切换选中，尾部菜单提供单项还原/删除；选中后底部出现还原与删除按钮。清空与永久删除先弹二次确认，确认后才调 VM。
- 产出：提示出现时先通知浏览器刷新，再显示 Snackbar 并消费；有任务时叠加任务遮罩；空列表显示空状态；每行把回收站信息转成只读 `FileItem` 以复用文件类型图标。
