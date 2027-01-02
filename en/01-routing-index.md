# Routing Index

> Byte sizes are always in bytes; paths are relative to `app/src/main/java/dev/cluvex/strata/` unless noted (A0). Files are grouped by volume; see the volume for flow details.
> After changing code: verify bytes with `stat -c '%s %n' <path>`, and mirror additions/deletions/renames here.

## 1. Entry and Shell (see `10`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `MainActivity.kt` | 10228 | The only Activity; startup, external intents, theme and lock gate |
| `StrataApp.kt` | 3418 | Application; global init and Coil image loader |
| `core/security/AppLockPolicy.kt` | 1749 | App-lock state machine (delay, foreground/background, auth grace) |
| `core/sound/SoundPoolDevice.kt` | 4866 | SoundPool sound device and ringer state |
| `core/sound/UiSound.kt` | 2864 | Sound enum, selection policy and throttling |
| `feature/drawerbox/DrawerBoxScreen.kt` | 7463 | Drawer-box (stowed components) screen |
| `ui/ActionIcons.kt` | 7691 | Action enums to icons |
| `ui/IconBitmap.kt` | 2122 | Icon rasterizer (file-list icon to shortcut icon) |
| `ui/AppShell.kt` | 68275 | Shell: routing, open policy, dialogs, screen assembly |
| `ui/Bidi.kt` | 1066 | RTL text isolation and path styles |
| `ui/Incoming.kt` | 1535 | Incoming file modes and viewer materialisation |
| `ui/LocalUiDensity.kt` | 319 | UI density and settings composition locals |
| `ui/RouteStack.kt` | 1739 | Route stack and per-page ViewModelStore |
| `ui/SheetStates.kt` | 715 | Bottom-sheet state |
| `ui/TextClipboard.kt` | 1121 | Clipboard read/write wrapper |
| `ui/drawer/StrataDrawer.kt` | 29431 | Side drawer content and action forwarding |
| `ui/expressive/ExpressiveArt.kt` | 11509 | Expressive illustrations, hero and empty state |
| `ui/expressive/ExpressiveDialog.kt` | 5237 | Shared dialog skeleton |
| `ui/expressive/ExpressiveMenu.kt` | 2862 | Grouped dropdown menu |
| `ui/expressive/MorphShape.kt` | 7730 | Shape morphing, loader and painter |
| `ui/i18n/AppLocales.kt` | 3317 | App language and Android string source |
| `ui/security/AppLock.kt` | 3538 | App-lock gating and vault timer |
| `ui/security/DeviceAuth.kt` | 4755 | Biometric/device-credential auth |
| `ui/security/LockScreen.kt` | 7208 | Lock screen and unlock flow |
| `ui/security/VaultKeystore.kt` | 2532 | Vault AndroidKeyStore key |
| `ui/theme/KindColors.kt` | 2445 | File-kind colors |
| `ui/theme/Shape.kt` | 1453 | Shape scaling and icon shapes |
| `ui/theme/Theme.kt` | 8232 | Theme, dynamic color, motion and density |
| `ui/theme/Type.kt` | 1294 | Default typography and monospace style |

## 2. Shared Models and Utilities (see `15`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/art/Duotone.kt` | 1287 | Duotone color matrix |
| `core/color/ColorCodec.kt` | 8823 | Color encode/decode and formats |
| `core/color/RecentColors.kt` | 497 | Recent-color list |
| `core/i18n/AppLanguage.kt` | 1135 | App-language enum |
| `core/i18n/L10n.kt` | 1126 | Global string-source abstraction |
| `core/model/ActionLayout.kt` | 16484 | Action zones, availability and toolbar layout |
| `core/model/ActionMenu.kt` | 637 | Long-press menu action model |
| `core/model/Appearance.kt` | 3796 | Appearance settings model |
| `core/model/DrawerBox.kt` | 1751 | Drawer-box entry model |
| `core/model/FileItem.kt` | 1535 | File-item model |
| `core/model/Pane.kt` | 1283 | Three pane enum and mode with visibility helpers |
| `core/model/Prefs.kt` | 3330 | Browse/list/remote preference models |
| `core/model/Sort.kt` | 2610 | Sort model |
| `core/model/UiDensity.kt` | 794 | UI density enum |
| `core/open/IncomingFiles.kt` | 3804 | External file Uri parsing |
| `core/open/IncomingPaths.kt` | 3471 | External path parsing |
| `core/open/OpenDefaults.kt` | 1129 | Extension default-open mapping |
| `core/open/Opener.kt` | 5470 | Built-in opener enum and resolution |
| `core/permission/StorageAccess.kt` | 2990 | Storage permission state and request |
| `core/util/AppIconLoader.kt` | 2703 | App icon loading |
| `core/util/DateTimeText.kt` | 818 | Date/time text |
| `core/util/FileKind.kt` | 8452 | File-kind detection and extension sets |
| `core/util/Formatters.kt` | 7263 | Size/date/number formatting |
| `core/util/HomeDir.kt` | 1047 | First-run home directory |
| `core/util/IntentUtils.kt` | 4275 | Open/share intents and providers |
| `core/util/Shortcuts.kt` | 11977 | Home-screen shortcut creation |
| `core/util/Jalali.kt` | 2915 | Persian calendar conversion |
| `core/util/LocaleCompat.kt` | 294 | Compatible primary locale |
| `core/util/NaturalOrder.kt` | 1258 | Natural-order comparator |
| `core/util/QrCode.kt` | 2403 | QR code generation |
| `core/util/SharePolicy.kt` | 331 | Share policy constants |
| `feature/color/ColorPicker.kt` | 20420 | Color picker screen |
| `feature/open/OpenWithDialog.kt` | 16206 | "Open with" chooser |
| `feature/shortcuts/ShortcutsScreen.kt` | 7726 | Shortcut manager screen |

## 3. Explorer (see `20`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `feature/explorer/ExplorerScreen.kt` | 74644 | Explorer screen: layout, gestures, menus and dialogs |
| `feature/explorer/ExplorerState.kt` | 7287 | Explorer state and UI models |
| `feature/explorer/ExplorerViewModel.kt` | 97918 | Dual panes, directory loading and operation queue |

## 4. Explorer Components and Drag-and-Drop (see `22`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `feature/explorer/components/BatchRenameDialog.kt` | 13521 | Batch-rename preview and apply |
| `feature/explorer/components/BookmarksSheet.kt` | 14053 | Bookmark bottom sheet |
| `feature/explorer/components/ChecksumDialog.kt` | 6597 | Checksum computation and comparison |
| `feature/explorer/components/ExplorerBottomBar.kt` | 20293 | Browse/selection bottom bar |
| `feature/explorer/components/ExplorerDialogs.kt` | 17690 | Input, confirm, delete and sort dialogs |
| `feature/explorer/components/FileRow.kt` | 30508 | List row and grid tile |
| `feature/explorer/components/ItemActionSheet.kt` | 15861 | Item action sheet |
| `feature/explorer/components/ScrollProgressBars.kt` | 4845 | Draggable list and grid scrollbars |
| `feature/explorer/components/PaneColumn.kt` | 33859 | Single pane: header, list/grid, empty state |
| `feature/explorer/components/PaneTransferSlider.kt` | 6295 | Middle pane slide control for the copy/move target |
| `feature/explorer/components/TaskOverlay.kt` | 3366 | Task progress overlay |
| `feature/explorer/components/ToolDialogs.kt` | 34815 | Compress/extract/encrypt/link/split/merge dialogs |
| `feature/explorer/components/TransferDialog.kt` | 7282 | Copy/move and rename conflicts |
| `feature/explorer/dnd/DragLayer.kt` | 12167 | Drag ghost layer and edge scrolling |
| `feature/explorer/dnd/DropVisuals.kt` | 5188 | Drop halo and spring timing |
| `feature/explorer/dnd/FileDrag.kt` | 11028 | Drag session, hit-testing and gestures |

## 5. Browser Tools (see `25`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/bookmarks/BookmarkRepository.kt` | 1209 | Bookmark DataStore persistence |
| `core/bookmarks/Bookmarks.kt` | 4357 | Bookmark model and codec |
| `core/bookmarks/BookmarkTrees.kt` | 4499 | SAF tree bookmark permissions and connections |
| `core/checksum/Checksums.kt` | 2644 | Streaming checksums |
| `core/compare/FileCompare.kt` | 4722 | File diffing |
| `core/crypto/FileCipher.kt` | 10881 | File encryption/decryption (outside the vault) |
| `core/export/FileListExport.kt` | 17152 | File-list export |
| `core/props/AndroidIds.kt` | 3911 | Android id constants and names |
| `core/props/DirectoryStats.kt` | 2570 | Directory size/count stats |
| `core/props/OsPosixApi.kt` | 1069 | Android POSIX API adapter |
| `core/props/PermissionApplier.kt` | 2100 | Permission change application |
| `core/props/PermissionMode.kt` | 3292 | Permission mode parsing and formatting |
| `core/props/PosixApi.kt` | 485 | POSIX interface |
| `core/rename/AndroidRenameInfo.kt` | 1646 | Android rename metadata |
| `core/rename/BatchRename.kt` | 10449 | Batch-rename plan and apply |
| `core/rename/ExifDate.kt` | 650 | EXIF date reading |
| `core/search/SearchEngine.kt` | 6204 | Directory-walk search |
| `core/search/SearchQuery.kt` | 1367 | Search query parsing |
| `core/tools/FileSplitter.kt` | 7979 | File split/merge |
| `feature/compare/CompareScreen.kt` | 12051 | Compare screen |
| `feature/compare/CompareViewModel.kt` | 5113 | Compare state |
| `feature/export/ExportListDialog.kt` | 16831 | Export-list dialog |
| `feature/picker/PickerActivity.kt` | 5418 | Picker Activity |
| `feature/picker/PickerBridgeActivity.kt` | 3034 | Document-picker bridge and content-URI delivery |
| `feature/picker/PickerContract.kt` | 3144 | Picker contract and launcher |
| `feature/picker/PickerScreen.kt` | 26086 | Picker UI |
| `feature/props/PropertiesSheet.kt` | 25057 | Properties sheet |
| `feature/props/PropertiesViewModel.kt` | 6308 | Properties data |
| `feature/search/SearchScreen.kt` | 13401 | Search screen |
| `feature/search/SearchViewModel.kt` | 4384 | Search state |

## 6. Filesystem and Remote (see `30`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/fs/DirectoryLister.kt` | 1596 | Directory listing |
| `core/fs/DropRules.kt` | 1823 | Drop hit rules |
| `core/fs/FileAccess.kt` | 2734 | File-access interface |
| `core/fs/FileBackup.kt` | 4259 | Backup before save and restore |
| `core/fs/FileOperations.kt` | 11860 | Copy/move/delete/link |
| `core/fs/LocalStat.kt` | 1230 | Builds a local FileItem from one lstat call |
| `core/fs/FsUtil.kt` | 8068 | Path and file utilities |
| `core/fs/Mounts.kt` | 2052 | Mount point parsing |
| `core/fs/RestrictedDirs.kt` | 922 | Restricted-directory checks |
| `core/fs/SplitChannel.kt` | 2747 | Split-volume read/write channel |
| `core/fs/TopLevel.kt` | 2476 | Top-level root detection |
| `core/net/DnsLookup.kt` | 1548 | DNS lookup |
| `core/net/HttpTool.kt` | 2162 | HTTP requests |
| `core/net/IcmpEcho.kt` | 1746 | ICMP probe |
| `core/net/MagicPacket.kt` | 999 | Wake-on-LAN magic packet |
| `core/net/Nbns.kt` | 1862 | NetBIOS name lookup |
| `core/net/PortScanner.kt` | 1363 | Port scan |
| `core/net/ServiceNames.kt` | 1945 | Port service names |
| `core/net/Subnet.kt` | 2007 | Subnet math |
| `core/net/TlsInspector.kt` | 3540 | TLS certificate inspection |
| `core/net/Whois.kt` | 1369 | WHOIS query |
| `core/remote/CryptoProviders.kt` | 484 | BouncyCastle registration |
| `core/remote/FtpFileSystem.kt` | 7008 | FTP/FTPS implementation |
| `core/remote/LocalRemoteFileSystem.kt` | 4403 | Local-folder remote implementation |
| `core/remote/RemoteConnectionRepository.kt` | 1316 | Remote connection persistence |
| `core/remote/RemoteConnections.kt` | 1217 | Remote connection codec |
| `core/remote/RemoteFileSystem.kt` | 2789 | Remote filesystem interface/factory |
| `core/remote/RemoteModel.kt` | 2916 | Remote models and paths |
| `core/remote/RemoteSessions.kt` | 3205 | Remote session management |
| `core/remote/RemoteTransfers.kt` | 10729 | Remote transfers |
| `core/remote/RemoteUri.kt` | 1594 | `remote://` URIs |
| `core/remote/SafFileSystem.kt` | 8988 | SAF implementation |
| `core/remote/SftpFileSystem.kt` | 6971 | SFTP implementation |
| `core/remote/SmbFileSystem.kt` | 9830 | SMB implementation |
| `core/remote/WebDavFileSystem.kt` | 12891 | WebDAV implementation |
| `feature/remote/RemoteDialogs.kt` | 4101 | Remote connection dialogs |
| `feature/remote/RemoteScreen.kt` | 30357 | Remote management screen |
| `feature/remote/RemoteViewModel.kt` | 13349 | Remote state |

## 7. APK (see `40`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/apk/ApkCloner.kt` | 10471 | APK cloning (package/label/components) |
| `core/apk/ApkExtractor.kt` | 2625 | Installed-package extraction |
| `core/apk/ApkIconExtractor.kt` | 3512 | Raw icon bitmap extraction from APKs |
| `core/apk/ApkManifestInfo.kt` | 1759 | APK manifest info |
| `core/apk/ApkSignature.kt` | 2319 | Signature/certificate models |
| `core/apk/ApkSignatureInspector.kt` | 977 | Signature verification |
| `core/apk/ApkSigning.kt` | 2939 | APK signing (v1–v4) |
| `core/apk/AppIntents.kt` | 1022 | Launch/details/uninstall intents |
| `core/apk/CloneIcon.kt` | 1646 | Clone icon model and densities |
| `core/apk/CloneIconRenderer.kt` | 2785 | Clone icon rendering |
| `core/apk/InstalledApps.kt` | 3332 | Installed app queries |
| `core/apk/InstalledSigners.kt` | 2437 | Installed app signers |
| `core/apk/JksFormat.kt` | 8439 | JKS read/write |
| `core/apk/KeyStoreFactory.kt` | 4077 | Keystore generation/parsing |
| `core/apk/KeystoreFile.kt` | 7610 | Keystore file opening and entries |
| `core/apk/ProtectionDetector.kt` | 1444 | Hardening detection |
| `core/apk/SavedKeys.kt` | 3949 | Saved-key storage |
| `core/apk/SigningKeys.kt` | 1148 | Default signing-key cache |
| `core/apk/SplitBundle.kt` | 5862 | split/APKS/XAPK parsing and selection |
| `core/apk/install/ApkInstaller.kt` | 15754 | Install entry point and backends |
| `core/apk/install/InstallBackend.kt` | 4096 | Install backend enum and policy |
| `core/apk/install/InstallResult.kt` | 4466 | Install result and failure mapping |
| `core/apk/install/InstallResultReceiver.kt` | 2186 | Install result broadcast |
| `core/apk/install/PmInstall.kt` | 2457 | pm install commands |
| `feature/apk/ApkDialog.kt` | 30484 | APK action dialog |
| `feature/apk/ApkDialogViewModel.kt` | 16349 | APK dialog state |
| `feature/apk/ApkInfoScreen.kt` | 11290 | APK info screen |
| `feature/apk/SignApkDialog.kt` | 13428 | Signing dialog |
| `feature/apk/SplitInstallDialog.kt` | 13726 | Split install dialog |
| `feature/apk/SplitInstallViewModel.kt` | 7810 | Split install state |

## 8. Apps, Keys, Resources and Build (see `45`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/build/BuildLog.kt` | 9806 | Build progress/log models and tracker |
| `core/control/AppControlBridge.kt` | 10050 | App control (force-stop/suspend/component state) |
| `core/dhizuku/DhizukuBridge.kt` | 4886 | Dhizuku init and calls |
| `core/res/ArscDocument.kt` | 8745 | ARSC document parse/write-back |
| `core/res/AxmlCodec.kt` | 2605 | AXML codec |
| `core/res/BinaryResources.kt` | 4360 | Binary resource table parsing |
| `feature/apps/AppControlSheet.kt` | 7524 | App control sheet |
| `feature/apps/AppsScreen.kt` | 35539 | App management screen |
| `feature/apps/AppsViewModel.kt` | 21377 | App list/filter/extract state |
| `feature/arsc/ArscEditorScreen.kt` | 20576 | ARSC editor screen |
| `feature/arsc/ArscEditorViewModel.kt` | 7741 | ARSC editor state |
| `feature/build/BuildDialog.kt` | 18946 | Build progress dialog |
| `feature/build/BuildRunner.kt` | 1508 | Coroutine build runner |
| `feature/keys/CertificateDetails.kt` | 2939 | Certificate details |
| `feature/keys/ImportKeyDialog.kt` | 12527 | Key import dialog |
| `feature/keys/SigningKeysScreen.kt` | 16698 | Signing-key screen |
| `feature/keys/SigningKeysViewModel.kt` | 6330 | Signing-key state |

## 9. Settings (see `50`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `feature/settings/AppearancePage.kt` | 18684 | Appearance page |
| `feature/settings/ContributorWallCanvas.kt` | 22669 | Honeycomb wall canvas, pan/zoom, focus pill and fullscreen |
| `feature/settings/ContributorWallEdgeFade.kt` | 2631 | Edge fade mask for the honeycomb wall |
| `feature/settings/ContributorWallGeometry.kt` | 4440 | Honeycomb layout, zoom and rebound geometry |
| `feature/settings/ContributorWallMotion.kt` | 2695 | Wall fling inertia and edge rebound |
| `feature/settings/ContributorsSection.kt` | 7195 | About-page contributor section and details dialog |
| `feature/settings/DrawerBoxPage.kt` | 6837 | Drawer-box page |
| `feature/settings/SecurityPages.kt` | 13711 | Security/vault/language pages |
| `feature/settings/SettingsComponents.kt` | 19857 | Shared settings components |
| `feature/settings/SettingsPages.kt` | 61196 | Settings pages collection |
| `feature/settings/SettingsScreen.kt` | 27886 | Settings home and dispatch |
| `feature/settings/StartLocationPage.kt` | 8911 | Start-location page |
| `feature/settings/SupportPage.kt` | 9708 | Support and donation page |
| `feature/settings/ToolbarPage.kt` | 19353 | Toolbar settings |
| `feature/settings/ZoneEditor.kt` | 23032 | Toolbar zone drag editing |

## 10. Data, Updates and Donation (see `52`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/data/BackupLocations.kt` | 892 | Backup locations |
| `core/data/PasswordStore.kt` | 2038 | Password memory store |
| `core/data/SettingsBackup.kt` | 4389 | Settings backup codec |
| `core/data/SettingsRepository.kt` | 48026 | Settings I/O and DataStore |
| `core/data/StartFolders.kt` | 1305 | Start-folder persistence |
| `core/donate/Donation.kt` | 1366 | Donation wallet data |
| `core/update/UpdateInstaller.kt` | 656 | Update package install |
| `core/update/UpdateRepository.kt` | 6893 | GitHub Release check/download |
| `feature/update/ReleaseNotes.kt` | 7127 | Release-note language tabs and Markdown |
| `feature/update/UpdatePage.kt` | 24492 | Update page |
| `feature/update/UpdateDialog.kt` | 5623 | Automatic update prompt |
| `feature/update/UpdateViewModel.kt` | 6768 | Update state |

## 11. Archives (see `60`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/archive/ArchiveCreator.kt` | 21042 | Archive creation (format/level/password/split) |
| `io/github/disbishxb/dshz/` | 130192 | Vendored pure-Java DSHZ container: headers, frames, volumes, Reed–Solomon recovery |
| `core/archive/DshzArchive.kt` | 7662 | DSHZ reader/writer (zstd blocks, xxh3 checksums, central directory) |
| `core/archive/ArchiveManager.kt` | 20087 | Extraction, creation and conflicts |
| `core/archive/ArchiveReader.kt` | 10473 | Archive listing, reading and tree |
| `core/archive/ArchiveVolumes.kt` | 2008 | Split-volume naming and detection |
| `core/archive/RarArchive.kt` | 4723 | RAR native wrapper |
| `core/archive/SevenZHeaderCrypto.kt` | 5261 | 7z header encryption |
| `core/archive/SevenZKeys.kt` | 2566 | 7z key derivation and cache |
| `core/archive/ZipEditor.kt` | 4060 | Add/delete/rename inside a zip |
| `feature/archive/ArchiveScreen.kt` | 31392 | Archive screen |
| `feature/archive/ArchiveViewModel.kt` | 24087 | Archive operation state |

## 12. DEX, Hex and Databases (see `62`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/db/DatabaseEditor.kt` | 12947 | SQLite table/row query and edit |
| `feature/db/DbEditorScreen.kt` | 39778 | Database editor screen |
| `feature/db/DbViewModel.kt` | 15235 | Database editor state |
| `core/dex/DexConvert.kt` | 10197 | smali/jar to dex |
| `core/dex/DexIndex.kt` | 4437 | DEX class/method index |
| `core/dex/DexSearch.kt` | 11689 | DEX search |
| `core/dex/DexTools.kt` | 11427 | Decompile/assemble tools |
| `core/dex/DexTree.kt` | 2852 | DEX tree model |
| `core/dex/JavaDecompiler.kt` | 5529 | Java decompilation |
| `core/dex/SmaliAssembler.kt` | 5439 | Smali assembly |
| `core/dex/SmaliOutline.kt` | 3819 | Smali outline |
| `core/dex/SmaliRefs.kt` | 5407 | Smali references |
| `core/dex/SmaliText.kt` | 5276 | Smali text helpers |
| `core/hex/ByteSource.kt` | 3683 | Byte-source interface |
| `core/hex/ChannelByteSource.kt` | 1832 | Channel byte source |
| `core/hex/ChunkedSearch.kt` | 2844 | Chunked search |
| `core/hex/HexCodec.kt` | 10413 | Hex codec |
| `core/hex/HexDocument.kt` | 5726 | Hex document |
| `feature/dex/DexScreen.kt` | 36310 | DEX screen |
| `feature/dex/DexViewModel.kt` | 23031 | DEX state |
| `feature/hex/HexEditorScreen.kt` | 37266 | Hex editor screen |
| `feature/hex/HexEditorViewModel.kt` | 15898 | Hex editor state |
| `feature/hex/HexWorkspace.kt` | 1227 | Hex editor multi-file sessions |

## 13. PDF (see `65`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/pdf/PdfFile.kt` | 21487 | PDF parsing and object access |
| `core/pdf/PdfFilters.kt` | 6593 | PDF stream filters |
| `core/pdf/PdfLexer.kt` | 10384 | PDF lexer |
| `core/pdf/PdfMerger.kt` | 10597 | PDF merge |
| `core/pdf/PdfObjects.kt` | 4518 | PDF object models |
| `core/pdf/PdfSecurity.kt` | 10758 | PDF encryption and permissions |
| `core/pdf/PdfWriter.kt` | 4725 | PDF writing |
| `core/pdf/view/DocLayout.kt` | 5109 | Document layout |
| `core/pdf/view/PdfDocument.kt` | 8540 | Render document wrapper |
| `core/pdf/view/PdfSearch.kt` | 7201 | Text search |
| `core/pdf/view/PdfTextLayout.kt` | 21773 | Text layout and selection |
| `core/pdf/view/Pdfium.kt` | 1674 | pdfium JNI |
| `core/pdf/view/ReaderMemory.kt` | 3051 | Reading-position memory |
| `feature/pdf/PageImages.kt` | 6458 | Page image export |
| `feature/pdf/PdfReaderScreen.kt` | 44732 | Reader screen |
| `feature/pdf/PdfReaderViewModel.kt` | 13029 | Reader state |
| `feature/pdf/ReaderActions.kt` | 4873 | Reader actions |
| `feature/pdf/ReaderSheets.kt` | 24439 | Reader sheets |
| `feature/pdf/ReaderViewport.kt` | 17536 | Reader viewport |

## 14. Media, Images and NinePatch (see `68`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/image/PngChunks.kt` | 4397 | PNG chunk parsing |
| `core/media/ApkIcons.kt` | 1646 | APK icon fetcher |
| `core/media/AudioArtwork.kt` | 2845 | Embedded audio cover art fetch and cache |
| `core/media/Lyrics.kt` | 5338 | LRC lyrics parsing and loading |
| `core/media/AudioTags.kt` | 7151 | Audio tag read/write |
| `core/media/BundleIconLoader.kt` | 1347 | Bundle icon loader |
| `core/media/FontInfo.kt` | 4575 | Font info |
| `core/media/FontLibrary.kt` | 1812 | Font library import/delete |
| `core/media/ImageZoom.kt` | 3512 | Image zoom |
| `core/media/MediaFiles.kt` | 2674 | Media detection and readability |
| `core/media/MediaSiblings.kt` | 1217 | Sibling media files |
| `core/ninepatch/NinePatch.kt` | 13150 | NinePatch parsing and rendering |
| `feature/media/FontViewerScreen.kt` | 10298 | Font viewer |
| `feature/media/FontsScreen.kt` | 10779 | Font manager screen |
| `feature/media/ImageViewerScreen.kt` | 15051 | Image viewer |
| `feature/media/MusicPlayerSheet.kt` | 18317 | Music player sheet |
| `feature/media/AudioTagsViewModel.kt` | 4569 | Audio tag editor state |
| `feature/media/AudioTagsScreen.kt` | 12150 | Audio tag editor screen |
| `feature/media/MediaNotification.kt` | 2509 | Ongoing notification for local video playback |
| `feature/media/PlaybackService.kt` | 2569 | Media playback service |
| `feature/media/SystemBars.kt` | 925 | System bars control |
| `feature/media/VideoPlayerScreen.kt` | 11475 | Video player |
| `feature/ninepatch/NinePatchScreen.kt` | 21273 | NinePatch editor |
| `feature/ninepatch/NinePatchViewModel.kt` | 9484 | NinePatch state |

## 15. Root and Termux (see `70`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/root/RootCommands.kt` | 1376 | Root commands |
| `core/root/RootFileAccess.kt` | 2153 | Root file access |
| `core/root/RootManager.kt` | 8817 | Root grant and state |
| `core/root/RootPaths.kt` | 525 | Root path constants |
| `core/root/RootPosixApi.kt` | 1411 | Root POSIX |
| `core/root/RootShell.kt` | 3591 | Root shell directory fallback |
| `core/root/StrataRootService.kt` | 320 | Root service |
| `core/shizuku/ShizukuFsService.kt` | 635 | Shizuku file service |
| `core/shizuku/ShizukuManager.kt` | 5898 | Shizuku management |
| `core/termux/CommandFavoriteRepository.kt` | 2864 | Command favorite store |
| `core/termux/RunCommands.kt` | 5899 | Command execution |
| `core/termux/TermuxApi.kt` | 5519 | Termux API |
| `core/termux/TermuxBridge.kt` | 5760 | Termux bridge |
| `core/termux/TermuxLanguages.kt` | 11273 | Language-pack management |
| `core/termux/TermuxProjects.kt` | 7053 | Termux projects |
| `core/termux/TermuxSession.kt` | 13087 | Termux sessions |
| `core/termux/TermuxSsh.kt` | 1316 | SSH |
| `feature/termux/CommandRunnerScreen.kt` | 28834 | Command runner screen |
| `feature/termux/LanguagesScreen.kt` | 6476 | Language-pack screen |
| `feature/termux/NewProjectSheet.kt` | 8286 | New-project sheet |
| `feature/termux/TermuxUi.kt` | 29506 | Termux UI |
| `feature/termux/TermuxViewModel.kt` | 4132 | Termux state |

## 16. Plugins and LAN Sharing (see `72`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/plugin/PluginActions.kt` | 5044 | Plugin open handlers and uninstall operations |
| `core/plugin/PluginContext.kt` | 2071 | Plugin text override context |
| `core/plugin/PluginFiles.kt` | 1327 | Plugin files |
| `core/plugin/PluginManifest.kt` | 9273 | Plugin manifest and config models |
| `core/plugin/PluginPins.kt` | 1518 | Pin management |
| `core/plugin/PluginProtocol.kt` | 3698 | Plugin protocol |
| `core/plugin/PluginRuntime.kt` | 22933 | Plugin runtime overrides, code loading and host capabilities |
| `core/plugin/PluginShare.kt` | 2175 | Plugin share/FileProvider |
| `core/plugin/PluginSignature.kt` | 5239 | Ed25519 plugin signature verification |
| `core/plugin/PluginStore.kt` | 20839 | Plugin package store and installer |
| `core/plugin/Plugins.kt` | 4742 | Plugin discovery and trust |
| `plugin/api/PluginApi.kt` | 3448 | Code plugin API |
| `core/share/LanFtpServer.kt` | 3461 | LAN FTP |
| `core/share/LanGuards.kt` | 1955 | Access guards |
| `feature/share/DeviceName.kt` | 2600 | LAN device name |
| `feature/share/TransferService.kt` | 7591 | Transfer session and foreground service |
| `feature/share/TransferWindow.kt` | 7253 | Floating transfer controls |
| `core/share/QuickTransfer.kt` | 10274 | LAN quick transfer |
| `core/share/LanHttpServer.kt` | 13842 | LAN HTTP |
| `core/share/ShareFs.kt` | 6645 | Shared filesystem view |
| `feature/plugin/PluginPackageSheet.kt` | 14245 | Plugin package install sheet |
| `feature/plugin/PluginRunViewModel.kt` | 7508 | Plugin run state |
| `feature/plugin/PluginRunner.kt` | 11861 | Plugin runner |
| `feature/plugin/PluginScreenHost.kt` | 2383 | Plugin screen host |
| `feature/plugin/PluginSplash.kt` | 4274 | Plugin splash overlay |
| `feature/plugin/PluginsScreen.kt` | 17389 | Plugin management screen |
| `feature/share/ShareScreen.kt` | 15748 | Sharing screen with the file transfer entry |
| `feature/share/TransferSources.kt` | 12869 | Transfer source menu, app selection and staging |
| `feature/share/QuickTransferScreen.kt` | 22512 | File transfer screen: nearby devices, manual IP, multi-file picker, receive confirmation and progress |
| `feature/share/ShareService.kt` | 12044 | Sharing service |

## 17. Editor, Grammar and Markdown (see `80`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/markdown/MarkdownHtml.kt` | 22919 | Markdown to HTML renderer with source line mapping |
| `core/markdown/MarkdownLinks.kt` | 2909 | Markdown link parsing |
| `core/markdown/MarkdownOutline.kt` | 1275 | Markdown outline |
| `core/text/EditTracker.kt` | 1403 | Edit tracking |
| `core/text/GrammarCatalog.kt` | 4612 | Grammar catalog |
| `core/text/MtsxLanguages.kt` | 1407 | MT grammar lookup for files and the language picker |
| `core/text/mtsx/MtsxCatalog.kt` | 5578 | Two-pass loading of .mtsx assets into TextMate grammars |
| `core/text/mtsx/MtsxGrammar.kt` | 32005 | Parsed grammar model with include and define resolution |
| `core/text/mtsx/MtsxParser.kt` | 17727 | .mtsx DSL parser |
| `core/text/mtsx/MtsxTextMate.kt` | 7442 | MT styles and rules to TextMate JSON and token colors |
| `core/text/StgxIconLoader.kt` | 1246 | STGX icon loader |
| `core/text/StgxIcons.kt` | 3011 | STGX icons |
| `core/text/StgxParser.kt` | 4569 | STGX parser |
| `core/text/StgxRegistry.kt` | 5182 | STGX registry |
| `core/text/TextEncoding.kt` | 9805 | Encoding detection and conversion |
| `core/text/TextPager.kt` | 5594 | Text paging |
| `core/text/UrlShortcut.kt` | 1380 | .url target parsing |
| `feature/editor/CodeEditorView.kt` | 1920 | Code editor view |
| `feature/editor/EditorColors.kt` | 4410 | Editor colors |
| `feature/editor/EditorController.kt` | 12216 | Editor controller |
| `feature/editor/EditorWorkspace.kt` | 1500 | Text editor multi-file sessions |
| `feature/editor/TextEditorScreen.kt` | 63977 | Editor screen |
| `feature/editor/TextEditorViewModel.kt` | 23124 | Editor state |
| `feature/editor/TextMateEngine.kt` | 9371 | TextMate grammar and theme |
| `feature/grammar/GrammarScreen.kt` | 30616 | Grammar management screen |
| `feature/markdown/HtmlPreviewScreen.kt` | 5284 | HTML document preview screen |
| `feature/markdown/MarkdownScreen.kt` | 13749 | Markdown viewer |
| `feature/markdown/MarkdownViewModel.kt` | 2869 | Markdown state |
| `feature/markdown/PreviewWebView.kt` | 13305 | WebView host answering preview assets and local files |

## 18. Vault and Recycle Bin (see `90`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/trash/RecycleBin.kt` | 7173 | Recycle-bin move/restore/purge |
| `core/vault/Vault.kt` | 1437 | Vault singleton entry |
| `core/vault/VaultCipher.kt` | 6971 | Vault chunked encryption |
| `core/vault/VaultFileSystem.kt` | 1442 | Vault remote filesystem |
| `core/vault/VaultModel.kt` | 1727 | Vault models and exceptions |
| `core/vault/VaultStore.kt` | 19305 | Vault create/unlock/read/write/lock |
| `core/vault/VaultTransfers.kt` | 8501 | Vault import and restore |
| `feature/trash/RecycleBinScreen.kt` | 12146 | Recycle-bin screen |
| `feature/trash/RecycleBinViewModel.kt` | 4399 | Recycle-bin state |
| `feature/vault/VaultAccess.kt` | 5828 | Vault create/unlock/biometrics |
| `feature/vault/VaultDialogs.kt` | 15853 | Vault dialogs |

## 19. Native and Build Resources (see `A0`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/nativebridge/NativeBridge.kt` | 4180 | JNI facade |
| `core/nativebridge/RarSink.kt` | 210 | RAR stream callback |
| `native/src/lib.rs` | 14677 | Rust entry and JNI table |
| `native/src/crypt.rs` | 6177 | Argon2id and XChaCha20-Poly1305 |
| `native/src/hexio.rs` | 8388 | File range I/O and search |
| `native/src/rar.rs` | 12473 | unrar wrapper |
| `native/src/pdfium.rs` | 36403 | pdfium FFI |
| `native/build.rs` | 498 | Android link flags |
| `native/Cargo.toml` | 682 | Rust deps and release profile |
| `native/Cargo.lock` | 16088 | Dependency lock |
| `native/build.sh` | 694 | Cross-compile script |
| `native/fetch-pdfium.sh` | 1933 | Download and verify pdfium |
| `build.gradle.kts` | 176 | Root build script |
| `settings.gradle.kts` | 734 | Modules and repositories |
| `gradle.properties` | 402 | Build properties and version |
| `local.properties` | 26 | Local SDK path |
| `gradle/libs.versions.toml` | 10964 | Version catalog |
| `app/build.gradle.kts` | 10649 | App build, signing and deps |
| `app/proguard-rules.pro` | 3284 | R8 keep rules |
| `app/proguard-minified-test.pro` | 373 | Minified test rules |
| `app/src/main/AndroidManifest.xml` | 14960 | Manifest and components |
| `app/src/main/aidl/dev/cluvex/strata/core/shizuku/IShizukuFileService.aidl` | 179 | Shizuku file service |
| `app/src/main/res/` | see A0 | Strings, colors, icons, art, sounds and XML |
| `app/src/main/assets/` | see A0 | TextMate grammars (104) and licenses (22) |
| `app/src/main/jniLibs/` | see A0 | Native and pdfium libs per ABI |
| `.github/workflows/build.yml` | 5317 | CI build and signing |

## 20. File API, tasks and SO editor (see `95`)
| Path | Bytes | Responsibility |
|---|---:|---|
| `core/api/ApiFileOps.kt` | 11314 | File API operations: list, read/write, delete, copy/move |
| `core/api/ApiPermissionBroker.kt` | 1173 | API request dialog waiting and result handoff |
| `core/api/StrataApiProvider.kt` | 4730 | Exported ContentProvider: gate, policies and dispatch |
| `core/elf/ElfParser.kt` | 14655 | ELF header, sections, symbols and strings parser |
| `core/task/TaskNotifier.kt` | 6669 | File-task notification and cancel receiver |
| `core/text/Base64Tool.kt` | 913 | Base64 file name detection and codec |
| `core/update/UpdateDownloader.kt` | 6801 | Resumable update package downloader |
| `feature/api/ApiPermissionActivity.kt` | 1705 | File API permission request dialog activity |
| `feature/explorer/components/Base64Dialog.kt` | 4489 | Base64 results dialog with copy and save |
| `feature/settings/ApiPage.kt` | 31300 | File API settings page |
| `feature/so/SoEditorScreen.kt` | 17590 | SO editor screen (UI modeled after MT only) |
| `feature/so/SoEditorViewModel.kt` | 2535 | SO file loading and restricted-folder copy |
| `feature/update/UpdateHistoryPage.kt` | 4787 | Update history settings page |
| `feature/update/UpdateHistoryViewModel.kt` | 1529 | Update history loading state |

## 21. New modules in v2.2.0

> Routing entries for the new media, archive, task, plugin, API and CHM modules; see `68`, `60`, `72`, `95` and `A0` for details.

| Path | Bytes | Responsibility |
|---|---:|---|
| `core/media/FfmpegCommands.kt` | 13096 | FFmpeg argument builder for conversion, filters, trimming and concatenation |
| `core/media/FfmpegEngine.kt` | 3116 | FFmpegKit execution, cancellation and FFprobe wrapper with ABI guard |
| `feature/ffmpeg/FfmpegScreen.kt` | 21958 | FFmpeg media tool screen |
| `feature/ffmpeg/FfmpegViewModel.kt` | 7362 | FFmpeg media staging, execution and probe state |
| `feature/chm/ChmReaderScreen.kt` | 13223 | CHM reader UI with WebView request interception |
| `feature/chm/ChmReaderViewModel.kt` | 9029 | CHM open, table of contents and entry reading |
| `core/archive/GshzArchive.kt` | 2478 | GSHZ archive listing and extraction bridge |
| `core/archive/ChmArchive.kt` | 3840 | CHM listing/extraction bridge for the archive viewer and long-press actions |
| `core/task/TaskBoard.kt` | 3703 | Shared task board for archive and other external view models |
| `core/task/TaskState.kt` | 963 | Task state model and progress conversion |
| `core/plugin/PluginIconLoader.kt` | 3258 | Reads the bundled icon from a .strp package |
| `feature/api/ApiPermissionUi.kt` | 8638 | API permission overlay card and view builder |
| `io/github/disbishxb/gshz/` | 260279 | Vendored official GSHZ 1.0 indexed archive library with bundled Zstd codec; only the indexed format is used |
| `org/jchmlib/` | 125863 | Vendored pure-Java CHM (ITSF/LZX) reader library; prefers valid UTF-8 over the LCID fallback |
