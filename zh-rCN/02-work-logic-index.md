# 工作逻辑索引

> 按“想弄明白什么”查：先找到主题，再去对应分册读该文件的条目。表内只给定位，流程在分册里。

## 1. 启动、外壳与全局环境
| 主题 | 去哪 |
|---|---|
| 进程初始化、全局单例、Coil 图片加载器 | `10` · `StrataApp.kt` |
| 首帧设置读取、外部意图（VIEW/EDIT/SEND 与别名模式）、锁屏门、Splash 叠加 | `10` · `MainActivity.kt`、`Incoming.kt` |
| 路由栈、页面转场、页面装配、统一弹层 | `10` · `AppShell.kt`、`RouteStack.kt` |
| 返回键与抽屉开合 | `10` · `AppShell.kt` |
| 抽屉内容、存储用量、快捷目录、插件快捷方式 | `10` · `StrataDrawer.kt` |
| 抽屉盒（收纳/放回） | `10` · `DrawerBoxScreen.kt`；`50` · `DrawerBoxPage.kt` |
| 主题生成、配色、圆角、文字缩放、动态效果 | `10` · `Theme.kt`、`KindColors.kt`、`Shape.kt`、`Type.kt` |
| 表现力插画、对话框、菜单、形状变形 | `10` · `ui/expressive/` |
| 应用锁状态机与锁屏 | `10` · `AppLock.kt`、`AppLockPolicy.kt`、`LockScreen.kt`、`DeviceAuth.kt` |
| 保险库生物识别密钥 | `10` · `VaultKeystore.kt`；`90` · `VaultAccess.kt` |
| 语言切换与全局字符串源 | `10` · `AppLocales.kt`；`15` · `L10n.kt`、`AppLanguage.kt` |
| 界面音效选择与播放 | `10` · `UiSound.kt`、`SoundPoolDevice.kt` |
| 权限申请与存储访问 | `15` · `StorageAccess.kt` |
| 打开方式决策与“用其他应用打开” | `15` · `Opener.kt`、`OpenDefaults.kt`、`OpenWithDialog.kt` |

## 2. 浏览与文件工具
| 主题 | 去哪 |
|---|---|
| 浏览器屏幕布局、手势、菜单 | `20` · `ExplorerScreen.kt` |
| 单/双/三窗格状态、目录加载、操作队列、任务与剪贴板 | `20` · `ExplorerViewModel.kt`、`ExplorerState.kt` |
| 文件行、单栏、底栏、动作面板、各类对话框 | `22` · `components/` |
| 拖拽状态、拖影与落点 | `22` · `dnd/` |
| 文件选取器（返回结果、保存、覆盖确认） | `25` · `PickerContract.kt`、`PickerActivity.kt`、`PickerBridgeActivity.kt`、`PickerScreen.kt` |
| 搜索（查询、遍历、结果打开） | `25` · `SearchQuery.kt`、`SearchEngine.kt`、`SearchScreen.kt`、`SearchViewModel.kt` |
| 文件比较 | `25` · `FileCompare.kt`、`CompareScreen.kt`、`CompareViewModel.kt` |
| 文件列表导出 | `25` · `FileListExport.kt`、`ExportListDialog.kt` |
| 属性面板（大小、权限、哈希、时间） | `25` · `PropertiesSheet.kt`、`PropertiesViewModel.kt` |
| 批量重命名 | `25` · `BatchRename.kt` 等；`22` · `BatchRenameDialog.kt` |
| 文件分割/合并 | `25` · `FileSplitter.kt`；`22` · `ToolDialogs.kt` |
| 文件加密/解密 | `25` · `FileCipher.kt`；`22` · `EncryptDialog` |
| 书签 | `25` · `Bookmarks.kt`、`BookmarkRepository.kt` |
| 校验和 | `25` · `Checksums.kt`；`22` · `ChecksumDialog.kt` |

## 3. 文件系统、远程与网络
| 主题 | 去哪 |
|---|---|
| 本地/root/SAF 文件访问抽象 | `30` · `FileAccess.kt`、`FileOperations.kt`、`DirectoryLister.kt` |
| 复制/移动/删除/建链、冲突与分割通道 | `30` · `FileOperations.kt`、`SplitChannel.kt`、`DropRules.kt` |
| 远程协议（FTP/SFTP/SMB/WebDAV/SAF） | `30` · `core/remote/` |
| 远程会话与传输进度 | `30` · `RemoteSessions.kt`、`RemoteTransfers.kt` |
| 远程管理界面 | `30` · `RemoteScreen.kt`、`RemoteViewModel.kt` |
| 网络工具（DNS、HTTP、端口扫描、Whois、TLS 等） | `30` · `core/net/`（当前没有界面调用方） |

## 4. APK、应用与资源
| 主题 | 去哪 |
|---|---|
| APK 信息读取、加固检测、图标提取/启动 | `40` · `ApkManifestInfo.kt`、`ProtectionDetector.kt`、`ApkIconExtractor.kt`、`AppIntents.kt` |
| 签名/验签、v1–v4、密钥库解析 | `40` · `ApkSigning.kt`、`ApkSignatureInspector.kt`、`KeystoreFile.kt`、`JksFormat.kt` |
| 克隆（改包名、图标、名称） | `40` · `ApkCloner.kt`、`CloneIcon*.kt` |
| split/APKS/XAPK 识别与选择 | `40` · `SplitBundle.kt` |
| 安装后端（root/Shizuku/Dhizuku/Session/第三方） | `40` · `install/InstallBackend.kt`、`ApkInstaller.kt` |
| APK 对话框、签名对话框、split 安装 | `40` · `feature/apk/` |
| 应用列表、筛选、提取、控制 | `45` · `AppsScreen.kt`、`AppsViewModel.kt`、`AppControlBridge.kt` |
| 签名密钥管理界面 | `45` · `feature/keys/` |
| ARSC/AXML 解析与编辑 | `45` · `core/res/`、`feature/arsc/` |
| 构建进度与日志 | `45` · `core/build/`、`feature/build/` |

## 5. 设置与数据
| 主题 | 去哪 |
|---|---|
| 设置首页、页面分发 | `50` · `SettingsScreen.kt` |
| 贡献者展示（蜂巢头像墙、拖动缩放、聚焦信息条与全屏） | `50` · `ContributorsSection.kt`、`ContributorWallCanvas.kt`、`ContributorWallGeometry.kt`、`ContributorWallMotion.kt`、`ContributorWallEdgeFade.kt` |
| 各组设置页 | `50` · `SettingsPages.kt`、`AppearancePage.kt`、`SecurityPages.kt`、`SupportPage.kt`、`StartLocationPage.kt` |
| 工具栏排序与分区拖放 | `50` · `ToolbarPage.kt`、`ZoneEditor.kt` |
| 设置项组件 | `50` · `SettingsComponents.kt` |
| 设置持久化、默认值、备份导入导出 | `52` · `SettingsRepository.kt`、`SettingsBackup.kt`、`BackupLocations.kt` |
| 启动目录、密码记忆 | `52` · `StartFolders.kt`、`PasswordStore.kt` |
| 更新检查、下载与安装 | `52` · `UpdateRepository.kt`、`UpdateInstaller.kt`、`feature/update/` |
| 捐赠数据与钱包标签 | `52` · `Donation.kt` |

## 6. 归档、DEX、PDF、媒体与文本
| 主题 | 去哪 |
|---|---|
| 归档格式、压缩级别、密码、分卷 | `60` · `ArchiveCreator.kt`、`ArchiveVolumes.kt` |
| 归档读取、解压、冲突处理 | `60` · `ArchiveReader.kt`、`ArchiveManager.kt`、`RarArchive.kt` |
| 7z 头加密与密钥缓存 | `60` · `SevenZHeaderCrypto.kt`、`SevenZKeys.kt` |
| Zip 内增删改名 | `60` · `ZipEditor.kt` |
| 归档界面 | `60` · `ArchiveScreen.kt`、`ArchiveViewModel.kt` |
| DEX 索引、搜索、树、转换 | `62` · `DexIndex.kt`、`DexSearch.kt`、`DexTree.kt`、`DexConvert.kt` |
| 反编译、smali 汇编/大纲/引用 | `62` · `JavaDecompiler.kt`、`Smali*.kt`、`DexTools.kt` |
| DEX 界面 | `62` · `DexScreen.kt`、`DexViewModel.kt` |
| 十六进制文档、编解码、分块搜索 | `62` · `core/hex/` |
| 十六进制编辑器 | `62` · `HexEditorScreen.kt`、`HexEditorViewModel.kt` |
| PDF 解析、滤镜、写入、合并、加密 | `65` · `core/pdf/` |
| pdfium 渲染与文本布局 | `65` · `core/pdf/view/` |
| PDF 阅读器交互 | `65` · `feature/pdf/` |
| 图片/视频/音频/字体查看 | `68` · `feature/media/`、`core/media/` |
| PNG 块与 NinePatch | `68` · `PngChunks.kt`、`core/ninepatch/`、`NinePatchScreen.kt` |

## 7. root、Termux、插件、分享与编辑器
| 主题 | 去哪 |
|---|---|
| root 授权、命令、文件访问 | `70` · `core/root/` |
| Shizuku 管理与文件服务 | `70` · `core/shizuku/` |
| Termux 会话、API、桥、运行命令 | `70` · `core/termux/` |
| Termux 界面、命令运行器、项目、语言包 | `70` · `feature/termux/` |
| 插件清单、运行时、存储、安装、运行 | `72` · `core/plugin/`、`feature/plugin/` |
| 插件内置文件选取器、任务与通知权限 | `72` · `PluginApi.kt`、`PluginRuntime.kt`；`10` · `AppShell.kt` |
| 局域网设备名 | `72` · `feature/share/DeviceName.kt` |
| 快传会话与前台服务 | `72` · `feature/share/TransferService.kt` |
| 快传悬浮窗 | `72` · `feature/share/TransferWindow.kt` |
| 局域网文件快传 | `72` · `core/share/QuickTransfer.kt`、`feature/share/QuickTransferScreen.kt`、`feature/share/TransferSources.kt`、`feature/share/ShareScreen.kt` |
| 局域网 FTP/HTTP 分享 | `72` · `core/share/`、`feature/share/` |
| 编辑器加载、分页、编码、保存 | `80` · `feature/editor/`、`core/text/TextPager.kt`、`TextEncoding.kt` |
| TextMate 语法/主题、语法管理 | `80` · `TextMateEngine.kt`、`GrammarCatalog.kt`、`GrammarScreen.kt` |
| STGX 语法格式与图标 | `80` · `core/text/Stgx*.kt` |
| Markdown 查看、大纲与链接 | `80` · `core/markdown/`、`feature/markdown/` |

## 8. 保险库、回收站与原生
| 主题 | 去哪 |
|---|---|
| 保险库创建/解锁/锁定/销毁 | `90` · `Vault.kt`、`VaultStore.kt`、`VaultAccess.kt` |
| 保险库分块加密、索引与密钥包装 | `90` · `VaultCipher.kt`、`VaultModel.kt` |
| 保险库文件系统与导入/还原 | `90` · `VaultFileSystem.kt`、`VaultTransfers.kt` |
| 保险库对话框 | `90` · `VaultDialogs.kt` |
| 回收站移入/还原/清理 | `90` · `RecycleBin.kt`、`RecycleBinScreen.kt`、`RecycleBinViewModel.kt` |
| native JNI 表、Rust 模块 | `A0` · `native/src/`、`core/nativebridge/` |
| Gradle、Manifest、资源与 CI | `A0` · 构建配置、`AndroidManifest.xml`、`res/`、`assets/` |
## 9. 文件 API、任务与 SO 编辑器
| 主题 | 去哪 |
|---|---|
| 文件 API 与按应用授权 | `95` · `StrataApiProvider.kt`、`ApiFileOps.kt`、`ApiPermissionBroker.kt`、`ApiPermissionActivity.kt`、`ApiPage.kt` |
| 任务通知与取消 | `95` · `TaskNotifier.kt`；`20` · `ExplorerViewModel.kt` |
| 更新下载续传与更新历史 | `95` · `UpdateDownloader.kt`、`UpdateHistoryPage.kt`；`52` · `UpdateViewModel.kt` |
| Base64 | `95` · `Base64Tool.kt`、`Base64Dialog.kt`；`20` · `ExplorerViewModel.kt`、`ExplorerScreen.kt` |
| SO 编辑器（仅仿照界面） | `95` · `ElfParser.kt`、`SoEditorScreen.kt`、`SoEditorViewModel.kt` |
## 新增流程（v2.2.0）

| 功能 | 去向 |
|---|---|
| FFmpeg 媒体处理 | `68` · `FfmpegCommands.kt`、`FfmpegEngine.kt`、`FfmpegScreen.kt`、`FfmpegViewModel.kt` |
| CHM 阅读与归档浏览 | `68` · `ChmReaderScreen.kt`、`ChmReaderViewModel.kt`、`org/jchmlib/`；`60` · `ChmArchive.kt` |
| GSHZ 压缩/解压 | `60` · `GshzArchive.kt`、`ArchiveCreator.kt`、`ArchiveManager.kt`、`io/github/disbishxb/gshz/` |
| 归档任务面板 | `95` · `TaskBoard.kt`、`TaskState.kt`、`ArchiveViewModel.kt` |
| 插件内置图标与预览 | `72` · `PluginIconLoader.kt`、`PluginStore.kt`、`PluginManifest.kt` |
| API 授权浮层与 ROM 权限 | `95` · `ApiPermissionUi.kt`、`ApiPermissionActivity.kt` |
| 媒体播放通知 | `68` · `MediaNotification.kt`、`VideoPlayerScreen.kt` |

## 新增流程（v2.3.0）

| 功能 | 去向 |
|---|---|
| 音乐歌词与 LRC 解析 | `68` · `MusicPlayerSheet.kt`、`core/media/Lyrics.kt` |
| 音频封面回退与标签读写 | `68` · `AudioArtwork.kt`、`core/media/AudioTags.kt` |
| 音频标签编辑界面 | `68` · `feature/media/AudioTagsScreen.kt`、`AudioTagsViewModel.kt` |
| 文本编辑器多文件/最小化 | `80` · `EditorWorkspace.kt`、`TextEditorScreen.kt` |
| 十六进制编辑器多文件 | `80` · `HexWorkspace.kt`、`HexEditorScreen.kt` |
| 字体预览、导入与字体库 | `68` · `FontViewerScreen.kt`、`core/media/FontLibrary.kt`、`feature/media/FontsScreen.kt` |
| 桌面快捷方式 | `22` · `ItemActionSheet.kt`；`15` · `core/util/Shortcuts.kt`；`10` · `MainActivity.kt` |
| 快速删除（极速模式） | `22` · `ExplorerDialogs.kt`；`20` · `ExplorerViewModel.kt`、`ExplorerScreen.kt` |
| .url 内部网址分享 | `10` · `AppShell.kt`；`80` · `core/text/UrlShortcut.kt` |
| 自定义 su 命令 | `50`/`52` · 设置；`70` · `RootManager.kt` |
| 数据库结构与筛选界面 | `62` · `DatabaseEditor.kt`、`DbViewModel.kt`、`DbEditorScreen.kt` |
