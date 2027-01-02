# 72 · Plugins and LAN Sharing

> Scope: `core/plugin/`, `plugin/api/`, `feature/plugin/`, `core/share/`, `feature/share/`.
> How plugins' overrides are consumed by the drawer, settings pages and theme is covered in `10`; `pluginPins` in `52`; `FileItem` in `15` and remote storages in `30`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 72.1 Plugin core

The installable `.strp` plugin package layer lives in `core/plugin/`; the external-APK file protocol remains for separate apps and code-plugin API types live in `plugin/api/`.

### `core/plugin/PluginManifest.kt` · 9273 B
- Entry: `PluginManifest.parse`, `PluginJson.strings/ui/actions` and the manifest/UI/action/operation models.
- Flow: validates id, name, version, api, required minApp (at least 20000 and not above the current version), optional entry and every `preUninstall` operation (`delete`/`broadcast`/`start`); checks optional `icon`, `previewImages` (at most 20) and `previewVideos` (at most 5) as relative safe asset paths, normalizes text keys to resource names and checks colors, limits, shortcut targets and open-handler types; unknown JSON fields are ignored.
- Output: serialized models consumed by the store, runtime and UI.

### `core/plugin/PluginSignature.kt` · 5239 B
- Entry: `PluginSignature.verify(root)` during preview/install and `digest(root)` for signing helpers.
- Flow: hashes every file except `signature.json` into sorted `<sha256>  <path>\n` lines; verifies the Ed25519 signature with BouncyCastle; classifies the key as the embedded official key or third-party; returns unsigned when the file is absent.
- Output: `PluginSigner(kind/publicKey/fingerprint)`; the app only embeds the official public key and no secret.

### `core/plugin/PluginStore.kt` · 20839 B
- Entry: `preview`, `install`, `uninstall`, `setEnabled`, `list`, `find` and `grammarsOwnedBy`.
- Flow: extracts ZIPs with path/entry/size limits, locates the manifest at the root or a single top-level folder, reads manifests/configs and verifies the signature before install; pins the signer on replace and rejects a key change; writes `.plugin-meta`, injects the plugin id into bundled `.stgx` files copied to `stgx_extensions`, and removes owned grammars on disable/uninstall; uninstall calls the code hook and declared operations first, then deletes the plugin and plugin-data folders.
- Flow: `preview` collects the bundled icon and preview media without installing — the icon comes from `manifest.icon` or a top-level `icon.*` image, previews from the manifest lists or fall back to images/videos under `preview/` (or names starting with `preview`), staged into `cache/plugin-preview`; `resolveAsset` rejects paths that escape the plugin root.
- Output: `InstalledPlugin` lists/previews and plugin mutations; failures surface as `PluginException(PluginError)`.

### `core/plugin/PluginIconLoader.kt` · 3258 B
- Entry: `FileRow` calls it for `.strp` files in lists and grids so a package shows its bundled icon before installation.
- Flow: opens the ZIP, finds `manifest.json` at the root or one level down (at most 256 KiB), parses the manifest, takes `manifest.icon` or a top-level `icon.png/webp/jpg/jpeg/bmp/gif`, reads the entry with a 2 MiB cap and decodes it with `BitmapFactory`; results are cached in a 48-entry LRU keyed by path, length and modification stamp.
- Output: the decoded icon bitmap or null when the package is invalid or has no icon.

### `core/plugin/PluginRuntime.kt` · 22933 B
- Entry: `reload` at app start and after plugin changes; UI reads appearance, splash, texts, menus, open handlers, archive suffixes, screens and file openers; `runUninstallHook` invokes code cleanup.
- Flow: merges enabled plugins in install order (newer wins), loads `classes.jar` through `DexClassLoader` with the app API parent class loader, caches instances by install token, catches load/open/uninstall exceptions; exposes a shared event flow (open screen, message, picker requests, notification-permission requests) and a Compose-observed revision; `requestPick`/`resolvePick` and `requestNotificationPermission`/`resolveNotificationPermission` keep pending callbacks and deliver them on the main thread.
- Output: an immutable snapshot and the code-plugin contribution registry; the `PluginHost` implementation collects text/accent/screen/menu/opener registrations and provides built-in picker requests, `PluginTask` tasks backed by `TaskBoard`/`TaskNotifier`, and notification-permission checks and requests.

### `core/plugin/PluginContext.kt` · 2071 B
- Entry: `PluginContext`/`PluginResources` wrap activity/application base contexts when text overrides or code plugins exist.
- Flow: overrides `getString`/`getText`/quantity lookups by resource entry name against the runtime text map; format failures fall back to the unformatted replacement; plural overrides format with the quantity.
- Output: a resource context carrying runtime text overrides.

### `core/plugin/PluginActions.kt` · 5044 B
- Entry: `PluginActionExecutor.open` for `actions.open` handlers and `runUninstallOperations`.
- Flow: supports builtin openers, content-URI intents and plugin screens; uninstall operations safely resolve `delete` inside `filesDir`, send broadcasts or start activities with extras; failures are collected.
- Output: a handled Boolean plus the file argument bundle and operation failure strings.

### `plugin/api/PluginApi.kt` · 3448 B
- Entry: public types compiled by code plugins (`StrataPlugin`, `PluginHost`, `PluginScreen`, `PluginFileOpener`, `PluginMenuEntry`, `PluginFile`, `PluginPickMode`, `PluginPickResult`, `PluginTask`).
- Flow: the host exposes registration, text/accent overrides, screen navigation, message events and `dataDir`/`pluginDir`; `pick`/`pickFile`/`pickFiles`/`pickDirectory`/`saveFile` request the built-in picker, `startTask` creates tasks, and `hasNotificationPermission`/`requestNotificationPermission` handle notification permission; `onLoad` runs after loading and `onUninstall` before deletion.
- Output: the stable plugin ABI; the `pluginApiJar` task packages only this package into `strata-plugin-api.jar`.

### `core/plugin/PluginFiles.kt` · 1327 B
- Entry: plugin result landing (`save`) and capped copying of external data (`copyCapped`).
- Flow: `copyCapped` accumulates through a 64 KiB buffer and throws `IOException` past the cap; `save` writes back over the original when replacing, otherwise uses `FsUtil.uniqueSibling` to produce a non-clashing sibling name.
- Output: the target `File`; reads and writes go through the passed `FileAccess`, so root/Shizuku folders work too.

### `core/plugin/PluginPins.kt` · 1518 B
- Entry: the `SettingsRepository.pluginPins` flow and `pinPlugin` writes; `PluginRunViewModel.choose` reads it to judge trust.
- Flow: an immutable package-name → signer-digest map whose `trust` has three states — `NEW` when unrecorded, `TRUSTED` when the current or a past signer matches, otherwise `CHANGED`.
- Output: a persistable pin table and the trust verdict.

### `core/plugin/PluginProtocol.kt` · 3698 B
- Entry: `Plugins.discover` reads the manifest meta, `PluginRunViewModel.start` builds the Intent, and `interpret` parses the reply.
- Flow: the contract fixes the FILE action, the API/extensions/description meta and the API/file-name/result extras (API is 1); extension lists are de-dotted and lowercased, with an empty list or `*` meaning everything; `interpret` maps a failed reply to cancel, and text (≤512 KiB) or a `content` Uri to a result, where the Uri must use the `content` scheme and not an authority owned by this app.
- Output: `PluginOutcome` (cancel/message/text/content/refusal) plus `PluginInfo`; refusal reasons are already localized.

### `core/plugin/PluginShare.kt` · 2175 B
- Entry: `PluginRunViewModel` stages a file before handing it to an external plugin and receives results back.
- Flow: `stage` copies into a uuid folder under cache and obtains a grantable Uri through `PluginShareProvider` (authority `<package>.pluginshare`); `receive` copies a returned Uri into a result folder, refusing anything beyond 1 GiB.
- Output: a `StagedFile` and the landed result file; `release` and `cleanUp` revoke the grant and delete the folders.

### `core/plugin/Plugins.kt` · 4742 B
- Entry: `discover` finds activities that can handle the file; `textApps` lists `ACTION_PROCESS_TEXT` apps for the editor.
- Flow: it queries by MIME, drops non-exported activities and this package, reads signers (past signers included on API 28+, concatenated after SHA-256), then reads extensions, API and description, deduplicates and sorts by label.
- Output: a `PluginInfo` list; `reply` turns the result Intent into a `PluginReply` and `ownsAuthority` decides whether a returned Uri belongs to this app.

## 72.2 Plugin UI

### `feature/plugin/PluginRunViewModel.kt` · 7508 B
- Entry: `begin(item, open)` receives the file and a re-readable input stream; `PluginRunner` collects the `step` and `launch` flows.
- Flow: it first emits `Choose` with an empty list, discovers plugins on an IO thread and filters by extension; `choose` reads `pluginPins` to judge trust, runs straight on `TRUSTED` and otherwise enters `Confirm` (with the old digest for `CHANGED`); `start` stages the file after cleanup settles and builds the `ACTION_FILE` Intent (explicit component, API and file-name extras, read grant) for Compose to launch.
- Result: cancel returns to `Idle`, a refusal to `Failed`, a bare message to `Said`; text or a content Uri (≤1 GiB) lands as a temp file and moves to `Ready` with a 4 KiB preview.
- Output: the step machine and a one-shot launch Intent; `handOff` releases the result, `onCleared` frees the staged copy.

### `feature/plugin/PluginRunner.kt` · 11861 B
- Entry: takes the `PluginRunViewModel` and `onSave(ready, replace)`, registers a `StartActivityForResult` launcher and reports launch exceptions back to the view model.
- Flow: `Choose` is a bottom sheet (loading / no match / list); `Confirm` shows the package name and signer digest (forced LTR monospace), with a red warning and the previously trusted digest on `CHANGED`; `Running` cannot be dismissed; `Said` is read-only and copyable.
- Output: `Ready` shows the message, file name and size, an optional preview, and offers "replace original" (confirmed twice) and "save as new", handing both to `onSave`.

### `feature/plugin/PluginPackageSheet.kt` · 14245 B
- Entry: opened from the `.strp` action menu in the file list or from the Plugins screen picker.
- Flow: previews the package on IO, shows signer kind/fingerprint, capabilities, uninstall step count and a signer-change warning; disables install when the signer differs; install/replace runs `PluginStore.install` and reports localized errors.
- Flow: when the preview provides them, the sheet shows the bundled icon, preview image thumbnails and preview videos; tapping a video opens `VideoPlayerScreen`.
- Output: an installation sheet that refreshes the manager and recreates the activity when text overrides changed.

### `feature/plugin/PluginScreenHost.kt` · 2383 B
- Entry: `Route.PluginScreen(pluginId, screenId, title, args)` pushed by menus, open handlers or code events.
- Flow: resolves the registered screen from the runtime snapshot, hosts its Android View through `AndroidView`, shows a missing-screen message when the plugin is disabled, and handles back.
- Output: an in-app host for plugin-provided screens.

### `feature/plugin/PluginSplash.kt` · 4274 B
- Entry: composed as an overlay in `MainActivity` content.
- Flow: reads the runtime splash spec, starts an optional `MediaPlayer`, waits for the clamped duration, fades out, and draws optional background/logo images and title/subtitle text.
- Output: a transient launch overlay that follows plugin changes.

### `feature/plugin/PluginsScreen.kt` · 17389 B
- Entry: opened from the drawer tool or `Route.Plugins`; the top-bar add button opens the file picker.
- Flow: lists installed packages with signer badge, capability chips, enable switch, details dialog and uninstall confirmation; uninstall shows declared steps and the code cleanup note; it refreshes after changes and recreates the activity when text overrides changed.
- Output: plugin management UI and runtime refresh for text overrides.

## 72.3 LAN sharing

### `core/share/LanFtpServer.kt` · 3461 B
- Entry: `ShareService` assembles an `FtpShareConfig` (folder, port, user, password, anonymous, read-only, bind address) and calls `start()`.
- Flow: it requires a non-blank user that is not `anonymous` and a non-empty password; the listener binds the address and idle timeout, a `SessionFilter` admits LAN peers only, data connections disable active mode and check the passive IP (default `50000-50100`); the connection config allows anonymous login and delays 1 s after three failures; the file system wraps `ShareFs` with the read-only flag, and the account carries a concurrency limit plus write permission.
- Output: the actual listening port; `stop` shuts the server down and `isRunning` reports liveness.

### `core/share/LanGuards.kt` · 1955 B
- Entry: HTTP path and upload-name cleanup, login throttling, and plugin-protocol result-name cleanup.
- Flow: `safeChildName` rejects empty, `.`, `..`, names over 255 characters and any containing a separator or NUL, while `uploadName` takes the last path segment first; `isIpLiteralHost` accepts only IPv4 literals, `localhost` and bracketed IPv6, blocking DNS rebinding; `isLanPeer` admits loopback, link-local, site-local, 100.64/10 and fc00::/7.
- Output: `LoginThrottle` bans per IP with exponential backoff (capped at five minutes) and clears on success.

### `feature/share/DeviceName.kt` · 2600 B
- Quick transfer reads the saved device alias. Saving removes control characters and limits the name to 48 characters. Reset restores the model.

### `feature/share/TransferService.kt` · 7591 B
- The screen and overlay share a transfer, selection and staging area. The foreground service publishes a notification and active transfers register on TaskBoard. The receive directory persists. The session releases sockets and staged files after the last view closes and work ends.

### `feature/share/TransferWindow.kt` · 7253 B
- The transfer toolbar, navigation drawer and active task row request overlay access. A draggable window shows progress above the explorer and offers cancellation or return to the full screen.

### `core/share/QuickTransfer.kt` · 10274 B
- Discovery and outgoing offers use the shared device alias.
- Entry: The transfer screen starts discovery and sends files to a selected device or private IPv4 address.
- Flow: UDP broadcasts advertise peers. TCP port 45328 carries plaintext batches after approval within 60 seconds. The receiver checks lengths and numbers duplicate names.
- Output: State flows expose progress. Cancellation removes the partial file and closing the screen releases sockets. The session retains up to 20 recent transfers, with previews for nonempty sent and received TXT files up to 64 KiB.

### `core/share/LanHttpServer.kt` · 13842 B
- Update: downloads write directly to the Ktor ByteWriteChannel with 1 MiB chunks; uploads read the multipart channel directly into the target FileAccess write channel (or discard on a name clash) instead of adapting through an InputStream.
- Entry: `ShareService` builds it from a `ShareFs`, a password, `page()` (the packaged `strata-web/index.html`) and a cache folder; `start(host, port)` runs Ktor CIO.
- Flow: an interceptor decides first — a non-LAN peer gets 403, a non-literal `Host` 421, a write lacking `X-Strata` or with a mismatched Origin 403, any `/api/*` other than login without a session 401, a write under read-only 403 — and adds the security headers; `/api/login` compares the password in constant time, counts failures for throttling and issues a random `sid` as an HttpOnly cookie kept in an in-memory session set.
- Interface: `/api/info`, `/api/list` (folders first), `/api/download` (ETag, single Range and 206, 1 MiB copy buffer), `/api/upload` (multipart streamed directly into the target through the `FileAccess`, 1 MiB copy buffer, 409 on a clash) plus `mkdir`/`rename`/`delete`.
- Output: `stop` uses a 500 ms grace and a 3 s timeout and clears sessions.

### `core/share/ShareFs.kt` · 6645 B
- Update: FTP input/output remain wrapped in 256 KiB buffered streams for large transfers.
- Entry: shared by FTP and HTTP; `ShareService` builds it per folder.
- Flow: `resolveVirtual` walks segments, retreats on `..` and returns null when escaping, then joins through `access.child` and confirms the canonical prefix is still inside the root; `virtualPath` maps back.
- FTP view: `ShareFtpFile` refuses mkdir, delete, move and writes under read-only, wraps input/output in 256 KiB buffered streams (the FTP copy loop itself uses 4 KiB reads), skips by offset on reads, and lists through plain `File.listFiles`, so root/Shizuku folders list as well.
- Output: the view tracks a per-session working directory and throws `FtpException` on escape.

### `feature/share/ShareScreen.kt` · 15748 B
- Entry: `Route.Share` (the drawer's Wi-Fi sharing entry), taking the current pane folder, `privileged` (root, Shizuku or either granted) and a callback that opens file transfer.
- Flow: it collects `ShareService.state` and refreshes the local IP every 3 seconds; the file transfer card at the top explains the feature and offers an Open button that pushes the transfer route; the HTTP card configures folder, port (default 8080) and whether uploads are allowed, with a web password that is random by default and editable before start; the FTP card configures folder, port (default 2121), user (default `strata`, never `anonymous`), a random eight-character password, guest access and read-only; ports must fall in 1024–65535, and without privilege the folder has to exist and be readable.
- Runtime: it shows the copyable address, user, password and shared folder; HTTP additionally offers a centered QR code and a stop button, and the FTP address stays on one line.
- Output: a `ShareRequest.Web` or `ShareRequest.Ftp` plus the file transfer entry callback handed to `AppShell`; errors come back through `status.error`.

### `feature/share/TransferSources.kt` · 12869 B
- Staging belongs to the transfer session and survives background sends.
- Entry: the file selection dropdown on the transfer screen.
- Flow: the internal picker returns original files. The system picker accepts documents, photos, videos and audio. Search installed apps by label or package and export APK or split APKS bundles. Folders become ZIP files without symlinks. Typed and pasted text becomes editable UTF-8 text. Clipboard content URIs become files.
- Output: append prepared files to the queue. Cancelled or failed batches are discarded. Removal and session shutdown clear temporary copies.

### `feature/share/QuickTransferScreen.kt` · 22512 B
- Attaches to the shared session, requests notifications, edits the device name, changes or resets the receive folder and opens the overlay.
- Entry: `Route.QuickTransfer(folder)` in `AppShell`, reached from the file transfer entry on the Wi-Fi sharing screen; the initial file picker folder comes from the current pane.
- Flow: creates a `QuickTransfer` listener/discovery session and collects `peers`/`incoming`/`status`/`progress`; shows the local device name, LAN address and receive folder (switchable through the built-in directory picker, defaulting to `Download/Strata/QuickTransfer`, disabled during a transfer); lists nearby devices and sends to each, and also accepts a manually entered private IPv4; adds multiple items through the source menu, shows their total size and removes items; an incoming `Offer` opens an `ExpressiveDialog` with the sender, file names and total size to accept or decline; sending, receiving and waiting show a progress bar and a cancel button.
- Output: the UI wired to `QuickTransfer.start`/`send`/`answer`/`cancel`; changing the receive folder between transfers preserves the session and the session owns sockets after navigation. The confirmation list scrolls through every file name. Session history supports copying sent and received short texts and clearing the list without deleting files.

### `feature/share/ShareService.kt` · 12044 B
- Entry: `start(context, request)` parks the request in a static `pending` and calls `startForegroundService`; stopping goes through `stopFtp`/`stopWeb`/`stopAll`, and Intents are only sent while something runs.
- Flow: `onStartCommand` calls `startForeground` first (`specialUse`, the notification lists the addresses and carries a stop action), then hands over to a single-thread executor; `start` reads the Wi-Fi or Ethernet IPv4 address, reports no Wi-Fi when absent, and picks a `FileAccess` for the folder — `LocalFileAccess` when readable locally, otherwise trying root and then Shizuku; it then stops the old server and starts the new one, recording address, folder, read-only and credentials in `ShareStatus`.
- Lifecycle: while any server runs it holds a `PARTIAL_WAKE_LOCK` and refreshes the notification; once all stop it releases the lock and calls `stopSelf`.
- Output: bind or in-use failures map to "port taken"; `state` is a global `StateFlow`.

## 72.4 Limits

The external APK plugin protocol (`PluginProtocol`, `PluginPins`, `PluginShare`, `Plugins`, `PluginRunner`, `PluginRunViewModel`) remains for separate apps and is not mounted in `AppShell`; installable `.strp` packages are handled by the store/runtime UI above. Plugin code runs in-process only when the package carries `classes.dex` or `classes.jar` plus an `entry`; ProGuard keeps the API package. The app holds only the official public key. The LAN service still admits LAN peers only.
