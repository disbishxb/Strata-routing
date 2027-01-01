# 15 · Shared Models and Utilities

> Scope: `core/model/`, `core/util/`, `core/i18n/`, `core/permission/`, `core/open/`, `feature/open/`, `core/color/`, `feature/color/`, `core/art/`.
> Settings repository keys are covered in `52`, file-list rendering in `20`, the viewers in `68`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 15.1 Shared models

### `core/model/FileItem.kt` · 1535 B
- Entry: the row data for the file list, the selection set and the action sheet, always built by `FileItem.of(file)`.
- Flow: it carries name, absolute path, directory flag, size, modified time, hidden flag, read/write capability (root access always counts as writable), symlink flag and `FileAccess`; `extension` is lowercased and empty for folders.
- Output: the input for `FileKinds`, the sort comparators and `OpenResolver`; `access` decides whether later reads go through local, root or remote.

### `core/model/Prefs.kt` · 3330 B
- Entry: the settings repository reads and writes six groups — list, behavior, operations, backup, security, reader.
- Flow: `ListPrefs` covers view mode, thumbnails, APK icons, date and size display, the 24-hour clock, units, extensions and the Persian calendar; `BehaviorPrefs` covers the start folder (with overrides for the left, middle and right pane), double-back-to-exit and icon-tap-selects; the rest cover conflicts, backup, security and reading.
- Output: each settings page rewrites only its own group; the repository persists it.

### `core/model/Pane.kt` · 1283 B
- Entry: the explorer state, the view model, the bottom bar and the settings all speak this vocabulary; `SettingsRepository` stores the mode name in DataStore.
- Flow: `Pane` is the three explorer columns — `LEFT`, `CENTER`, `RIGHT` — with `isEdge` telling the edge panes apart from the middle one and `counterpart` giving the pane a two-pane action targets (the middle one falls back to the right). `PaneMode` is `SINGLE`, `DUAL` or `TRIPLE`; `panes(active)` returns the columns to draw in screen order (the single mode shows only the active one), and the `Pane.visibleIn(mode)` extension maps a pane that a mode cannot show onto the left pane, which keeps the active pane valid when the user switches back to dual mode.
- Output: a tiny, dependency-free model so the settings layer can describe the pane mode without importing the explorer feature.

### `core/model/Sort.kt` · 2610 B
- Entry: `ExplorerState` and the picker sort their lists by it, and the settings page edits it.
- Flow: `SortOrder.comparator` compares by name (case-insensitive), size, date or type, `descending` reverses it and `dirsFirst` wraps it with folders first; `FolderSorts` keeps per-folder overrides keyed by the normalized path, capped at 500 entries and evicting the oldest, with `encode`/`decode` over JSON. `SortScope` (`ALL`, `PANE`, `FOLDER`) names the three targets the sort sheet edits.
- Output: `StrataSettings.sortFor(path, pane)` starts from the pane's saved order when present, otherwise the global order, then applies the folder override; the list sorts with it.

### `core/model/ActionLayout.kt` · 16484 B
- Entry: the repository's `actions` is restored from the `ACTION_LAYOUT` key via `ActionLayout.decode`, and `ToolbarPage` writes it back through `editActions`.
- Flow: `BrowseAction` (browse toolbar, including `EXIT`), `SelectionAction` (selection bar, `asks` marks items needing confirmation) and `SheetAction` (item sheet, grouped by `SheetGroup`) each pair with a `Zoned<T>` holding its zones and order; `encode` writes `b=…|s=…|q=…`, `decode` resolves by name, drops unknown items and appends missing ones; `moveTo`/`dropAt` reorder by drag, and `spill` pushes overflow into the next zone once the first zone exceeds 6/5/4 slots. `available` decides clickability from context, `hint` explains why not.
- Output: the `DEFAULT_BROWSE`/`DEFAULT_SELECTION`/`DEFAULT_SHEET` factory layouts that `ExplorerBottomBar`, `ItemActionSheet` and the long-press menu render; `EXIT` ships in the bottom-bar overflow zone.
- Update: the v2.2 defaults add `FFMPEG` to `SelectionAction` and `SheetAction`; it sits in the second sheet zone (visible in the long-press menu) and in the third selection zone (the "more" area, hidden by default), while `available` exposes it only for local media.

### `core/model/Appearance.kt` · 3796 B
- Entry: `StrataTheme` and the appearance settings page.
- Flow: six enums — `ThemeMode`, `ThemeStyle` (nine), `ContrastLevel`, `CornerStyle` (with scale), `IconShape`, `MotionStyle` — plus `ThemeSeeds` with eleven seeds (default `STRATA`, `named` reverse lookup) and the aggregate `AppearancePrefs`.
- Output: the full appearance parameter set the theme builder reads; `textScale` clamps text scaling to 0.85–1.3 in 0.05 steps.

### `core/model/DrawerBox.kt` · 1751 B
- Entry: the drawer tools area, the drawer-box page and the settings item; the repository persists it under `DRAWER_BOX`.
- Flow: `DrawerComponent`'s eight entries render in declaration order; `decode` parses the `name:0|1` string, drops unknown components and appends missing ones unstowed, `encode` writes it back.
- Output: a `DrawerBoxEntry` list; `StrataDrawer` shows only entries that are not stowed and not hidden by a plugin, and `DrawerBoxPage` uses `toZoned` to reorder by drag.

### `core/model/ActionMenu.kt` · 637 B
- Entry and output: the nineteen fixed actions of the long-press menu (select, open, rename, share, compress, encrypt and so on) with hard-coded labels; `SettingsRepository.longPressMenu` stores them by name and `decodeActionMenu` filters unknown names.

### `core/model/UiDensity.kt` · 794 B
- Entry and output: `LocalUiDensity` and the settings page share the three steps `COMPACT`/`COMFORTABLE`/`LARGE`, each with icon size, row padding, font sizes and max name lines; `fromName` falls back to `COMPACT`.

## 15.2 Utilities and formatting

### `core/util/Formatters.kt` · 7263 B
- Entry: every size and date string in file rows, the properties sheet and dialogs; startup writes `locale` and the Persian-calendar switch.
- Flow: `size` picks the binary or decimal base and then a resource template; `date`/`listDate` first check for the Persian calendar (`fa` plus the switch), using `Jalali` for the year/month/day and month names and the system `DateFormat` otherwise; `DateStyle` picks compact, ISO, long or relative text.
- Output: plain strings; `displayName` hides extensions per settings and `isoTime` emits an ISO string with zone offset.

### `core/util/Jalali.kt` · 2915 B
- Entry: the Persian-calendar branch of `Formatters`, its only caller.
- Flow: a breakpoint table drives the leap-year and Julian-day arithmetic; `fromGregorian` yields the Persian date, `toGregorian` the inverse, and `isLeap`/`monthLength` give month lengths.
- Output: `Jalali.Date(year, month, day)`.

### `core/util/DateTimeText.kt` · 818 B
- Entry: the properties sheet shows and edits the modified time.
- Flow: a fixed `yyyy-MM-dd HH:mm:ss` pattern, `format` renders in the given zone, and `parse` checks the length first, then requires non-lenient parsing to consume the whole string.
- Output: round-trippable absolute time text.

### `core/util/NaturalOrder.kt` · 1258 B
- Entry: sibling ordering in `MediaSiblings` and the volume tool.
- Flow: character by character; when both sides are digits it takes the digit run, strips leading zeros, compares by length then value, compares other characters case-insensitively, and breaks ties by remaining length and the raw string.
- Output: a comparator that puts `file_2` before `file_10`.

### `core/util/FileKind.kt` · 8452 B
- Update: `FileKind` now has twenty values including `DB` (database icon and label) for `.db`, `.sqlite`, `.sqlite3` and `.db3`, `PLUGIN` (puzzle icon and Plugin label) for `.strp` plugin packages, and `CHM` (menu-book icon and CHM label) for `.chm` help files.
- Entry: file-row icons, the drag layer, the action sheet, the recycle bin and `OpenResolver`.
- Flow: the twenty `FileKind` values each carry a Material icon and a label; `FileKinds.of` decides from extension sets plus special cases (`.apk.1`, `strp`, `db`/`sqlite`/`sqlite3`/`db3`, `.chm`, `senc`, key files, numeric volumes, plugin-declared archive suffixes) and falls back to `BINARY`; `getCustomIcon` checks `customFileIcons` first, then STGX.
- Output: `isImage`/`isVideo`/`isThumbnailable`/`isTextEditable`/`isArchive` decide whether a thumbnail loads and whether the editor opens.

### `core/util/AppIconLoader.kt` · 2703 B
- Entry: `FileRow` loads icons for APKs and app data folders through this suspending call.
- Flow: it checks a 100-entry `LruCache` first; APKs use `getPackageArchiveInfo` with `sourceDir` set; other paths have the package name extracted by three regexes from `/Android/data|obb|media`, `/data/data|user` and `/data/app-*`, then ask `PackageManager` for the icon, drawn at 128×128.
- Output: a `Bitmap?`; null on failure, where the row falls back to the kind icon.

### `core/util/HomeDir.kt` · 1047 B
- Entry: `StrataApp.onCreate` and the "home" entry points.
- Flow: it creates `files/home` (deleting a stale symlink first) and then `Os.symlink`s external storage as `home/sdcard`.
- Output: `ensure` returns the home directory and `path` its canonical path, used as the default landing folder.

### `core/util/IntentUtils.kt` · 4275 B
- Entry: share, external open and open-with call sites.
- Flow: `SharePolicy` decides whether a file may leave the app, then `FileProvider` yields a content Uri; `openWith` shows the chooser and `openIn` targets an explicit component; `share` first copies files it cannot read directly into `cache/share`, then sends `ACTION_SEND` or `SEND_MULTIPLE`.
- Output: a success flag or a system UI launch; `mimeType` falls back to `*/*`.

### `core/util/QrCode.kt` · 2403 B
- Entry: the QR codes on the Wi-Fi share page and the support page.
- Flow: ZXing encodes at level H into a bit matrix drawn pixel by pixel; saving goes through `MediaStore`, writing `Pictures/Strata` on Android 10+ with a two-step `IS_PENDING` commit and deleting the draft row on failure.
- Output: a `Bitmap?` and a boolean for the gallery write.

### `core/util/SharePolicy.kt` · 331 B
- Entry and output: `IntentUtils.mayShare` allows sharing when the file is outside the private directories, or inside them but under a cache directory, and refuses otherwise.

### `core/util/LocaleCompat.kt` · 294 B
- Entry and output: `StrataApp`, `MainActivity`, `PickerActivity`, `AppLocales` and sheets call `Configuration.primaryLocale()`, falling back to `Locale.getDefault()` when the locale list is empty.

## 15.3 Localization and storage access

### `core/i18n/L10n.kt` · 1126 B
- Entry: every non-Compose string (`tr`) and plural (`trPlural`).
- Flow: `L10n.source` is injected with `AndroidStrings` by `AppLocales.install`; without injection it looks for an implementation via `ServiceLoader` and otherwise prints `#<hex id>`.
- Output: strings decoupled from Android resources; `separator()` reads the common separator.

### `core/i18n/AppLanguage.kt` · 1135 B
- Entry: the language settings page and `AppLocales` reads/writes.
- Flow: besides `SYSTEM` there are English, Persian, Russian, Chinese and Japanese; `of(tag)` normalizes the system tag (underscore to hyphen, primary language), `zh` follows the system for traditional-script regions, and Persian is marked RTL.
- Output: the language enum and its BCP 47 tag; `choices` drops "follow system" and labels use native names.

### `core/permission/StorageAccess.kt` · 2990 B
- Entry: the permission gate in `AppShell`.
- Flow: `hasStorageAccess` checks `isExternalStorageManager()` on Android 11+ and the read permission below that; `rememberStorageAccessState` remembers the state and registers two launchers — all-files-access settings (falling back to the general list) on new versions, the read/write request on old ones — and rechecks on `ON_RESUME`.
- Output: `StorageAccessState(granted, request)`; once granted, `AppShell` swaps the permission page for the file page.

## 15.4 Opening files

### `core/open/Opener.kt` · 5470 B
- Entry: the file list picks a built-in opener, plugin backends resolve opener names, and `OpenWithDialog` lists candidates.
- Flow: `builtIn` checks extensions first (`apk`/`.apk.1`, split bundles, `dex`, `arsc`, archives and plugin-declared archive suffixes including `.gshz`, fonts, Markdown, PDF, `.9.png`, keys, and `.chm` → `CHM_READER`) and otherwise uses `FileKinds` to reach the editor, image, music or video opener; `resolve` consults the extension default before the built-in; `candidates` returns the deduplicated set with built-ins first.
- Output: `OpenTarget.BuiltIn` or `OpenTarget.App(packageName, activity)`, encodable as `builtin:`/`app:` strings; `NO_EXTENSION` (`*`) keys the no-extension case and `OpenAs` maps text/image/audio/video/any to a MIME type.

### `core/open/IncomingFiles.kt` · 3804 B
- Entry: Uris arriving through `VIEW`/`SEND`; `ExplorerViewModel` uses it to locate and import.
- Flow: `file` Uris yield the path directly; `content` Uris try document-id resolution, `openFileDescriptor` plus the `/proc/self/fd` symlink (length-checked) and the `_data` column in turn, then rebuild an absolute path from common storage root segments (storage/sdcard/mnt/data, which covers QQ FileProvider `external_files` Uris); an `Android` segment is resolved under the primary external-storage root. Each result is normalized by `IncomingPaths.normalize`, the first path accepted by the caller's `exists` predicate wins and the first candidate is kept otherwise, so the view model can test with root or Shizuku access.
- Output: an absolute path or null; `displayName`/`size` feed the import dialog.

### `core/open/IncomingPaths.kt` · 3471 B
- Entry: the three resolution paths in `IncomingFiles` and the import flow.
- Flow: `normalize` rejects relative paths, `(deleted)`, pseudo paths such as `/dev` and any `.`/`..` segment, collapses duplicate slashes, then folds `/mnt/…/emulated/<user>` and `/data/media/<user>` into `/storage/emulated/<user>`; `fromDocumentId` restores `primary:`/`home:`/volume ids plus relative paths, and Downloads `raw:` ids are normalized directly.
- Output: a readable absolute path; `safeName` strips control and FAT-illegal characters, falls back to `file` for empty or dot-only names and trims over 255 bytes by code point.

### `core/open/OpenDefaults.kt` · 1129 B
- Entry: the user long-presses an entry in open-with to set a default; `OpenResolver.resolve` reads the table.
- Flow: keys are extensions (dot-stripped, lowercased, `*` when empty) and values are `OpenTarget.encode()` strings stored as JSON; malformed data degrades to an empty table and `set`/`remove` return new tables.
- Output: the extension-to-target map, persisted through the repository's `OPEN_DEFAULTS` key.

### `feature/open/OpenWithDialog.kt` · 16206 B
- Entry: `AppShell` falls back to it when opening fails, or the user picks open-with.
- Flow: the header prefers the STGX custom icon, then the `FileKind` icon, next to the file name; the upper half tiles `Strata` built-in openers from `OpenResolver.candidates` (long-press sets a default); the lower half re-queries the Activities handling that Uri after an `OpenAs` chip changes the MIME, excludes the app itself and dedupes by package name.
- Output: `onBuiltIn`, `onApp(target, mime)` and `onSetDefault(target)` callbacks, with `AppShell` launching the target or persisting the default; `Opener.icon` supplies the icon mapping.

## 15.5 Color and duotone

### `core/color/ColorCodec.kt` · 8823 B
- Entry: the color picker, the text editor's highlight picking and the ARSC editor's value editing.
- Flow: ARGB/HSV conversion, channel splitting, `onColor` picking black or white by luminance; `format` emits five styles (`#AARRGGBB`, `#RRGGBB`, `0x…`, `Color(0x…)`, `rgb()`) and `parse` accepts them; `literalAt` scans an 80-character window around the caret with one combined regex for 3/4/6/8-digit hex, `0x` and CSS forms, rejecting matches surrounded by word characters.
- Output: a `Literal(start, end, argb, style)` whose `render` writes back in the original style and case, widening digits when alpha appears; the editor replaces the literal under the caret.

### `core/color/RecentColors.kt` · 497 B
- Entry and output: the repository's `recentColors` flow and `pushRecentColor` maintain at most 16 ARGB values with duplicates moved to the front; `encode` writes upper-case 8-digit hex separated by commas and `decode` drops bad entries.

### `feature/color/ColorPicker.kt` · 20420 B
- Entry: the seed color on the appearance page, the picking dialogs in the text and ARSC editors, and the standalone picker page reached from the drawer.
- Flow: `ColorPickerState` holds HSV plus alpha and survives recreation; the panel is an SV square, hue and alpha sliders, a before/after block, a hex field that parses as you type and flags errors, recent swatches and a 22-color palette, all with accessibility descriptions.
- Output: `ColorPickerDialog` writes the color into recents in an uncancellable coroutine on Apply before calling `onPick(argb)`; `ColorPickerScreen` also lists five formats for copying and records recents on each copy.

### `core/art/Duotone.kt` · 1287 B
- Entry: `ExpressiveArt` tints its illustrations.
- Flow: it maps channels between a deep and a light color by luminance weights into a 4×5 color matrix; `apply` runs one ARGB through the same matrix and clamps.
- Output: the `FloatArray` for `ColorMatrix`, turning illustrations into the theme's duotone.
