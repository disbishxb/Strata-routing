# 25 · Browser Tools

> Scope: `feature/picker/`, `feature/search/`, `feature/compare/`, `feature/export/`, `feature/props/`, and under `core/` the `bookmarks/`, `checksum/`, `documents/`, `search/`, `compare/`, `export/`, `props/`, `rename/`, `tools/` packages plus `crypto/FileCipher.kt`.
> File I/O and root/remote access are covered in `20`, settings persistence in `50`, and the vault's reuse of the cipher in `90`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 25.1 Picker

### `feature/picker/PickerContract.kt` · 3144 B
- Entry: the APK, archive, grammar, signing-key, plugin, remote and settings screens call `rememberStrataPicker` when the user must choose a file or folder.
- Flow: `StrataPickerLauncher`'s `open`/`openMultiple`/`directory`/`save` assemble a `PickerMode`, MIME and start path, then launch `PickerActivity`; `PickerResult.from` parses the mode and paths on return.
- Output: `PickerResult(mode, paths, uris)`; an invalid mode or empty paths-and-uris means cancellation, and `uri` is the first Uri.

### `feature/picker/PickerBridgeActivity.kt` · 3034 B
- Entry: other apps launch it through an `ACTION_GET_CONTENT` or `ACTION_OPEN_DOCUMENT` chooser; only those actions are accepted, and `EXTRA_ALLOW_MULTIPLE` selects one or many files.
- Flow: it forwards the request to the internal `PickerActivity` in FILE/FILES mode with the MIME filter, then turns `PickerResult` into content URIs; multiple URIs go into `ClipData`, and only URIs are returned, never file paths.
- Output: `RESULT_OK` with one or more read-granted `content://` URIs (open-document requests also carry the persistable flag); cancel or failure returns `RESULT_CANCELED`.

### `feature/picker/PickerActivity.kt` · 5418 B
- Entry: a non-exported Activity in the manifest, started through that contract or by `PickerBridgeActivity`; `attachBaseContext` first applies the app language and plugin text context.
- Flow: it reads `EXTRA_MODE`/`EXTRA_MIME`/`EXTRA_INITIAL_PATH`/`EXTRA_SUGGESTED_NAME`, takes the first settings frame with a 500 ms timeout, provides density and settings inside `StrataTheme`, and mounts a `PickerScreen` driven by the shared `ExplorerViewModel`; without a start path it falls back to the external-storage root, then to `filesDir`.
- Output: `finishWith` drops blank entries and returns `EXTRA_PATHS`; outside directory mode it also builds `EXTRA_URIS` through `FileProvider`, with read/write grants and `ClipData`.

### `feature/picker/PickerScreen.kt` · 26086 B
- Entry: `PickerActivity`'s `setContent`, with the mode, start path, suggested name, MIME filter and cancel/pick callbacks.
- Flow: it reuses the explorer's visible-item filtering, sorting, bookmarks, creation and back/forward history, hides files that do not match the requested MIME (including `type/*`), and points both panes at the start folder (remote paths kept verbatim). Its sort sheet offers only the `ALL` and `FOLDER` scopes because the picker does not persist pane orders. Tapping a file branches by mode: single-file returns it, multi-select toggles it, directory and save modes ignore it.
- Flow: the bottom primary button follows the mode — `FILES` shows the selected count and list, `DIRECTORY` returns the current folder, `SAVE` opens `SaveFileDialog`, which rejects blank names, `.`, `..` and separators, asks before overwriting an existing file, and refuses remote folders.
- Output: `onPicked(paths)`; save mode creates the empty file with `createNewFile()` before returning its absolute path.

## 25.2 Search

### `core/search/SearchQuery.kt` · 1367 B
- Entry: `SearchViewModel.start` translates the screen state into a query.
- Flow: fields cover the root, the five `NameMatchMode` values, case sensitivity, subdirectories and max depth, hidden entries, files-only/dirs-only, size and date filters, the content term and its regex flag, excluded paths, and the result and per-file hit limits.
- Output: `SearchQuery`, plus `ContentHit`, `SearchResult` and `SearchEvent.Progress`/`Found`/`Finished`.

### `core/search/SearchEngine.kt` · 6204 B
- Entry: `SearchViewModel` passes the query with the `listDir` and `readFile` suspend functions (both go through the file-access layer).
- Flow: an explicit stack walks depth-first, skipping excluded paths and hidden entries; `matchesName` compares per mode (GLOB goes through `globToRegex`, escaped into an anchored regex), `passesFilters` checks size and time; content search caps at 25 MB, sniffs 8000 bytes for binariness, then scans lines for the column and keeps a 200-character preview.
- Output: `Flow<SearchEvent>` with progress every 64 items, `Found` per hit, and an early finish flagged `stoppedEarly` at the result cap.

### `feature/search/SearchViewModel.kt` · 4384 B
- Entry: `SearchScreen` calls `configure` to inject the two data functions, then `initRoot` to fix the root.
- Flow: the `setXxx` setters update `SearchUiState`; `start` cancels the previous job, clears results and collects engine events, accumulating hits and republishing the list only at the first 20 or every 20 after.
- Output: the `StateFlow<SearchUiState>` driving the screen; `stop` and `onCleared` both cancel the job.

### `feature/search/SearchScreen.kt` · 13401 B
- Entry: `AppShell`'s `Route.Search`, given the root, the open-item callback and the two data functions.
- Flow: the query card holds the name field, the segmented name-match buttons (Contains/Glob/Regex), the Other dropdown (Exact/Plain) at the left of the second row, the content field and four filter chips (hidden files default to shown), plus ALL/FILES/DIRS; the status bar shows Stop and the scanned count while running, and Search with the result summary when idle.
- Output: results keyed by path, showing name, parent path and the first content hit; the open callback sends folders to `locate` and files to `openFile`, and an empty run shows `ExpressiveEmptyState`.

## 25.3 Compare

### `core/compare/FileCompare.kt` · 4722 B
- Entry: `CompareViewModel.compute` picks the concrete comparison here by file type.
- Flow: `bytesEqual` compares in 64 KB double-buffered chunks, `sha256` streams a digest; `textDiff` normalizes newlines, builds an LCS table and backtracks into `DiffLine` entries with left/right line numbers, `stats` counts added/removed/same; `archiveDiff` reads each entry's size and CRC via `ZipFile` and judges added/removed/changed/same over the union of names.
- Output: `DiffLine`, `DiffStats` and `ArchiveEntryDiff`; `isArchivePair` uses `ArchiveReader.isZip` to decide on archive comparison.

### `feature/compare/CompareViewModel.kt` · 5113 B
- Entry: `CompareScreen` calls `start` once on the first frame, guarded by `started`.
- Flow: on IO it `resolve`s both sides — readable files are used directly, otherwise a `FileAccess` chosen by the root switch copies them into `cacheDir/compare`; it then branches: two archives go to `archiveDiff`, ≤4 MB non-binary pairs go to `TextEncoding.decode` plus `textDiff`, everything else to byte comparison plus two SHA-256 digests.
- Output: `CompareResult.Text`/`Archive`/`Binary` or an error message in `CompareUiState`; temporary files are deleted in `finally`.

### `feature/compare/CompareScreen.kt` · 12051 B
- Entry: `AppShell`'s `Route.Compare`, pushed after the explorer selects two items.
- Flow: the text view renders monospace line numbers, +/− markers and horizontal scrolling under LTR, with a summary row that says the files are identical or shows added/removed counts; the archive view lists only differing entries; the binary view shows both sizes and SHA-256 digests, with an extra note when sizes match but content differs.
- Output: presentation only, with colors following light/dark; back is delegated to `onBack` for popping.

## 25.4 Export

### `core/export/FileListExport.kt` · 17152 B
- Entry: `ExportListDialog` calls `collectDirectory`, `collectArchive` or `collectSelection`.
- Flow: the directory walk dedupes with `visited`, caps at 300000 entries, reports progress every 512 and records unreadable folders in `skipped`; selection mode additionally handles split volumes (merged only when `.001` onward is contiguous) and expands archives; `renderTo` writes the header and folds the rows back into a tree.
- Output: `FileListExport(rows, skipped, notes, sourceRoot)`; `preview` truncates at 400 rows and `renderCsvTo` emits `path,is_directory,size,modified`, escaping quotes and commas.

### `feature/export/ExportListDialog.kt` · 16831 B
- Entry: the explorer's item action and multi-select menu entry "export list", that is `Dialog.ExportList` / `Dialog.ExportSelection`.
- Flow: step one collects options (absolute/relative paths, one level or recursive, trailing slash for folders, expand archives and merge split volumes, Markdown/CSV, UTF-8/GBK, BOM); on confirm it collects on IO, shows the scanned count through `TaskState`, and renders the preview.
- Flow: step two picks a target with `rememberStrataPicker`, and `writeTo` writes the Uri in the chosen encoding with an optional BOM; the same text can also go to `cacheDir` for `IntentUtils.share`.
- Output: a `.md`/`.csv` file named after the folder or the extension-less file name plus `-list`.

## 25.5 Properties

### `core/props/PosixApi.kt` · 485 B
- Entry: the properties UI reads uid/gid/permissions/symlink data through this interface.
- Flow: it declares `lstat`, `chmod`, `chown`, `readlink`, `userName` and `groupName`, and defines `PosixStat` (mode, uid, gid, size, millisecond time, directory and symlink flags).
- Output: the shared contract for the local and root implementations.

### `core/props/OsPosixApi.kt` · 1069 B
- Entry: `PropertiesViewModel` holds it by default and falls back to it when root is unavailable.
- Flow: everything goes through `android.system.Os`; `chmod` masks with `PERMISSION_MASK`, `readlink` catches `ErrnoException` and returns null, and user/group names come from `AndroidIds.name`.
- Output: the POSIX wrapper available under ordinary app permissions.

### `core/props/AndroidIds.kt` · 3911 B
- Entry: the properties sheet, the owner picker and both `PosixApi` name lookups.
- Flow: a well-known id table is built in; `name` splits on the 100000 per-user base, mapping the 10k/20k/30k/40k ranges to `uX_aN` (including cache/ext/ext_cache), the 50k range to `all_aN` and the 99k range to isolated users; `idOf` reverses numeric input, symbolic names and those patterns.
- Output: bidirectional conversion between numeric ids and Android-style names, plus `suggestions()` for the sorted common list.

### `core/props/PermissionMode.kt` · 3292 B
- Entry: the permissions editor and the permission display in the properties sheet.
- Flow: constants cover setuid/setgid/sticky and the nine permission bits; `toSymbolic` handles the s/S/t/T casing rules, `toOctal` prints four octal digits, `parseOctal`/`parseSymbolic` validate input, and `typeChar` reads S_IFMT for directory and symlink.
- Output: pure functions, with `has`/`with` toggling single bits for the checkboxes.

### `core/props/DirectoryStats.kt` · 2570 B
- Entry: the properties sheet requests folder size and file/folder counts.
- Flow: `compute` returns once, `stream` emits as it goes; `walk` iterates with a deque, counts a symlink as one file without following it, and ticks a snapshot every 256 entries.
- Output: `DirStats(bytes, files, folders)`, running on IO and honoring cancellation.

### `core/props/PermissionApplier.kt` · 2100 B
- Entry: `PropertiesViewModel.applyPermissions` and `applyOwner` each instantiate one.
- Flow: it expands targets per the sub-file/sub-directory switches (skipping symlinks), then applies in reverse order so parents land last; failures are collected into name-carrying messages.
- Output: `Result(changed, failed)` for the view model to phrase.

### `feature/props/PropertiesViewModel.kt` · 6308 B
- Entry: `PropertiesSheet` calls `load` when the targets or the root switch change.
- Flow: it first decides whether root is needed (unreadable, or `RootPaths.needsRoot`), and when granted switches to `RootManager.access()` and `RootPosixApi`; a single item triggers `refreshStat` for mode, owner, group and link target, then `DirectoryStats.stream` keeps updating the size.
- Flow: permission, owner and time changes go through `applyTree` or `FileOperations.setModified`, after which items are refreshed and `changes + 1`.
- Output: `PropertiesUiState` (items, stats, stat, owner name, busy, message, whether via root); the incrementing `changes` drives the caller's refresh.

### `feature/props/PropertiesSheet.kt` · 25057 B
- Entry: the explorer's item action and multi-select menu entry "properties", that is `Dialog.Properties`.
- Flow: the bottom sheet shows location, type, size (with grouping), contained counts and modification time — for one item or many — plus the symbolic permissions and octal value parsed from stat, and owner/group with app labels.
- Flow: buttons open the permissions editor (checkboxes + octal + special bits + recursion), the owner editor (`AndroidIds.idOf` validation, a picker merging system ids and installed apps) and the time editor (`DateTimeText` parsing).
- Output: the path button copies every path to the clipboard; `onChanged` tells the caller to refresh, and edits land as `chmod`/`chown`/`setLastModified`.

## 25.6 Batch rename

### `core/rename/BatchRename.kt` · 10449 B
- Entry: `ExplorerViewModel`'s preview and apply, given the items, a `RenameRule` and the folder's existing names.
- Flow: `ordered` sorts by current order/name/date/size; `plan` compiles the date format and optional regex, and `expand` substitutes `{P}`, `{S}`, `{T}`, `{E}`, `{AN}/{AP}/{AV}/{AC}` and `{001}`-style counters, then flags invalid names, unchanged entries, duplicates and collisions.
- Flow: `apply` first moves entries whose new name collides with an old name to `.strata-rename-` temporary names, then renames them to their targets; any failure rolls the temporary names back.
- Output: `RenamePlan` (`changes`/`conflicts`/`canApply`) and a `Flow<OpProgress>`.

### `core/rename/ExifDate.kt` · 650 B
- Entry: `AndroidRenameInfo` calls it after reading an EXIF time string.
- Flow: it accepts only 19-character `yyyy:MM:dd HH:mm:ss` values, parsed by a non-lenient `SimpleDateFormat` in the given zone, and requires the whole string to be consumed.
- Output: milliseconds, or null.

### `core/rename/AndroidRenameInfo.kt` · 1646 B
- Entry: `ExplorerViewModel` creates one instance as the `RenameInfo` for batch rename.
- Flow: `exifTime` reads `TAG_DATETIME_ORIGINAL`, falls back to `TAG_DATETIME` and passes it to `ExifDate.parse`; `apk` uses `getPackageArchiveInfo` for label, package name, version name and version code; both are cached per path.
- Output: the metadata behind the `{E}` and `{AN}` placeholders.

## 25.7 Split and merge

### `core/tools/FileSplitter.kt` · 7979 B
- Entry: `ExplorerViewModel`'s split and merge tasks; `ToolDialogs` uses the same conversion functions for its estimates.
- Flow: `parseSize` parses text like `1.5g`, `partSize`/`partCount` derive the per-part size and count (capped at 10000, fewer than two parts is an error), and `partNames` reuses `BatchRename.expand` on `{P}{S}.{z001}` and checks for duplicates; `split` copies each part exactly and reads one extra byte to prove the source did not grow, while `merge` concatenates in the given order.
- Output: a `Flow<OpProgress>` that reports every new path; on error the written files are deleted.

## 25.8 File encryption

### `core/crypto/FileCipher.kt` · 10881 B
- Entry: `ExplorerViewModel`'s encrypt/decrypt tasks (password from a dialog), and the vault for password derivation and parameter validation.
- Flow: a 64-byte header holds the `STRATENC` magic, version, Argon2id and XChaCha20-Poly1305 ids, chunk bits, KDF parameters, salt and prefix; the password is NFC-normalized and passed to `NativeBridge.deriveKey`.
- Flow: the body is sealed per chunk, with a nonce built from the prefix, chunk index and a last-block flag that exposes truncation; decryption opens chunk by chunk, treating a first-chunk failure as a wrong password and later failures as damage, after validating the header ranges.
- Output: the `.senc` file or the restored file, with progress every 4 MB; failures clean up the partial output, and keys and plaintext buffers are zeroed in `finally`.

## 25.9 Bookmarks, checksums and the documents provider

### `core/bookmarks/Bookmarks.kt` · 4357 B
- Entry: `ExplorerViewModel`'s add/edit/remove/move and group operations, all pure functions.
- Flow: `normalize` strips trailing slashes and maps empty to `/`; `add` skips existing paths; `update` rejects blank names and paths already used elsewhere, and moves an entry to the end when it changes group; `move` reorders within a group, `deleteGroup` returns members to the default group. `encode`/`decode` use lenient JSON, normalizing and deduplicating by path.
- Output: a new list plus a failure `Result`; `Bookmark(name, path, group, treeUri)` is the persisted unit, and edits preserve `treeUri`.

### `core/bookmarks/BookmarkTrees.kt` · 4499 B
- Entry: bookmark row authorization checks, the folder-plus tree picker, restored bookmarks and `ExplorerViewModel.openBookmark`.
- Flow: `isAuthorized` checks `ContentResolver.persistedUriPermissions` for read access; `takePermission` persists read/write (falling back to read); `connectionFor` reuses a SAF connection by tree URI or updates/creates one with the default label; `bookmarkFor` returns a bookmark whose `path` is the connection's root and whose `treeUri` is the tree URI.
- Output: a saved SAF connection plus a `Bookmark` with `treeUri`; missing permission leaves the bookmark visible with a re-authorization hint.

### `core/bookmarks/BookmarkRepository.kt` · 1209 B
- Entry: `ExplorerViewModel` creates it at construction and collects `bookmarks`.
- Flow: DataStore (`strata_bookmarks`) holds a single JSON string key; `edit` decodes, transforms and re-encodes inside the transaction and `replaceAll` writes a restored list directly.
- Output: `Flow<List<Bookmark>>` and the latest list after a write.

### `core/checksum/Checksums.kt` · 2644 B
- Entry: the item action "checksum", where `ChecksumDialog` calls `compute`.
- Flow: it opens a seekable read channel through `FileAccess`, reads 1 MiB into one direct buffer and feeds that same block to CRC32, MD5, SHA-1 and SHA-256 so each byte is read once; any exception yields null.
- Output: `Result`, whose `rows()` gives four algorithm-to-digest rows, CRC32 padded to eight hex digits and the rest lowercase.

## 25.10 Cross-reference note
The dialogs and list shells live outside this volume: `ExplorerScreen`'s `Dialog` enum hosts the properties, export and checksum sheets, while `ToolDialogs` and `BookmarksSheet` belong to the explorer volume. This volume describes the algorithms and state only. All I/O goes through `FileAccess`, so root, Shizuku and remote differences are handled uniformly in `20`.
