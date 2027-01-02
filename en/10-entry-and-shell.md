# 10 · Entry and Shell

> Scope: `MainActivity.kt`, `StrataApp.kt`, all of `ui/`, `core/sound/`, `core/security/AppLockPolicy.kt`, `feature/drawerbox/`.
> Settings pages are covered in `50`, settings persistence in `52`, shared models in `15` and the vault implementation in `90`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 10.1 Process and app entry

### `StrataApp.kt` · 3418 B
- Entry: the system instantiates `StrataApp` when the process is created; `attachBaseContext` runs before `onCreate`.
- Flow: `attachBaseContext` wraps the base context with `AppLocales.wrap` and adds `PluginContext` when text overrides or code plugins exist; `onCreate` initializes in a fixed order — reload the STGX grammar registry, initialize the MTSX catalog, point `DshzArchive.stagingRoot`, `GshzArchive.stagingRoot` and `ChmArchive.stagingRoot` at `cacheDir`, install the app language (`AppLocales.install`), reload the plugin runtime (`PluginRuntime.reload`), set `Formatters` locale, `Vault.init`, `HomeDir.ensure` (creates the sdcard link inside `files/home`), `PasswordStore.init`, `AppLock.track`, `RootManager.init`, `TaskBoard.init`, `SafFileSystem.appContext`, and finally, each in `runCatching`, Shizuku, Dhizuku and `SoundPoolDevice` (preloads sounds and tracks foreground activities).
- Output: global singletons are ready; `newImageLoader` installs the video-frame, GIF/APNG and SVG decoders plus the APK icon fetcher/keyer for Coil, so every image request in the app uses this loader.

### `MainActivity.kt` · 10228 B
- Launch and new intents from notifications or the overlay reopen an existing transfer session.
- Entry: LAUNCHER start, or one of the `OpenFileActivity`/viewer `activity-alias` entries (`VIEW`/`EDIT`/`SEND`/`SEND_MULTIPLE`, file/content and common MIME types); `attachBaseContext` first applies the app language and the plugin text context.
- Flow: `onCreate` installs the splash screen and enables edge-to-edge, binds biometrics with `DeviceAuth.attach`, creates `SettingsRepository`, and reads the first frame of settings with a 500 ms timeout. Per settings it adds `FLAG_SECURE`, applies `AppLock`, toggles the recents screenshot flag, and seeds the Persian-calendar and sound switches. It then parses the intent by component alias: `VIEW`/`EDIT` and `SEND`/`SEND_MULTIPLE` (taking the first `EXTRA_STREAM` Uri) become an `IncomingRequest`; `OpenFileActivity` maps to locate, viewer aliases map to `IncomingMode`, and `PdfViewerActivity` (plus PDF `VIEW`s sent directly to MainActivity) becomes a `ReaderSource` (file path or content Uri). Each parse increments a sequence number and `onNewIntent` updates it the same way so a reused Activity still responds; `EXTRA_PATH` / `EXTRA_PATH_OTHER` are only read on DEBUG builds.
- `setContent`: continuously collects settings; on change it syncs the security flags, `AppLock`, sounds and calendar preference; `StrataTheme`, `LocalUiDensity` and `LocalSettings` provide the global environment; a `Box` holds `AppLockGate` around `AppShell` with `PluginSplashHost` overlaid for plugin splash screens.
- Output: one Activity hosts the whole Compose app; `startActivityForResult` first calls `AppLock.leavingForResult`, so returning from a system auth or picker screen is not mistaken for an absence and re-locked.

## 10.2 Routing, shell and drawer

### `ui/AppShell.kt` · 68275 B
- Transfer navigation clears the stack on minimize and reopens the transfer route on restore.
- Entry: called by `MainActivity` after the theme and lock gate; parameters carry the initial settings, settings repository, start paths, an external PDF `ReaderSource`, an external file Uri, `IncomingMode` and an incrementing sequence number.
- Flow: it first checks storage access — when denied it shows `PermissionScreen`, except for an external PDF, which opens a read-only `PdfReaderScreen` directly. It then creates the `ExplorerViewModel`, `RouteStack`, drawer state, snackbar, `TermuxViewModel` and the saveable-state holder, and subscribes to explorer bookmarks and storages for the drawer.
- Intents and lifecycle: `LaunchedEffect`s handle the external PDF (clear then push `Route.Pdf(external = true)`), start paths (active/inactive pane) and the external file (by sequence and `IncomingMode`: locate clears the stack and calls `locateIncoming`; image/video/audio/text/Markdown are materialised through `IncomingContent.viewerItem` and push the matching route or open the music sheet); returning to `Route.Files` triggers `refreshAll` and `checkRemoteEdits`; `ON_RESUME` registers package-install/media-mount broadcasts and refreshes, `ON_PAUSE` unregisters.
- Opening files: `.stgx` opens the grammar action sheet and `.strp` opens the plugin package action menu (install/preview package, view as archive, open as text, open with); an explicit user default comes first, then plugin `actions.open` handlers, code-plugin file openers (restricted files are copied through `MediaFiles.readable`) and `OpenResolver.resolve`'s built-in opener (dispatched by `Opener` to APK, split install, archive, CHM reader, editor, Markdown, NinePatch, hex, image, video, music, font, PDF, DEX, ARSC, database) or an external app, falling back to `OpenWithDialog` when that fails.
- Navigation: `RouteStack` holds pages and `AnimatedContent` slides/fades by stack order; each entry owns a separate `ViewModelStore` and saveable state, cleared after popping. `BackHandler`s close the drawer and handle back for settings/recycle bin/search/APK info and similar pages. The drawer itself is `StrataDrawerContent`, and every callback goes through `DrawerActions` (shortcut folders, bookmarks, storages, recycle bin, apps, settings, sharing, vault, plugin menus, and so on); plugin menus close the drawer before opening a URL, an intent or a registered screen, and drawer swipe gestures are disabled on the plugin management page (`Route.Plugins`) and plugin screens (`Route.PluginScreen`). Besides plugin screen and message events, the shared event flow queues built-in picker requests and notification-permission requests into `ActivityResult` launchers and resolves their callbacks when results return.
- Screen dispatch: `Screen()` is one large `when` that maps a `Route` to its screen and injects settings, the view model and action callbacks; `Route.Files` is served by the always-present `ExplorerScreen`, and other pages overlay it. v2.2 adds `Route.Chm(path)` (CHM reader) and `Route.Ffmpeg(paths)` (pushed from explorer `onOpenFfmpeg` for local media); v2.4 adds `Route.QuickTransfer(folder)`, pushed from the file transfer entry on `Route.Share` to `QuickTransferScreen`.
- Dialogs: `openDialog` manages the STGX install/replace sheet, plugin package, APK dialog, split install, open-with, signing, music and key import; `InstallPolicy` is composed from the root mode, install-with-root and verify-before-install settings.
- Output: this file owns routing, open-policy and dialog hosting for the whole app; it implements no file operations itself and forwards actions to features and view models.

### `ui/Incoming.kt` · 1535 B
- Entry: `MainActivity` derives an `IncomingMode` from the component alias; `AppShell` hands external files over for materialisation while `ExplorerViewModel` keeps using `IncomingFiles` for locating.
- Flow: `IncomingMode` enumerates locate/image/video/audio/text/Markdown; `IncomingContent.viewerItem` checks readability directly for `file` Uris, copies `content` Uris into `cache/incoming` through `contentResolver.openInputStream`, and on failure resolves a local path via `IncomingFiles.locate` and validates it.
- Output: a `FileItem` for built-in viewers, or null so the caller falls back to locating the file.

### `ui/RouteStack.kt` · 1739 B
- Entry: `AppShell` creates and holds the `RouteStack`; all page navigation goes through `push` / `replace` / `pop` / `clear`.
- Flow: `push` with `Route.Files` clears the stack instead of pushing; otherwise it appends a `RouteEntry`, each with an auto-incrementing `key`, its own `ViewModelStore` and default factory. `replace` pops then pushes, `pop` removes the top, `clear` empties the stack.
- Output: `top` / `route` drive `AppShell`'s `AnimatedContent`; after an entry is popped, `AppShell` clears its view models and saveable state in `onDispose`, and an empty stack means the file page.

### `ui/drawer/StrataDrawer.kt` · 29431 B
- The drawer header opens the floating transfer controller.
- Entry: the content of `AppShell`'s `ModalNavigationDrawer`, receiving the root path, root mode, bookmarks, remote storages, drawer box, open state and `DrawerActions`.
- Flow: on entry, reduced motion decides the entrance animation and each block staggers in. Top to bottom it renders: the brand mark, a storage-usage card (`StatFs` computes the used ratio, drawn as a wave gauge), a six-tile `Places` grid (Download/Pictures/DCIM/Movies/Music/Documents, analogous hues from `TemperatureCache`), the bookmark row, system folders (`/`, plus `/data` and `/system` under root mode), remote storages and Wi-Fi sharing, drawer tools (links generated from `drawerBox` components that are not stowed and not hidden by a plugin), plugin menus (declarative shortcuts and code-plugin menu entries), the vault card (observing `VaultStore.State`), and the recycle-bin/settings buttons at the bottom.
- Output: display and click forwarding only; every action returns through `DrawerActions` so `AppShell` can navigate, switch folders or open the vault.

### `ui/i18n/AppLocales.kt` · 3317 B
- Entry: `Application`/`Activity` `attachBaseContext`, `StrataApp.onCreate`, and the language switch in settings.
- Flow: on Android 13+ it reads/writes the system `LocaleManager.applicationLocales`; on older versions it stores the language tag in `SharedPreferences("strata_locale"/"tag")`, `wrap` builds a locale-aware `ConfigurationContext`, and `applyTo` updates the Application resources; `install` registers `AndroidStrings` as the `L10n` string source.
- Output: the global string source and language persistence; `current`/`set` let the settings page read and change the language.

### `feature/drawerbox/DrawerBoxScreen.kt` · 7463 B
- Entry: opened as `Route.DrawerBox` from the drawer tools, receiving current settings and open/release callbacks.
- Flow: filters `settings.drawerBox` down to `stowed` components, sorted by component name (the top-bar button flips ascending/descending); an empty list shows the box's empty state; tapping a card opens its page, while the right-hand button releases the component back to the drawer.
- Output: `onOpen` / `onRelease` callbacks; `AppShell` either navigates or calls `settingsRepo.toggleDrawerComponent(component, false)` to persist.

## 10.3 Theme and expressive components

### `ui/theme/Theme.kt` · 8232 B
- Entry: `MainActivity` wraps the app in `StrataTheme(appearance)`.
- Flow: it reads `PluginRuntime.revision` and merges plugin accent and wallpaper colors via `PluginRuntime.appearance`; `ThemeMode` plus the system setting decides dark; `StrataColors.scheme` uses dynamic colors when wallpaper colors are available and supported, otherwise generates a scheme from seed/style/contrast via material-kolor, with pure-black mode pulling the surface ramp toward black. It also builds a `Density` with text scaling, `Shapes` scaled by the corner setting, a `MotionScheme` chosen by `MotionStyle` (all `snap` for reduced motion), and an empty `HapticFeedback` when haptics are off.
- Output: `MaterialExpressiveTheme` around the content, `LocalAppearance` provided, and status/navigation bar icon contrast following dark mode.

### `ui/theme/KindColors.kt` · 2445 B
- Entry: file rows, icons and other components that color by file type call `KindPalette.colors`.
- Flow: `FileKind` maps to a fixed hue (folders map to `null`); when `colorful` is off or the hue is null it falls back to a neutral container color; otherwise `TonalPalette` generates container/content colors for the current light/dark mode, cached per kind and per hue.
- Output: `KindColors(container, content)` used by `FileRow`, the drawer and other file-type coloring.

### `ui/theme/Shape.kt` · 1453 B
- Entry: theme construction and icon-shape backgrounds.
- Flow: `strataShapes(scale)` scales every Material shape and clamps to at least 2 dp; `IconShape.toShape()` maps the icon-shape setting to rounded, circular or a `MaterialShapes` polygon.
- Output: the global `Shapes` and icon background shapes.

### `ui/theme/Type.kt` · 1294 B
- Entry: the theme and any UI needing monospace text.
- Flow: `StrataTypography` simply uses the Material defaults; `MonoTextStyle` provides a 13 sp monospace style.
- Output: the global typography object and the code/path text style.

### `ui/expressive/ExpressiveArt.kt` · 11509 B
- Entry: empty states, dialogs and the permission page call `ExpressiveHero` / `ExpressiveEmptyState`.
- Flow: the `Art` enum supplies illustration resources and `ArtTone.colors()` derives deep/light/container colors from the theme. `ExpressiveHero` draws a looping `MorphingShape` background from `MaterialShapes`, overlays three pulsing sparks, then places a picture, bitmap or icon in the middle with an entrance scale and a slight bob; illustrations are tinted with a `Duotone` color matrix.
- Output: the shared expressive illustration component; `ExpressiveEmptyState` combines illustration, title, body and an optional action.

### `ui/expressive/ExpressiveDialog.kt` · 5237 B
- Entry: custom dialogs across features.
- Flow: wraps `BasicAlertDialog` in a `Surface` with a 0.88→1 entrance scale and an optional sound; a `ExpressiveHero` (illustration/icon/bitmap) sits on top, followed by the title, scrollable body and cancel/confirm buttons in a `FlowRow`.
- Output: a shared dialog skeleton; callers provide only title, body and buttons.

### `ui/expressive/ExpressiveMenu.kt` · 2862 B
- Entry: long-press menus, overflow menus and similar.
- Flow: groups `MenuEntry` items into `DropdownMenuPopup`, giving each group a `DropdownMenuGroup` segmented shape; first/middle/last items take the matching corner shape, with optional leading icon and supporting text.
- Output: a grouped dropdown menu.

### `ui/expressive/MorphShape.kt` · 7730 B
- Entry: expressive illustrations, loaders and icon backgrounds.
- Flow: `PolygonMorph` interpolates a `Morph` between two `RoundedPolygon`s, scales by bounds and rotates the resulting path; `MorphShape` exposes it as a Compose `Shape` and `MorphPainter` draws it on a Canvas; `MorphLoader` cycles through the seven shapes of `LoaderShapes.cycle` while rotating, stopping at the middle frame under reduced motion.
- Output: reusable shape morphing and loading animation.

### `ui/ActionIcons.kt` · 7691 B
- Entry: the explorer toolbar, selection menu and item action sheet.
- Flow: three extension properties map every `BrowseAction` (including `EXIT`), `SelectionAction` and `SheetAction` enum value to a Material icon.
- Output: the single action-to-icon mapping, so UI only refers to the enums.

### `ui/Bidi.kt` · 1066 B
- Entry: paths, file names and code snippets shown under RTL languages.
- Flow: `Bidi.isolate` wraps text in Unicode isolate marks; `isolated()` applies it only in RTL layout; `TextStyle.asPath()` forces LTR and aligns right/left, `asName()` lets direction follow the content.
- Output: bidirectional-text display helpers.

### `ui/TextClipboard.kt` · 1121 B
- Entry: any UI that copies or reads plain text.
- Flow: `rememberTextClipboard` takes `LocalClipboard` and a coroutine scope; `setText` writes plain text, and `readText` asynchronously reads the first text item and calls back (empty string when absent).
- Output: a Compose-friendly clipboard wrapper.

### `ui/LocalUiDensity.kt` · 319 B
- Entry: provided by `MainActivity` inside the theme.
- Flow: declares the `LocalUiDensity` and `LocalSettings` `staticCompositionLocalOf`s, defaulting to `UiDensity.DEFAULT` and empty settings.
- Output: globally readable UI density and settings snapshot.

### `ui/SheetStates.kt` · 715 B
- Entry: bottom sheets across the app.
- Flow: `rememberSheetState(skipPartiallyExpanded)` creates a `SheetState` starting hidden and, by default, allowing only Hidden/Expanded.
- Output: a shared bottom-sheet state.

## 10.4 App lock and biometrics

### `core/security/AppLockPolicy.kt` · 1749 B
- Entry: every `AppLock` state change delegates here.
- Flow: `configure` records enabled state and delay, locking immediately on a cold start of a newly enabled lock; `hidden(now)` records the leave time (ignored while authenticating, already locked or already recorded); `shown(now)` compares the absence against the delay and locks unless the user is returning from a system screen within a five-minute grace; `lockNow` / `turnedOn` force the switch; `authStarted` / `authFinished` pause the judgement during authentication and clear the leave record on success.
- Output: a pure state machine with no Android dependency, easy to unit test.

### `ui/security/AppLock.kt` · 3538 B
- Entry: `StrataApp` calls `track`, and `MainActivity` calls `apply` on settings changes.
- Flow: `apply` pushes enabled state, app-lock delay and vault delay into the policy; `track` registers activity lifecycle callbacks and counts started activities: the 0→1 transition calls `shown()`, the 1→0 transition (not a configuration change) calls `hidden()`; `hidden` also starts the vault timer, while `shown` cancels it and locks the vault if the absence exceeds the delay; `leavingForResult` marks a trip to an external screen; `lockVault` calls `Vault.store.lock()` on a worker thread.
- Output: the `locked` StateFlow drives `AppLockGate`, and the vault auto-locks after the configured background time.

### `ui/security/DeviceAuth.kt` · 4755 B
- Entry: the lock screen, vault unlock and other gated UI.
- Flow: `DeviceAuth.current` can be replaced for tests/plugins; the default `Biometrics` builds a `BiometricPrompt` on `attach`; `lockAvailability` checks weak biometrics or device credential, `cryptoAvailability` requires Android 9+ and strong biometrics; `authenticate` assembles title, subtitle, negative button and an optional `Cipher`, normalizing callbacks into `Success` / `Canceled` / `UsePassword` / `Failed(lockedOut)`.
- Output: a single authentication entry point and result type.

### `ui/security/LockScreen.kt` · 7208 B
- Entry: `AppLockGate` wraps app content and overlays the lock screen while `AppLock.locked` is true.
- Flow: `LockScreen` first checks availability; when available it auto-prompts once the Activity reaches RESUMED, and the "Unlock" button retries; success calls `AppLock.authFinished(true)` and plays the unlock sound, failure shows the message and stays locked; when unavailable it offers only "turn off app lock"; back moves the task to the background. While locked, the content underneath has its semantics cleared so screen readers cannot read it.
- Output: the full-screen lock UI and unlock flow.

### `ui/security/VaultKeystore.kt` · 2532 B
- Entry: the biometric path of vault encryption.
- Flow: creates an AES-256-GCM `strata_vault` key in AndroidKeyStore requiring strong biometrics and invalidated when biometrics change; on Android 11+ it uses `setUserAuthenticationParameters(0, AUTH_BIOMETRIC_STRONG)`. `encrypter()` deletes the old key, creates a new one and returns an encrypt cipher; `decrypter(iv)` builds a decrypt cipher from the existing key and IV, deleting an invalidated key and returning null.
- Output: the key and ciphers used by the vault's biometric unlock.

## 10.5 UI sounds

### `core/sound/UiSound.kt` · 2864 B
- Entry: features call `UiSounds.play` or `UiSounds.forTask` on success/failure/delete/select.
- Flow: `SoundPolicy` allows a sound based on the enable switch, ringer mode, foreground state, a 90 ms global gap and a 400 ms same-sound gap; `UiSounds.play` asks the policy only when a device exists and the app is foregrounded, then hands `loud` (non-normal ringer mode) to the device; `SoundPolicy.forTask` picks success/trash/restore/lock/unlock/land by keywords in the task title.
- Output: shared sound selection and throttling; actual playback is a `SoundDevice`.

### `core/sound/SoundPoolDevice.kt` · 4866 B
- Entry: `StrataApp.onCreate` creates it and installs it as `UiSounds.device`.
- Flow: initializes two `SoundPool`s — `USAGE_ASSISTANCE_SONIFICATION` and a louder `USAGE_MEDIA` — loading each `UiSound` raw resource twice and tracking load completion; `ringer` combines do-not-disturb/call state with the ringer mode; `trackActivities` counts foreground activities; `play` selects the normal or loud pool.
- Output: real audio output with awareness of system state.

## 10.6 Drawer box note
`feature/drawerbox/DrawerBoxScreen.kt` only lists the stowed components and releases them; the drawer-box data (`DrawerBoxEntry`/`DrawerComponent`) lives in `15`, the drawer itself in `10.2`, and persistence goes through the settings repository in `52`.
