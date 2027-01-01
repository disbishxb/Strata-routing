# 22 · Explorer Components and Drag-and-Drop

> Scope: everything in `feature/explorer/components/` and `feature/explorer/dnd/`.
> Explorer state, actions and the view model are covered in `20`; the shell and dialog hosting in `10`; shared models (`FileItem`, `ActionLayout`, `DropSpot`) in `15`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 22.1 Rows, panes and the bottom bar

### `feature/explorer/components/FileRow.kt` · 30508 B
- Entry: `PaneColumn` renders `FileRow` per item in list mode and `FileTile` in grid mode; the two differ only in layout and share the same parameter set, with the pane supplying the item, selection state and four callbacks.
- State: `selected` comes from the pane selection; `flashKey`/`flashPulses` drive the blink after a reveal; `showThumbnail` is turned off by the host on remote paths; `hasApkInDir` decides between a real APK icon and a kind icon; `drop: DropLook` and `onDragStart` are injected by the drag layer, and `DropLook.NONE` means the row is not a drop target.
- Flow: presses are collected through a `MutableInteractionSource` (rows scale to 0.96, tiles to 0.95); tap, long-press and drag are all handled by `fileGestures`, which also exposes accessibility `onClick`/`onLongClick`; `rememberFlash` blinks at 200/280 ms per pulse for `flashDurationMs`; the `Leading` icon degrades through "selection check → thumbnail → APK icon → STGX grammar icon → kind palette", and an STGX hit switches to its palette and custom icon.
- Detail: the second line is built by `trailingInfo` for the right-hand value (symlink marker, file size, or nothing), and the date follows the `ListPrefs` date style and 24-hour setting; `showExtensions`, `wrapNames` and the density step control name lines and font size.
- Output: `onClick`/`onLongClick`/`onIconClick`; `PaneColumn` reads a tap as "toggle when selecting, otherwise open", a long-press opens the item sheet, and an icon tap always toggles selection.

### `feature/explorer/components/ScrollProgressBars.kt` · 4845 B
- Entry: `FolderList`, `FolderGrid` and the archive `EntryList` overlay this bar on their list content.
- Flow: reads `LazyListState.layoutInfo` or `LazyGridState.layoutInfo`, shows a vertical track and thumb only when the item count exceeds the visible count, and maps a drag on the right edge to `scrollToItem`; the `enabled` flag prevents dragging while loading.
- Output: a draggable vertical scrollbar with no internal state of its own.

### `feature/explorer/components/PaneColumn.kt` · 33859 B
- Update: global loads (including app-initiated/startup navigations) reveal the path-card spinner, morphing indicator, veil and pane-top linear bar together after the 0.5-second threshold; bookmark opens are immediate. The pane list and grid also show draggable vertical scrollbars only when content overflows, disabled while the pane is loading.
- Update: when a pane blocks after one second, the gray/white veil covers the whole pane including the path card surroundings, the path card is redrawn above the veil and shows its circular loading indicator again for non-initial loads; drag and drop spots are removed.
- Entry: `ExplorerScreen` calls it once per visible pane, passing the `PaneState`, the filtered `visible` list, the active flag, the root path and `onActivate`/`onUp`/`onOpen`/`onToggleSelect`/`onItemMenu`/`onJumpTo`/`onRefresh`.
- Flow: the outer `Box` carries `dropSpot("pane:n")` for whole-pane drops plus a highlight outline, and any press first calls `onActivate`; `PathHeader` shows the title, an `/sdcard`-friendly path, root and read-only badges and long-press as path jump (no loading spinner); the body is an `AnimatedContent` keyed by path, sliding horizontally for forward/back (mirrored in RTL) and cross-fading otherwise. When `PaneState.blocking` is set, the content area is covered by a gray veil in light mode or a white veil in dark mode, centered on an Expressive `LoadingIndicator`, the path header stays on top, and pointer input is consumed; drag links are dropped (`drag = null`, no pane/row drop spots), so the pane cannot be dragged or accept drops.
- List: `FolderList` puts a `LazyColumn` inside `PullToRefreshBox`, with a `ParentRow` for `..` as the first item; scroll positions are remembered per folder in `scrollMemory`, and entering a folder pre-scrolls to `cameFrom` and blinks that entry once; `reveal`/`revealSeq` trigger a scroll plus flash. `rememberDragLinks` gives each item a `DropLook` (folders get `DropKind.FOLDER`) and a `start` callback that derives the drag payload from the current selection; behavior settings can turn long-press dragging off or limit dragging to selected items.
- Smoothness: list and grid items no longer attach `animateItem`, dropping placement/fade layout animations to cut per-item animation cost during fast scrolling; drag, flash and reveal logic is unchanged.
- Grid and empty state: `FolderGrid` reproduces the same flash, scroll and drag logic on a `LazyVerticalGrid(GridCells.Adaptive(92.dp))`, with a square `ParentTile` for the parent entry; `EmptyFolder` shows an `ExpressiveEmptyState` for the restricted `Android/data` case with this app's own folders as tappable entries, and separate art and tones for errors and genuinely empty folders.

### `feature/explorer/components/ExplorerBottomBar.kt` · 20293 B
- Entry: the `bottomBar` of `ExplorerScreen`, receiving the selection count, back/forward availability, clipboard count and move flag, the pane mode and whether the active pane is the middle one, remote/project/vault/trash markers, and both the `browse` and `selection` `Zoned<Action>` layouts; callbacks are grouped into `BottomBarActions`.
- Flow: inside a `FlexibleBottomAppBar`, an `AnimatedContent` slides between browse and selection mode on `selectionCount > 0`; the whole bar also catches an upward drag and opens bookmarks once the accumulated distance passes 48 dp.
- Browse mode: buttons follow `browse.zones[0]`; the paste button is badged and only appears with a non-empty clipboard, the new-file button opens an `ExpressiveMenu`, and the rest are filtered by `available(context)`; `zones[1]` goes into the "more" menu together with clear-clipboard and customize-toolbar, and `BrowseAction.EXIT` calls the `onExit` callback.
- Selection mode and output: `SelectionActions` shows the count and a clear button, and with more than one pane copy/move become `DirectionalAction` with a corner arrow pointing at the destination (mirrored in RTL), except on the middle pane, where they stay plain buttons because the target is chosen on `PaneTransferSlider`; the new `transferEnabled` flag greys out copy/move when the transfer target is blocking, `canSwap` disables swap on the middle pane in triple mode and when its target is blocking, and triple-mode edge labels name the middle pane; the component only maps enums to callbacks and never touches files, keeping menu-open state local.

### `feature/explorer/components/PaneTransferSlider.kt` · 6295 B
- Entry: `ExplorerScreen` shows it above the bottom bar when the middle pane starts a copy or a move; it receives the move flag, `onCancel` and `onPick(Pane)`.
- Flow: an outer capsule holds a track with the left and right pane names and one circular thumb in the middle; the thumb is dragged with `detectDragGestures`, and as soon as it passes 42 % of the reachable distance the callback fires with `Pane.LEFT` or `Pane.RIGHT`.
- Detail: there is no spring-back animation because the transfer starts immediately; the thumb only recentres when the drag ends inside the trigger band, so a cancelled or short drag leaves no side effect.

## 22.2 Menus, dialogs and overlays

### `feature/explorer/components/ItemActionSheet.kt` · 15861 B
- Entry: opened by `ExplorerScreen` as `Dialog.ItemSheet` after a long-press, with the item, an `ItemActions`, `smaliFolder` and a `Zoned<SheetAction>` layout.
- Flow: item properties are first folded into a `SheetContext` (file, local, editable, extractable, APK, JAR, smali folder, symlink, vault) and used with `available` to filter both layout segments; each `SheetAction` maps to a `SheetEntry` (icon, label, callback), encrypted files turn encrypt into decrypt, and non-local items skip the thumbnail.
- Output: the `ModalBottomSheet` holds a header (icon or thumbnail, name, kind, size, date, optional customize button), a row of primary actions, four-column groups by `SheetGroup`, and a fixed delete button at the bottom; every tap only calls `ItemActions`, which `ExplorerScreen` forwards to the view model or an opener.

### `feature/explorer/components/ExplorerDialogs.kt` · 17690 B
- Entry: the basic input and confirmation dialogs for new folder/file, rename, path jump, delete, sort and inaccessible incoming files; `InputDialog` and `ConfirmDialog` are also reused by bookmarks, archive and the file picker.
- Flow: `InputDialog` requests focus and shows the keyboard, `InputSelection` picks the initial selection (end, all, or base name only via `baseNameEnd` finding the last dot), and confirmation trims whitespace and rejects blanks; `ConfirmDialog` is the minimal confirm box.
- Delete: `DeleteDialog` is an `ExpressiveDialog`; ticking "move to recycle bin" switches to the bin illustration and primary tone, unticking swaps in a permanent-delete illustration, error tone and an extra warning, and `onConfirm(toRecycleBin)` reports the final choice.
- Sort: `SortSheet` is a bottom sheet with the four `SortBy` chips, ascending/descending, folders-first and show-hidden; when a `SortScope` is supplied it adds an "Apply sort to" radio group with all folders, this pane (only when multi-pane or already selected) and only this folder, and `onScope` changes the saved target while `onChange` returns the new `SortOrder` directly.
- Incoming access: `IncomingAccessDialog` titles the detail sheet, picks one issue explanation from `IncomingIssue`, shows the file path in a selectable block, and offers only the actions valid for that issue: save a copy for `HIDDEN`, Shizuku or root for `PROTECTED`, root for `PRIVATE`, and close for `UNREACHABLE`.

### `feature/explorer/components/ToolDialogs.kt` · 34815 B
- Entry: the tool dialogs for compressing, extraction and decryption passwords, encrypting, creating links, splitting and merging, plus the shared `PasswordField`.
- Flow: `CreateArchiveDialog` keeps format, level, password, name encryption, per-item compression and split mode as local state, disabling unsupported options per `ArchiveFormat` and explaining why; on confirm it parses the split text into bytes, appends the format's extension and emits `ArchiveOptions` with `independent`.
- Validation: `SplitDialog` predicts the part count with `FileSplitter.parseSize`, `partCount` and `partNames` and previews the first and last names, turning any problem into one error line and a disabled confirm; `MergeDialog` sorts by `NaturalOrder` with moving up/down, offers "join pages" versus "join bytes" when everything is PDF and rewrites the suggested name accordingly, then avoids existing names through `FsUtil.uniqueName`, flagging a name that equals a part or is already taken.
- Passwords and links: `PasswordDialog`/`EncryptDialog` reuse `PasswordField` (visibility toggle, password keyboard, IME Done submits), and the encrypt dialog requires both entries to match and previews the new name; `CreateLinkDialog` lets a single item change its link name and target while multiple items only choose a parent, emitting `LinkRequest`s; the parent field is no longer prefilled from the other pane and its trailing arrow opens a menu of `LinkParentChoice` entries (the left and right pane folders).

### `feature/explorer/components/TransferDialog.kt` · 7282 B
- Entry: opened by `ExplorerScreen` from `transferPrompt` when a copy or move finds existing names; rename clashes go to `RenameConflictDialog` in the same file.
- Flow: it shows the number of conflicts and the destination, listing the first six in monospace when there are several; the policy is a three-way choice (keep both, replace, skip) defaulting to keep both, and the confirm label switches between "Move" and "Copy" with `move`.
- Output: `onConfirm(Conflict)` goes to `vm.confirmTransfer`; `RenameConflictDialog` mirrors this with `SWAP`/`DELETE`/`BACKUP`. Both only collect a choice and perform no file operation.

### `feature/explorer/components/ChecksumDialog.kt` · 6597 B
- Entry: the checksum action in the item menu, opened by `ExplorerScreen` as `Dialog.Checksum(item)`.
- Flow: on entry it computes every algorithm with `Checksums.compute` on the IO dispatcher, showing a spinner and "computing" until done; each row is monospace with a copy button (`rememberTextClipboard`), and the verify field below can paste from the clipboard.
- Output: the input is normalized (spaces removed, lowercased) and compared against every row, highlighting a match with the primary color and naming the algorithm, otherwise reporting a mismatch; the dialog never modifies the file.

### `feature/explorer/components/BatchRenameDialog.kt` · 13521 B
- Entry: bulk rename for the selection, taking the items, the rule history and a suspending `preview` that turns a rule into a `RenamePlan`.
- Flow: keyed by `PreviewKey(rule, order, descending)`, it calls `preview` after a 120 ms pause; the form has find/replace (defaulting to `{P}_{1}{S}` for multiple items), variable chips (`{P}` `{S}` `{1}` `{z1}` `{T}` `{E}`), a regex switch, and a date-pattern field that only appears when the replacement uses date variables; numbering order and reversing follow below. When history exists, the top bar can expand recent rules and refill the form in one tap.
- Output: a full-screen `Dialog` plus `Scaffold`, with a `Summary` on top (changed, unchanged and conflict counts, turning to the error color on failure or conflict) and a per-item "old→new" preview below (invalid, duplicate and existing names in red); the top-bar rename is enabled only when the preview is current and `plan.canApply`, and `onApply(plan, rule)` hands the plan to the view model. `DialogSystemBarIcons` flips the dialog's system bar icons to match light or dark.

### `feature/explorer/components/BookmarksSheet.kt` · 14053 B
- Entry: the bookmark button in the toolbar, or an upward swipe on the bottom bar; parameters are the `List<Bookmark>` and `BookmarkActions`.
- Flow: sections come from `Bookmarks.groups`/`inGroup`, headers appear only with more than one group (the default group has no rename or delete menu); a row tap opens the bookmark, its overflow menu offers edit, move up/down (hidden at the ends) and delete; an empty list shows an `ExpressiveEmptyState`, a folder-plus icon button (no text) opens the system `ACTION_OPEN_DOCUMENT_TREE` picker to add a tree bookmark, and the text button adds the current folder. A tree bookmark row shows its supporting path in red plus the re-authorization hint when `BookmarkTrees.isAuthorized` is false, and tapping it requests the tree picker (`onReauthorize`) instead of opening.
- Output: editing uses `BookmarkEditDialog` (name, path, group, with existing groups as `FlowRow` chips), while deletion and group rename reuse `ConfirmDialog` and `InputDialog`; results return through `onUpdate`/`onMove`/`onDelete`/`onRenameGroup`/`onDeleteGroup` to the view model for persistence.

### `feature/explorer/components/TaskOverlay.kt` · 3366 B
- Entry: rendered by `ExplorerScreen`, the recycle bin, apps and archive pages while a task state is present, with a `TaskState` (title, detail, fraction, indeterminate).
- Flow: an `AlertDialog` that can neither be dismissed nor confirmed, titled with the task name, with a single-line elided detail and a `LinearWavyProgressIndicator` — looping when indeterminate, otherwise driven by `fraction`.
- Output: a read-only progress overlay; starting, finishing and closing a task belong to the view model that owns `TaskState`, and the host page separately decides whether to keep the screen on.

## 22.3 Drag and drop

### `feature/explorer/dnd/FileDrag.kt` · 11028 B
- Entry: `ExplorerScreen` creates a `FileDragState` and publishes it through `LocalFileDrag`; `PaneColumn` and `FileRow`/`FileTile` register drop areas and snap anchors with `dropSpot`/`dropAnchor`, and `dragHost` sits on the page's root `Box`.
- State: `DragSession` records the pane, participating items, the primary item, the pointer id and the origin rectangle; `FileDragState` exposes `session`/`ghost`/`pointer`/`hover`/`landing`/`gulp` and keeps the `spots`, `anchors` and `scrollers` tables plus the `onDrop`/`onSpring` hooks.
- Flow: `begin` records the origin and fires a threshold haptic; `move`/`retarget` uses `DropRules.pick` to take the smallest hit area (row targets before the whole pane) and buzzes again only when the target changes; `end` with a target builds a `Landing` (recording `gulp` for that key when dropping into a folder) and calls `onDrop`, while no target springs the ghost back to the origin; `spring` is triggered by the hover timer and becomes `onSpring`, which switches to that pane and descends into the folder.
- Gestures: `fileGestures` folds tap, long-press and drag into one `awaitEachGesture` — the timeout means a long-press, and past the touch slop a long-press only turns into a drag when `onDragStart` returns true, with Press/Release/Cancel emitted to the interaction source so the ripple survives; `dragHost` takes over in the Initial pass, consuming events during the drag and calling `cancel` if the gesture is interrupted.

### `feature/explorer/dnd/DragLayer.kt` · 12167 B
- Entry: called by `ExplorerScreen` after the content as `DragLayer(drag) { host.positionInRoot() }`, floating above the explorer with `zIndex(20)`; nothing renders while `ghost` is null.
- Flow: the target is the landed `Landing` point when landing, the anchor interpolated 38% while hovering a folder, or the pointer otherwise, animated with springs (a `snap` under reduced motion); scale drops to 0.7 over a folder and to 0.1 or 0.85 on landing, the card lifts slightly when the drag starts, and it tilts up to ±14° with horizontal pointer speed, straightening after 90 ms.
- Card: `GhostCard` shows the primary item's icon and a one-line hint (item count for multi-select, the folder name when hovering one, "move here" for a pane); multi-select stacks two fanned back plates and puts a `Cookie7Sided` count badge in the corner; `GhostIcon` morphs between `Cookie9Sided` and `SoftBurst` through `MorphPainter` and spins, standing still under reduced motion.
- Edge scrolling and cleanup: when the pointer enters a pane's top or bottom 72 dp and moves 24 dp toward that edge, the list scrolls up to 16 dp per frame and `retarget` runs again; the landing animation clears `ghost` and `landing` after 460 ms (into a folder) or 380 ms.

### `feature/explorer/dnd/DropVisuals.kt` · 5188 B
- Entry: `PaneColumn`, `FileRow`, `FileTile` and `ParentRow`/`ParentTile` describe themselves with a `DropLook` — whether they are a drop target, whether they are being dragged, and whether they were just swallowed; `DropLook.NONE` means the component has nothing to do with dragging.
- Flow: `rememberDropAnimation` turns `hovered` into a 0→1 hover value (spring, `snap` under reduced motion), pops the scale to 1.34 and springs back when `gulp` changes, and while hovering with an `onSpringOpen` it runs a full `SPRING_OPEN_MS` ring before invoking the open callback; the resulting `DropAnimation` carries the hover, ring, gulp and spin states so the halo and scale compose in the same frame.
- Output: `dropHaloBehind` draws a `Circle→Cookie12Sided` morphing halo behind the component (growing with hover, at 0.28 alpha, slowly spinning), overlays a ring arc and scales by the hover and gulp values; `DropHalo` wraps the halo around an icon and tags the element `drop-target` once hover passes halfway.

## 22.4 How the pieces fit
The three `dnd` files form one chain: `FileDrag` owns the session and hit-testing, `DragLayer` owns the ghost card that follows the pointer and the edge scrolling, and `DropVisuals` owns each target's halo and spring timing. The `components` files only consume the `DropLook`, `FileDragState` and callbacks they expose, which is why rows, panes and grids behave identically; the actual file move is `onDrop`, injected by `ExplorerScreen` into the view model's `dropInto`, and conflicts come back through `TransferDialog`.

## 22.x Shortcuts (v2.3.0)

- `feature/explorer/ExplorerScreen.kt`: the long-press shortcut action first shows a choice dialog with "Home screen shortcut" and "Sidebar bookmark shortcut"; the home-screen path checks the MIUI install-shortcut AppOps on Xiaomi devices and guides to permission settings when denied; after a successful request it checks `pinnedShortcuts` after 900 ms and hints about the permission if not pinned.
- `core/util/Shortcuts.kt`: uses `ShortcutManagerCompat.requestPinShortcut` with a `ShortcutResultReceiver` callback, falls back to the legacy broadcast below API 26, and the manifest declares `com.android.launcher.permission.INSTALL_SHORTCUT`.

## 22.y Shortcut fixes round 3 (v2.3.0)

- `core/util/Shortcuts.kt`: adds `createIconShortcut` (API 25+ writes app-icon-menu shortcuts via `ShortcutManagerCompat.setDynamicShortcuts`, API 24 falls back to desktop shortcuts only), the `ShortcutIcon` enum, tap-action constants (open/locate/text/hex) and `EXTRA_SHORTCUT_ACTION`; desktop shortcuts use the selected icon and action.
- `feature/explorer/ExplorerScreen.kt`: the shortcut dialog now lets users pick type (only shown on API 25+), tap action and icon; adds `res/drawable/ic_shortcut_*.xml` resources.
- `MainActivity.kt` / `ui/AppShell.kt`: receive the shortcut action and route open/locate/text/hex accordingly.

## 22.z Shortcut fixes round 4 (v2.3.0)

- `core/util/Shortcuts.kt`: shortcuts can carry a file-list icon bitmap (`IconCompat.createWithBitmap`, legacy broadcast uses `EXTRA_SHORTCUT_ICON`); `ShortcutIcon.FILE_KIND` is rendered from the file-type icon and colors by `rememberTileIconBitmap` in `ui/IconBitmap.kt`; adds `entries`/`remove`/`removeAll` management APIs.
- `feature/shortcuts/ShortcutsScreen.kt`: shortcut manager listing app-icon and home-screen shortcuts with individual or bulk deletion.
- `feature/explorer/ExplorerScreen.kt`: the icon chooser gains "File/folder icon" and the dialog links to the shortcut manager.
