# 62 · DEX, Hex and Databases

> Scope: `core/dex/`, `feature/dex/`, `core/hex/`, `feature/hex/`, `core/db/`, `feature/db/`.
> Open policy and routing for the DEX and Hex pages are covered in `10`; build logs and `runBuild` are covered in `45`, and the code-editor components (`CodeEditorView`, `FindBar`) in `80`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 62.1 DEX core (index, tree, search, conversion, decompile, smali)

### `core/dex/DexIndex.kt` · 4437 B
- Entry: `DexViewModel` calls `load` on every open; `DexTools.listClasses`, `classToSmali` and every reference jump go through it.
- Flow: `DexFileFactory.loadDexContainer` reads dex/apk/jar, collects each `DexBackedDexFile`, merges same-named types into one class table with `putIfAbsent`, and sorts the class list by lowercase fully-qualified name. `smali` runs baksmali's `BaksmaliOptions` (parameter registers, `.local`, sequential labels, debug info, API taken as `maxOf(24, dex.opcodes.api)`) into a `StringWriter`, then by default passes the text through `SmaliText.readable`.
- Resolution: `resolveMethod`/`resolveField` walk up `superclass` first, then expand interfaces breadth-first and return the declaring class; `target` turns a type/method/field reference into a `DexTarget`, and `SmaliOutline` narrows methods and fields to a line and column.
- Output: one cross-class index that the tree, search, jumps and write-back all build on.

### `core/dex/DexTree.kt` · 2852 B
- Entry: `DexViewModel` builds it from the class list once loading succeeds; the tree page reads `children` level by level.
- Flow: the initializer walks the classes once and records each package's direct classes, direct sub-packages and total class count including descendants; `children` first `compact`s away intermediate packages that hold no classes and have a single sub-package, then sorts packages by label and classes by simple name. `shown`/`landing` decide which visible path a compressed package lands on, and `parent`/`crumbs` build the tappable breadcrumb trail.
- Output: package nodes (`Package` with a count, `Class`) plus navigation paths; an empty filter degrades to a flat class list.

### `core/dex/DexSearch.kt` · 11689 B
- Entry: `DexViewModel.runSearch`; the query is a `DexSearchQuery` with one of five `DexSearchMode`s plus match-case, whole-word, regex and package-scope switches.
- Flow: `TextMatcher` does all matching — regex goes through a compiled `Regex` and skips empty matches, literals use `indexOf`, and whole-word checks boundaries with letters, digits and underscore. `CLASSES` compares fully-qualified names only; `STRINGS` first scans each dex `stringSection` into a set of matching strings and keeps only classes that actually reference them (annotations, field initial values, `StringReference`s in instructions); `METHODS`/`FIELDS` only accept declaration lines recognised by `SmaliOutline.member`.
- Concurrency: candidate classes are split across at most four threads, results are published in submission order and streamed out through callbacks; search stops at 2000 hits or when every class is scanned.
- Output: `DexSearchResult(hits, truncated, searched, total)`; `hit` trims context to 240 characters and reports the highlight range, while debug lines (`.param`, `.local`, `.source` and the like) never match strings.

### `core/dex/DexTools.kt` · 11427 B
- Update: dex→jar processes archive dex entries one at a time and translates classes in 1000-class slices with debug info skipped and converts unexpected failures (including OOM) into a reported build error, limiting peak memory to avoid OOM on large APKs.
- Entry: the conversion menu and save path in `DexViewModel`, plus the member sheet in `DexScreen`.
- Flow: `dexToJar` translates with dex2jar into a temp directory (topological sort, debug info kept), zips the result and deletes the directory; `disassemble` runs baksmali across threads and creates a sub-directory per entry for multi-dex input; `replaceClassSmali` assembles the edited smali into a class, merges it with the original classes (same type replaced, new types appended) and writes the dex; `replaceClassInApk` finds the dex entry holding the class, extracts it, rebuilds it and swaps it back with `ZipEditor.put`.
- Helpers: `extractDexContaining` pulls out the one dex Java decompilation needs, `assembleSmali`/`writeDex` pick opcodes per API level, and `DexClass` supplies FQCN, simple name, package name and the smali-relative path.
- Output: the on-disk work behind dex↔jar, dex→smali and single-class rewrites, reporting steps and sizes through `BuildListener`.

### `core/dex/DexConvert.kt` · 10197 B
- Entry: called from the build entry point, in the directions smali folder → dex and jar → dex.
- Flow: `smaliGroups` splits output only when two or more `classes`/`classesN` directories exist and every file sits under one of them, otherwise it keeps a single group; `smaliToDex` assembles group by group with `SmaliAssembler` and restarts the whole group at a higher API level when `apiFor` asks for one; `jarToDex` takes `.class` entries from the zip (skipping `META-INF/` and `module-info.class`) and hands them to R8's `D8` (`CompilationMode.DEBUG`, `DexIndexedConsumer` collecting bytes, at most 40 warnings logged).
- Output: a single dex becomes `base.dex`, multiple dexes become `base-dex/classes*.dex`; everything goes through `FileAccess` and avoids overwriting via `FsUtil.uniqueSibling`.

### `core/dex/JavaDecompiler.kt` · 5529 B
- Update: decompiling to Java extracts and decompiles each APK dex separately with a single jadx thread; GC runs between dex files to keep peak memory low.
- Entry: the Java view and the "decompile to Java" menu in `DexViewModel`.
- Flow: jadx `JadxArgs` skips resources and debug info, sets threads to the CPU count (1–4) and lifts the security policy except for the XML parser; `decompileToDir` calls `load` then `saveSources` into a directory; `decompile` installs a `classFilter` that keeps only the target class (plus `$` inner classes) and matches by full name, then `defpackage.` prefix, then simple name.
- Output: single-class Java source plus a member list — `members` binary-searches jadx `defPos` offsets into line numbers and emits field, constructor and method entries (types stripped of packages, constructors written as `Class(args)`) for the member sheet; or a directory of Java sources.

### `core/dex/SmaliAssembler.kt` · 5439 B
- Entry: `DexConvert.smaliToDex`, `DexTools.assembleSmali` and `replaceClassSmali`.
- Flow: it holds one dexlib2 `DexBuilder`; `add(source, text)` runs the smali flex lexer first, records ERROR-channel tokens as `SmaliError`, then parses to an AST and lets the tree walker fill the builder; both levels attach source file, line and column to recognition errors, and a failing call returns false while keeping the classes already processed.
- API: `apiFor` looks for `invoke-polymorphic`, `invoke-custom`, `const-method-handle` and `const-method-type`, raising the level to at least 28 when one appears.
- Output: on success `build()` writes the builder into a `MemoryDataStore` and returns the dex bytes; on failure it throws `SmaliSyntaxException` (line and column for a single error, a count for many), which the save path uses to place the cursor on the first error line.

### `core/dex/SmaliOutline.kt` · 3819 B
- Entry: the member sheet, the method/field modes of `DexSearch`, and member lookup from `DexIndex.target`.
- Flow: each line is tested for `.method` and `.field`; a method takes its name before `(`, splits parameters and return type by descriptor, reads `static` from the flags and treats `<init>`/`<clinit>` as constructors; a field splits name and type at the last `:`. `readable` turns descriptors into `int`, `String`, `byte[]`, and `params` uses `SmaliRefs.descriptorEnd` to split arguments.
- Output: `ClassMember(kind, name, descriptor, label, line, isStatic, nameColumn)`; `nameColumn` lets the editor select the member name exactly, and `findMethod`/`findField` serve jumps.

### `core/dex/SmaliRefs.kt` · 5407 B
- Entry: editor taps and the "go to definition" button hand a line and column to `at`.
- Flow: it first locates the comment start and the string-literal spans, and ignores everything inside literals; it then scans every `->` into an "owner → member" reference (`(` means method, `:` means field), parsing the whole signature on `.method` lines; finally it sweeps bare type descriptors that start at a delimiter. `descriptorEnd` accepts array prefixes, primitives and `L…;` forms and gives up on an illegal character.
- Output: a `RefSpan(start, end, ref)` list and a column-to-`SmaliRef` mapping; when resolution fails the view model distinguishes "not in this file" from "not defined on this class".

### `core/dex/SmaliText.kt` · 5276 B
- Entry: `DexIndex.smali(readable = true)`, the string mode of search, and reference scanning.
- Flow: `readable` advances character by character and only decodes `\uXXXX` inside string literals — surrogate pairs are combined into a code point, `visible` rejects control, format, private-use, unassigned and separator characters, and anything rejected keeps its original escape; `literals` and `commentStart` supply the in-line string and comment boundaries, and `unescape` handles `\n`, `\t`, `\uXXXX` and similar.
- Output: more readable smali text, plus the shared "what is a string and what is a comment" test used by search and reference scanning.

## 62.2 DEX UI

### `feature/dex/DexScreen.kt` · 36310 B
- Entry: `Route.Dex` from `AppShell`, receiving `path`, `originalPath`, `onBack`, `onLocate` and `onSignApk`; the view model comes from `viewModel()`.
- Three states: an open class shows the class page, an open search shows the search page, otherwise the class tree; back steps out of search, clears the filter, goes up a package, then leaves. The tree page's top bar shows the file name and class count (marked read-only when not editable), followed by a class-name filter, breadcrumbs, package/class rows and the conversion menu; the search page has a query field, mode chips, match-case/whole-word/regex/package chips, a progress bar and the hit list, with the matched range highlighted through `AnnotatedString`.
- Class page: a Smali/Java segmented button switches views, the code is hosted by the sora editor, and `TextMateEngine` attaches grammar highlighting for `source.smali`/`source.java` and picks a theme by background lightness. In read-only mode a tap on a smali reference jumps straight there; while editing, save and jump buttons appear, `FindBar` searches inside the class, and the member sheet lists members in a bottom sheet that jumps to the member name.
- Output: `BuildDialog` shows build progress; leaving with unsaved changes asks save/discard/cancel according to `DexLeave`; a rebuilt APK prompts for signing and calls back `onSignApk`.

### `feature/dex/DexViewModel.kt` · 23031 B
- Entry: `DexScreen` starts it with `open`; all state lives in one `DexUiState`.
- Opening: only `.dex`, `.apk` and `.jar` are editable; when a file cannot be read, the root or Shizuku `FileAccess` materialises it into `cache/dex-view`, and once the index is built on `Dispatchers.Default` the tree is created alongside it, with failures landing in `error`.
- Editing and saving: `openClass` sets `leave` for the UI to arbitrate when there are unsaved edits; smali comes from the index disassembler, the Java view first extracts the containing dex and hands it to jadx, and member lists are cached; `dirty` comes from comparing the edited text against `savedSmali`. `save` picks its step sequence per bare dex, apk or jar, runs `replaceClassSmali` or `replaceClassInApk` through `runBuild`, materialises the result back, then reloads the index and tree.
- Output: one `DexUiState` drives the tree, search and editing views; queries pass `TextMatcher.check` first, hits stream to the UI in 150 ms batches and can be stopped, and opening a hit sets `fromSearch` and hands the match position to the editor as `find`. `toJar`/`toSmali`/`toJava` go through `fileTask` — an unwritable folder switches to root/Shizuku, generating into the cache and copying the tree over afterwards.

## 62.3 Hex documents, codecs and search

### `core/hex/ByteSource.kt` · 3683 B
- Entry: `HexEditorViewModel.open` calls `ByteSources.openAny`; `HexDocument` only ever sees the `ByteSource` interface.
- Flow: the interface exposes size, a writable flag, region reads and writes, and forward/backward search. `open` picks `NativeByteSource` (size, read/write and search all go to `NativeBridge`) when the native bridge is available and `FileChannelByteSource` otherwise (`RandomAccessFile`, followed by `fd.sync` on writes). `openAny` tries local access first and only switches to `RootManager.openChannel` wrapped in `ChannelByteSource` when root is enabled and the file is not locally writable: it tries writable, then falls back to read-only.
- Output: one entry point for region reads and searches plus the writability verdict; out-of-range or read-only writes throw a localised `IOException`.

### `core/hex/ChannelByteSource.kt` · 1832 B
- Entry: `ByteSources.openAny` wraps a `FileChannel` in it when taking the root route.
- Flow: reads loop `channel.read` at a position until the buffer is full or the file ends, shrinking the array on a short read; writes advance the same way and then call `force(false)`; search is delegated to `ChunkedSearch`; every access holds a lock on the channel.
- Output: positional reads and writes over the root channel, with size and bounds behaviour matching the local implementation.

### `core/hex/ChunkedSearch.kt` · 2844 B
- Entry: searches from all three byte sources and from `HexDocument` land here.
- Flow: 64 KB chunks by default; a forward search over-reads "pattern length minus one" bytes per chunk as overlap and returns the absolute offset on a hit; a backward search slices from the target end downwards with the same overlap. Inside a chunk it filters on the first byte and compares byte by byte (`indexIn`/`lastIndexIn`), so the whole file is never held in memory.
- Output: the absolute offset of a byte pattern; empty patterns, out-of-range starts and files shorter than the pattern all return -1.

### `core/hex/HexDocument.kt` · 5726 B
- Entry: `HexEditorViewModel` constructs it from an already-open byte source, with a 4 KB page size and a 512-page cache cap.
- Flow: reads assemble pages first and then overlay the pending changes (offset to new byte); `write` records the previous bytes, drops bytes equal to the original from the overlay, stores the differing ones, pushes an undo entry and clears the redo stack; `undo`/`redo` replay the deltas through `applyRaw`. `isDirty`, `modifiedCount` and `modifiedOffsets` let the UI mark changed bytes.
- Saving: `save` merges consecutive overlay offsets into runs, writes each run back to the source, then clears the overlay and page cache and returns the byte count; `find` delegates to the source when the overlay is empty and otherwise reads through the chunked search, so unsaved edits are searchable.
- Output: an in-memory, save-on-demand editing model; `replaceAll` only supports overwrite-in-place of equal length.

### `core/hex/HexCodec.kt` · 10413 B
- Entry: editor rendering, the inspector, find and replace, copy and paste, and the offset dialogs.
- Flow: `toHex`/`parseHex` convert between bytes and hex text (accepting space, comma, colon, semicolon and a `0x` prefix, with an even number of digits); `formatOffset` prints at least 8 uppercase hex digits sized to the file, and `parseOffset` accepts either radix and rejects negatives; `byteToHex` and `asciiChar` feed the cells and the ASCII preview.
- Types and byte order: `HexDataType` covers hex, ASCII, UTF-8, UTF-16, GBK and every signed/unsigned fixed-width integer plus floats, with `endianSensitive` flagging the types affected by byte order; `encode` packs with the requested order and validates integers through `BigInteger`, handling `UInt64` bounds separately.
- Output: `copyAs` supports hex, decimal, binary, ASCII, Base64, SHA-1, MD5 and CRC32, `pasteFrom` accepts five input formats with per-item validation, and `inspect` interprets up to 8 bytes at the cursor as binary, integers of each width and floats, with a dash when bytes are missing; invalid input is reported as a localised `IllegalArgumentException`.

## 62.4 Hex editor

### `feature/hex/HexEditorScreen.kt` · 37266 B
- Entry: `Route.Hex` from `AppShell`, receiving `path`, `rootEnabled` (from the root setting) and `onBack`.
- Paging and positioning: the available width and roughly 33.5 dp per byte decide whether a row holds 4, 8 or 16 bytes; the `LazyColumn` renders one `HexRow` each — offset at the left, hex byte cells, ASCII at the right, with distinct background and text colors for cursor, selection and modified bytes, and a half-typed nibble shown as `X_`; `snapshotFlow` hands the first visible row and visible row count to the view model to pick the load window, and a changed `scrollSeq` scrolls near the target row.
- Interaction: tap selects, long-press starts a selection; back exits search, then cancels a pending nibble, then clears the selection, then leaves. The top bar carries undo, redo, save, search and a menu (go to offset, select range, copy as, paste from, zero fill, byte order, inspector); leaving with unsaved changes asks save/discard/cancel. `SearchPanel` picks a search type and byte order, searches forward or backward and runs replace or replace-all; `InspectorPanel` shows each width in two columns and toggles byte order; `HexKeypad` is a two-row 16-key nibble pad, hidden for read-only files.
- Output: an editor that loads as it scrolls and edits bytes directly; messages go through the snackbar and the unsaved prompt reuses the shared expressive components.

### `feature/hex/HexEditorViewModel.kt` · 15898 B
- Entry: `HexEditorScreen` starts it with `open`; `rootEnabled` decides whether the root channel is allowed.
- Window: it tracks the first visible row and the visible row count, reads a window of at most 1 MB with 96 extra rows on each side, and reloads only when the viewport is not covered; `byteAt` reads from the window and shows a placeholder outside it. Disk access is serialised by one `Mutex`, and an incrementing sequence number drops stale results.
- Editing and positioning: `tap` extends into a selection when an anchor is set, `longPress` sets the anchor, and `goto`/`selectRange` validate the range before requesting a scroll; `typeNibble` merges two nibbles into a byte and advances the cursor, `fillSelection` and `pasteFrom` are capped at 4 MB and truncate at end of file; `undo`/`redo` reuse the document stacks and follow the cursor.
- Output: `HexUiState` drives the window, selection, inspector and keypad; `find` starts from the cursor or the previous hit and wraps around at the end, `replace` needs an equally long pattern and replaces one occurrence or all, `save` flushes the document and refreshes the dirty and undo flags, and `copyAs` plus the inspector read bytes on an IO thread.

## 62.5 Database editor

### `core/db/DatabaseEditor.kt` · 12947 B
- Update: DB tables are browsed with a rowid column when available and SQL write results trigger the caller write-back path.
- Entry: `DbViewModel` opens a local `.db`/`.sqlite` file and runs every table/SQL operation on an IO thread.
- Flow: `open` chooses read-write or read-only flags; `tables` reads `sqlite_master`; `columns` runs `PRAGMA table_info`; `readTable` first tries `SELECT rowid AS _rowid_, *` and falls back to plain `SELECT *` for WITHOUT ROWID tables; `query`/`execute` return up to 500 rows or run `execSQL`; `updateRow`/`deleteRow` bind values by column and rowid.
- Output: typed `DbTableInfo`, `DbColumn` and `DbResult` values consumed by the database screen; identifiers are quoted.

### `feature/db/DbViewModel.kt` · 15235 B
- Update: databases in restricted or read-only locations are copied through root/Shizuku access into a writable cache copy; row edits, deletes and write SQL statements are written back to the original file using the privileged access.
- Entry: `DbEditorScreen` calls `load(path, rootEnabled)` when the route opens.
- Flow: an unreadable database is copied through root or Shizuku access into `cacheDir/db-editor` and opened read-only; table selection loads columns and 200 rows; `runSql` executes the SQL editor text; `updateRow`/`deleteRow` then reload the current table.
- Output: `DbUiState` with tables, current table, result grid, SQL mode, read-only flag and transient messages.

### `feature/db/DbEditorScreen.kt` · 39778 B
- Update: DB files use the `FileKind.DB` database icon; the editor UI is unchanged and reports read-only only when no writable privileged path exists.
- Entry: `Route.Db` from `AppShell`; `OpenResolver` sends `.db`, `.sqlite`, `.sqlite3` and `.db3` files to it.
- Flow: the top bar toggles SQL mode and refreshes; the table list uses Expressive `ListItem` rows; the result grid is a monospace table with horizontal row scrolling; tapping a row with a rowid opens an edit dialog and a delete action; SQL mode offers a multiline editor plus execute and result grid.
- Output: an Expressive Material 3 database browser and editor; errors and save/delete confirmations render inline or in the snackbar.

## 62.6 Division of labour with neighbouring volumes
Opener selection, extension checks and the stack push for `Route.Dex` and `Route.Hex` live in `10`; dex entries inside archives and APK signing are outside this volume. `core/dex` only handles one dex container and `core/hex` knows nothing about file formats; both receive their path and permissions from their own view model.

## 62.7 Hex multi-file and database UI improvements (v2.3.0)

### `feature/hex/HexWorkspace.kt` · 1227 B
- See the multi-file section in `80`; `HexEditorScreen` keeps one `HexEditorViewModel` per path through this workspace.

### `core/db/DatabaseEditor.kt` · 12947 B
- Update: `DbColumn` now carries not-null, default value and primary-key flags; adds `DbFilterKind` (contains/equals/gt/ge/lt/le/starts/ends), `indexes` and `triggers` queries; `readTable`/`countRows` build WHERE by filter kind.

### `feature/db/DbViewModel.kt` · 15235 B
- Update: table structure (columns, indexes, triggers, create SQL) is loaded with the data page; filtering uses `filterKind` plus `clearFilter`; SQL execution records elapsed time.

### `feature/db/DbEditorScreen.kt` · 39778 B
- Update: selecting a table shows Structure and Data table tabs; the structure tab shows basic info, fields (primary key/not null/default), indexes and triggers; the filter bar adds condition kinds and clear; the SQL panel adds example statements, execution time and result statistics.

## 62.8 Second test-round fixes (v2.3.0)

- `core/db/DatabaseEditor.kt`: `query` reads cells by cursor type, shows BLOBs as `x'HEX'` text and restores that format to bytes on write, fixing "Unable to convert BLOB to string"; `tables` now carries column/row counts and global `allIndexes`/`allTriggers` queries were added.
- `feature/db/DbEditorScreen.kt`: the database home adds Tables/Views/Indexes/Triggers tabs; table items show field and row counts; index and trigger pages list names, owning tables and contents.
- `feature/db/DbViewModel.kt`: loads global index and trigger lists with the database.
