# 60 · Archives

> Scope: all of `core/archive/` and `feature/archive/`.
> How archives are opened and where compression starts is covered in `10` and `20`; progress and conflict models in `15`; the conflict preference in `50`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 60.1 Creation and formats

### `core/archive/ArchiveCreator.kt` · 21042 B
- Entry: the explorer's compress and compress-each actions hand a `FileItem` list plus `ArchiveOptions(format, level, password, encryptNames, splitSize)` to `create` / `createEach`; an existing target throws immediately.
- Flow: `ArchiveFormat` offers fifteen values — ZIP, 7Z, TAR and its gz/bz2/xz/zst/lz4 variants, single-stream gzip/bzip2/xz/lz4/zstd, DSHZ and GSHZ. `singleStream` accepts only one non-directory item and errors otherwise; only ZIP, 7Z and DSHZ take a password, and single-stream formats and GSHZ cannot split (DSHZ produces its own volumes). `defaultName` / `fileName` strip a known extension before appending the target one. Before writing, `collectWork` flattens the tree (sorted by name, symlinks skipped, empty directories kept as entries); then the format decides the writer — ZIP uses commons-compress, ZIP with a password switches to zip4j AES-256, 7Z uses LZMA2 or COPY for STORE, TAR wraps the matching compressor around a tar stream, single-stream formats do a bare compression, DSHZ goes through `DshzArchive.create`, and GSHZ writes the official indexed GSHZ format through `GshzArchive.Writer` with no password, recovery record or compression level.
- Flow: the six `CompressionLevel` values are folded into each algorithm's parameters — deflate 0/1/3/6/8/9, zip4j from NO_COMPRESSION to ULTRA, an LZMA2 preset with niceLen/depthLimit, bzip2 block size 1–9, zstd 1–19. Formats with `supportsLevel = false` ignore the choice; GSHZ always uses the official writer's fixed default level. Destination outputs are buffered with the 256 KiB copy buffer instead of the default stream buffer, and gzip uses the same 256 KiB internal buffer. Splitting happens after the whole file is written: it is cut into `splitSize` chunks named by `ArchiveVolumes.partName`, then the original is deleted; DSHZ handles its own split volumes.
- Output: the finished archive and `OpProgress.Finished`; any mid-write error deletes the half product before rethrowing; `createEach` avoids collisions per item via `uniqueSibling` and reports separate success and failure counts.

### `core/archive/ArchiveVolumes.kt` · 2008 B
- Entry: archive listing, file-type coloring, export and split creation all ask whether a name belongs to a volume set.
- Flow: `^(.+)\.(\d{3})$` yields base name and part number; `baseName` counts as a volume only when the base is itself a readable archive name, while `anyBaseName` skips that check, so a user-created `notes.001` stays an ordinary file; `partName` produces the zero-padded 001 sequence.
- Output: the volume base name, part number and an `isSplitMember` answer — the first part looks for the next one and later parts look for the first one, so the last part can also open the merged preview; the same check drives `FileKind.ARCHIVE` and whether later parts are hidden.

### `core/archive/DshzArchive.kt` · 7662 B
- Entry: `ArchiveReader.list`, `ArchiveManager.extract`, `ArchiveCreator` and the archive screen's repair action call this bridge; the container format itself is owned by the vendored pure-Java `io.github.disbishxb.dshz` library under `app/src/main/java`.
- Flow: `Archive.open` reads a single volume, a `.dshz.NNN` volume set or a headerless stream, validates the footer and central directory with xxh3, derives the Argon2id key from the stream header, and decrypts frames with XChaCha20-Poly1305. The whole volume set is staged into one temporary directory when any part is unreadable, so root-only archives and sibling discovery still work. Missing or wrong passwords become `PasswordRequiredException` / `WrongPasswordException`.
- Flow: creation mirrors the selected tree into a temporary directory, calls `Dshz.create` with the chosen zstd/store method, password, split size and the optional recovery record percentage / recovery volume count, then publishes every product through the target `FileAccess`, so restricted destinations are written through root.
- Flow: `repair` runs the library's Reed–Solomon repair on the IO dispatcher — recovery volumes rebuild a missing or damaged volume, the recovery record patches damaged blocks, and the UI reloads the entry list afterwards.
- Output: `ArchiveEntry` rows or extracted streams through `Sink`.

### `core/archive/GshzArchive.kt` · 2478 B
- Entry: `ArchiveReader.list`, `ArchiveManager.extract` and `ArchiveCreator`'s GSHZ writer call this bridge; unreadable sources are first staged through `FileAccess` into a temporary directory.
- Flow: only the official GSHZ 1.0 indexed reader (`io.github.disbishxb.gshz.GshzArchive.Reader`, magic `GSHZ1IDX`) is used; the legacy prototype streaming format is not read. `list` reports each indexed name and size (negative sizes become directories), while `extract` walks the index, maps directories and files to `Sink`, forwards cancellation and returns the number of extracted files. `ArchiveCreator` writes with the official `Writer` and `protect = false`.
- Output: archive entries or the extracted file count; malformed or legacy-format input fails in the official reader instead of falling back to a second parser.

### `core/archive/ChmArchive.kt` · 3840 B
- Entry: `ArchiveReader.supports`/`list` and `ArchiveManager.isExtractable`/`extract` route CHM files here, so the archive viewer and the long-press "View content"/"Extract" actions work for CHM files as well; the default opener stays the CHM reader.
- Flow: unreadable sources are staged through `FileAccess` into a temporary directory; `ChmFile` opens the book and `enumerate` collects only `NORMAL` files and directories, hidden metadata such as `/#SYSTEM` and helper maps stay out of the list. `list` returns normalized entries and `extract` writes each normal object through `Sink`, checking `isActive` between entries.
- Output: archive entries or the extracted file count; CHM is read-only (never editable), needs no password and cannot be split or created.

## Vendored DSHZ library

`app/src/main/java/io/github/disbishxb/dshz/` holds the pure-Java DSHZ container implementation: headers and central directory (`Fmt`, `LE`, `Xxh3`), the streaming reader (`StreamReader`, `SegReader`), frame compression (`ZstdCodec`, backed by zstd-jni on Android), encryption (`Crypto`), and the volume writer (`VolWriter`). Recovery support lives in `Ecc` (recovery record), `Galois16` / `ReedSolomon` (GF(2^16) erasure code) and `Recovery` / `Repair`; `Dshz` exposes `open`, `create`, `extract`, `test` and `repair`. Keep this copy in sync with the `dshz` repository's `java/` sources, except `ZstdCodec` which uses the Android native zstd on this side.

## Vendored GSHZ library

`app/src/main/java/io/github/disbishxb/gshz/` is the official GSHZ 1.0 Java implementation: `GshzArchive` provides the indexed `GSHZ1IDX` reader/writer, `Gshz` keeps the shared path-validation helper (its legacy streaming API is no longer used by Strata), and `internal/zstd/` carries the bundled pure-Java Zstd codec adapted from Aircompressor. The GSHZ code is MIT-licensed and the Zstd codec is Apache-2.0; the Aircompressor LICENSE/NOTICE ship under `app/src/main/assets/licenses/` and the READMEs credit gshz-java and gshz-archive.


## 60.2 Reading and extraction

### `core/archive/ArchiveReader.kt` · 10473 B
- Entry: the archive screen, list export, archive comparison and the action sheet ask `supports` / `isZip` / `canUpdate` about capabilities, then call `list` for the entries.
- Flow: DSHZ is dispatched first to `DshzArchive.list`, GSHZ to `GshzArchive.list` (indexed format only) and CHM to `ChmArchive.list`; other volumes are detected and stitched into one seekable channel through `SplitChannel`; ordinary files are read locally, falling back to the root channel when unreadable and root is granted. Dispatch is by extension: ZIP family (including jar/apk/apks/xapk/apkm/war/aar/mtz/strp and suffixes declared by plugin `actions.archives`) uses `ZipFile` and reports size, compressed size, time, the encryption flag and whether the entry is STORED; 7z uses `SevenZFile` and clears `SevenZKeys` afterwards; tarballs are decompressed and their headers read one by one; a single-stream file becomes one virtual entry named without its extension; RAR cannot be read at random offsets, so it reports an explicit error and the caller falls back to the file path.
- Flow: `ArchiveTree` indexes normalized paths, synthesizes missing parent directories and lets real entries displace synthesized ones; `normalize` unifies backslashes and drops empty segments and `.`.
- Output: the `ArchiveEntry` list and tree; the tree offers `list` / `files` / `sizeOf` for per-directory display, whole-folder extraction and size totals, and `canUpdate` is true only for the ZIP family, which is what lets the UI offer editing.

### `core/archive/ArchiveManager.kt` · 20087 B
- Entry: the explorer's extract action and the archive screen's "extract to" pass the archive path, destination, optional password, an `ArchiveSelection` and a `Conflict` to `extract`; in `ArchiveSelection(paths, base)` empty `paths` means the whole archive and `base` drops the upper path so entries land in the current directory; `isExtractable` / `extractionFolderName` serve the action sheet and the default folder name; `createZip` is a thin wrapper kept for older callers.
- Flow: dispatch by extension to DSHZ / GSHZ / CHM / zip / 7z / rar / tar / single stream. DSHZ (including its split volumes) uses `DshzArchive.extract` with the optional password; GSHZ uses `GshzArchive.extract` through an `Output`-backed `Sink`, emits byte progress and accepts no password; CHM uses `ChmArchive.extract` through the same sink and is read-only. ZIP is first scanned without a password; only when an entry carries the encryption flag does it demand a password and switch to zip4j streaming. 7z normalizes commons-compress `PasswordRequiredException` and IO errors into `PasswordRequiredException` / `WrongPasswordException` and clears the key cache at the end. RAR first stages unreadable volumes to a temp directory via `RarArchive.readable`, then streams through `NativeBridge.rarStream` entry by entry (`RarSink` begin/write/end), translating error codes with `RarArchive.failure`. TAR and single-stream inputs wrap gzip/bzip2/xz/zstd/lz4 by suffix, and 7z/RAR progress reports no total when it is unknown.
- Flow: `Output` is the single write path — it maps entry names through the selection, joins the destination path and verifies the canonical result still sits inside the destination, raising `SecurityException` to stop zip-slip; conflicts are handled as SKIP, KEEP_BOTH via `uniqueSibling`, or OVERWRITE, creating parent folders as needed; a failed destination write is wrapped as `DestinationException` so it is not mistaken for a wrong password.
- Output: the destination folder and an entry count; a full rollback happens only for a missing or wrong password, or cancellation, and only when the destination folder was created by this run — other failures keep what was already extracted.

### `core/archive/RarArchive.kt` · 4723 B
- Entry: `ArchiveManager` calls `readable` for a path the native bridge can open before extracting, `list` for headers, and `failure` to translate codes; `isRar` / `baseName` / `firstVolume` are reused for reading and naming.
- Flow: volumes are recognized as `name.partN.rar`; `firstVolume` pulls any part back to the first one, and `volumes` collects every part with the same base, sorted by name. A readable first volume goes straight to the native bridge; when it is unreadable (a SAF source, say), each part is copied into `java.io.tmpdir/rar-stage-*` first and `cleanup` removes that directory afterwards.
- Flow: the bridge returns `\0`-separated header lines and `parseHeader` reads name, flags, size, packed size and modified time; `FLAG_ENCRYPTED` / `FLAG_DIRECTORY` / `FLAG_LINK` decide encryption, directories and skipping symlinks.
- Output: `Header` rows and `ArchiveEntry` values; missing password, wrong password, bad data, cannot open, not a RAR, oversized dictionary, out of memory and cancellation each map to a matching exception, and an unavailable bridge reports "extractor unavailable".

### `core/archive/SevenZHeaderCrypto.kt` · 5261 B
- Entry: when `ArchiveCreator` writes a 7z with "encrypt file names" enabled, it calls `encryptHeader` on the finished file after `finish`.
- Flow: it reads the 32-byte start header to verify the 7z signature, takes NextHeaderOffset and NextHeaderSize, then seeks to and reads the unencoded header; a random IV and a key derived through `SevenZKeys` drive AES-CBC, and the key is zeroed afterwards.
- Flow: it assembles the EncodedHeader by hand — AES codec id, cycles=19 and IV, the decoded size, and the CRC32 of the original header; the ciphertext is written at the original header offset and the file truncated, then the start header's NextHeaderOffset/Size and the EncodedHeader CRC are rewritten along with the leading 8-byte start-header CRC.
- Output: a 7z whose entry names also require the password; malformed structures (not 7z, empty header, already-encoded header) throw, and `ArchiveCreator`'s cleanup then deletes the target.

### `core/archive/SevenZKeys.kt` · 2566 B
- Entry: the 7z read and write paths call `key` / `derive` from `SevenZHeaderCrypto` and from the commons-compress AES decoder.
- Flow: `derive` implements 7z key derivation — without hashing it takes the first 32 bytes of salt plus UTF-16 password, otherwise it builds a block of salt, password and an 8-byte counter and hashes it with SHA-256 `1 shl power` times, with power capped at 24; `utf16` produces little-endian UTF-16 bytes.
- Output: a 32-byte key; `key` caches eight of them in an LRU keyed by the SHA-256 of password, salt and rounds, `clear` zeroes the cache, and `derivations` counts real derivations so cache reuse is visible.

## 60.3 Editing

### `core/archive/ZipEditor.kt` · 4060 B
- Entry: rename/delete/add on the archive screen, write-back after editing (`ArchiveViewModel.applyUpdates`), and the ARSC and DEX tools writing back into an APK all call `put` / `putAll` / `add` / `delete` / `rename`.
- Flow: `checkEditable` rejects split and encrypted archives first; rename moves the whole subtree and keeps directory slashes, throwing when the target already exists or the entry is missing; delete matches "equal path or starts with `path/`" and returns the number removed; `add` flattens the source tree into entry names, optionally under a target directory prefix.
- Flow: writes keep each existing entry's compression method (skipping AES_INTERNAL_ONLY), while new entries store `resources.arsc` and `.so` and deflate the rest; an entry that already exists is `removeFiles`d before `addFile`, so no duplicate entries appear.
- Output: an in-place modified zip or apk; split and encrypted archives stay read-only, so editing is offered only for unencrypted ZIP-family files.

## 60.4 Archive UI

### `feature/archive/ArchiveScreen.kt` · 31392 B
- Update: the archive path-card spinner, full-content veil and a linear progress bar above the path card all appear immediately with loading; nested entry materialization participates in the same loader. The archive entry list also shows a draggable vertical scrollbar when its content overflows, disabled while loading.
- Update: the loading veil now covers the whole archive content (including around the rounded path card), the path card is redrawn above it with a circular spinner while archive or nested-entry preparation is loading, and materializing a nested archive also triggers the delayed loader.
- Entry: `AppShell` maps `Route.Archive` here with the path, original path, other pane directory, `ArchiveActions` (back, open file, sign, locate, open ARSC) and the conflict policy from settings; `LaunchedEffect(path)` opens the archive and `LifecycleResumeEffect` re-checks entries for outside edits when the screen resumes.
- Loading: while `ArchiveViewModel` loads a clicked archive or a nested archive, `s.loading` drives a one-second delay; before the delay the previous entry list stays visible, and after it a tinted `LoadingIndicator` overlay covers the content. The top bar has two states — the selection state shows the selected count, select-all, extract, rename (single entry only) and delete (only when `canUpdate`); the normal state shows the archive name, entry count and a read-only note, with extract-all and an overflow menu (add files, sign APK, export list, show in files). The list renders through `FileRow` with an up row, an empty-folder state and an inner-path card; tapping a directory enters it, tapping `resources.arsc` on a writable archive opens the ARSC editor, and any other entry is `materialize`d to the cache before the opener takes it.
- Flow: dialogs sit behind `ArchiveDialog` — extract (new folder, next to the archive, or the other pane, with an editable path and a password field when encrypted), rename, delete, password (rememberable, re-prompted with an error, then continues opening the pending entry), and the leave prompt for a modified APK; extraction conflicts go to `TransferDialog`, and a failed write-back shows an encode error offering "edit again" or "discard edits".
- Output: the full-screen archive browser; `rememberStrataPicker` multi-select files are copied to `cache/archive-add/*` before `vm.add`; back clears the selection, then goes up, then leaves — the screen itself performs no file operations and forwards everything to the view model.

### `feature/archive/ArchiveViewModel.kt` · 24087 B
- Entry: obtained by `ArchiveScreen` through `viewModel()`; `open(path, originalPath)` resets state and loads a remembered password from `PasswordStore`, and does not rebuild when the path is unchanged and no error is showing.
- Flow: `reload` builds the tree with `ArchiveReader.list` on the IO dispatcher, sorts "directories first, case-insensitive" and keeps the current directory when possible; on a missing password it checks the password store once more, on a wrong password it forgets the password and sets `passwordNeeded` / `wrongPassword`; `submitPassword` writes or clears the store depending on "remember"; archives that cannot be read locally fall back to the root channel.
- Flow: `materialize` extracts only the single entry into `cache/archive/<path digest>`, decodes binary XML to text automatically (`decodeXmlInApk` inside APKs) and dumps `resources.arsc` to a side file; `checkModified` compares timestamp and length to find entries edited outside the app, and `applyUpdates` records steps through `runBuild`, re-encodes binary XML and writes back with `ZipEditor.putAll`, turning a failed encode into `EncodeError` while keeping the cached copy.
- Output: `ArchiveUiState` (entries, directory, selection, modified list, task, dialogs) drives the UI; before extracting it narrows the selection to the current directory and detects files already present at the destination, mapping `ConflictChoice` ask/keep-both/overwrite/skip onto `Conflict`; delete, rename and add share `runTask`, which plays a sound on success and shows a message on failure; a modified APK sets `apkChanged` for the leave prompt, and `onCleared` zeroes the password and deletes the cache.

## 60.5 Boundary notes
RAR relies entirely on the native bridge; this volume only handles volume resolution, header parsing and error-code translation. The 7z AES decoder is patched in by `StrataAesDecoder.install()` during `ArchiveManager` initialization. Anything beyond ZIP capabilities (7z header encryption, RAR, tarballs, single-stream formats, split sets, CHM) is read-only, and the editing actions disappear from the UI accordingly.

## 60.5 Plugin archive suffix recognition (v2.3.0)

### `core/archive/ArchiveManager.kt` · 20087 B
- Update: `isExtractable`, `extract` and `extractionFolderName` treat suffixes declared by `PluginRuntime.isArchive` as ZIP containers, matching `ArchiveReader`; opening contents from plugin-declared archives no longer reports "Unsupported archive".

## 60.6 Second test-round fixes (v2.3.0)

- `core/archive/ArchiveManager.kt`: `zipSuffixes` now includes `.strp` and `.aar`, so opening contents from a plugin package viewed as an archive no longer reports "Unsupported archive"; plugin `actions.archives` suffixes remain ZIP containers.
