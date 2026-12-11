# 52 · Data, Updates and Donation

> Scope: `core/data/`, `core/donate/`, `core/update/`, `feature/update/`.
> Field meanings of the settings groups are in `15`; the settings and backup pages in `50`; install backends in `40`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 52.1 Settings model and repository

### `core/data/SettingsRepository.kt` · 37214 B
- Entry: `MainActivity` creates the repository and collects the `settings` flow; `AppShell`, the view models, the settings pages and the `PickerActivity` picker all receive the same instance.
- Storage: a single Preferences DataStore (`strata_settings`). `Keys` declares every key with `string/boolean/int/floatPreferencesKey` and registers them in the four lists `BOOLEANS`, `INTS`, `FLOATS` and `STRINGS`, so a backup can look a key up by name and type; `PRIVATE` (plugin pins, last folders, reading spots, app lock and its delays, and more) decides which keys are never exported, and `HISTORY` adds rename history, recent colors and reader marks on top of `PRIVATE` to decide what a reset keeps.
- Flow (read): `read` maps Preferences key by key into `StrataSettings`, and every missing key falls back — sort by name ascending, folders first, hidden files shown, dual pane on, trash by default, verify before install on, APK name `{A}_{V}`, editor 14 sp / 4 spaces, control backend AUTO; appearance is `SYSTEM`, dynamic color on, `TONAL_SPOT`, standard contrast, text 1f, rounded corners, rounded icons, haptics on and sounds off; list is list view, thumbnails and APK icons on, date and size shown, 24-hour clock, binary units, Persian calendar on; security is secure screen off, app lock off, lock immediately, vault after one minute.
- Flow (write): the group-level `editAppearance` / `editList` / `editBehavior` / `editOperations` / `editSecurity` / `editEditor` / `editReader` / `editBackup` take an `(old) -> new` transform and, inside one `dataStore.edit` transaction, `read*` then write the whole group back; single-value setters (`setShowHidden`, `setRootAccess`, `setUiDensity`, `setLastFolders`, `setDrawerBox`, …) write one key. Composite structures are stored as strings: `openDefaults`, `folderSorts`, `actionLayout`, `longPressMenu`, `runCommands`, `drawerBox`, reading spots and marks; `installPriority` stores comma-separated `InstallBackend` names and is merged with the built-in priority and de-duplicated on read; `controlBackends` stores `package,backend|…`.
- Output: once an `edit*` lands, DataStore re-emits `settings`, so the theme, security flags, explorer and settings switches agree on the next frame with no extra broadcast; `lastFolders`, `renameHistory`, `recentColors`, `pluginPins`, `readerSpots`, `readerMarks` and `controlBackends` are separate small flows; `exportBackup` takes the current value set minus `PRIVATE` and hands it to `SettingsBackup`, `importBackup` decodes, validates and writes key by key and returns the applied count, and `resetToDefaults` removes every key except those in `HISTORY`.

### `core/data/SettingsBackup.kt` · 3847 B
- Entry: `SettingsRepository.exportBackup` / `importBackup`, and the import confirmation on the backup page.
- Flow (export): `encode` sorts the `Map<String, Any>` by name, keeps only Boolean/Int/Long/Float/Double/String (anything else is dropped silently) and wraps it in a pretty-printed JSON with `format`, `version` and `settings`, using `strata-settings` and version 1.
- Flow (import): `decode` parses the text into a `JsonObject`, reporting "not a Strata backup" when it is not an object or `format` differs, "backup from a newer version" when `version` is outside 1..1, and an empty-backup error when `settings` is missing. `put` finds the same-named key in the four lists and checks the type with `booleanOrNull` / `longOrNull` / `doubleOrNull`, additionally requiring an Int range for integers and a string value for string keys; an unknown name or a mismatched type returns false.
- Output: `fileName(epoch)` builds `strata-settings-yyyyMMdd-HHmmss.json`, `known(name)` lets UI test whether a key exists, and the applied count becomes the "N restored" message.

### `core/data/BackupLocations.kt` · 892 B
- Entry: the backup page uses it to choose the export folder, list importable files and cap the import size.
- Flow: `exportFolder` uses the current folder only when it is non-blank, not remote and writable, otherwise falls back to `Download/Strata`; `isBackup` accepts only the `strata-settings` prefix with a `.json` suffix.
- Output: `find` de-duplicates folders by canonical path, lists files between 1 B and 1 MiB and sorts them newest first; `MAX_BYTES` is also the read limit.

### `core/data/StartFolders.kt` · 935 B
- Entry: `ExplorerViewModel` resolves the starting folders of both panes from `behavior` and `lastFolders` at startup.
- Flow: `resolve` checks the per-pane setting (`leftStart` / `rightStart`) first and only then the global `startFolder`; `HOME` means the root path, `LAST` the recorded folder, `CUSTOM` the configured path; `usable` accepts only paths starting with `/` and free of NUL, trims trailing slashes, turns an empty string into `/` and falls back to the root otherwise.
- Output: a `Pair(left, right)`; `ExplorerViewModel` navigates to it first and writes the actual paths back through `setLastFolders` with an 800 ms debounce.

### `core/data/PasswordStore.kt` · 2038 B
- Entry: archive extraction and APK signing read and write it when the user opts to remember a password; `StrataApp` calls `init` with the private directory.
- Flow: the whole store is one tab-separated text file `remembered_passwords` with both keys and values base64-encoded (NO_WRAP); `remember` filters out the old line for the key and appends, `get` decodes the first matching prefix, `forget` drops that key alone, and `forgetForFile` clears both the archive password and the `::key` key password.
- Output: per-file password memory that survives sessions, with no plain text on disk; callers trigger `forgetForFile` when a file is deleted or the recycle bin is emptied.

## 52.2 Updates

### `core/update/UpdateRepository.kt` · 6717 B
- Entry: checking and downloading from `UpdateViewModel`, plus the release page link read from `releasesUrl` by `UpdatePage`.
- Flow (check): `latest` requests `repos/disbishxb/Strata/releases/latest` with the GitHub JSON accept header and a `Strata/<versionName>` User-Agent; a 404 throws `NoReleaseException` and any other non-2xx throws an `IOException` carrying the status. The body is deserialized into the internal `GitHubRelease` (unknown keys ignored), assets without a name or without any download URL are dropped, and the result is mapped to `UpdateRelease` / `UpdateAsset`, with the tag standing in for a blank title.
- Flow (download): `download` creates `<name>.part` in the target folder and prefers the API URL (`Accept: application/octet-stream`), falling back to the browser URL only when it is blank; it streams through a 64 KiB buffer and reports progress only when the percentage changes, then checks the length against the asset size, checks that the header is `PK` (deleting the file and throwing when it is not an APK), and finally deletes the old file and renames.
- Output: `isNewer` strips a `v` prefix and `-`/`+` suffixes and compares dot-separated integers segment by segment, falling back to a plain inequality when parsing fails; `pickAsset` matches the device ABIs in order, then takes an APK without any ABI token, then the first one; timeouts are 15/30/60 s for connect/read/call.

### `core/update/UpdateInstaller.kt` · 656 B
- Entry: called by `UpdatePage` once the downloaded file exists.
- Flow: turns the file into a content Uri through `${packageName}.fileprovider` and hands it to the system installer with `ACTION_VIEW`, the APK MIME type, a read-permission flag and a new-task flag.
- Output: a `Boolean` for whether the installer could be launched; the actual confirmation belongs to the system, and failure returns false silently.

### `feature/update/UpdateViewModel.kt` · 4371 B
- Entry: obtained by `UpdatePage` through `viewModel()`, with `check` triggered on first composition according to the automatic-check setting.
- Flow (check): it returns immediately while a check or download is running; otherwise it cancels the previous job and resets the state (clearing release, upToDate, noRelease, both error fields and the install file). On success `isNewer` decides, keeping the release only for a newer version and marking up-to-date otherwise; `NoReleaseException` maps to the no-release state and other errors store `message` or the exception class name.
- Flow (download): `download` picks the asset with `Build.SUPPORTED_ABIS`, reporting `update_no_apk` when there is none; the file goes to `cacheDir/updates`, progress lands in `progress`, and success sets `installFile`; `claimAutoDownload` limits automatic download of a version to once per page lifetime.
- Output: `UpdateUiState` (checking, release, upToDate, noRelease, checkError, downloading, progress, installFile, downloadError) drives the page; `consumeInstall` clears the install file so the installer is not launched twice, and `installFailed` swaps in the install-failure message.

### `feature/update/UpdatePage.kt` · 16916 B
- Entry: the `SettingsPage.UPDATE` route with a back callback.
- Flow: inside `SettingsPageScaffold` it first shows the current version name and code, then a card that switches on the state — a spinner while checking; retry and open-releases after a failed check; the release page when there is no release; a check mark when up to date; for a new version the tag, publication date (first 10 characters), release notes and download error, a linear progress bar with a percentage while downloading, and download/open-releases buttons otherwise; a check button before anything starts; the "Update settings" group toggles automatic check and download.
- Flow (install): `LaunchedEffect(installFile)` calls `UpdateInstaller.install`, then `consumeInstall` on success or `installFailed` on failure.
- Output: a page that only reads state and sends commands; `openReleases` opens `releasesUrl` with `ACTION_VIEW` and ignores failures.

## 52.3 Donation

### `core/donate/Donation.kt` · 1052 B
- Entry: `SupportPage` reads the two wallet lists and renders the original-author and maintainer blocks.
- Flow: `Wallet` is a data class holding an id, a network name (`@StringRes`), the address, an is-link flag, an optional description and QR content; `originalWallets` holds three on-chain addresses for TRON, BNB and TON, while `forkWallets` holds one Alipay link entry with an empty address, `isLink` true, a description and a `qrContent` URL.
- Output: a pure data list; copying an address, showing the QR code and opening the link all happen in `SupportPage`, and this volume performs no network request.

## 52.4 Boundary note
`core/data/` owns only key names, defaults, encoding and persistence; UI changes settings through `edit*` and the single-value setters and never holds the DataStore itself. Updates and donation are read-only external data (GitHub releases, wallet addresses), so a failure affects only the current page and never writes settings.
