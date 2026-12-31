# 95 · File API, tasks and SO editor

> Scope: `core/api/`, `core/elf/`, `core/task/`, `core/text/Base64Tool.kt`, `core/update/UpdateDownloader.kt`, `feature/api/`, `feature/so/`, `feature/update/UpdateHistoryPage.kt`, `feature/update/UpdateHistoryViewModel.kt`, `feature/explorer/components/Base64Dialog.kt`, `feature/settings/ApiPage.kt`.
> Meta rule: after changing sources, sync byte counts (`stat -c '%s %n' <path>`).

## 95.1 File API and tasks

### `core/api/ApiFileOps.kt` · 11314 B
- Entry: `StrataApiProvider.call` forwards the method and extras to `handle(context, method, arg, extras)`; methods are `ping`, `list`, `stat`, `exists`, `read`, `write`, `mkdir`, `delete`, `rename`, `copy` and `move`.
- Flow: paths are normalized against the external-storage root, an access is chosen through `FileAccess` (root when the write target needs it), and each method runs on IO; `read` and `write` cap payloads at 512 KiB, list/stat return file metadata and failed calls return `ok=false` with an error message instead of throwing to the provider.
- Output: a `Bundle` with `ok` and result/error fields; no shell is involved.

### `core/api/ApiPermissionBroker.kt` · 1173 B
- Entry: `StrataApiProvider` creates a pending request per call; the overlay, activity or timeout resolves it.
- Flow: `Pending` holds a `CountDownLatch`, `allow` and `remember`; `resolve`/`cancel` complete it once, and `await(id, request, timeoutSeconds)` waits for the timeout, removes the pending entry and returns `(false, false)` on timeout.
- Output: the allow/remember pair returned to the provider.

### `core/api/StrataApiProvider.kt` · 4730 B
- Entry: external apps call the exported `ContentProvider` through `call`; `query`/`insert`/`delete`/`update` are no-ops.
- Flow: rejects when the master switch is off; maps the calling UID to its package (or a `uid:` fallback), reads the per-app policy or default (`DENY` / `ALLOW` / ask), and for ask shows `ApiPermissionOverlay` first, falling back to `ApiPermissionActivity`; waits up to 90 s through the broker, records `ALLOW` when the user chose remember, and only then dispatches to `ApiFileOps`; the own-package caller skips the prompt. Unknown methods return an error `Bundle` with `version`.
- Output: result `Bundle` with `ok`, `error` and `version`.

### `core/elf/ElfParser.kt` · 14655 B
- Entry: `SoEditorViewModel` and the SO editor's search and dynamic tabs parse a file through `parse(file)`/`parse(RandomAccessFile)`.
- Flow: reads the ELF header and section table, then collects sections, normalized symbols from `SHT_SYMTAB`/`SHT_DYNSYM` with bind/type/section/value/size and the undefined-import flag, strings and `SHT_DYNAMIC` entries; dynamic tags such as `DT_NEEDED`, `DT_SONAME`, `DT_RPATH` and `DT_RUNPATH` resolve their value in the dynstr table, other tags get their standard names or `DT_0x…`.
- Output: `ElfInfo` with header, sections, symbols, strings and dynamic entries; the parser is read-only.

### `core/task/TaskBoard.kt` · 3703 B
- Entry: `ArchiveViewModel` and other non-explorer view models call `register`, while the explorer merges `tasks` into its task sidebar/overlay.
- Flow: keeps a shared `StateFlow<List<TaskState>>` with cancellers keyed by id starting at 1,000,000; `progress` converts `OpProgress.Running`, `hide`/`show` toggle visibility, `finish` removes the task and clears its notification, `cancel` marks `cancelling`, invokes the callback and keeps the notification in sync.
- Output: the shared task list; hidden tasks remain cancellable from their `TaskNotifier` notification.

### `core/task/TaskState.kt` · 963 B
- Entry: used by `TaskBoard`, `TaskNotifier` and the explorer task UI.
- Flow: `TaskState` carries title, detail, fraction, indeterminate, id, cancellable, visible, notified and cancelling; `taskState(title, progress, id, cancellable)` picks the byte or file fraction, sets the detail to the current name and marks zero-total progress indeterminate.
- Output: a common state model for every task surface.

### `core/task/TaskNotifier.kt` · 6669 B
- Entry: `TaskBoard` shows/clears notifications; `ExplorerViewModel` uses `TaskNotifier` too; `TaskCancelReceiver` forwards notification cancel.
- Flow: uses the low-importance `strata_tasks` channel, one notification per task (id 4201 + id mod 1000) with a summary at 4200, a foreground `TaskService` updating notifications, a cancel action carrying the task id, and `show`/`clear`/`triggerCancel`/`activeCount`.
- Output: grouped progress notifications that call back into the board/explorer cancellation path.

## 95.2 API UI, SO editor and updates

### `feature/api/ApiPermissionUi.kt` · 8638 B
- Entry: `StrataApiProvider.requestPermission` calls `ApiPermissionOverlay.show`; the activity fallback reuses `buildPermissionCard`.
- Flow: builds a dark rounded card with title, app label/package/operation text, a 90-second countdown and allow-once / allow-always / cancel buttons, sliding up from the bottom over a fading scrim; the overlay adds it with `WindowManager` `TYPE_APPLICATION_OVERLAY` (or `TYPE_PHONE` on older Android) and returns false when overlay permission is missing; `dismiss` removes the view and releases the handler.
- Output: allow/remember callback and overlay availability.

### `feature/api/ApiPermissionActivity.kt` · 1705 B
- Entry: `StrataApiProvider` starts it with `NEW_TASK | NO_HISTORY` when the overlay is unavailable; empty task affinity keeps it out of the caller's task.
- Flow: wraps the locale, builds the same card with a 90-second timeout, resolves the broker with allow/remember and finishes; `onDestroy` cancels an unresolved request.
- Output: a fallback permission screen and a single broker resolution.

### `feature/settings/ApiPage.kt` · 31300 B
- Entry: `AppShell` renders it for the settings API page; the page receives settings, `SettingsActions` and back.
- Flow: shows the master API switch, permission rows for all-files storage, overlay, battery/background, app-list (request plus settings fallback), a vendor-only "background pop-up" row on Xiaomi/OPPO/vivo/Huawei, the authority, ADB/app usage samples and a self-test; `ApiAppPoliciesPage` loads installed apps on IO and filters by label or package with a search box, offers a default policy spinner and one policy spinner per app, saving through `setApiEnabled`/`setApiDefaultPolicy`/`setApiPolicy`; back leaves the subpage before the page.
- Output: the API settings UI; permission state is re-read on resume.

### `feature/so/SoEditorScreen.kt` · 17590 B
- Entry: `AppShell` pushes the SO editor with path, root flag and back; the optional hex button opens the hex editor.
- Flow: eight tabs — overview, sections, symbols, imports, exports, strings, dynamic and search; sections/symbols/strings/dynamic tabs each filter with a search box, and the search tab searches across all sections/symbols/strings/dynamic with scope chips (`ALL`/`SECTIONS`/`SYMBOLS`/`STRINGS`/`DYNAMIC`) and hit limits; symbol rows show bind/type/value/size and a dynamic marker.
- Output: a read-only ELF viewer with global search and a dynamic-linking tab.

### `feature/so/SoEditorViewModel.kt` · 2535 B
- Entry: `SoEditorScreen` calls `load(path, rootEnabled)`.
- Flow: reads the file on IO, staging unreadable files through root or Shizuku into `cache/so-editor` before parsing with `ElfParser`; exposes loading, error, path, size and `ElfInfo`.
- Output: `SoUiState`; errors fall back to the localized invalid-SO message.

### `feature/update/UpdateHistoryPage.kt` · 4787 B
- Entry: the update-history settings page; `UpdateHistoryViewModel` loads releases and the page supports refresh.
- Flow: uses `SettingsPageScaffold` with a refresh action; shows loading, error, empty and card list states; each card shows tag, a differing title, the first ten date characters and `ReleaseNotes` Markdown.
- Output: a read-only changelog list; errors do not remove already loaded cards.

### `feature/update/UpdateHistoryViewModel.kt` · 1529 B
- Entry: `UpdateHistoryPage` creates it and calls `load(mirror, force)`.
- Flow: `UpdateRepository.history(mirror)` runs once unless forced; state tracks loading, releases and error, and a failure resets the loaded flag so a later call retries.
- Output: `UpdateHistoryUiState`.

### `core/update/UpdateDownloader.kt` · 6801 B
- Entry: `UpdateViewModel` drives download and pause/resume with `download(resume, onProgress)` and `cancel`.
- Flow: builds mirror/api/asset candidates, writes to `<name>.part`, resumes with `Range` when requested, resets the part on `416` or an invalid `Content-Range`, retries other sources, verifies `asset.size` when known, renames to the target, and rejects non-APK ZIP headers; progress is throttled to percentage changes.
- Output: the downloaded file or cancellation; a size mismatch or non-APK deletes the target.

### `core/text/Base64Tool.kt` · 913 B
- Entry: the explorer Base64 actions and `.base64` open flow.
- Flow: recognises the `.base64` suffix, derives original/encoded names, encodes with `NO_WRAP` and decodes after stripping whitespace, mapping empty or malformed input to `IOException`.
- Output: encoded text or decoded bytes.

### `feature/explorer/components/Base64Dialog.kt` · 4489 B
- Entry: the explorer shows it with `List<Base64Entry>` and save/dismiss callbacks.
- Flow: lists each file's name and a horizontally scrollable one-line monospace Base64 value with copy and save buttons; copy writes the clipboard and shows a per-row confirmation.
- Output: copy/save callbacks only; no file access in the dialog.
