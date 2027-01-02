# 50 · Settings

> Scope: the 15 settings files under `feature/settings/` (ApiPage.kt is covered in `95`).
> Settings persistence is covered in `52`; the settings models and `Zoned`/`ActionLayout` in `15`; theme generation in `10.3`; the drawer itself in `10.2`; the vault implementation in `90`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 50.1 Settings home and page dispatch

### `feature/settings/SettingsScreen.kt` · 27886 B
- Entry: `AppShell.Screen()` calls it for `Route.Settings` and `Route.Customize(tab)`, passing the first settings snapshot, `SettingsRepository`, root state, the active folder, and back/open-vault callbacks; the customize route additionally passes `startPage`/`startTab` and lands directly on the matching toolbar tab.
- Flow: `rememberSaveable` holds the current page and two `AnimatedVisibility` blocks fade between the home list and a subpage; when entered directly the back key goes to the outer callback, otherwise it clears the page first; one `when` maps the `SettingsPage` enum (20 entries, each with title, icon and a `Tint.PRIMARY`/`SECONDARY`/`TERTIARY`/`NEUTRAL` color) to its screen and injects `SettingsActions`, the start tab, recycle-bin, vault and root callbacks.
- Flow: a non-empty query lists matching pages (filtering out pages a plugin hid through `isSettingsPageHidden`); an empty query puts `SupportCard` first, then entries in the three groups `settings_home_look`, `settings_home_files` and `settings_home_system`; each row's summary comes from `summary()`, e.g. theme + seed + text scale, view + density, bottom-bar and quick-action counts, or the left/right start locations.
- Output: every write goes back through `SettingsActions` to the repository (`editAppearance`/`editList`/`editBehavior`/`editOperations`/`editBackup`/`editSecurity`/`editEditor`/`editReader`/`editActions`, with whole-object writes via `run`), and the pages never touch storage or cache settings; the search index is title + page name + keywords plus an English overlay, folded for Persian characters and zero-width joiners, requiring every word to match, with a dedicated empty-result note while a hit still opens its page.

## 50.2 General pages

### `feature/settings/ContributorWallCanvas.kt` · 22669 B
- Entry: `ContributorsSection` hands the shuffled contributor list to it for drawing; tapping an avatar or the bottom focus pill returns the selected profile.
- Flow: lays out hexagon centers with `contributorWallGeometry` for the author count; the canvas starts at 1.5x zoom, `awaitEachGesture` handles pan and pinch zoom (0.6–3x), edge dragging uses elastic resistance, and release hands over to `settleContributorWall` for fling inertia and edge rebound; a radial glow in the primary color sits behind the wall, avatars are positioned through `graphicsLayer` using `wallBubbleTransform` to shrink toward the edges, and the avatar nearest the center gets a highlight ring; recenter and fullscreen buttons appear in the top-right corner when relevant, the bottom focus pill shows the centered contributor's avatar, name, handle and an icon, and fullscreen hosts the same wall in a `Dialog` with larger avatars; tapping an avatar while zoomed in or in fullscreen only opens the details dialog without leaving fullscreen or resetting the zoom.
- Output: a pannable, zoomable, fullscreen-capable honeycomb avatar wall and the focus pill; `AuthorAvatar` decodes the bundled asset avatar and falls back to the initial letter, while avatars and roster ship in assets with no network access.

### `feature/settings/ContributorWallEdgeFade.kt` · 2631 B
- Entry: `ContributorWallCanvas` calls `wallEdgeFade()` on the canvas modifier.
- Flow: `drawWithCache` builds horizontal and vertical gradients applied with `BlendMode.DstIn` on an offscreen layer to fade the four edges; on narrow canvases each gradient strip is clipped to the fade extent plus 2 px so corner alpha survives.
- Output: the soft faded border around the honeycomb wall.

### `feature/settings/ContributorWallGeometry.kt` · 4440 B
- Entry: used by the canvas layout and gesture logic.
- Flow: computes the ring radius for the count, sorts hex grid cells by ring distance and angle, takes outer positions in pairs so partial rings do not lean the wall, and provides `fitScale`, `panLimit`, centroid-anchored zoom, over-drag resistance/restore and the edge bubble transform that compresses position and scale together.
- Output: hexagon centers, content size and the geometry/resistance helpers.

### `feature/settings/ContributorWallMotion.kt` · 2695 B
- Entry: the coroutine started by `ContributorWallCanvas` when the gesture ends.
- Flow: `settleContributorWall` decays both axes independently and switches to a spring when a bound is crossed; `WallVelocityHandoff` keeps velocity only for 40 ms after the lift event so a two-finger-to-one-finger transition can carry fling into the drag.
- Output: natural fling scrolling and edge rebound animation.

### `feature/settings/ContributorsSection.kt` · 7195 B
- Entry: called by `AboutPage` after the version, license, device and component sections.
- Flow: loads contributors (login/name/profileUrl/local avatar path/contribution count) from `assets/github_contributors.json` and shuffles them into `ContributorWallCanvas`; the count badge beside the title and the honeycomb canvas inside keep the original rounded shell; tapping an avatar opens an `ExpressiveDialog` whose content stays the large avatar, handle and contribution count, with the count in a tonal pill and a shaped `ButtonDefaults.shapes()` confirm button that launches the GitHub profile with a system intent.
- Output: the contributor section at the bottom of the About page; the whole block hides when there is no data.

### `feature/settings/SettingsPages.kt` · 61196 B
- Entry: dispatched page by page from `SettingsScreen`'s `when`; each page receives the settings snapshot, `SettingsActions` and a back callback, and only reads and renders, with subtitles and group titles taken from resources.
- Flow: the list page reuses `ThemePreview` on top; its layout group sets `ViewMode`, `UiDensity` (via `setUiDensity`) and name wrapping, its files group covers hidden files, extensions, folders-first, `SortBy` and descending order, followed by thumbnail/APK-icon, date, size, `DateStyle`, `SizeUnits` and 24-hour groups; the behavior page offers the start-location entry (jumping to `StartLocationPage`), the pane mode stepper, double-back to exit, icon tap selects, and keep-screen-on during tasks.
- Flow: the operations page sets `ConflictChoice` (ASK/KEEP_BOTH/OVERWRITE/SKIP with a `photo (1).jpg`-style example in the dialog), keep-modified-time, trash-by-default, the auto-clean interval in days (0 meaning never), an open-recycle-bin link, plus backup enable and timestamp; the reader sets only `ReaderTheme` and keep-screen-on and turns "forget reading spots" into a one-shot action that swaps itself for a done note; the editor parses themes from `assets/textmate/themes.json` with "follow app" first, reading the list once per visit and degrading to "follow app" only when parsing fails, then line numbers, pinned line numbers, current line, brackets, indent guides and whitespace, the typing group with `EditorPrefs.TAB_WIDTHS`, auto-indent, auto-close, word wrap and the symbol bar, and the scrolling group with sticky scroll, pinch zoom, cursor animation and keep-screen-on, with font size and tab width committed as integers.
- Flow: the apps page combines `InstallAccess.probe` with `policyOf(...).resolve` for backend availability and the effective policy, writes `InstallBackend.Root`/`Shizuku`/`Dhizuku` only after the grant succeeds, re-probes availability when those switches or the priority change, reorders the priority list with up/down buttons and persists immediately, keeps a package name for the third-party installer, and edits the APK extract folder and name pattern in single-line dialogs; the access page's root switch calls `RootManager.request` before persisting and rolls back on failure, while Shizuku and Dhizuku use their own `ensurePermission`; the open-with page lists `OpenTarget.BuiltIn`/`App` per extension with a per-row delete, keeping the no-extension case on its own row and showing an empty state when nothing is stored; the backup page adds two content switches for bookmarks and command favorites (off means neither exported nor overwritten on import), then picks a folder with `BackupLocations.exportFolder` (the active folder or `DIRECTORY_DOWNLOADS`), exports UTF-8 text, lists the most recent files, imports through the file picker (capped at `MAX_BYTES`) behind a confirmation, confirms again before resetting all settings, and turns read failures into an error message.
- Output: the about page shows version, AGPL license, device and component list (including LocalSend / Apache-2.0 acknowledgement), mounts `ContributorsSection` at the bottom and builds the app icon once at 192 px, while install backends' labels, icons and off-state hints come from one set of extension functions; `TextSettingDialog` (single-line input) and `PriorityList` (sortable cards with up/down arrows) fill in the remaining interactions, empty lists and summaries each have copy, and together these pages cover every setting outside appearance, toolbar, security and support.

## 50.3 Appearance, toolbar and zone editing

### `feature/settings/AppearancePage.kt` · 18684 B
- Entry: the appearance entry on the settings home; it reads `settings.appearance` and writes only through `act.appearance`.
- Flow: the theme group offers `ThemeMode.SYSTEM`/`LIGHT`/`DARK`, with pure black disabled in light mode; wallpaper colors require `StrataColors.wallpaperAvailable` and the switch is disabled with a note about the required system version otherwise; seed swatches render a three-color disc computed live by `StrataColors.generate`, a custom color opens `ColorPickerDialog` and gets an opaque alpha added, and picking any swatch turns wallpaper colors off; `ThemeStyle` chips and `ContrastLevel` follow.
- Flow: the text-scale slider is clamped to `AppearancePrefs.MIN_TEXT_SCALE..MAX_TEXT_SCALE`, derives the sample font size from the current value and commits on release; corners are a `CornerStyle` segmented choice, `IconShape` previews with a real folder icon, colorful icons toggle list tinting; motion is `MotionStyle`, with separate haptics and sounds, and "sounds in silent mode" only appears when sounds are on.
- Output: only `AppearancePrefs` is written; `StrataTheme` rebuilds colorScheme, Density, Shapes and MotionScheme from it. `ThemePreview` uses `KindPalette` and `Formatters` to render the current icon shape, colorful icons, extension display and date/size formats as a mock file list that previews every switch above live, with fixed sample paths and names.

### `feature/settings/ToolbarPage.kt` · 19353 B
- Entry: the toolbar entry on the settings home, or `Route.Customize` carrying a `startTab`; `ToolbarTab` splits into bottom bar, selection bar and long-press menu, switched by `ConnectedChoice` on top with an `AnimatedContent` scale-fade below.
- Flow: a local `layout` follows `settings.actions`, and writes record `pending` before going through `act.actions`, so the write-back does not make the list jump; each page is a preview, a capacity note, the `ZoneEditor` and a reset button, and reset only restores that page's default `Zoned`.
- Flow: capacities come from `ActionLayout.BROWSE_SLOTS` (6), `SELECTION_SLOTS` (5) and `QUICK_SLOTS` (4); `barStyles` gives the "in the bar / in more or the menu / hidden" zones their own shape and tint, `zoneButtons` offers move-in, move-out and hide per zone, and displaced actions are reported by snackbar together with the capacity, while the note between rows states this page's slot limit.
- Output: `ActionLayout` (three `Zoned`s: `browse`, `selection`, `sheet`) is persisted; the preview follows the zone being edited live with icons and labels taken straight from the action enums, conditional actions render translucent, the selection preview adds a close item and a count, the long-press preview shows per-`SheetGroup` item and hidden counts, and an empty quick zone gets placeholder copy.

### `feature/settings/ZoneEditor.kt` · 23032 B
- Entry: shared by the three `ToolbarPage` tabs and by `DrawerBoxPage`; parameters are the `Zoned`, per-zone capacities, `ZoneStyle`s, per-zone `ZoneButton`s, label/icon/hint mappings, the scroll state, preview and change callbacks, and a spill callback.
- Flow: `Zoned` is several zones each holding a list of enums, flattened into a `ZoneSlot.Header`/`Item` sequence; the caps give each capacity, overflow pushes the last item into the next zone without evicting the one being dragged, reordering goes through `dropAt`/`moveTo` and then spill, and the result is committed as a new `Zoned` with the preview synced through `onPreview`.
- Flow: a long press on the row or a drag on the right-hand handle starts it (`detectDragGesturesAfterLongPress` alongside immediate dragging on the handle), and the item's center decides the insertion point; crossing zones fires `ToggleOn` while same-zone moves fire only `SegmentTick`, release fires `Confirm` and commits while reporting spilled items to the callback; near the top or bottom edge it auto-scrolls per frame and folds the scroll into the drag offset, so long lists can still be dragged across zones.
- Output: a custom `Layout` computes target positions from the flattened order, non-dragged rows settle with an `Animatable` spring while the dragged row is lifted; zone headers show the title, count/capacity and a small segment gauge, and empty zones get a dashed placeholder, with the insertion point's zone taken from the last header before it; a lifted row scales up, tilts slightly and blends toward the primary color, its icon morphing to the zone shape in `MorphShape` while rotating slowly, with row heights cached by key so they land correctly after scrolling; each row reports its zone through `stateDescription` and offers up/down `CustomAccessibilityAction`s, and reduced motion makes every move immediate.

## 50.4 Security, support, drawer box and start location

### `feature/settings/SecurityPages.kt` · 13711 B
- Entry: the security page and the language page; the security page receives settings, act and the open-vault callback.
- Flow: enabling the app lock first checks `DeviceAuth.lockAvailability` for `AuthAvailability.READY`/`NOT_ENROLLED`/`UNAVAILABLE`, then calls `AppLock.authStarted` before authenticating, and only `AuthResult.Success` triggers `turnedOn`, persistence and `UiSound.LOCK`; `LockDelay` (sharing its ladder with the vault) and lock-now sit beside it, and `SecureScreen.ignoredBySystem` adds a note when the system ignores the secure flag, with availability re-checked on every attempt.
- Flow: with `VaultStore.State.NONE` only the create entry is shown; once created it shows the status (locked, or unlocked with file count and size), open-vault, the biometric switch (prompting an unlock first when locked), the auto-lock delay, lock-now, change password and delete, with the dialog switching between create, unlock-then-biometric, change password and delete, both of the latter confirming again and refreshing the summary with a message.
- Output: the language page lists `AppLanguage.SYSTEM` plus the built-in languages with the current one marked, and a tap calls `AppLocales.set` and takes effect immediately; the Persian-calendar switch lives in the list settings and its note renders a real sample date with the Persian locale and the solar calendar; below Android 13 a footer explains the system-language behavior.

### `feature/settings/SupportPage.kt` · 9708 B
- Entry: the pinned `SupportCard` on the settings home and the support page itself.
- Flow: an intro body first; the first group lists the `Donation` addresses as selectable monospace text with a copy button that writes the clipboard and confirms via snackbar; the second group gives notes and a QR button, leaving a blank placeholder when a wallet has no note; copy and QR are independent, and addresses are display-only with no jump.
- Output: the QR code is generated live by `QrCode.generate` and shown in an `ExpressiveDialog`, and `QrCode.saveToGallery` saves it to the gallery with success/failure feedback; the page writes no settings and does not touch the tray or notifications.

### `feature/settings/DrawerBoxPage.kt` · 6837 B
- Entry: the drawer-box entry on the settings home; it converts the `DrawerBoxEntry` list into a two-zone `Zoned` (released / stowed).
- Flow: it uses the same `ZoneEditor` with unlimited capacity and a single directional button per row (`MoveToInbox` to stow, `Outbox` to release); dragging and buttons both change the layout, changes go straight to `repo.setDrawerBox` on an IO coroutine with pending guarding against jumps, relative order is kept inside each group, and reset goes through the same submission path.
- Output: the layout persists and resets to `DrawerBoxEntry.defaults()` in one tap; every `DrawerComponent` (languages, command, apps, color picker, signing keys, plugins, grammar, drawer box) has a fixed icon, each empty group has its own placeholder, and the drawer generates its tool links from the saved order.

### `feature/settings/StartLocationPage.kt` · 8911 B
- Entry: opened from the behavior page's start-location link, carrying the active folder.
- Flow: one group per pane; opening one offers `StartFolder.HOME`/`LAST`/`CUSTOM`, and choosing custom opens a single-line dialog for the path with a one-tap "use current folder", writing back immediately with no separate save button; `applyPane` writes `leftStart`/`leftPath` and `rightStart`/`rightPath` respectively, and a blank path renders as the custom entry.
- Flow (pane mode): the pane-mode switch is a `SettingsGroupScope.stepper` row — the current mode name sits on the trailing side above stacked up/down arrows, tapping the row or an arrow cycles SINGLE/DUAL/TRIPLE through `SettingsActions.paneMode`, and the value writes `pane_mode` in DataStore while the explorer picks it up from the settings flow.
- Output: `describeStart` turns one pane's settings into a text summary that falls back to the global start location when the pane has none, ellipsizing long paths, and both the behavior page and the settings home share that summary.

## 50.5 Components

### `feature/settings/SettingsComponents.kt` · 19857 B
- Entry: the scaffold and item vocabulary for every settings page.
- Flow: `SettingsPageScaffold` wraps a collapsible `LargeFlexibleTopAppBar` (title, optional subtitle, actions, snackbar) around a vertically scrolling column; `SettingsGroup` collects items and slices them with `ListItemDefaults.segmentedShapes` into a segmented list with rounded first and last rows, optionally with a group title and footer, and an empty group renders nothing at all; the subtitle shows before collapsing and only the title remains after.
- Flow: `switch`, `link`, `custom`, `choice`, `pick` and `slider` are group-scope extensions that all go through `SegmentedListItem` and `settingColors`; `ConnectedChoice` uses the connected `ToggleButton`s of `ButtonGroupDefaults` for single choice, `pick` opens a scrollable radio dialog, and `slider` commits only on release, optionally with a value label and a custom preview slot.
- Output: `SettingIcon` uses a `MaterialShapes.Cookie9Sided` shape with a tinted container and the five `Tint` levels map to theme container colors; `SettingNote` supplies footnote-style copy; each page describes only its content, while the scaffold, icon backing, segmented shapes and tints all come from this file, group titles use `titleSmall` with heading semantics, actions and snackbar are optional, rows take their segment shapes in order, and `item` is the single low-level entry.

## 50.6 Note
These pages only map settings to `SettingsActions`; the actual reads, writes, defaults and migrations live in `52`'s `SettingsRepository`. `SettingsPage` and `ToolbarTab` are the sole basis of dispatch, so wiring in a new page means registering it in the enum, the home groups, the search entries and the `when` together. Appearance pages write preferences only, with theme computation in `10.3`; the toolbar and drawer box share the `ZoneEditor` and the `Zoned` zone model, whose definition and encoding live in `15`. The File API page (`ApiPage.kt`, including its app-policy search and vendor background-pop-up row) is documented in `95`. This volume does not repeat enum definitions or storage details.

## 50.7 Toolbar "Selection" tab crash fix (v2.3.0)

- `core/model/ActionLayout.kt`: `AUDIO_TAGS` had been appended as a fourth zone of `DEFAULT_SELECTION`, so `ZoneEditor` read out of bounds and the Selection tab crashed; it is now moved into the hidden zone of the fixed three-zone layout.
