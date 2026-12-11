# 72 · Plugins and LAN Sharing

> Scope: `core/plugin/`, `feature/plugin/`, `core/share/`, `feature/share/`.
> How plugins' overrides are consumed by the drawer, settings pages and theme is covered in `10`; `pluginPins` in `52`; `FileItem` in `15` and remote storages in `30`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 72.1 Plugin core

### `core/plugin/PluginContext.kt` · 1106 B
- Entry: `attachBaseContext` in `StrataApp`, `MainActivity` and `PickerActivity` wraps the base in `PluginContext` when text overrides exist.
- Flow: `PluginResources` overrides `getString`/`getText` and asks `PluginRuntime.textFor` first, falling back to the system resources on a miss; format-argument overloads call `String.format` in the current locale.
- Output: every string read in the process is plugin-replaced; with no overrides nothing is wrapped.

### `core/plugin/PluginFiles.kt` · 1327 B
- Entry: plugin result landing (`save`) and capped copying of external data (`copyCapped`).
- Flow: `copyCapped` accumulates through a 64 KiB buffer and throws `IOException` past the cap; `save` writes back over the original when replacing, otherwise uses `FsUtil.uniqueSibling` to produce a non-clashing sibling name.
- Output: the target `File`; reads and writes go through the passed `FileAccess`, so root/Shizuku folders work too.

### `core/plugin/PluginManifest.kt` · 3163 B
- Entry: `manifest.json`, `ui.json`, `actions.json` and `strings.json` inside a `.strp` package.
- Flow: `parse` deserializes then validates id, credential, name ≤80, version ≤32 and `api` within 1..2; a credential starting with `strata.official.` marks an official package. `PluginUi` describes accent, splash, hidden entries and shortcuts, while `PluginActions.open` maps extensions to a built-in `opener` or an `intent`.
- Output: typed manifest models; `PluginJson` parses leniently, returning null or an empty map for a broken section and `INVALID_MANIFEST` on a validation failure.

### `core/plugin/PluginPins.kt` · 1518 B
- Entry: the `SettingsRepository.pluginPins` flow and `pinPlugin` writes; `PluginRunViewModel.choose` reads it to judge trust.
- Flow: an immutable package-name → signer-digest map whose `trust` has three states — `NEW` when unrecorded, `TRUSTED` when the current or a past signer matches, otherwise `CHANGED`.
- Output: a persistable pin table and the trust verdict.

### `core/plugin/PluginProtocol.kt` · 3698 B
- Entry: `Plugins.discover` reads the manifest meta, `PluginRunViewModel.start` builds the Intent, and `interpret` parses the reply.
- Flow: the contract fixes the FILE action, the API/extensions/description meta and the API/file-name/result extras (API is 1); extension lists are de-dotted and lowercased, with an empty list or `*` meaning everything; `interpret` maps a failed reply to cancel, and text (≤512 KiB) or a `content` Uri to a result, where the Uri must use the `content` scheme and not an authority owned by this app.
- Output: `PluginOutcome` (cancel/message/text/content/refusal) plus `PluginInfo`; refusal reasons are already localized.

### `core/plugin/PluginRuntime.kt` · 6035 B
- Entry: `StrataApp.onCreate`, and every install, uninstall or enable toggle in `PluginStore`, calls `reload`; the theme, drawer and settings pages read the snapshot.
- Flow: only enabled plugins are considered; `strings.json` layers are merged (later wins), the first accent, wallpaper switch and splash win, hidden drawer components, settings pages and shortcuts accumulate, and `actions.open` is folded into one backend table.
- Output: a volatile snapshot serving `textFor`, `appearance`, `openFor`, `splash`, the hidden checks and `shortcuts`; `hasTextOverrides` only scans the folder for a non-empty `strings.json`.

### `core/plugin/PluginShare.kt` · 2175 B
- Entry: `PluginRunViewModel` stages a file before handing it to an external plugin and receives results back.
- Flow: `stage` copies into a uuid folder under cache and obtains a grantable Uri through `PluginShareProvider` (authority `<package>.pluginshare`); `receive` copies a returned Uri into a result folder, refusing anything beyond 1 GiB.
- Output: a `StagedFile` and the landed result file; `release` and `cleanUp` revoke the grant and delete the folders.

### `core/plugin/PluginStore.kt` · 11740 B
- Entry: add/remove/toggle from `PluginsScreen`, preview and install from `PluginPackageSheet`, and folder scanning from `PluginRuntime`.
- Flow: the folder is `filesDir/plugins/<id>`, where `.disabled` means off and `.installed` holds a timestamp; `preview` reads only the manifest inside the zip (package ≤64 MiB, at the root or one level down), then checks the existing folder and credential ownership; `install` extracts into `.staging-<uuid>` (≤2000 entries, rejecting `..` and empty segments), renames the old folder aside for rollback, and on success clears `.disabled`, copies bundled `.stgx` files to `stgx_extensions/<id>__<name>` and reloads the grammar registry and runtime.
- Output: an `InstalledPlugin` (manifest, folder, enabled flag, texts/ui/actions, grammars, install time); failures throw `PluginException` carrying a `PluginError`.

### `core/plugin/Plugins.kt` · 4742 B
- Entry: `discover` finds activities that can handle the file; `textApps` lists `ACTION_PROCESS_TEXT` apps for the editor.
- Flow: it queries by MIME, drops non-exported activities and this package, reads signers (past signers included on API 28+, concatenated after SHA-256), then reads extensions, API and description, deduplicates and sorts by label.
- Output: a `PluginInfo` list; `reply` turns the result Intent into a `PluginReply` and `ownsAuthority` decides whether a returned Uri belongs to this app.

## 72.2 Plugin UI

### `feature/plugin/PluginBackend.kt` · 1612 B
- Entry: `AppShell.openFile` asks `handlerFor` before resolving an opener.
- Flow: `open` dispatches on `type` — `builtin` maps the name back to an `Opener` and calls the host back, `intent` converts to a grantable Uri via `IntentUtils.contentUri` and launches an external app with action/mime/package.
- Output: a boolean for whether the file was taken over; a failed mapping or a launch exception returns false.

### `feature/plugin/PluginPackageSheet.kt` · 8414 B
- Entry: `AppShell` raises it as `OpenDialog.PluginPackage` for a `.strp` file, taking the package path.
- Flow: it calls `PluginStore.preview` on an IO thread and only shows on the frame after the result arrives; the body shows name, version and author, official or third-party, credential, description and installed version, and when the credential is owned elsewhere it names the owner and disables install.
- Output: the button toggles between "replace" and "install" by whether the plugin is already present; `onManage` opens the plugins page and error codes map to strings.

### `feature/plugin/PluginRunViewModel.kt` · 7508 B
- Entry: `begin(item, open)` receives the file and a re-readable input stream; `PluginRunner` collects the `step` and `launch` flows.
- Flow: it first emits `Choose` with an empty list, discovers plugins on an IO thread and filters by extension; `choose` reads `pluginPins` to judge trust, runs straight on `TRUSTED` and otherwise enters `Confirm` (with the old digest for `CHANGED`); `start` stages the file after cleanup settles and builds the `ACTION_FILE` Intent (explicit component, API and file-name extras, read grant) for Compose to launch.
- Result: cancel returns to `Idle`, a refusal to `Failed`, a bare message to `Said`; text or a content Uri (≤1 GiB) lands as a temp file and moves to `Ready` with a 4 KiB preview.
- Output: the step machine and a one-shot launch Intent; `handOff` releases the result, `onCleared` frees the staged copy.

### `feature/plugin/PluginRunner.kt` · 11861 B
- Entry: takes the `PluginRunViewModel` and `onSave(ready, replace)`, registers a `StartActivityForResult` launcher and reports launch exceptions back to the view model.
- Flow: `Choose` is a bottom sheet (loading / no match / list); `Confirm` shows the package name and signer digest (forced LTR monospace), with a red warning and the previously trusted digest on `CHANGED`; `Running` cannot be dismissed; `Said` is read-only and copyable.
- Output: `Ready` shows the message, file name and size, an optional preview, and offers "replace original" (confirmed twice) and "save as new", handing both to `onSave`.

### `feature/plugin/PluginSplash.kt` · 3844 B
- Entry: `MainActivity` layers `PluginSplashHost` over `AppShell` inside `setContent`.
- Flow: nothing renders when `PluginRuntime.splash()` is null; otherwise a full-screen box uses the custom color or `primaryContainer`, with an optional image, title and subtitle.
- Output: a one-shot splash that plays the sound first and fades after `durationMs`, releasing the player on exit.

### `feature/plugin/PluginsScreen.kt` · 15090 B
- Entry: opened from the drawer tool or `Route.Plugins`; the top-bar plus opens a `*/*` picker for `.strp` files.
- Flow: it calls `PluginStore.list` on an IO thread; an empty list shows the expressive empty state, otherwise one card per plugin (name, version and author, official marker, enable switch, description, capability chips, credential and actions); toggles go through `setEnabled` then refresh, and an `EXISTS` install failure becomes a replace prompt.
- Output: details list id, version, author, capabilities, the restart hint, the copyable credential, bundled grammars and the extensions taken over.

## 72.3 LAN sharing

### `core/share/LanFtpServer.kt` · 3461 B
- Entry: `ShareService` assembles an `FtpShareConfig` (folder, port, user, password, anonymous, read-only, bind address) and calls `start()`.
- Flow: it requires a non-blank user that is not `anonymous` and a non-empty password; the listener binds the address and idle timeout, a `SessionFilter` admits LAN peers only, data connections disable active mode and check the passive IP (default `50000-50100`); the connection config allows anonymous login and delays 1 s after three failures; the file system wraps `ShareFs` with the read-only flag, and the account carries a concurrency limit plus write permission.
- Output: the actual listening port; `stop` shuts the server down and `isRunning` reports liveness.

### `core/share/LanGuards.kt` · 1955 B
- Entry: HTTP path and upload-name cleanup, login throttling, and plugin-protocol result-name cleanup.
- Flow: `safeChildName` rejects empty, `.`, `..`, names over 255 characters and any containing a separator or NUL, while `uploadName` takes the last path segment first; `isIpLiteralHost` accepts only IPv4 literals, `localhost` and bracketed IPv6, blocking DNS rebinding; `isLanPeer` admits loopback, link-local, site-local, 100.64/10 and fc00::/7.
- Output: `LoginThrottle` bans per IP with exponential backoff (capped at five minutes) and clears on success.

### `core/share/LanHttpServer.kt` · 14092 B
- Entry: `ShareService` builds it from a `ShareFs`, a password, `page()` (the packaged `strata-web/index.html`) and a cache folder; `start(host, port)` runs Ktor CIO.
- Flow: an interceptor decides first — a non-LAN peer gets 403, a non-literal `Host` 421, a write lacking `X-Strata` or with a mismatched Origin 403, any `/api/*` other than login without a session 401, a write under read-only 403 — and adds the security headers; `/api/login` compares the password in constant time, counts failures for throttling and issues a random `sid` as an HttpOnly cookie kept in an in-memory session set.
- Interface: `/api/info`, `/api/list` (folders first), `/api/download` (ETag, single Range and 206), `/api/upload` (multipart spooled to a temp file, 409 on a clash) plus `mkdir`/`rename`/`delete`.
- Output: `stop` uses a 500 ms grace and a 3 s timeout and clears sessions.

### `core/share/ShareFs.kt` · 6507 B
- Entry: shared by FTP and HTTP; `ShareService` builds it per folder.
- Flow: `resolveVirtual` walks segments, retreats on `..` and returns null when escaping, then joins through `access.child` and confirms the canonical prefix is still inside the root; `virtualPath` maps back.
- FTP view: `ShareFtpFile` refuses mkdir, delete, move and writes under read-only, skips by offset on reads, and lists through plain `File.listFiles`, so root/Shizuku folders list as well.
- Output: the view tracks a per-session working directory and throws `FtpException` on escape.

### `feature/share/ShareScreen.kt` · 14962 B
- Entry: `Route.Share` (the drawer's Wi-Fi sharing entry), taking the current pane folder and `privileged` (root, Shizuku or either granted).
- Flow: it collects `ShareService.state` and refreshes the local IP every 3 seconds; the HTTP card configures folder, port (default 8080) and whether uploads are allowed, with a web password that is random by default and editable before start; the FTP card configures folder, port (default 2121), user (default `strata`, never `anonymous`), a random eight-character password, guest access and read-only; ports must fall in 1024–65535, and without privilege the folder has to exist and be readable.
- Runtime: it shows the copyable address, user, password and shared folder; HTTP additionally offers a centered QR code and a stop button, and the FTP address stays on one line.
- Output: a `ShareRequest.Web` or `ShareRequest.Ftp`; errors come back through `status.error`.

### `feature/share/ShareService.kt` · 12044 B
- Entry: `start(context, request)` parks the request in a static `pending` and calls `startForegroundService`; stopping goes through `stopFtp`/`stopWeb`/`stopAll`, and Intents are only sent while something runs.
- Flow: `onStartCommand` calls `startForeground` first (`specialUse`, the notification lists the addresses and carries a stop action), then hands over to a single-thread executor; `start` reads the Wi-Fi or Ethernet IPv4 address, reports no Wi-Fi when absent, and picks a `FileAccess` for the folder — `LocalFileAccess` when readable locally, otherwise trying root and then Shizuku; it then stops the old server and starts the new one, recording address, folder, read-only and credentials in `ShareStatus`.
- Lifecycle: while any server runs it holds a `PARTIAL_WAKE_LOCK` and refreshes the notification; once all stop it releases the lock and calls `stopSelf`.
- Output: bind or in-use failures map to "port taken"; `state` is a global `StateFlow`.

## 72.4 Boundary note
A `.strp` package is installed through `PluginStore` and its text and appearance reloaded by `PluginRuntime`, disjoint from the `PluginProtocol` path used by external APK plugins. `PluginRunner` and `PluginRunViewModel` implement that protocol but are not mounted by `AppShell`, so file opening only covers the install sheet and the `actions.json` backend; the LAN servers serve LAN peers only.
