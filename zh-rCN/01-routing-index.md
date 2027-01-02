# 总路由索引

> 字节数一律用 byte；路径相对 `app/src/main/java/dev/cluvex/strata/`，A0 另注。按册分组，详细流程见对应分册。
> 改代码后：用 `stat -c '%s %n' <path>` 核对字节，新增/删除/重命名同步本表。

## 1. 入口与外壳（详见 `10`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `MainActivity.kt` | 10228 | 唯一 Activity；启动、外部意图、主题与锁屏门 |
| `StrataApp.kt` | 3418 | Application；全局初始化与 Coil 图片加载器 |
| `core/security/AppLockPolicy.kt` | 1749 | 应用锁状态机（延迟、前后台、认证宽限） |
| `core/sound/SoundPoolDevice.kt` | 4866 | SoundPool 音效设备与铃声状态 |
| `core/sound/UiSound.kt` | 2864 | 音效枚举、选择策略与节流 |
| `feature/drawerbox/DrawerBoxScreen.kt` | 7463 | 抽屉盒（已收纳组件）页面 |
| `ui/ActionIcons.kt` | 7691 | 动作枚举到图标的映射 |
| `ui/IconBitmap.kt` | 2122 | 图标位图渲染（文件列表图标转快捷方式图标） |
| `ui/AppShell.kt` | 68275 | 外壳：路由、打开策略、弹层、页面装配 |
| `ui/Bidi.kt` | 1066 | RTL 文本隔离与路径样式 |
| `ui/Incoming.kt` | 1535 | 外部文件打开模式与查看器物化 |
| `ui/LocalUiDensity.kt` | 319 | UI 密度与设置的 CompositionLocal |
| `ui/RouteStack.kt` | 1739 | 路由栈与每页 ViewModelStore |
| `ui/SheetStates.kt` | 715 | 底部弹层状态 |
| `ui/TextClipboard.kt` | 1121 | 剪贴板读写封装 |
| `ui/drawer/StrataDrawer.kt` | 29431 | 侧边抽屉内容与动作转发 |
| `ui/expressive/ExpressiveArt.kt` | 11509 | 表现力插画、Hero 与空状态 |
| `ui/expressive/ExpressiveDialog.kt` | 5237 | 统一对话框骨架 |
| `ui/expressive/ExpressiveMenu.kt` | 2862 | 分组下拉菜单 |
| `ui/expressive/MorphShape.kt` | 7730 | 形状变形、加载器与画笔 |
| `ui/i18n/AppLocales.kt` | 3317 | 应用语言与 Android 字符串源 |
| `ui/security/AppLock.kt` | 3538 | 应用锁门控与保险库定时 |
| `ui/security/DeviceAuth.kt` | 4755 | 生物识别/设备凭据认证 |
| `ui/security/LockScreen.kt` | 7208 | 锁屏界面与解锁流程 |
| `ui/security/VaultKeystore.kt` | 2532 | 保险库 AndroidKeyStore 密钥 |
| `ui/theme/KindColors.kt` | 2445 | 文件类型配色 |
| `ui/theme/Shape.kt` | 1453 | 形状缩放与图标形状 |
| `ui/theme/Theme.kt` | 8232 | 主题、动态色、动效与密度 |
| `ui/theme/Type.kt` | 1294 | 默认排版与等宽样式 |

## 2. 全局模型与工具（详见 `15`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/art/Duotone.kt` | 1287 | 双色调颜色矩阵 |
| `core/color/ColorCodec.kt` | 8823 | 颜色编码/解码与多格式输出 |
| `core/color/RecentColors.kt` | 497 | 最近颜色列表 |
| `core/i18n/AppLanguage.kt` | 1135 | 应用语言枚举 |
| `core/i18n/L10n.kt` | 1126 | 全局字符串源抽象 |
| `core/model/ActionLayout.kt` | 16484 | 动作分区、可用性与工具栏布局 |
| `core/model/ActionMenu.kt` | 637 | 长按菜单动作模型 |
| `core/model/Appearance.kt` | 3796 | 外观设置模型 |
| `core/model/DrawerBox.kt` | 1751 | 抽屉盒条目模型 |
| `core/model/FileItem.kt` | 1535 | 文件条目模型 |
| `core/model/Pane.kt` | 1283 | 三窗格枚举与模式，含可见性辅助 |
| `core/model/Prefs.kt` | 3330 | 浏览/列表/远程等偏好模型 |
| `core/model/Sort.kt` | 2610 | 排序模型 |
| `core/model/UiDensity.kt` | 794 | UI 密度枚举 |
| `core/open/IncomingFiles.kt` | 3804 | 外部文件 Uri 解析 |
| `core/open/IncomingPaths.kt` | 3471 | 外部路径解析 |
| `core/open/OpenDefaults.kt` | 1129 | 扩展名默认打开映射 |
| `core/open/Opener.kt` | 5470 | 内置打开器枚举与解析 |
| `core/permission/StorageAccess.kt` | 2990 | 存储权限状态与请求 |
| `core/util/AppIconLoader.kt` | 2703 | 应用图标加载 |
| `core/util/DateTimeText.kt` | 818 | 日期时间文本 |
| `core/util/FileKind.kt` | 8452 | 文件类型判定与扩展名集合 |
| `core/util/Formatters.kt` | 7263 | 大小/日期/数字格式化 |
| `core/util/HomeDir.kt` | 1047 | 首次启动建立 home 目录 |
| `core/util/IntentUtils.kt` | 4275 | 打开/分享意图与 Provider |
| `core/util/Shortcuts.kt` | 11977 | 桌面快捷方式创建 |
| `core/util/Jalali.kt` | 2915 | 波斯历转换 |
| `core/util/LocaleCompat.kt` | 294 | 兼容取主 Locale |
| `core/util/NaturalOrder.kt` | 1258 | 自然排序比较器 |
| `core/util/QrCode.kt` | 2403 | 二维码生成 |
| `core/util/SharePolicy.kt` | 331 | 分享策略常量 |
| `feature/color/ColorPicker.kt` | 20420 | 取色器页面 |
| `feature/open/OpenWithDialog.kt` | 16206 | “用其他应用打开”选择器 |
| `feature/shortcuts/ShortcutsScreen.kt` | 7726 | 快捷方式管理页面 |

## 3. 文件浏览器（详见 `20`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `feature/explorer/ExplorerScreen.kt` | 74644 | 浏览器主屏：布局、手势、菜单与弹层装配 |
| `feature/explorer/ExplorerState.kt` | 7287 | 浏览器状态与 UI 模型 |
| `feature/explorer/ExplorerViewModel.kt` | 97918 | 双窗格、目录加载与文件操作队列 |

## 4. 浏览器组件与拖拽（详见 `22`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `feature/explorer/components/BatchRenameDialog.kt` | 13521 | 批量重命名预览与执行 |
| `feature/explorer/components/BookmarksSheet.kt` | 14053 | 书签底部弹层 |
| `feature/explorer/components/ChecksumDialog.kt` | 6597 | 校验和计算与比对 |
| `feature/explorer/components/ExplorerBottomBar.kt` | 20293 | 浏览/选择两态底栏 |
| `feature/explorer/components/ExplorerDialogs.kt` | 17690 | 输入、确认、删除、排序对话框 |
| `feature/explorer/components/FileRow.kt` | 30508 | 列表行与网格块 |
| `feature/explorer/components/ItemActionSheet.kt` | 15861 | 条目动作面板 |
| `feature/explorer/components/ScrollProgressBars.kt` | 4845 | 列表与网格可拖动滚动条 |
| `feature/explorer/components/PaneColumn.kt` | 33859 | 单窗格：路径头、列表/网格、空态 |
| `feature/explorer/components/PaneTransferSlider.kt` | 6295 | 中间窗格复制/移动的目标滑块 |
| `feature/explorer/components/TaskOverlay.kt` | 3366 | 任务进度浮层 |
| `feature/explorer/components/ToolDialogs.kt` | 34815 | 压缩/解压/加密/链接/拆分/合并对话框 |
| `feature/explorer/components/TransferDialog.kt` | 7282 | 复制移动冲突与改名冲突 |
| `feature/explorer/dnd/DragLayer.kt` | 12167 | 拖影层与边缘滚动 |
| `feature/explorer/dnd/DropVisuals.kt` | 5188 | 放置区光晕与吸附时序 |
| `feature/explorer/dnd/FileDrag.kt` | 11028 | 拖拽会话、命中判定与手势 |

## 5. 浏览工具（详见 `25`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/bookmarks/BookmarkRepository.kt` | 1209 | 书签 DataStore 持久化 |
| `core/bookmarks/Bookmarks.kt` | 4357 | 书签模型与编解码 |
| `core/bookmarks/BookmarkTrees.kt` | 4499 | 目录树书签权限与连接 |
| `core/checksum/Checksums.kt` | 2644 | 流式校验和 |
| `core/compare/FileCompare.kt` | 4722 | 文件差异比较 |
| `core/crypto/FileCipher.kt` | 10881 | 文件加解密（保险库外） |
| `core/export/FileListExport.kt` | 17152 | 文件列表导出 |
| `core/props/AndroidIds.kt` | 3911 | Android 资源 ID 常量 |
| `core/props/DirectoryStats.kt` | 2570 | 目录大小与数量统计 |
| `core/props/OsPosixApi.kt` | 1069 | Android POSIX API 适配 |
| `core/props/PermissionApplier.kt` | 2100 | 权限变更应用 |
| `core/props/PermissionMode.kt` | 3292 | 权限模式解析与格式化 |
| `core/props/PosixApi.kt` | 485 | POSIX 接口定义 |
| `core/rename/AndroidRenameInfo.kt` | 1646 | Android 重命名信息读取 |
| `core/rename/BatchRename.kt` | 10449 | 批量重命名计划与执行 |
| `core/rename/ExifDate.kt` | 650 | EXIF 日期读取 |
| `core/search/SearchEngine.kt` | 6204 | 目录遍历搜索 |
| `core/search/SearchQuery.kt` | 1367 | 搜索查询解析 |
| `core/tools/FileSplitter.kt` | 7979 | 文件分割/合并 |
| `feature/compare/CompareScreen.kt` | 12051 | 比较界面 |
| `feature/compare/CompareViewModel.kt` | 5113 | 比较状态 |
| `feature/export/ExportListDialog.kt` | 16831 | 列表导出对话框 |
| `feature/picker/PickerActivity.kt` | 5418 | 选取器 Activity |
| `feature/picker/PickerBridgeActivity.kt` | 3034 | 文档选择器桥接与内容 URI 返回 |
| `feature/picker/PickerContract.kt` | 3144 | 选取器契约与 Launcher |
| `feature/picker/PickerScreen.kt` | 26086 | 选取器 UI |
| `feature/props/PropertiesSheet.kt` | 25057 | 属性面板 |
| `feature/props/PropertiesViewModel.kt` | 6308 | 属性数据 |
| `feature/search/SearchScreen.kt` | 13401 | 搜索界面 |
| `feature/search/SearchViewModel.kt` | 4384 | 搜索状态 |

## 6. 文件系统与远程（详见 `30`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/fs/DirectoryLister.kt` | 1596 | 目录列举 |
| `core/fs/DropRules.kt` | 1823 | 拖放命中规则 |
| `core/fs/FileAccess.kt` | 2734 | 文件访问接口 |
| `core/fs/FileBackup.kt` | 4259 | 保存前备份与恢复 |
| `core/fs/FileOperations.kt` | 11860 | 复制/移动/删除/建链 |
| `core/fs/LocalStat.kt` | 1230 | 单次 lstat 构造本地 FileItem |
| `core/fs/FsUtil.kt` | 8068 | 路径与文件工具 |
| `core/fs/Mounts.kt` | 2052 | 挂载点解析 |
| `core/fs/RestrictedDirs.kt` | 922 | 受限目录判断 |
| `core/fs/SplitChannel.kt` | 2747 | 分卷读写通道 |
| `core/fs/TopLevel.kt` | 2476 | 顶层根探测 |
| `core/net/DnsLookup.kt` | 1548 | DNS 查询 |
| `core/net/HttpTool.kt` | 2162 | HTTP 请求 |
| `core/net/IcmpEcho.kt` | 1746 | ICMP 探测 |
| `core/net/MagicPacket.kt` | 999 | 网络唤醒魔术包 |
| `core/net/Nbns.kt` | 1862 | NetBIOS 名称查询 |
| `core/net/PortScanner.kt` | 1363 | 端口扫描 |
| `core/net/ServiceNames.kt` | 1945 | 端口服务名 |
| `core/net/Subnet.kt` | 2007 | 子网计算 |
| `core/net/TlsInspector.kt` | 3540 | TLS 证书检查 |
| `core/net/Whois.kt` | 1369 | WHOIS 查询 |
| `core/remote/CryptoProviders.kt` | 484 | BouncyCastle 注册 |
| `core/remote/FtpFileSystem.kt` | 7008 | FTP/FTPS 实现 |
| `core/remote/LocalRemoteFileSystem.kt` | 4403 | 本地文件夹远程实现 |
| `core/remote/RemoteConnectionRepository.kt` | 1316 | 远程连接持久化 |
| `core/remote/RemoteConnections.kt` | 1217 | 远程连接编解码 |
| `core/remote/RemoteFileSystem.kt` | 2789 | 远程文件系统接口/工厂 |
| `core/remote/RemoteModel.kt` | 2916 | 远程模型与路径 |
| `core/remote/RemoteSessions.kt` | 3205 | 远程会话管理 |
| `core/remote/RemoteTransfers.kt` | 10729 | 远程传输 |
| `core/remote/RemoteUri.kt` | 1594 | `remote://` URI |
| `core/remote/SafFileSystem.kt` | 8988 | SAF 实现 |
| `core/remote/SftpFileSystem.kt` | 6971 | SFTP 实现 |
| `core/remote/SmbFileSystem.kt` | 9830 | SMB 实现 |
| `core/remote/WebDavFileSystem.kt` | 12891 | WebDAV 实现 |
| `feature/remote/RemoteDialogs.kt` | 4101 | 远程连接对话框 |
| `feature/remote/RemoteScreen.kt` | 30357 | 远程管理界面 |
| `feature/remote/RemoteViewModel.kt` | 13349 | 远程状态 |

## 7. APK（详见 `40`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/apk/ApkCloner.kt` | 10471 | APK 克隆（包名/名称/组件） |
| `core/apk/ApkExtractor.kt` | 2625 | 安装包提取 |
| `core/apk/ApkIconExtractor.kt` | 3512 | 读取 APK 内原始图标位图 |
| `core/apk/ApkManifestInfo.kt` | 1759 | APK manifest 信息读取 |
| `core/apk/ApkSignature.kt` | 2319 | 签名/证书模型 |
| `core/apk/ApkSignatureInspector.kt` | 977 | 验签 |
| `core/apk/ApkSigning.kt` | 2939 | APK 签名（v1–v4） |
| `core/apk/AppIntents.kt` | 1022 | 启动/详情/卸载意图 |
| `core/apk/CloneIcon.kt` | 1646 | 克隆图标模型与密度 |
| `core/apk/CloneIconRenderer.kt` | 2785 | 克隆图标渲染 |
| `core/apk/InstalledApps.kt` | 3332 | 已安装应用查询 |
| `core/apk/InstalledSigners.kt` | 2437 | 已安装应用签名 |
| `core/apk/JksFormat.kt` | 8439 | JKS 格式读写 |
| `core/apk/KeyStoreFactory.kt` | 4077 | 密钥库生成/解析 |
| `core/apk/KeystoreFile.kt` | 7610 | 密钥库文件打开与条目 |
| `core/apk/ProtectionDetector.kt` | 1444 | 加固检测 |
| `core/apk/SavedKeys.kt` | 3949 | 保存密钥存储 |
| `core/apk/SigningKeys.kt` | 1148 | 默认签名密钥缓存 |
| `core/apk/SplitBundle.kt` | 5862 | split/APKS/XAPK 解析与选择 |
| `core/apk/install/ApkInstaller.kt` | 15754 | 安装总入口与各后端 |
| `core/apk/install/InstallBackend.kt` | 4096 | 安装后端枚举与策略 |
| `core/apk/install/InstallResult.kt` | 4466 | 安装结果与失败映射 |
| `core/apk/install/InstallResultReceiver.kt` | 2186 | 安装结果广播 |
| `core/apk/install/PmInstall.kt` | 2457 | pm 安装命令 |
| `feature/apk/ApkDialog.kt` | 30484 | APK 操作对话框 |
| `feature/apk/ApkDialogViewModel.kt` | 16349 | APK 对话框状态 |
| `feature/apk/ApkInfoScreen.kt` | 11290 | APK 信息页 |
| `feature/apk/SignApkDialog.kt` | 13428 | 签名对话框 |
| `feature/apk/SplitInstallDialog.kt` | 13726 | 分卷安装对话框 |
| `feature/apk/SplitInstallViewModel.kt` | 7810 | 分卷安装状态 |

## 8. 应用、密钥、资源与构建（详见 `45`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/build/BuildLog.kt` | 9806 | 构建进度/日志模型与 tracker |
| `core/control/AppControlBridge.kt` | 10050 | 应用控制（强停/挂起/组件状态） |
| `core/dhizuku/DhizukuBridge.kt` | 4886 | Dhizuku 初始化与调用 |
| `core/res/ArscDocument.kt` | 8745 | ARSC 文档解析与写回 |
| `core/res/AxmlCodec.kt` | 2605 | AXML 编解码 |
| `core/res/BinaryResources.kt` | 4360 | 二进制资源表解析 |
| `feature/apps/AppControlSheet.kt` | 7524 | 应用控制面板 |
| `feature/apps/AppsScreen.kt` | 35539 | 应用管理界面 |
| `feature/apps/AppsViewModel.kt` | 21377 | 应用列表/筛选/提取状态 |
| `feature/arsc/ArscEditorScreen.kt` | 20576 | ARSC 编辑器界面 |
| `feature/arsc/ArscEditorViewModel.kt` | 7741 | ARSC 编辑状态 |
| `feature/build/BuildDialog.kt` | 18946 | 构建进度对话框 |
| `feature/build/BuildRunner.kt` | 1508 | 协程构建执行器 |
| `feature/keys/CertificateDetails.kt` | 2939 | 证书详情 |
| `feature/keys/ImportKeyDialog.kt` | 12527 | 导入密钥对话框 |
| `feature/keys/SigningKeysScreen.kt` | 16698 | 签名密钥界面 |
| `feature/keys/SigningKeysViewModel.kt` | 6330 | 签名密钥状态 |

## 9. 设置（详见 `50`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `feature/settings/AppearancePage.kt` | 18684 | 外观设置页 |
| `feature/settings/ContributorWallCanvas.kt` | 22669 | 蜂巢头像墙画布、拖动缩放、聚焦信息条与全屏 |
| `feature/settings/ContributorWallEdgeFade.kt` | 2631 | 蜂巢墙四边淡出遮罩 |
| `feature/settings/ContributorWallGeometry.kt` | 4440 | 蜂巢排布、缩放与回弹几何 |
| `feature/settings/ContributorWallMotion.kt` | 2695 | 蜂巢墙惯性滑动与边界回弹 |
| `feature/settings/ContributorsSection.kt` | 7195 | 关于页贡献者区与详情弹窗 |
| `feature/settings/DrawerBoxPage.kt` | 6837 | 抽屉盒设置页 |
| `feature/settings/SecurityPages.kt` | 13711 | 安全/保险库/语言设置页 |
| `feature/settings/SettingsComponents.kt` | 19857 | 设置通用组件 |
| `feature/settings/SettingsPages.kt` | 61196 | 各设置页集合 |
| `feature/settings/SettingsScreen.kt` | 27886 | 设置首页与页面分发 |
| `feature/settings/StartLocationPage.kt` | 8911 | 启动位置设置 |
| `feature/settings/SupportPage.kt` | 9708 | 支持与捐赠页 |
| `feature/settings/ToolbarPage.kt` | 19353 | 工具栏设置 |
| `feature/settings/ZoneEditor.kt` | 23032 | 工具栏分区拖放编辑 |

## 10. 数据、更新与捐赠（详见 `52`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/data/BackupLocations.kt` | 892 | 备份存放位置 |
| `core/data/PasswordStore.kt` | 2038 | 密码记忆存储 |
| `core/data/SettingsBackup.kt` | 4389 | 设置备份编解码 |
| `core/data/SettingsRepository.kt` | 48026 | 设置读写与 DataStore |
| `core/data/StartFolders.kt` | 1305 | 启动目录持久化 |
| `core/donate/Donation.kt` | 1366 | 捐赠钱包数据 |
| `core/update/UpdateInstaller.kt` | 656 | 更新包安装 |
| `core/update/UpdateRepository.kt` | 6893 | GitHub Release 检查与下载 |
| `feature/update/ReleaseNotes.kt` | 7127 | 更新说明语言切换与 Markdown |
| `feature/update/UpdatePage.kt` | 24492 | 更新页 |
| `feature/update/UpdateDialog.kt` | 5623 | 自动更新弹窗 |
| `feature/update/UpdateViewModel.kt` | 6768 | 更新状态 |

## 11. 归档（详见 `60`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/archive/ArchiveCreator.kt` | 21042 | 创建归档（格式/级别/密码/分卷） |
| `io/github/disbishxb/dshz/` | 130192 | vendored 纯 Java DSHZ 容器：头、帧、分卷、Reed–Solomon 恢复 |
| `core/archive/DshzArchive.kt` | 7662 | DSHZ 读写（zstd 块、xxh3 校验、中央目录） |
| `core/archive/ArchiveManager.kt` | 20087 | 解压、创建与冲突处理 |
| `core/archive/ArchiveReader.kt` | 10473 | 归档列表、读取与树 |
| `core/archive/ArchiveVolumes.kt` | 2008 | 分卷命名与识别 |
| `core/archive/RarArchive.kt` | 4723 | RAR 的 native 封装 |
| `core/archive/SevenZHeaderCrypto.kt` | 5261 | 7z 头加密 |
| `core/archive/SevenZKeys.kt` | 2566 | 7z 密钥派生与缓存 |
| `core/archive/ZipEditor.kt` | 4060 | zip 内增删改名 |
| `feature/archive/ArchiveScreen.kt` | 31392 | 归档界面 |
| `feature/archive/ArchiveViewModel.kt` | 24087 | 归档操作状态 |

## 12. DEX、十六进制与数据库（详见 `62`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/db/DatabaseEditor.kt` | 12947 | SQLite 表/行查询与编辑 |
| `feature/db/DbEditorScreen.kt` | 39778 | 数据库编辑界面 |
| `feature/db/DbViewModel.kt` | 15235 | 数据库编辑状态 |
| `core/dex/DexConvert.kt` | 10197 | smali/jar 转 dex |
| `core/dex/DexIndex.kt` | 4437 | DEX 类/方法索引 |
| `core/dex/DexSearch.kt` | 11689 | DEX 搜索 |
| `core/dex/DexTools.kt` | 11427 | 反编译/汇编等工具 |
| `core/dex/DexTree.kt` | 2852 | DEX 树模型 |
| `core/dex/JavaDecompiler.kt` | 5529 | Java 反编译 |
| `core/dex/SmaliAssembler.kt` | 5439 | smali 汇编 |
| `core/dex/SmaliOutline.kt` | 3819 | smali 大纲 |
| `core/dex/SmaliRefs.kt` | 5407 | smali 引用 |
| `core/dex/SmaliText.kt` | 5276 | smali 文本编辑辅助 |
| `core/hex/ByteSource.kt` | 3683 | 字节源接口 |
| `core/hex/ChannelByteSource.kt` | 1832 | 通道字节源 |
| `core/hex/ChunkedSearch.kt` | 2844 | 分块搜索 |
| `core/hex/HexCodec.kt` | 10413 | 十六进制编解码 |
| `core/hex/HexDocument.kt` | 5726 | 十六进制文档 |
| `feature/dex/DexScreen.kt` | 36310 | DEX 界面 |
| `feature/dex/DexViewModel.kt` | 23031 | DEX 状态 |
| `feature/hex/HexEditorScreen.kt` | 37266 | 十六进制编辑器 |
| `feature/hex/HexEditorViewModel.kt` | 15898 | 十六进制状态 |
| `feature/hex/HexWorkspace.kt` | 1227 | 十六进制编辑器多文件会话 |

## 13. PDF（详见 `65`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/pdf/PdfFile.kt` | 21487 | PDF 文档解析与对象访问 |
| `core/pdf/PdfFilters.kt` | 6593 | PDF 流滤镜 |
| `core/pdf/PdfLexer.kt` | 10384 | PDF 词法 |
| `core/pdf/PdfMerger.kt` | 10597 | PDF 合并 |
| `core/pdf/PdfObjects.kt` | 4518 | PDF 对象模型 |
| `core/pdf/PdfSecurity.kt` | 10758 | PDF 加密与权限 |
| `core/pdf/PdfWriter.kt` | 4725 | PDF 写入 |
| `core/pdf/view/DocLayout.kt` | 5109 | 文档布局 |
| `core/pdf/view/PdfDocument.kt` | 8540 | 渲染文档封装 |
| `core/pdf/view/PdfSearch.kt` | 7201 | 文本搜索 |
| `core/pdf/view/PdfTextLayout.kt` | 21773 | 文本布局与选择 |
| `core/pdf/view/Pdfium.kt` | 1674 | pdfium JNI |
| `core/pdf/view/ReaderMemory.kt` | 3051 | 阅读位置记忆 |
| `feature/pdf/PageImages.kt` | 6458 | 页面图片导出 |
| `feature/pdf/PdfReaderScreen.kt` | 44732 | 阅读器界面 |
| `feature/pdf/PdfReaderViewModel.kt` | 13029 | 阅读器状态 |
| `feature/pdf/ReaderActions.kt` | 4873 | 阅读器动作 |
| `feature/pdf/ReaderSheets.kt` | 24439 | 阅读器弹层 |
| `feature/pdf/ReaderViewport.kt` | 17536 | 阅读器视口 |

## 14. 媒体、图像与 NinePatch（详见 `68`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/image/PngChunks.kt` | 4397 | PNG 块解析 |
| `core/media/ApkIcons.kt` | 1646 | APK 图标加载器 |
| `core/media/AudioArtwork.kt` | 2845 | 音频内嵌封面读取与缓存 |
| `core/media/Lyrics.kt` | 5338 | LRC 歌词解析与加载 |
| `core/media/AudioTags.kt` | 7151 | 音频标签读取与写入 |
| `core/media/BundleIconLoader.kt` | 1347 | 图标包加载 |
| `core/media/FontInfo.kt` | 4575 | 字体信息 |
| `core/media/FontLibrary.kt` | 1812 | 字体库导入与删除 |
| `core/media/ImageZoom.kt` | 3512 | 图片缩放 |
| `core/media/MediaFiles.kt` | 2674 | 媒体文件判断与可读性 |
| `core/media/MediaSiblings.kt` | 1217 | 同目录媒体 |
| `core/ninepatch/NinePatch.kt` | 13150 | NinePatch 解析与渲染 |
| `feature/media/FontViewerScreen.kt` | 10298 | 字体查看 |
| `feature/media/FontsScreen.kt` | 10779 | 字体管理页面 |
| `feature/media/ImageViewerScreen.kt` | 15051 | 图片查看 |
| `feature/media/MusicPlayerSheet.kt` | 18317 | 音乐播放弹层 |
| `feature/media/AudioTagsViewModel.kt` | 4569 | 音频标签编辑状态 |
| `feature/media/AudioTagsScreen.kt` | 12150 | 音频标签编辑界面 |
| `feature/media/MediaNotification.kt` | 2509 | 本地视频播放的常驻通知 |
| `feature/media/PlaybackService.kt` | 2569 | 媒体播放服务 |
| `feature/media/SystemBars.kt` | 925 | 系统栏控制 |
| `feature/media/VideoPlayerScreen.kt` | 11475 | 视频播放 |
| `feature/ninepatch/NinePatchScreen.kt` | 21273 | NinePatch 编辑界面 |
| `feature/ninepatch/NinePatchViewModel.kt` | 9484 | NinePatch 状态 |

## 15. root 与 Termux（详见 `70`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/root/RootCommands.kt` | 1376 | root 命令 |
| `core/root/RootFileAccess.kt` | 2153 | root 文件访问 |
| `core/root/RootManager.kt` | 8817 | root 授权与状态 |
| `core/root/RootPaths.kt` | 525 | root 路径常量 |
| `core/root/RootPosixApi.kt` | 1411 | root POSIX |
| `core/root/RootShell.kt` | 3591 | root shell 目录列表回退 |
| `core/root/StrataRootService.kt` | 320 | root 服务 |
| `core/shizuku/ShizukuFsService.kt` | 635 | Shizuku 文件服务 |
| `core/shizuku/ShizukuManager.kt` | 5898 | Shizuku 管理 |
| `core/termux/CommandFavoriteRepository.kt` | 2864 | 命令收藏存储 |
| `core/termux/RunCommands.kt` | 5899 | 运行命令 |
| `core/termux/TermuxApi.kt` | 5519 | Termux API |
| `core/termux/TermuxBridge.kt` | 5760 | Termux 桥 |
| `core/termux/TermuxLanguages.kt` | 11273 | 语言包管理 |
| `core/termux/TermuxProjects.kt` | 7053 | Termux 项目 |
| `core/termux/TermuxSession.kt` | 13087 | Termux 会话 |
| `core/termux/TermuxSsh.kt` | 1316 | SSH |
| `feature/termux/CommandRunnerScreen.kt` | 28834 | 命令运行器界面 |
| `feature/termux/LanguagesScreen.kt` | 6476 | 语言包界面 |
| `feature/termux/NewProjectSheet.kt` | 8286 | 新项目弹层 |
| `feature/termux/TermuxUi.kt` | 29506 | Termux 界面 |
| `feature/termux/TermuxViewModel.kt` | 4132 | Termux 状态 |

## 16. 插件与局域网分享（详见 `72`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/plugin/PluginActions.kt` | 5044 | 插件打开处理与卸载操作 |
| `core/plugin/PluginContext.kt` | 2071 | 插件文本覆写上下文 |
| `core/plugin/PluginFiles.kt` | 1327 | 插件文件 |
| `core/plugin/PluginManifest.kt` | 9273 | 插件清单与配置模型 |
| `core/plugin/PluginPins.kt` | 1518 | pin 管理 |
| `core/plugin/PluginProtocol.kt` | 3698 | 插件协议 |
| `core/plugin/PluginRuntime.kt` | 22933 | 插件运行时覆写、代码加载与宿主能力 |
| `core/plugin/PluginShare.kt` | 2175 | 插件分享/FileProvider |
| `core/plugin/PluginSignature.kt` | 5239 | Ed25519 插件签名校验 |
| `core/plugin/PluginStore.kt` | 20839 | 插件包存储与安装 |
| `core/plugin/Plugins.kt` | 4742 | 插件发现与信任 |
| `plugin/api/PluginApi.kt` | 3448 | 代码插件 API |
| `core/share/LanFtpServer.kt` | 3461 | 局域网 FTP |
| `core/share/LanGuards.kt` | 1955 | 访问守卫 |
| `feature/share/DeviceName.kt` | 2600 | 局域网设备名 |
| `feature/share/TransferService.kt` | 7591 | 快传会话与前台服务 |
| `feature/share/TransferWindow.kt` | 7253 | 快传悬浮窗 |
| `core/share/QuickTransfer.kt` | 10274 | 局域网文件快传 |
| `core/share/LanHttpServer.kt` | 13842 | 局域网 HTTP |
| `core/share/ShareFs.kt` | 6645 | 共享文件视图 |
| `feature/plugin/PluginPackageSheet.kt` | 14245 | 插件包安装弹层 |
| `feature/plugin/PluginRunViewModel.kt` | 7508 | 插件运行状态 |
| `feature/plugin/PluginRunner.kt` | 11861 | 插件运行器 |
| `feature/plugin/PluginScreenHost.kt` | 2383 | 插件界面宿主 |
| `feature/plugin/PluginSplash.kt` | 4274 | 插件开屏覆盖层 |
| `feature/plugin/PluginsScreen.kt` | 17389 | 插件管理界面 |
| `feature/share/ShareScreen.kt` | 15748 | 分享界面与文件快传入口 |
| `feature/share/TransferSources.kt` | 12869 | 快传来源菜单、应用多选与临时文件准备 |
| `feature/share/QuickTransferScreen.kt` | 22512 | 文件快传界面：附近设备、手动 IP、多选文件、接收确认与进度 |
| `feature/share/ShareService.kt` | 12044 | 分享服务 |

## 17. 编辑器、语法与 Markdown（详见 `80`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/markdown/MarkdownHtml.kt` | 22919 | Markdown 转 HTML，带源码行号映射 |
| `core/markdown/MarkdownLinks.kt` | 2909 | Markdown 链接解析 |
| `core/markdown/MarkdownOutline.kt` | 1275 | Markdown 大纲 |
| `core/text/EditTracker.kt` | 1403 | 编辑跟踪 |
| `core/text/GrammarCatalog.kt` | 4612 | 语法目录 |
| `core/text/MtsxLanguages.kt` | 1407 | 按文件与选择器查找 MT 语法 |
| `core/text/mtsx/MtsxCatalog.kt` | 5578 | 两趟读取 .mtsx 资源并转成 TextMate 语法 |
| `core/text/mtsx/MtsxGrammar.kt` | 32005 | 语法模型、include 与 define 展开 |
| `core/text/mtsx/MtsxParser.kt` | 17727 | .mtsx DSL 解析器 |
| `core/text/mtsx/MtsxTextMate.kt` | 7442 | MT 样式与规则转 TextMate JSON 与主题色 |
| `core/text/StgxIconLoader.kt` | 1246 | STGX 图标加载 |
| `core/text/StgxIcons.kt` | 3011 | STGX 图标 |
| `core/text/StgxParser.kt` | 4569 | STGX 解析 |
| `core/text/StgxRegistry.kt` | 5182 | STGX 注册表 |
| `core/text/TextEncoding.kt` | 9805 | 编码检测与转换 |
| `core/text/TextPager.kt` | 5594 | 文本分页 |
| `core/text/UrlShortcut.kt` | 1380 | .url 内部网址解析 |
| `feature/editor/CodeEditorView.kt` | 1920 | 代码编辑视图 |
| `feature/editor/EditorColors.kt` | 4410 | 编辑器配色 |
| `feature/editor/EditorController.kt` | 12216 | 编辑器控制器 |
| `feature/editor/EditorWorkspace.kt` | 1500 | 文本编辑器多文件会话 |
| `feature/editor/TextEditorScreen.kt` | 63977 | 编辑界面 |
| `feature/editor/TextEditorViewModel.kt` | 23124 | 编辑状态 |
| `feature/editor/TextMateEngine.kt` | 9371 | TextMate 语法与主题 |
| `feature/grammar/GrammarScreen.kt` | 30616 | 语法管理页 |
| `feature/markdown/HtmlPreviewScreen.kt` | 5284 | HTML 文档预览页 |
| `feature/markdown/MarkdownScreen.kt` | 13749 | Markdown 查看 |
| `feature/markdown/MarkdownViewModel.kt` | 2869 | Markdown 状态 |
| `feature/markdown/PreviewWebView.kt` | 13305 | 承载预览的 WebView，响应资源与本地文件 |

## 18. 保险库与回收站（详见 `90`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/trash/RecycleBin.kt` | 7173 | 回收站移入/还原/清理 |
| `core/vault/Vault.kt` | 1437 | 保险库单例入口 |
| `core/vault/VaultCipher.kt` | 6971 | 保险库分块加解密 |
| `core/vault/VaultFileSystem.kt` | 1442 | 保险库远端文件系统 |
| `core/vault/VaultModel.kt` | 1727 | 保险库模型与异常 |
| `core/vault/VaultStore.kt` | 19305 | 保险库创建/解锁/读写/锁定 |
| `core/vault/VaultTransfers.kt` | 8501 | 保险库导入与还原 |
| `feature/trash/RecycleBinScreen.kt` | 12146 | 回收站界面 |
| `feature/trash/RecycleBinViewModel.kt` | 4399 | 回收站状态 |
| `feature/vault/VaultAccess.kt` | 5828 | 保险库创建/解锁/生物识别 |
| `feature/vault/VaultDialogs.kt` | 15853 | 保险库对话框 |

## 19. native 与构建资源（详见 `A0`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/nativebridge/NativeBridge.kt` | 4180 | JNI 门面 |
| `core/nativebridge/RarSink.kt` | 210 | RAR 流回调接口 |
| `native/src/lib.rs` | 14677 | Rust 入口与 JNI 总表 |
| `native/src/crypt.rs` | 6177 | Argon2id 与 XChaCha20-Poly1305 |
| `native/src/hexio.rs` | 8388 | 文件区间读写与搜索 |
| `native/src/rar.rs` | 12473 | unrar 封装 |
| `native/src/pdfium.rs` | 36403 | pdfium FFI |
| `native/build.rs` | 498 | Android 链接参数 |
| `native/Cargo.toml` | 682 | Rust 依赖与 release 配置 |
| `native/Cargo.lock` | 16088 | 依赖锁定 |
| `native/build.sh` | 694 | 交叉编译脚本 |
| `native/fetch-pdfium.sh` | 1933 | 下载并校验 pdfium |
| `build.gradle.kts` | 176 | 根构建脚本 |
| `settings.gradle.kts` | 734 | 模块与仓库 |
| `gradle.properties` | 402 | 构建属性与版本号 |
| `local.properties` | 26 | 本机 SDK 路径 |
| `gradle/libs.versions.toml` | 10964 | 版本目录 |
| `app/build.gradle.kts` | 10649 | 应用构建、签名与依赖 |
| `app/proguard-rules.pro` | 3284 | R8 保留规则 |
| `app/proguard-minified-test.pro` | 373 | 混淆测试规则 |
| `app/src/main/AndroidManifest.xml` | 14960 | Manifest 与组件声明 |
| `app/src/main/aidl/dev/cluvex/strata/core/shizuku/IShizukuFileService.aidl` | 179 | Shizuku 文件服务接口 |
| `app/src/main/res/` | 见 A0 | 文案、颜色、图标、插画、音效与 XML |
| `app/src/main/assets/` | 见 A0 | TextMate 语法（104）与许可证（22） |
| `app/src/main/jniLibs/` | 见 A0 | 每 ABI 的 native 与 pdfium 库 |
| `.github/workflows/build.yml` | 5317 | CI 构建与签名 |

## 20. 文件 API、任务与 SO 编辑器（详见 `95`）
| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/api/ApiFileOps.kt` | 11314 | 文件 API 的操作执行器：列表、读写、增删与复制移动 |
| `core/api/ApiPermissionBroker.kt` | 1173 | API 请求弹窗的等待与结果转交 |
| `core/api/StrataApiProvider.kt` | 4730 | 导出的 ContentProvider，鉴权、总开关与按应用策略 |
| `core/elf/ElfParser.kt` | 14655 | ELF 文件头、节区、符号与字符串解析 |
| `core/task/TaskNotifier.kt` | 6669 | 文件任务的前台通知与取消广播接收 |
| `core/text/Base64Tool.kt` | 913 | Base64 文件名识别与编解码 |
| `core/update/UpdateDownloader.kt` | 6801 | 更新包单流断点续传下载器 |
| `feature/api/ApiPermissionActivity.kt` | 1705 | API 请求弹窗 Activity |
| `feature/explorer/components/Base64Dialog.kt` | 4489 | Base64 结果弹窗，支持复制与保存 |
| `feature/settings/ApiPage.kt` | 31300 | 设置中的文件 API 页：开关、权限、示例与按应用策略 |
| `feature/so/SoEditorScreen.kt` | 17590 | SO 编辑器界面（仅仿照 MT 界面） |
| `feature/so/SoEditorViewModel.kt` | 2535 | SO 文件加载与受限目录复制 |
| `feature/update/UpdateHistoryPage.kt` | 4787 | 设置中的更新历史页 |
| `feature/update/UpdateHistoryViewModel.kt` | 1529 | 更新历史列表加载状态 |

## 21. v2.2.0 新增模块

> 新增媒体、归档、任务、插件、API 与 CHM 模块的路由入口；工具与界面分别见 `68`、`60`、`72`、`95`、`A0`。

| 路径 | 字节 | 职责 |
|---|---:|---|
| `core/media/FfmpegCommands.kt` | 13096 | FFmpeg 参数构建、格式/滤镜/裁剪/拼接命令 |
| `core/media/FfmpegEngine.kt` | 3116 | FFmpegKit 执行、取消与 FFprobe 封装（带 ABI 检查） |
| `feature/ffmpeg/FfmpegScreen.kt` | 21958 | FFmpeg 媒体处理界面 |
| `feature/ffmpeg/FfmpegViewModel.kt` | 7362 | FFmpeg 媒体物化、命令执行与探测状态 |
| `feature/chm/ChmReaderScreen.kt` | 13223 | CHM 阅读器界面与 WebView 资源拦截 |
| `feature/chm/ChmReaderViewModel.kt` | 9029 | CHM 文件打开、目录解析与条目读取 |
| `core/archive/GshzArchive.kt` | 2478 | GSHZ 归档列表与解压桥接 |
| `core/archive/ChmArchive.kt` | 3840 | CHM 归档列表/解压桥接，供压缩预览器与长按操作使用 |
| `core/task/TaskBoard.kt` | 3703 | 归档等外部 ViewModel 的共享任务面板 |
| `core/task/TaskState.kt` | 963 | 任务状态模型与进度折算 |
| `core/plugin/PluginIconLoader.kt` | 3258 | 从 .strp 包读取内置图标 |
| `feature/api/ApiPermissionUi.kt` | 8638 | API 授权浮层卡片与界面构建 |
| `io/github/disbishxb/gshz/` | 260279 | vendored 官方 GSHZ 1.0 索引归档库，内置 Zstd 编解码；应用只使用索引格式 |
| `org/jchmlib/` | 125863 | vendored 纯 Java CHM(ITSF/LZX) 解析库；合法 UTF-8 优先于 LCID 回退编码 |
