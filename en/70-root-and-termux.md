# 70 · Root and Termux

> Scope: `core/root/`, `core/shizuku/`, `core/termux/`, `feature/termux/`.
> This volume covers authorization, command execution and Termux sessions only; the file browser's page assembly is not part of it.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 70.1 Root

### `core/root/RootManager.kt` · 8817 B
- Entry: `StrataApp.onCreate` calls `init`; the settings page, install backends, the explorer and `FileOperations` read `state` or call `request`.
- Flow: `init` sets the libsu default builder (`FLAG_MOUNT_MASTER`, 20 s timeout); `request` first checks `Shell.getShell().isRoot`, then probes `su -c id` once (3 s) — success means GRANTED, otherwise DENIED; the flavor comes from ksud/apd/magisk under `/data/adb`, reported as KernelSU, APatch or Magisk.
- File system: `access` returns a `RootFileAccess`; the remote `FileSystemManager` is bound to `StrataRootService` via `RootService.bind` (20 s timeout, `bindMutex` prevents concurrent binds, handles are dropped on disconnect).
- Output: `state`/`isGranted`/`flavor` feed the settings page; `exec` runs raw command lines and `copyFileToCache` serves callers that need a privileged file pulled into the cache.

### `core/root/StrataRootService.kt` · 320 B
- Entry: libsu's `RootService` instantiates it inside the root process, triggered by `RootManager.bind`.
- Output: `onBind` only returns `FileSystemManager.getService()`, exposing the root process's file-system service as a binder.

### `core/root/RootShell.kt` · 3591 B
- Entry: `ExplorerViewModel`'s root directory listing calls it first, so restricted folders remain browsable even when the libsu file service fails to bind.
- Flow: runs a single `stat -c '%n|%F|%s|%Y' -- * .[!.]* ..?*` through `su -c` for the whole directory instead of spawning a process per entry, parses name/type/size/mtime from the right, and skips `.`/`..`; the caller's `FileAccess` is stored on every `FileItem` so icons, thumbnails and opening files inside restricted folders can read through root.
- Output: a `FileItem` list carrying privileged `access` for directory navigation; returns null without root or when the path does not exist.

### `core/root/RootCommands.kt` · 1376 B
- Entry: called by `RootPosixApi` when building commands, and `quote` is reused wherever a path must be escaped.
- Flow: `stat` reads the hex type/permissions, owner, size and mtime; `chmod` masks the mode with `PERMISSION_MASK` and prints four octal digits; `chown` and `readlink` build the path directly.
- Output: `parseStat` turns one line into a `PosixStat`, deriving directory/symlink from `0xF000` and converting mtime to milliseconds; malformed fields return null.

### `core/root/RootFileAccess.kt` · 2153 B
- Entry: both `RootManager.access` and `ShizukuManager.access` construct it, so the two channels share one `FileAccess` implementation.
- Flow: `file`/`child` build remote `File`s with `getFile`, and streams plus read/write channels all go through the remote file system (write channels carry CREATE and TRUNCATE); symlinks use `isSymlink` and `createNewSymlink`, throwing localized IO errors on collision or failure.
- Output: `list` maps a remote directory to `FileItem`s and `openChannel` serves random access; `isRoot` is always true, which lets callers decide whether to offer elevation.

### `core/root/RootPosixApi.kt` · 1411 B
- Entry: the properties panel and permission editors — screens that need POSIX metadata.
- Flow: `lstat` runs `RootCommands.stat` and parses it; `chmod`/`chown` throw the first stderr line as `IOException` on a non-zero exit; `readlink` just returns null on failure.
- Output: the root implementation of `PosixApi`; uid/gid display names come from `AndroidIds`.

### `core/root/RootPaths.kt` · 525 B
- Entry: `ExplorerViewModel` decides whether a directory requires elevation.
- Flow and output: `isRestrictedShared` marks `Android/data` and `Android/obb` (and their subtrees) as restricted under shared storage; `needsRoot` adds unreadable and write-without-permission, and the result chooses plain `FileAccess` or a privileged channel.

## 70.2 Shizuku

### `core/shizuku/ShizukuManager.kt` · 5898 B
- Entry: `StrataApp.onCreate` calls `init` inside `runCatching`; the settings page, explorer, install backends and `AppControlBridge` read `state` or call `ensurePermission`/`access`/`exec`.
- Flow: `init` registers a sticky binder-received listener and a dead listener, then calls `refresh`; `refresh` classifies into NOT_RUNNING / NEEDS_PERMISSION / READY with `pingBinder` and `checkSelfPermission`; `isInstalled` only checks the package name.
- Permission and file service: `ensurePermission` issues `requestPermission(4211)` when it may and awaits the callback; once granted it binds `ShizukuFsService` through `bindUserService` (`daemon(false)`, `fs` suffix), converts `fileSystemService` into a `FileSystemManager` and wraps it as a `RootFileAccess`.
- Output: `exec` reuses the same service for short commands; a dead binder or disconnect resets the state to NOT_RUNNING, so the next call re-requests permission and rebinds.

### `core/shizuku/ShizukuFsService.kt` · 635 B
- Entry: Shizuku launches this user service under the granted identity.
- Flow and output: `getFileSystemService` returns `FileSystemManager.getService()`; `exec` runs `sh -c`, merges stdout/stderr and trims, returning an empty string on failure; `destroy` exits the process.

## 70.3 Termux core

### `core/termux/TermuxApi.kt` · 5519 B
- Entry: every constant and data model behind Termux interaction lives here.
- Flow: it fixes the `com.termux` package, `RunCommandService` and the `RUN_COMMAND` action, and lists command path, arguments, workdir, label, result PendingIntent and other extras plus stdout/stderr, exitCode and similar result keys; success is -1.
- Model and diagnosis: `TermuxCommand.extras()` builds the extras, foreground commands add session action `2`, and the `bash` factory uses `bash -c <script> strata <args>`; `issue` classifies failures as ExternalAppsDisabled, StorageNotGranted (a `/storage` permission denial in stderr), CommandNotFound, ExitCode or Failed.
- Output: the `ENABLE_EXTERNAL_APPS` and `SETUP_STORAGE` repair commands plus the F-Droid/GitHub download URLs.

### `core/termux/TermuxBridge.kt` · 5760 B
- Entry: `AndroidTermux` implements `TermuxPort` and delegates to `TermuxBridge`, so the session layer only depends on the port interface.
- Flow: `run` checks installation and the `RUN_COMMAND` permission, then mints an incrementing id and an intent aimed at `RunCommandService`; background commands carry a one-shot (mutable on 31+) result PendingIntent, and `startService` falls back to a foreground service on `IllegalStateException`.
- Waiting and results: background commands await that id on the `TermuxEvents` SharedFlow (replay 16) and return `TimedOut` when the timeout hits; `TermuxResultReceiver` synthesizes an err=2 failure when the bundle is missing; foreground commands wake Termux after 300 ms and return `Opened`.
- Output: the six `TermuxRun` states, with `SecurityException` mapped to no permission; `launchDisplayId` opens Termux on the current display.

### `core/termux/TermuxSession.kt` · 13087 B
- Entry: `TermuxViewModel` builds it over `AndroidTermux`; the editor run sheet, explorer, command runner, languages page and new-project sheet all subscribe to its `state`.
- State and detection: `TermuxUiState` aggregates installation, permission, language versions, running, output, issue and terminal-wait flags; `reachable` needs install plus permission and `canRun` adds "no issue and language installed", with output attributed by `target`; `refresh` re-checks permission, runs `detectionCommand` (20 s), stores a failure as the issue and otherwise parses the version table.
- Run: `run` and `runProject` assemble a `TermuxCommand` from the language template, project template or a custom command; background runs fold into a `RunOutput` (output, exit code, duration, truncation) while interactive runs only report `Opened`; a `programMissing` hit drops that language from the installed map; `createProject` validates the name then runs the scaffold (180 s).
- Terminal and degradation: `install`, `setupStorage` and `installSsh` are all foreground commands; `openTerminal`/`openSsh` first record a `PendingTerminal` and set `terminalWaiting`, executing only after detection passes, with SSH failure raising `sshMissing`; `settle` folds the failure states into state and issue.

### `core/termux/TermuxProjects.kt` · 7053 B
- Entry: session runs, the new-project sheet and the run-command templates.
- Flow: `kinds` defines seven project types — cargo, go, deno, npm, dart, zig, python — with marker files and run scripts; `detect` checks the current directory then up to four parents, except python which never searches upward; `templates` supplies six scaffolds and naming rules, and `validate` rejects blank, malformed and duplicate names.
- Run and output: non-interactive runs execute the kind's runScript; interactive ones use `preloaded` and decide on the spot whether cargo/npm/deno/zig should use `cargo run`, `npm start` versus `node .`, `main.ts` versus `deno task start`; `terminalCommand` starts an interactive bash in that directory and hints at `termux-setup-storage` when it cannot enter.

### `core/termux/TermuxLanguages.kt` · 11273 B
- Entry: extension lookup (`forFile`), the languages page list (`all`), running, installing and library installs.
- Flow: `all` covers 22 languages and runtimes, each with extensions, `pkg` packages, binary, version script, run script, an optional library manager and a project marker; `byExtension` backs a case-insensitive lookup for `forFile`.
- Run: `runCommand` uses the project script when the file sits in a project and the language has `projectRunScript`, otherwise runs `cd … && <binary> <file>`; interactive runs use `PRELOAD_INTERACTIVE`, which prints the pre-filled command, lets the user edit it via `read -e -i`, runs it on Enter and then `exec bash -i`.
- Install and output: `projectDir` walks upward for the project marker and `commandTemplate`/`projectTemplate` restore editable templates; `installCommand` is `pkg install -y`, `libraryCommand` builds per `LibraryManager` (npm adds `--no-bin-links` under sdcard), and `detectionCommand`/`parseDetection` write and read the `@@id`-tagged detection output as a pair.

### `core/termux/RunCommands.kt` · 5899 B
- Entry: the run-command dialog, the editor run sheet and the `runCommands` map in settings.
- Model: `RunTarget` describes "some file" or "some project" (directory, extension, available scopes); `RunScope` is ONCE/FILE/PROJECT/TYPE with `file:`, `project:` and `type:` keys.
- Flow: `saved` looks up FILE → PROJECT → TYPE, `defaultCommand` returns the default template when nothing is stored (adding `cd "$PROJECT" &&` inside a project), and `remember` drops higher-priority keys on save, treating input equal to the default as a deletion.
- Run and output: `command` wraps the script as `BACKGROUND` or `PRELOAD`, exporting `$DIR/$FILE/$NAME/$BASE/$PROJECT/$OUT` plus build-cache variables; `encode`/`decode` persist the map as JSON.

### `core/termux/TermuxSsh.kt` · 1316 B
- Entry: "SSH here" in the explorer and remote screens, reached through `openSsh`.
- Flow and output: it validates a non-empty host that does not start with `-` and a port in 1–65535, defaults the user to root, and accepts only plain-ASCII remote directories other than `/`, building `cd <dir> && exec $SHELL -l` with `ssh -t`; `detection` and `install` support the session's pre-check.

### `core/termux/CommandFavoriteRepository.kt` · 2864 B
- Entry: the command runner's favorites menu, which creates the repository on demand.
- Flow: `FavoriteCommand` carries id, name, command and a run-on-open flag; the pure `add`/`update`/`remove` functions edit immutable lists and decoding drops entries with a blank name or command.
- Output: a JSON list in DataStore (`strata_command_favorites`, key `commands`) exposed as a cold flow; `edit` reads, transforms and writes in one transaction and returns the new list.

## 70.4 Termux UI

### `feature/termux/TermuxUi.kt` · 29506 B
- Entry: shared by the editor run sheet, explorer, languages page, new-project sheet and command runner.
- Permission and repair: `TermuxSetupStep` renders four cards — not installed (F-Droid/GitHub), not permitted (requests `RUN_COMMAND`, falling back to app settings when permanently denied), `allow-external-apps` disabled (copy the repair command) and storage not granted (`termux-setup-storage`) — plus a generic Failed retry.
- Run sheet: `RunSheet`/`ProjectRunSheet` share one `ModalBottomSheet`: language and version, an install-packages button, the current command with its scope label, Run and "Run in Termux", the output panel and a library install field; `RunCommandDialog` offers a monospace field, variable chips, scope radio buttons and "restore default".
- Terminal gate and output: `TerminalGate` explains a blocked terminal or SSH launch with `TermuxSetupStep` and offers to install openssh via `sshMissing`; `TrackTermuxLaunchDisplay` publishes the current display to `launchDisplayId`.

### `feature/termux/CommandRunnerScreen.kt` · 28834 B
- Entry: the drawer's "Run command" entry (`Route.CommandRunner`), receiving the `TermuxViewModel` and explorer state.
- Flow: when not ready the page shows only `TermuxSetupStep`; once ready it shows the working directory (Termux HOME by default, switchable to the panes visible in the current mode — current pane in single mode, left/right in dual, left/middle/right in triple — or a custom path, remote paths excluded), a multi-line monospace command field, run/cancel buttons and a dark terminal panel.
- Output and interaction: the panel shows at most 200 lines, writes the rest to a log file and reports its path; `su`, `sudo` and `tsu` are restricted to "Run in Termux", which copies `cd <cwd> && <cmd>` to the clipboard and launches Termux.
- Favorites and output: the star menu adds, edits, deletes and fills favorites, and autoRun executes immediately when ready and non-interactive; commands go through `TermuxViewModel.runCommand` with a 60 s background timeout and `onBack` clears the previous result.

### `feature/termux/NewProjectSheet.kt` · 8286 B
- Entry: the explorer's "New project", receiving the parent directory, the session and a created callback.
- Flow: `TermuxSetupStep` comes first; templates are radio rows where installed ones are selectable, missing ones offer install and unknown state says "checking"; picking one reveals the name field, which validates blank/rule/duplicate live and previews the generator command.
- Output: `session.createProject` yields `createdProject`, consumed to call back with the path; closing the sheet clears the create error.

### `feature/termux/LanguagesScreen.kt` · 6476 B
- Entry: the drawer's "Language packs" (`Route.Languages`).
- Flow and output: the subtitle shows the Termux status or the installed count, each row lists name, extensions and version (or "not installed") with a check mark or install button on the right; installs and refreshes are delegated to the session.

### `feature/termux/TermuxViewModel.kt` · 4132 B
- Entry: `AppShell` creates one instance with `viewModel()`, so the command runner, languages page, editor and explorer share the same session.
- Flow: it builds `TermuxSession` over `AndroidTermux`; `runCommand` cancels the previous job, wraps the command as a background `TermuxCommand` (working directory, 60 s timeout) and translates the six `TermuxRun` states into a result or a localized error.
- Output: `CommandRunState` (running, cancelled, result, error, log path, line counts); beyond 200 lines it writes a log under `cacheDir/cmdlogs`, and `cancelCommand`/`clearCommandResult` stop and reset it.

## 70.5 Boundaries of the three channels
Both root and Shizuku yield a `RootFileAccess`, so callers only pick a source by "is it authorized"; Termux never touches the app's file system and runs scripts through `RUN_COMMAND` alone, with results returning over the broadcast receipt.

## 70.6 Custom su command (v2.3.0)

### `core/root/RootManager.kt` · 8817 B
- Update: adds `suCommand`/`setSuCommand`; `tokens` parses a quoted command prefix and `suProcess` appends `-c <script>` when `-c` is absent; `request`, `probeSuExec`, `exec` and `execSync` use the configured command first while the default `su` keeps using libsu; `RootShell` fallback and `RootPosixApi` share the same entry point.
