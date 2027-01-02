# Work-Logic Index

> Look up what you want to understand, then read the file's entry in the listed volume. This table locates; the volume explains the flow.

## 1. Startup, shell and global environment
| Topic | Where |
|---|---|
| Process init, global singletons, Coil image loader | `10` · `StrataApp.kt` |
| First-frame settings, external intents (VIEW/EDIT/SEND and alias modes), lock gate, splash overlay | `10` · `MainActivity.kt`, `Incoming.kt` |
| Route stack, transitions, screen assembly, shared dialogs | `10` · `AppShell.kt`, `RouteStack.kt` |
| Back handling and drawer open/close | `10` · `AppShell.kt` |
| Drawer content, storage usage, shortcut folders, plugin shortcuts | `10` · `StrataDrawer.kt` |
| Drawer box (stow/release) | `10` · `DrawerBoxScreen.kt`; `50` · `DrawerBoxPage.kt` |
| Theme generation, colors, corners, text scale, motion | `10` · `Theme.kt`, `KindColors.kt`, `Shape.kt`, `Type.kt` |
| Expressive art, dialogs, menus, shape morphing | `10` · `ui/expressive/` |
| App-lock state machine and lock screen | `10` · `AppLock.kt`, `AppLockPolicy.kt`, `LockScreen.kt`, `DeviceAuth.kt` |
| Vault biometric key | `10` · `VaultKeystore.kt`; `90` · `VaultAccess.kt` |
| Language switching and the global string source | `10` · `AppLocales.kt`; `15` · `L10n.kt`, `AppLanguage.kt` |
| UI sound selection and playback | `10` · `UiSound.kt`, `SoundPoolDevice.kt` |
| Permission request and storage access | `15` · `StorageAccess.kt` |
| Open-with decision and the open-with dialog | `15` · `Opener.kt`, `OpenDefaults.kt`, `OpenWithDialog.kt` |

## 2. Browsing and file tools
| Topic | Where |
|---|---|
| Explorer screen layout, gestures, menus | `20` · `ExplorerScreen.kt` |
| Pane state (single/dual/triple), directory loading, operation queue, tasks and clipboard | `20` · `ExplorerViewModel.kt`, `ExplorerState.kt` |
| File rows, panes, bottom bar, action sheet, dialogs | `22` · `components/` |
| Drag state, drag layer and drop visuals | `22` · `dnd/` |
| File picker (result delivery, save, overwrite confirmation) | `25` · `PickerContract.kt`, `PickerActivity.kt`, `PickerBridgeActivity.kt`, `PickerScreen.kt` |
| Search (query, traversal, opening results) | `25` · `SearchQuery.kt`, `SearchEngine.kt`, `SearchScreen.kt`, `SearchViewModel.kt` |
| File comparison | `25` · `FileCompare.kt`, `CompareScreen.kt`, `CompareViewModel.kt` |
| File-list export | `25` · `FileListExport.kt`, `ExportListDialog.kt` |
| Properties sheet (size, permissions, hashes, times) | `25` · `PropertiesSheet.kt`, `PropertiesViewModel.kt` |
| Batch rename | `25` · `BatchRename.kt` etc.; `22` · `BatchRenameDialog.kt` |
| File split/merge | `25` · `FileSplitter.kt`; `22` · `ToolDialogs.kt` |
| File encrypt/decrypt | `25` · `FileCipher.kt`; `22` · `EncryptDialog` |
| Bookmarks | `25` · `Bookmarks.kt`, `BookmarkRepository.kt` |
| Checksums | `25` · `Checksums.kt`; `22` · `ChecksumDialog.kt` |

## 3. Filesystem, remote and network
| Topic | Where |
|---|---|
| Local/root/SAF access abstraction | `30` · `FileAccess.kt`, `FileOperations.kt`, `DirectoryLister.kt` |
| Copy/move/delete/link, conflict handling, split channel | `30` · `FileOperations.kt`, `SplitChannel.kt`, `DropRules.kt` |
| Remote protocols (FTP/SFTP/SMB/WebDAV/SAF) | `30` · `core/remote/` |
| Remote sessions and transfer progress | `30` · `RemoteSessions.kt`, `RemoteTransfers.kt` |
| Remote management UI | `30` · `RemoteScreen.kt`, `RemoteViewModel.kt` |
| Network tools (DNS, HTTP, port scan, Whois, TLS, etc.) | `30` · `core/net/` (no UI caller at present) |

## 4. APK, apps and resources
| Topic | Where |
|---|---|
| APK info, protection detection, icon extraction/launch | `40` · `ApkManifestInfo.kt`, `ProtectionDetector.kt`, `ApkIconExtractor.kt`, `AppIntents.kt` |
| Signing/verification, v1–v4, keystore parsing | `40` · `ApkSigning.kt`, `ApkSignatureInspector.kt`, `KeystoreFile.kt`, `JksFormat.kt` |
| Cloning (package name, icon, label) | `40` · `ApkCloner.kt`, `CloneIcon*.kt` |
| split/APKS/XAPK detection and selection | `40` · `SplitBundle.kt` |
| Install backends (root/Shizuku/Dhizuku/Session/third-party) | `40` · `install/InstallBackend.kt`, `ApkInstaller.kt` |
| APK dialog, signing dialog, split install | `40` · `feature/apk/` |
| App list, filter, extract, control | `45` · `AppsScreen.kt`, `AppsViewModel.kt`, `AppControlBridge.kt` |
| Signing-key UI | `45` · `feature/keys/` |
| ARSC/AXML parsing and editing | `45` · `core/res/`, `feature/arsc/` |
| Build progress and logs | `45` · `core/build/`, `feature/build/` |

## 5. Settings and data
| Topic | Where |
|---|---|
| Settings home and page dispatch | `50` · `SettingsScreen.kt` |
| Contributor display (honeycomb wall, pan/zoom, focus pill and fullscreen) | `50` · `ContributorsSection.kt`, `ContributorWallCanvas.kt`, `ContributorWallGeometry.kt`, `ContributorWallMotion.kt`, `ContributorWallEdgeFade.kt` |
| Settings pages | `50` · `SettingsPages.kt`, `AppearancePage.kt`, `SecurityPages.kt`, `SupportPage.kt`, `StartLocationPage.kt` |
| Toolbar ordering and zone drag | `50` · `ToolbarPage.kt`, `ZoneEditor.kt` |
| Setting components | `50` · `SettingsComponents.kt` |
| Settings persistence, defaults, backup import/export | `52` · `SettingsRepository.kt`, `SettingsBackup.kt`, `BackupLocations.kt` |
| Start folders, password memory | `52` · `StartFolders.kt`, `PasswordStore.kt` |
| Update check, download and install | `52` · `UpdateRepository.kt`, `UpdateInstaller.kt`, `feature/update/` |
| Donation data and wallet labels | `52` · `Donation.kt` |

## 6. Archives, DEX, PDF, media and text
| Topic | Where |
|---|---|
| Archive formats, levels, passwords, split volumes | `60` · `ArchiveCreator.kt`, `ArchiveVolumes.kt` |
| Archive reading, extraction, conflicts | `60` · `ArchiveReader.kt`, `ArchiveManager.kt`, `RarArchive.kt` |
| 7z header encryption and key cache | `60` · `SevenZHeaderCrypto.kt`, `SevenZKeys.kt` |
| Add/delete/rename inside a zip | `60` · `ZipEditor.kt` |
| Archive UI | `60` · `ArchiveScreen.kt`, `ArchiveViewModel.kt` |
| DEX index, search, tree, conversion | `62` · `DexIndex.kt`, `DexSearch.kt`, `DexTree.kt`, `DexConvert.kt` |
| Decompile, smali assemble/outline/refs | `62` · `JavaDecompiler.kt`, `Smali*.kt`, `DexTools.kt` |
| DEX UI | `62` · `DexScreen.kt`, `DexViewModel.kt` |
| Hex document, codec, chunked search | `62` · `core/hex/` |
| Hex editor | `62` · `HexEditorScreen.kt`, `HexEditorViewModel.kt` |
| PDF parsing, filters, writing, merging, encryption | `65` · `core/pdf/` |
| pdfium rendering and text layout | `65` · `core/pdf/view/` |
| PDF reader interaction | `65` · `feature/pdf/` |
| Image/video/audio/font viewers | `68` · `feature/media/`, `core/media/` |
| PNG chunks and NinePatch | `68` · `PngChunks.kt`, `core/ninepatch/`, `NinePatchScreen.kt` |

## 7. root, Termux, plugins, sharing and the editor
| Topic | Where |
|---|---|
| root grant, commands, file access | `70` · `core/root/` |
| Shizuku management and file service | `70` · `core/shizuku/` |
| Termux session, API, bridge, command run | `70` · `core/termux/` |
| Termux UI, command runner, projects, language packs | `70` · `feature/termux/` |
| Plugin manifest, runtime, store, install, run | `72` · `core/plugin/`, `feature/plugin/` |
| Plugin built-in file picker, tasks and notification permission | `72` · `PluginApi.kt`, `PluginRuntime.kt`; `10` · `AppShell.kt` |
| LAN device name | `72` · `feature/share/DeviceName.kt` |
| Transfer session and foreground service | `72` · `feature/share/TransferService.kt` |
| Floating transfer controls | `72` · `feature/share/TransferWindow.kt` |
| LAN quick transfer | `72` · `core/share/QuickTransfer.kt`, `feature/share/QuickTransferScreen.kt`, `feature/share/TransferSources.kt`, `feature/share/ShareScreen.kt` |
| LAN FTP/HTTP sharing | `72` · `core/share/`, `feature/share/` |
| Editor load, paging, encoding, save | `80` · `feature/editor/`, `core/text/TextPager.kt`, `TextEncoding.kt` |
| TextMate grammar/theme, grammar management | `80` · `TextMateEngine.kt`, `GrammarCatalog.kt`, `GrammarScreen.kt` |
| STGX format and icons | `80` · `core/text/Stgx*.kt` |
| Markdown viewer, outline and links | `80` · `core/markdown/`, `feature/markdown/` |

## 8. Vault, recycle bin and native
| Topic | Where |
|---|---|
| Vault create/unlock/lock/destroy | `90` · `Vault.kt`, `VaultStore.kt`, `VaultAccess.kt` |
| Vault chunked encryption, index and key wrapping | `90` · `VaultCipher.kt`, `VaultModel.kt` |
| Vault filesystem and import/restore | `90` · `VaultFileSystem.kt`, `VaultTransfers.kt` |
| Vault dialogs | `90` · `VaultDialogs.kt` |
| Recycle-bin move/restore/purge | `90` · `RecycleBin.kt`, `RecycleBinScreen.kt`, `RecycleBinViewModel.kt` |
| Native JNI table and Rust modules | `A0` · `native/src/`, `core/nativebridge/` |
| Gradle, manifest, resources and CI | `A0` · build config, `AndroidManifest.xml`, `res/`, `assets/` |
## 9. File API, tasks and SO editor
| Topic | Where |
|---|---|
| File API and per-app permissions | `95` · `StrataApiProvider.kt`, `ApiFileOps.kt`, `ApiPermissionBroker.kt`, `ApiPermissionActivity.kt`, `ApiPage.kt` |
| Task notification and cancellation | `95` · `TaskNotifier.kt`; `20` · `ExplorerViewModel.kt` |
| Resumable update download and update history | `95` · `UpdateDownloader.kt`, `UpdateHistoryPage.kt`; `52` · `UpdateViewModel.kt` |
| Base64 | `95` · `Base64Tool.kt`, `Base64Dialog.kt`; `20` · `ExplorerViewModel.kt`, `ExplorerScreen.kt` |
| SO editor (UI imitation only) | `95` · `ElfParser.kt`, `SoEditorScreen.kt`, `SoEditorViewModel.kt` |
## New flows (v2.2.0)

| Feature | Where |
|---|---|
| FFmpeg media tools | `68` · `FfmpegCommands.kt`, `FfmpegEngine.kt`, `FfmpegScreen.kt`, `FfmpegViewModel.kt` |
| CHM reading and archive browsing | `68` · `ChmReaderScreen.kt`, `ChmReaderViewModel.kt`, `org/jchmlib/`; `60` · `ChmArchive.kt` |
| GSHZ compress/extract | `60` · `GshzArchive.kt`, `ArchiveCreator.kt`, `ArchiveManager.kt`, `io/github/disbishxb/gshz/` |
| Archive task board | `95` · `TaskBoard.kt`, `TaskState.kt`, `ArchiveViewModel.kt` |
| Plugin bundled icon and previews | `72` · `PluginIconLoader.kt`, `PluginStore.kt`, `PluginManifest.kt` |
| API overlay and ROM permissions | `95` · `ApiPermissionUi.kt`, `ApiPermissionActivity.kt` |
| Media playback notification | `68` · `MediaNotification.kt`, `VideoPlayerScreen.kt` |

## New flows (v2.3.0)

| Feature | Where |
|---|---|
| Lyrics and LRC parsing | `68` · `MusicPlayerSheet.kt`, `core/media/Lyrics.kt` |
| Audio artwork fallback and tag I/O | `68` · `AudioArtwork.kt`, `core/media/AudioTags.kt` |
| Audio tag editor | `68` · `feature/media/AudioTagsScreen.kt`, `AudioTagsViewModel.kt` |
| Text editor multi-file/minimize | `80` · `EditorWorkspace.kt`, `TextEditorScreen.kt` |
| Hex editor multi-file | `80` · `HexWorkspace.kt`, `HexEditorScreen.kt` |
| Font preview, import and library | `68` · `FontViewerScreen.kt`, `core/media/FontLibrary.kt`, `feature/media/FontsScreen.kt` |
| Home-screen shortcuts | `22` · `ItemActionSheet.kt`; `15` · `core/util/Shortcuts.kt`; `10` · `MainActivity.kt` |
| Fast delete (high-speed mode) | `22` · `ExplorerDialogs.kt`; `20` · `ExplorerViewModel.kt`, `ExplorerScreen.kt` |
| .url target text sharing | `10` · `AppShell.kt`; `80` · `core/text/UrlShortcut.kt` |
| Custom su command | `50`/`52` · settings; `70` · `RootManager.kt` |
| Database structure and filter UI | `62` · `DatabaseEditor.kt`, `DbViewModel.kt`, `DbEditorScreen.kt` |
