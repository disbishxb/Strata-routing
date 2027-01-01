# 52 · Data, Updates and Donation

> Scope: `core/data/`, `core/donate/`, `core/update/`, `feature/update/`.
> Field meanings of the settings groups are in `15`; the settings and backup pages in `50`; install backends in `40`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 52.1 Settings model and repository

### `core/data/SettingsRepository.kt` · 48026 B
- Entry: `MainActivity` creates the repository and collects the `settings` flow; `AppShell`, the view models, the settings pages and the `PickerActivity` picker all receive the same instance.
- Storage: a single Preferences DataStore (`strata_settings`). `Keys` declares every key with `string/boolean/int/floatPreferencesKey` and registers them in the four lists `BOOLEANS`, `INTS`, `FLOATS` and `STRINGS`, so a backup can look a key up by name and type; `PRIVATE` (plugin pins, last folders, reading spots, app lock and its delays, and more) decides which keys are never exported, and `HISTORY` adds rename history, recent colors and reader marks on top of `PRIVATE` to decide what a reset keeps.
- Flow (read): `read` maps Preferences key by key into `StrataSettings`, and every missing key falls back — sort by name ascending, folders first, hidden files shown, dual pane on, trash by default, verify before install on, APK name `{A}_{V}`, editor 14 sp / 4 spaces, control backend AUTO; appearance is `SYSTEM`, dynamic color on, `TONAL_SPOT`, standard contrast, text 1f, rounded corners, rounded icons, haptics on and sounds off; list is list view, thumbnails and APK icons on, date and size shown, 24-hour clock, binary units, Persian calendar on; security is secure screen off, app lock off, lock immediately, vault after one minute. Saved per-pane orders decode from `PANE_SORTS` into `paneSorts`.
- Flow (write): the group-level `editAppearance` / `editList` / `editBehavior` / `editOperations` / `editSecurity` / `editEditor` / `editReader` / `editBackup` take an `(old) -> new` transform and, inside one `dataStore.edit` transaction, `read*` then write the whole group back; single-value setters (`setShowHidden`, `setRootAccess`, `setUiDensity`, `setLastFolders`, `setDrawerBox`, …) write one key, and `setFolderSort` / `setPaneSort` rewrite the encoded folder or pane map. Composite structures are stored as strings: `openDefaults`, `folderSorts`, `paneSorts`, `actionLayout`, `longPressMenu`, `runCommands`, `drawerBox`, reading spots and marks; `installPriority` stores comma-separated `InstallBackend` names and is merged with the built-in priority and de-duplicated on read; `controlBackends` stores `package,backend|…`.
- Output: once an `edit*` lands, DataStore re-emits `settings`, so the theme, security flags, explorer and settings switches agree on the next frame with no extra broadcast; `lastFolders`, `renameHistory`, `recentColors`, `pluginPins`, `readerSpots`, `readerMarks` and `controlBackends` are separate small flows. `exportBackup` takes the current value set minus `PRIVATE`, includes the bookmark list only when `backup.bookmarks` is on and the command favorites only when `backup.commandFavorites` is on, and hands the three sections to `SettingsBackup`; `importBackup` captures the two switches before editing, decodes and writes settings key by key, then replaces bookmarks/favorites only when the matching switch was on and the section exists, returning the applied count; `resetToDefaults` removes every key except those in `HISTORY`. The update checker stores mirror switches, current mirror URLs and user mirror lists as settings keys.

### `core/data/SettingsBackup.kt` · 4389 B
- Entry: `SettingsRepository.exportBackup` / `importBackup`, and the import confirmation on the backup page.
- Flow (export): `encode` sorts the `Map<String, Any>` by name, keeps only Boolean/Int/Long/Float/Double/String (anything else is dropped silently), wraps it in a pretty-printed JSON with `format`, `version` and `settings`, optionally adds `bookmarks` and `favorites` arrays, and uses `strata-settings` and version 2.
- Flow (import): `decode` parses the text into a `JsonObject`, reporting "not a Strata backup" when it is not an object or `format` differs, "backup from a newer version" when `version` is outside 1..2, and an empty-backup error when `settings` is missing; `Decoded` carries the settings map plus optional bookmark and favorite JSON arrays (older version 1 files have neither). `put` finds the same-named key in the four lists and checks the type with `booleanOrNull` / `longOrNull` / `doubleOrNull`, additionally requiring an Int range for integers and a string value for string keys; an unknown name or a mismatched type returns false.
- Output: `fileName(epoch)` builds `strata-settings-yyyyMMdd-HHmmss.json`, `known(name)` lets UI test whether a key exists, and the applied count (restored settings plus restored bookmark/favorite sections) becomes the "N restored" message.

### `core/data/BackupLocations.kt` · 892 B
- Entry: the backup page uses it to choose the export folder, list importable files and cap the import size.
- Flow: `exportFolder` uses the current folder only when it is non-blank, not remote and writable, otherwise falls back to `Download/Strata`; `isBackup` accepts only the `strata-settings` prefix with a `.json` suffix.
- Output: `find` de-duplicates folders by canonical path, lists files between 1 B and 1 MiB and sorts them newest first; `MAX_BYTES` is also the read limit.

### `core/data/StartFolders.kt` · 1305 B
- Entry: `ExplorerViewModel` resolves the starting folders of both panes from `behavior` and `lastFolders` at startup.
- Flow: `resolve` checks the per-pane setting (`leftStart` / `rightStart`) first and only then the global `startFolder`; `HOME` means the root path, `LAST` the recorded folder, `CUSTOM` the configured path; `usable` accepts only paths starting with `/` and free of NUL, trims trailing slashes, turns an empty string into `/` and falls back to the root otherwise.
- Output: a `Pair(left, right)`; `ExplorerViewModel` navigates to it first and writes the actual paths back through `setLastFolders` with an 800 ms debounce.

### `core/data/PasswordStore.kt` · 2038 B
- Entry: archive extraction and APK signing read and write it when the user opts to remember a password; `StrataApp` calls `init` with the private directory.
- Flow: the whole store is one tab-separated text file `remembered_passwords` with both keys and values base64-encoded (NO_WRAP); `remember` filters out the old line for the key and appends, `get` decodes the first matching prefix, `forget` drops that key alone, and `forgetForFile` clears both the archive password and the `::key` key password.
- Output: per-file password memory that survives sessions, with no plain text on disk; callers trigger `forgetForFile` when a file is deleted or the recycle bin is emptied.

## 52.2 Updates

### `core/update/UpdateRepository.kt` · 6893 B
- Update: downloads are handled by `UpdateDownloader` with single-stream HTTP Range resumption; `history` loads releases for the update history page.
- Update: mirror requests fall back to direct GitHub URLs when the mirror fails; `DEFAULT_MIRROR` is enabled by default through settings; downloads retry browser/API sources with a 256 KiB copy buffer.
- Entry: checking and downloading from `UpdateViewModel`, plus the release page link read from `releasesUrl` by `UpdatePage`.
- Flow (check): `latest(mirror)` requests `repos/disbishxb/Strata/releases/latest` with the GitHub JSON accept header and a `Strata/<versionName>` User-Agent, optionally prefixed by a mirror URL through `proxied`; a 404 throws `NoReleaseException`, other non-2xx throws an `IOException` with the status. The body is deserialized into the internal `GitHubRelease` (unknown keys ignored), assets without a name and any URL are dropped, and the result maps to `UpdateRelease`/`UpdateAsset`, with the tag standing in for a blank title.
- Flow (download): `download(asset, directory, mirror, onProgress)` creates `<name>.part`; when a mirror is set it prefixes the browser download URL, otherwise it prefers the API URL (`Accept: application/octet-stream`) and falls back to the browser URL. It streams through a 64 KiB buffer, reports progress only when the percentage changes, validates the asset length, checks the `PK` header, then replaces the old file after rename.
- Output: `isNewer` strips a `v` prefix and `-`/`+` suffixes and compares dot-separated integers, falling back to a plain inequality when parsing fails; `pickAsset` matches device ABIs in order, then takes an APK without an ABI token, then the first one; the check client uses 15/30/60 s connect/read/call timeouts, while the download client allows 10 minutes for read and call; `DEFAULT_MIRROR` is `https://cdn.gh-proxy.org/` and `normalizeMirror` ensures a trailing slash.

### `core/update/UpdateInstaller.kt` · 656 B
- Entry: called by `AppShell` for every non-null `updateUi.installFile`; `UpdatePage` no longer launches the installer itself.
- Flow: turns the file into a content Uri through `${packageName}.fileprovider` and hands it to the system installer with `ACTION_VIEW`, the APK MIME type, a read-permission flag and a new-task flag.
- Output: a `Boolean` for whether the installer could be launched; the actual confirmation belongs to the system, and failure returns false silently.

### `feature/update/UpdateViewModel.kt` · 6768 B
- Update: automatic update prompts now use the app-entry check and remain dismissible; mirrors are passed into check and download calls.
- Entry: `AppShell` calls `autoCheck(mirror)` once per process when automatic checking is enabled; `UpdatePage` and its manual refresh call `check(mirror)`.
- Flow (check): `autoCheck` ignores repeated calls and then runs a check with `auto = true`; `check` returns immediately while checking/downloading, otherwise cancels the previous job and resets state. On success `isNewer` decides which release to keep; `autoPrompt` becomes true for a newer release found by `autoCheck`, so `AppShell` can show `UpdateDialog`. `NoReleaseException` maps to the no-release state and other errors store `message` or the exception class name.
- Flow (download): `download(mirror)` picks the asset with `Build.SUPPORTED_ABIS`, reporting `update_no_apk` when none exists; the file goes to `cacheDir/updates`, progress lands in `progress`, and success sets `installFile`; `claimAutoDownload` limits automatic download of a version to once per process.
- Output: `UpdateUiState` (checking, release, upToDate, noRelease, checkError, downloading, progress, installFile, downloadError, autoPrompt) drives the page and dialog; `dismissPrompt` lowers `autoPrompt`; `consumeInstall` clears the install file and `installFailed` swaps in the install-failure message.

### `feature/update/UpdatePage.kt` · 24492 B
- Update: release notes render through the shared `ReleaseNotes` composable with native Markdown, a blue language selector and reduced heading sizes; settings keeps the language row fixed above a 360 dp card whose content scrolls independently.
- Update: mirror switches default to on; the check and download mirror selectors follow the new defaults and mirror fallback behavior.
- Entry: the `SettingsPage.UPDATE` route with a back callback.
- Flow: inside `SettingsPageScaffold` it shows the current version name and code, then a state-driven card (checking, check failure, no release, up to date, or a newer release with tag/date/notes/download state). Release notes are rendered by `ReleaseNotes` with native Markdown and a language selector instead of raw text. A manual check and download pass the enabled check/download mirror URL. Below the card are the automatic-check/download switches and two mirror groups (download mirror and update-check mirror): each group has a switch, an outlined selector showing the current mirror with a drop-down of the default mirror, user mirrors and an add action, plus an add-mirror dialog that validates `http(s)://` and normalizes the URL.
- Output: a page that reads state and sends commands; `openReleases` opens `releasesUrl` with `ACTION_VIEW` and ignores failures; installation is triggered by `AppShell`.

### `feature/update/ReleaseNotes.kt` · 7127 B
- Entry: `UpdatePage` and `UpdateDialog` pass the release body into this composable.
- Flow: parses the release body's `<a id="...">` anchors and its language-link block, displays a blue horizontal language selector, and renders only the selected language section with the native Markdown renderer. Headings use capped Material 3 typography, links use the blue underlined style, and bodies without language anchors fall back to rendering the whole text.
- Output: scroll-neutral release-note content that participates in the parent page or dialog scroll.

### `feature/update/UpdateDialog.kt` · 5623 B
- Update: the dialog uses a custom full-width Dialog at 88% of screen height with `ReleaseNotes`, native Markdown scrolling, blue language switching and always-visible action buttons; the WebView was removed.
- Entry: `AppShell` renders it while `updateUi.autoPrompt` is true and a release exists after the app-entry check.
- Flow: the alert shows the new tag, release title and `ReleaseNotes` Markdown with language switching, plus download progress or error; the confirm action starts the download with the configured download mirror and the dismiss action calls `dismissPrompt`.
- Output: a modal prompt for automatic update checks; the actual download/install lifecycle remains in `UpdateViewModel` and `AppShell`.

## 52.3 Donation

### `core/donate/Donation.kt` · 1366 B
- Entry: `SupportPage` reads the two wallet lists and renders the original-author and maintainer blocks.
- Flow: `Wallet` is a data class holding an id, a network name (`@StringRes`), the address, an is-link flag, an optional description and QR content; `originalWallets` holds three on-chain addresses for TRON, BNB and TON, while `forkWallets` holds one Alipay link entry with an empty address, `isLink` true, a description and a `qrContent` URL.
- Output: a pure data list; copying an address, showing the QR code and opening the link all happen in `SupportPage`, and this volume performs no network request.

## 52.4 Boundary note
`core/data/` owns only key names, defaults, encoding and persistence; UI changes settings through `edit*` and the single-value setters and never holds the DataStore itself. Updates and donation are read-only external data (GitHub releases, wallet addresses), so a failure affects only the current page and never writes settings.

## 52.4 Custom su command setting (v2.3.0)

### `core/data/SettingsRepository.kt` · 48026 B
- Update: adds `rootSuCommand`, the `root_su_command` key, `setRootSuCommand` and normalized read-back (empty falls back to `su`); the key is part of the backup string list.

## 52.5 Enabled font setting (v2.3.0)

- `core/data/SettingsRepository.kt`: adds `activeFont`, the `active_font` key and `setActiveFont`; an empty value means the system font and the key is included in backup strings.
