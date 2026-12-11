# 45 · Apps, Keys, Resources and Build

> Scope: `feature/apps/`, `feature/keys/`, `core/control/`, `core/dhizuku/`, `core/res/`, `feature/arsc/`, `core/build/`, `feature/build/`.
> APK installation, signing and extraction are implemented in `40`; settings pages in `50` and persistence in `52`; routing and sheet hosting in `10`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 45.1 App management

### `feature/apps/AppsViewModel.kt` · 21384 B
- Entry: `AppsScreen` obtains it with `viewModel()`; the constructor stores `selfPackage`, collects `DhizukuBridge.state`, and calls `checkAppsPermissionAndRefresh`.
- Flow: `reload` first checks whether `com.android.permission.GET_INSTALLED_APPS` is declared and granted; when not, it sets `showPermissionDialog` and returns, otherwise it calls `InstalledApps(pm).list(includeSystem = true)`. The visible list is computed by `AppsUiState.visible`: `filters` (ALL/USER/SYSTEM/LAUNCHABLE/RESTRICTED/DEBUG_SIGNED, where RESTRICTED also consults `restrictedKinds` DISABLED/HIDDEN/SUSPENDED) intersects with `query` (label or package), then `AppSort` orders it and `ascending` reverses it.
- Flow: the first `DEBUG_SIGNED` selection runs `loadSigners` to build a `SignerSummary` per package (platform/debug/rotated/multiple); choosing the `SIZE` sort runs `loadSizes` to sum `apkPaths` lengths; `reloadAndSync` reloads the list after a control action and recomputes the hidden/suspended sets.
- Output: `extract` exports package by package through `ApkExtractor.extract`, driving `TaskState` and reporting success count plus failed names; `control` resolves the backend, runs one of the four operations and reports through `message`; icons are cached in a 256-entry `LruCache`.

### `feature/apps/AppsScreen.kt` · 35539 B
- Entry: `AppShell`'s `Route.Apps`, receiving `settings.apkExtractDir`, `apkNamePattern` and `AppsActions` (back, open APK, locate, save extraction settings).
- Flow: the top bar has two states — with a selection it shows the count, select-all and extract; otherwise the title plus app count, a search toggle and an overflow menu (extraction settings, refresh). `AppFilterBar` scrolls the filter chips horizontally and expands the three restricted kinds when RESTRICTED is on; the sort menu on the right picks NAME/PACKAGE/INSTALL_TIME/UPDATE_TIME/SIZE and flips ascending/descending.
- Flow: the list is a `LazyColumn` (`apps-list`); `AppRow` shows the icon, label, self badge, package name, version/size/split/system markers, and a signer summary line with hash and platform/debug/rotated badges that opens `SignatureSheet`, which lists current and past certificates with `CertificateDetails`. `BackHandler` clears the selection, closes search, then goes back.
- Output: `AppSheet` offers extract APK, APK info, signature, launch, app info, show in files, data folder, app control, copy package and uninstall (non-system); the permission is requested with `rememberLauncherForActivityResult` and re-checked silently on resume; extraction results show a snackbar that can jump to the folder, and `ExtractSettingsDialog` writes back the folder and naming pattern.

### `feature/apps/AppControlSheet.kt` · 7524 B
- Entry: `AppsScreen` sets `controlOf` and calls `vm.loadControl(context)` from "App control", showing only a spinner until the load finishes.
- Flow: backend chips list AUTO/ROOT/PRIVILEGED/DHIZUKU/SHIZUKU, greyed out when absent from `availableBackends`; each action row is enabled by the current backend's capabilities and by a "not the app itself" check, with notes for PRIVILEGED and self-control.
- Output: force stop, disable/enable, hide/unhide and suspend/unsuspend rows; clicks only call `onForceStop`/`onSetEnabled`/`onSetHidden`/`onSetSuspended`, and the view model and bridge do the work.

## 45.2 Device control

### `core/control/AppControlBridge.kt` · 10050 B
- Entry: `AppsViewModel.loadControl`/`control` call `available`, `resolve`, `capabilities` and the four write operations; the backend enum is AUTO/ROOT/SHIZUKU/DHIZUKU/PRIVILEGED and the capability enum is FORCE_STOP/DISABLE/HIDE/SUSPEND.
- Flow: `available` combines AUTO, PRIVILEGED, `rootAccess`, `shizukuAccess && isReady` and `dhizukuAccess && isReady`; `resolve(AUTO)` prefers ROOT, then PRIVILEGED, DHIZUKU and SHIZUKU, while `resolveFor` reuses the backend that last worked for that package; `privileged` requires a non-updated system app holding `CHANGE_COMPONENT_ENABLED_STATE` or `FORCE_STOP_PACKAGES`.
- Flow: `capabilities` grants ROOT all four, SHIZUKU stop/disable/suspend, DHIZUKU hide/suspend and PRIVILEGED stop/disable; writes land on `am force-stop`, `pm enable`/`disable-user --user 0`, `pm hide`/`unhide` and `pm suspend`/`unsuspend`, with PRIVILEGED using `setApplicationEnabledSetting` and a reflective `forceStopPackage`.
- Output: `hiddenPackages` diffs `pm list packages` against `-u` (DHIZUKU queries the DPM per package with `isApplicationHidden`) and `suspendedPackages` reads `isPackageSuspended`; `autoLiftLimit` walks backends in per-operation priority order, re-checks with `isStillRestricted` after 300 ms, and returns the last error.

### `core/dhizuku/DhizukuBridge.kt` · 4886 B
- Entry: `StrataApp.onCreate` calls `init`; UI observes `state` for READY and `AppControlBridge` uses `isReady`.
- Flow: `init` caches the application context; below SDK 26 it marks UNAVAILABLE, otherwise `Dhizuku.init` followed by `refresh` toggles among READY, NEEDS_PERMISSION and DENIED, and a denial stays until cleared; `ensurePermission` suspends on the `requestPermission` callback via `suspendCancellableCoroutine`; `ensurePackageDelegation` requires version ≥ 5 and requests `DELEGATION_PACKAGE_ACCESS`.
- Output: `setApplicationHidden`/`setPackagesSuspended` execute through the `DevicePolicyManager` and return an error string, `isApplicationHidden`/`isSuspended` read state back, and every call is wrapped in `runCatching` so nothing throws.

## 45.3 Signing keys UI

### `feature/keys/SigningKeysViewModel.kt` · 6330 B
- Entry: created by `SigningKeysScreen` with `viewModel(key = "signing-keys")`; the store is `SavedKeys(File(filesDir, "keystores"))`.
- Flow: `refresh` reads `vault.list()` on IO; `work` wraps busy state, error messages and refresh; `generate`/`rename`/`delete` mutate the store, `export` delegates to `KeystoreFile.export`, and `exportPk8` writes a `.pk8`/`.x509.pem` pair.
- Flow: before writing, `accessFor` uses `RootPaths.needsRoot` to decide whether root/Shizuku is required and falls back to `LocalFileAccess`; names are sanitized by `safe()` and collisions avoided with `FsUtil.uniqueSibling` or a counter; password arrays are cleared in `finally`.
- Output: `created` records the last written path for the "show" action; `importFrom` copies a Uri into `cacheDir/import-key` and sets `importing`, and `importDone` clears the cache and refreshes.

### `feature/keys/SigningKeysScreen.kt` · 16698 B
- Entry: `AppShell`'s `Route.SigningKeys`, with `exportDir` taken from the active pane or Download for remote folders; the way out is `onLocate`.
- Flow: two top-bar buttons — `rememberStrataPicker` imports any file, the plus generates; the `ListItem` rows show name, CN · algorithm · expiry, with a quick-sign AssistChip on the default key; tapping opens a bottom sheet with `CertificateDetails` and export chips (one per `KeystoreFormat` extension plus `pk8 + x509.pem`), and non-default keys can be renamed or deleted.
- Flow: `GenerateKeyDialog` takes CN, organization, validity years and algorithm (RSA 2048/4096, EC P-256) to build a `KeyIdentity`; `ExportKeyDialog` takes alias, store password and confirmation, an optional key password (PKCS12 forces one password, minimum six characters) and shows the fingerprint; `ImportKeyDialog` appears while `importing` is set.
- Output: a successful write shows a snackbar whose "show" action locates the exported file; all writes go through the view model and the screen only owns dialog state.

### `feature/keys/ImportKeyDialog.kt` · 12527 B
- Entry: rendered while `SigningKeysViewModel.importing` is set, with `path` pointing at the temporary copy in the cache; `KeyFiles` separates keystores from pk8/pem by extension.
- Flow: `open()` materializes the file locally when needed; the pk8 branch requires a sibling `.x509.pem` and fails without it, while the keystore branch calls `KeystoreFile.open` for an `OpenedKeystore` and preselects the first alias; the store password can be remembered via `PasswordStore.remember`.
- Flow: pk8 shows its certificate directly; keystores list aliases as radio options (only those with a private key are selectable), the selected entry shows details and a "same as store" checkbox; the name can be edited and confirming calls `SavedKeys.save`.
- Output: `onDone(message)` reports the result and errors render in place; `importDone` deletes the cache directory and refreshes the list.

### `feature/keys/CertificateDetails.kt` · 2939 B
- Entry: the signature sheet, key details and the import dialog.
- Flow: `keyDescription` takes the modulus length from `RSAKey` or the curve order from `ECKey`, `commonName` extracts CN from the DN by regex, and the body lists owner, issuer, serial, validity (switched to an expired string when past), key, signature algorithm and SHA-256/SHA-1/MD5 fingerprints.
- Output: monospace fingerprints and serial numbers inside a `SelectionContainer`, so the whole block can be copied.

## 45.4 Resource editing

### `core/res/ArscDocument.kt` · 8745 B
- Entry: `ArscEditorViewModel.load` opens a `.arsc` file or an APK's `resources.arsc` with `read`/`readFromZip`, linking the framework table through `AxmlCodec.linkFramework` first.
- Flow: `index()` lazily walks every package and resource into `ArscResource` values (id/type/name plus an `ArscValue` per configuration, with COMPLEX marked read-only); `types`, `resources(type, query)`, `search` and `matches` (name, `0x` id, value text) serve the UI.
- Flow: `setValue` finds the entry by qualifiers and rejects complex ones; STRING uses `setValueAsString`, `@null` writes NULL, `@`/`?` go through `encodeReference` (accepting `@0x…` and `ValueCoder.encodeReference`), BOOLEAN accepts only true/false, and everything else goes to `ValueCoder.encode` with a typed error message; success sets dirty and replaces the cached entry.
- Output: `encode` calls `refreshFull` before taking the bytes; `writeInto` writes a temp file and puts it back into the APK with `ZipEditor.put`, reporting encoded size and result through `log.step/info`.

### `core/res/AxmlCodec.kt` · 2605 B
- Entry: AXML text writes, plus framework-table linking while reading ARSC.
- Flow: `encodeForApk` opens the target APK with `ApkModule.loadApkFile`, builds a `ResXmlDocument` and calls `setApkFile`; with a resource table it links the framework and calls `setPackageBlock(pickOne())`, otherwise it uses `standalonePackage()` (0x7f, "app"); `encodeStandalone` only takes the latter path.
- Output: `parse` feeds the text through `XMLFactory`, converts `XmlPullParserException` into `AxmlEncodeException` with a line number, normalizes other exceptions and returns the binary XML after `refreshFull`.

### `core/res/BinaryResources.kt` · 4360 B
- Entry: openers and APK/ARSC detail screens detect the file kind here; it is also the layer above `AxmlCodec`.
- Flow: `isBinaryXml`/`isResourceTable` compare the leading magic (03 00 08 00 / 02 00 0C 00), with the file variant reading only the first four bytes; `decodeXml` reads a `ResXmlDocument` and calls `serializeToXml`.
- Flow: `decodeXmlInApk` decodes through `ApkModule` with the resource table when possible and falls back to a raw zip-entry decode; `dumpResources`/`dumpResourcesFromArsc` list `hexId type/name` per package plus a resource count.
- Output: plain-text XML and resource listings for the viewers.

### `feature/arsc/ArscEditorViewModel.kt` · 7741 B
- Entry: `ArscEditorScreen` calls `load` when `path`/`entry` change; a non-null `entry` means editing a file inside an APK.
- Flow: the same path and entry with a loaded document is skipped so re-entry does not lose state; otherwise `originals`/`changed` are cleared and the table is read on `Dispatchers.IO.limitedParallelism(1)`. `openType`/`setQuery` trigger `refreshList`, cancelling the previous job first.
- Flow: `setValue` calls `ArscDocument.setValue` on IO, keeps the first value in `originals`, records keys whose text differs in `changed`, and derives `dirty` from a non-empty `changed`; `save` wraps encoding and write-back in `runBuild`, using `writeInto` for zips and `writeBytes` for a bare `.arsc`, with `publish` advancing `build`.
- Output: success clears the dirty state; writing into an `.apk` sets `apkNeedsSigning`, and `build` and `message` can each be dismissed.

### `feature/arsc/ArscEditorScreen.kt` · 20576 B
- Entry: `AppShell`'s `Route.Arsc(path, entry)`, carrying `rootEnabled` and `onSignApk`.
- Flow: with no type and no query it shows `TypeList` (type, count, per-type icon), otherwise `ResourceList` (monospace id, name, default-value preview, color swatch, configuration count); the search field filters inside a type or the whole table. `BackHandler` steps back through clearing the type, clearing the query, then confirming unsaved changes.
- Flow: tapping a resource opens `ValuesSheet` with one row per qualifier, editable rows carrying a pencil; `EditValueDialog` uses LTR monospace input, multiple lines for strings, a `ColorPickerDialog` and swatch for colors, and writes a failed save into the supporting text.
- Output: a save button appears while dirty; leaving raises an `ExpressiveDialog` (save/discard/cancel), saving shows `BuildDialog`, and writing into an APK raises a "needs re-signing" prompt that can jump straight to signing; `message` goes to a snackbar.

## 45.5 Build log

### `core/build/BuildLog.kt` · 9806 B
- Entry: `runBuild` constructs a `BuildTracker`; anything reporting progress implements `BuildListener` (`step`/`info`/`warn`/`progress`) and uses `BuildListener.NONE` when it has nothing to report.
- Flow: `BuildRun` holds the title, subject, `BuildStep` list, log lines, start/end times, failure text, summary, warning count and dropped count; `progress` scores DONE/SKIPPED as 1, RUNNING as 0.9 × `done/total` and the rest as 0 before averaging; `elapsed` picks the time source by finished state.
- Flow: `step` closes the running step, skips earlier waiting steps, marks the named step RUNNING and appends a `▸` line, appending an unplanned step at the end; `progress` touches only the running step; `info`/`warn`/`error` append lines, counting warnings and letting info double as the step detail; `finish` closes out and writes the summary, while `fail` marks the running step (else the first waiting one) as FAILED.
- Output: state is guarded by `synchronized` and emitted through `onChange` with an 80 ms throttle (except forced updates and finished runs); beyond `maxLines` (2000) lines are dropped from the head and counted in `dropped`; `text()` renders a copyable plain-text report.

### `feature/build/BuildRunner.kt` · 1508 B
- Entry: operations that need progress, such as saving ARSC, call `runBuild(title, subject, plan, publish, summary, work)`.
- Flow: it builds a `BuildTracker`, wires `onChange` to `publish` and runs `work(tracker)` on `Dispatchers.Default`; cancellation calls `fail` before rethrowing, and any other throwable becomes a `Result.failure` (except `VirtualMachineError`).
- Output: success calls `finish(summary(result))` and plays the success sound; failure summarizes up to five cause levels via `BuildTracker.describe`, expands `SmaliSyntaxException` into per-error lines and plays the error sound.

### `feature/build/BuildDialog.kt` · 18946 B
- Entry: features hand a `BuildRun` to `BuildDialog(run, onClose)`; `BUILD_DIALOG_TAG` is used by tests.
- Flow: `Header` switches container color and `MaterialShapes` shape for failed/finished/running, showing the title, a status line (step N of M, or the summary plus elapsed) and the subject; the progress bar is full when failed or finished and a `LinearWavyProgressIndicator` while running; `StepRow` renders the RUNNING spinner, done/failed/skipped/waiting icons, the detail, in-step progress and elapsed time.
- Flow: while running it refreshes `now` every 100 ms to recompute elapsed time; the failure sits in an `errorContainer` card; the log section collapses, and `Console` renders `+seconds` timestamps with INFO/WARN/ERROR colors in monospace LTR, prefixes dropped lines with "N earlier lines" and scrolls to the bottom.
- Output: once finished it shows copy (`run.text()`) and close buttons; an unfailed untouched run closes itself after 1400 ms; before finishing, back and outside taps are blocked.

## 45.6 Cross-references
`core/res/` only reads and writes bytes while `feature/arsc/` owns the UI and save flow; `core/build/` is the model and tracker, `feature/build/` the execution shell and dialog. Whether app control works depends on the APK and permission context in `40`, the root/Shizuku channels in `70` and the switches in `50`.
