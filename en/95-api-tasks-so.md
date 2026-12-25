# 95 · File API, tasks and SO editor

> Scope: `core/api/`, `core/elf/`, `core/task/`, `core/text/Base64Tool.kt`, `core/update/UpdateDownloader.kt`, `feature/api/`, `feature/so/`, `feature/update/UpdateHistoryPage.kt`, `feature/update/UpdateHistoryViewModel.kt`, `feature/explorer/components/Base64Dialog.kt`, `feature/settings/ApiPage.kt`.
> Meta rule: after changing sources, sync byte counts (`stat -c '%s %n' <path>`).

## 95.1 File API and tasks

### `core/api/ApiFileOps.kt` · 11314 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `core/api/ApiPermissionBroker.kt` · 1173 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `core/api/StrataApiProvider.kt` · 4315 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `core/elf/ElfParser.kt` · 10814 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `core/task/TaskNotifier.kt` · 6669 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `core/text/Base64Tool.kt` · 913 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `core/update/UpdateDownloader.kt` · 6801 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `feature/api/ApiPermissionActivity.kt` · 2174 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `feature/explorer/components/Base64Dialog.kt` · 4489 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `feature/settings/ApiPage.kt` · 26031 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `feature/so/SoEditorScreen.kt` · 11928 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `feature/so/SoEditorViewModel.kt` · 2535 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `feature/update/UpdateHistoryPage.kt` · 4787 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.
### `feature/update/UpdateHistoryViewModel.kt` · 1529 B
- Entry: called by `StrataApiProvider`, the settings page, file menus or the corresponding editor UI.
- Flow: validates inputs, accesses files or network, and updates state; restricted folders go through `FileAccess`.
- Output: UI state, file results or a Bundle returned through the ContentProvider.

- The API switch and per-app policies live in `SettingsRepository` (`API_ENABLED`/`API_POLICIES`); `StrataApiProvider` reads settings on every `call`, maps the caller UID to a package and asks, allows or denies, starting `ApiPermissionActivity` to wait for the user's choice when needed.
- `TaskNotifier` shows, updates and clears the notification at task start, progress and end in `ExplorerViewModel.runTask`; the notification cancel action reaches the running task through `TaskCancelReceiver`.

## 95.2 Update history, Base64 and SO

- `UpdateHistoryPage` uses `UpdateHistoryViewModel` and `UpdateRepository.history` to load GitHub releases and renders them with `ReleaseNotes`; `UpdateDownloader` handles HTTP Range resumption for pause/resume and validates the finished file.
- `Base64Tool` provides suffix checks and encoding for the long-press menu, multi-select toolbar and `.base64` open flow; `Base64Dialog` lists one single-line Base64 text per file in a scrollable dialog.
- The SO editor parses ELF with `ElfParser` and loads it through `SoEditorViewModel`; only its layout is modeled after the MT Manager SO editor, and it is read-only.
