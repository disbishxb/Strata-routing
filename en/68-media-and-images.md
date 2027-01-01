# 68 · Media, Images and NinePatch

> Scope: all of `core/media/`, `core/image/`, `core/ninepatch/`, `feature/media/`, `feature/ffmpeg/`, `feature/chm/`, `feature/ninepatch/`.
> Open policy and screen assembly are in `10`, file-row icons in `22`, APK and split reading in `40`, the file-access abstraction in `30`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 68.1 Media basics

### `core/media/ApkIcons.kt` · 1646 B
- Entry: `AppIconLoader`, `BundleIconLoader` and Coil's `ApkIconFetcher` call `ApkIcons.load` for an app icon in file rows and on the APK detail page.
- Flow: `getPackageArchiveInfo` yields the `applicationInfo`; it points `sourceDir`/`publicSourceDir` back at the APK path, calls `loadIcon`, and scales the result to a 192 px ARGB_8888 bitmap. `ApkIcon(path, modified)` is the Coil data type and `ApkIconKeyer` keys the cache by path plus modification time.
- Output: a decodable icon bitmap or `null`; every failure collapses to `null` so callers fall back to the file-kind placeholder.

### `core/media/AudioArtwork.kt` · 2845 B
- Entry: `StrataApp.newImageLoader` registers the `AudioArtFetcher`/`AudioArtKeyer` pair, and `FileRow` requests an `AudioThumbnail` for every audio item in list and grid mode.
- Flow: the file is first resolved to a readable path with `MediaFiles.readable`, which is what makes restricted storages (root, Shizuku, Dhizuku) work; `MediaMetadataRetriever` then reads the embedded picture, the bytes are decoded with `BitmapFactory` and scaled down, and the result is cached as a file under `cacheDir/audio_art` keyed by path plus modification time.
- Output: an `ImageBitmap` for Coil, or `null` so the row falls back to the kind icon; the cache directory is cleared with the rest of the cache, and failures never throw into the list.

### `core/media/BundleIconLoader.kt` · 1347 B
- Entry: `FileRow` calls it for split APK bundles, passing a local path already resolved as readable plus the modification time.
- Flow: it checks a 50-entry `LruCache` by `path:modified`; on a miss it finds the base split with `SplitBundles.read`, extracts that split's `base.apk` entry into a temp file under `cache/bundle_icon`, hands it to `ApkIcons.load`, then deletes the temp file.
- Output: the bundle's app icon; the cache holds 50 entries and evicts as the list scrolls.

### `core/media/FontInfo.kt` · 4575 B
- Entry: the font viewer calls `FontInfoReader.read` while loading a font, taking a file or a `ByteArray`.
- Flow: it reads the big-endian sfnt header — `ttcf` gives the collection count and the offset of the first font table, `OTTO` means OpenType (CFF), `0x00010000` or `true` means TrueType, and anything else throws "not a font"; `tables` parses the table directory, `names` scans the `name` table scoring Windows 3/10, Unicode and Mac Roman records and keeping the best score per nameId; the glyph count comes from `maxp`.
- Output: `FontInfo` — format, family/subfamily, full name, version, PostScript name, copyright, designer, glyph count and fonts in the collection; when the collection's first font is CFF the format is reported as OpenType Collection.

### `core/media/ImageZoom.kt` · 3512 B
- Entry: the image viewer calls it for zoom limits, the double-tap target and the top-bar percentage.
- Flow: `fitScale` is the smaller viewport/content ratio, `baseScale` is that ratio capped at 1 (small images are not enlarged), and `maxScale` is the larger of 8 and 4× fit. `doubleTapTarget` returns to the base scale when already zoomed, otherwise picks a target between fit and base×2.5 clamped to the maximum; `oriented` uses the display aspect to tell whether the picture is rotated 90°; `drawsDirectly` reads a 32-byte header and allows a full decode only for PNG/BMP/ICO or a non-animated WebP under 1M pixels.
- Output: a set of pure functions plus percentage text, holding no state.

### `core/media/MediaFiles.kt` · 2674 B
- Entry: every component that hands a file to an in-process decoder (Coil, `BitmapFactory`, ExoPlayer, `FontInfoReader`) first gets a readable path here.
- Flow: `readable` tries the original path; when unreadable it copies the content through `FileAccess` into `cacheDir` in 256 KB chunks, naming the copy after the original plus a path hash and reusing an existing non-empty copy; `shareCopy` targets sharing, creating a hash subdirectory, keeping the original file name and validating the copy against the `expectedSize` from the listing.
- Output: a `File` this process can read; files under `Android/data` or `Android/obb` that neither a normal user nor root can read become previewable and shareable.

### `core/media/MediaSiblings.kt` · 1217 B
- Entry: the image, video and music viewers call it to build a paging or playback list from sibling files.
- Flow: `of` takes the parent directory, drops hidden entries unless `showHidden`, keeps files whose `FileKinds.of` kind matches and that are regular files, then sorts them with `NaturalOrder`; an empty directory or a missing current file gets the file appended.
- Output: `MediaList(files, start)`, where `start` indexes the current file and `current` returns it directly.

## 68.2 Viewers and playback

### `feature/media/ImageViewerScreen.kt` · 15051 B
- Entry: `AppShell` pushes `Route.Image(item)` for `Opener.IMAGE_VIEWER`, passing the item, the hidden-files flag and back / open-with callbacks.
- Flow: an IO thread builds the sibling image list, and a `HorizontalPager` starts at the current index with one preloaded neighbour. Each page resolves a local file through `MediaFiles.readable`; `BitmapFactory` reads bounds only for the size, and `ImageZoom.drawsDirectly` decides between decoding the full bitmap into a self-drawn `PixelPainter` and handing the file to `ZoomableAsyncImage`. `ViewerZoom` implements both `DynamicZoomSpec` and the double-click listener, toggling between base scale and 2.5×; unsettled pages reset zoom with `snap`; a tap toggles the top and bottom overlays, which show name, `n / total`, resolution and the current percentage plus share, open-with and info buttons.
- Output: a full-screen black pager; above 3× zoom `PixelPainter` turns filtering off to keep pixels crisp; the info dialog lists resolution, size, modified time and path; sharing goes through `IntentUtils`.

### `feature/media/VideoPlayerScreen.kt` · 11475 B
- Entry: `Opener.VIDEO_PLAYER` pushes `Route.Video(item)` and `VideoPlayerViewModel` is created with the page.
- Flow: `open` builds the sibling video list on first open or path change, maps each file to a `MediaItem` (Uri pointing at the readable copy), builds an `ExoPlayer`, calls `setMediaItems` at the current item, prepares and plays; `onMediaItemTransition` updates the title. The UI is media3's Compose `Player`, with back, title, speed, repeat and a fill/fit toggle in the top bar.
- Flow: tapping the picture toggles the controls, which auto-hide after 3.5 s of playback and switch to immersive mode; `ON_STOP` pauses and `onCleared` releases the player.
- Flow: while playing it posts an ongoing `MediaNotification` with the title and playback text, and clears it on pause, end and dispose; posting is skipped until notification permission is granted.
- Output: a video page with its own playlist; `LightSystemBarIcons` forces light system-bar icons and restores them on exit.

### `feature/media/MusicPlayerSheet.kt` · 18317 B
- Entry: `Opener.MUSIC_PLAYER` does not push a route; `AppShell` opens the `OpenDialog.Music(item)` bottom sheet instead.
- Flow: `rememberMediaController` connects to `PlaybackService` with a `SessionToken` and releases on dispose; once the controller exists and the current `mediaId` is not this file, it builds the sibling audio list, maps it to `MediaItem`s, calls `setMediaItems` at the current index and plays; a `Player.Listener` follows `onMediaMetadataChanged` to update the title and embedded artwork (decoded from `artworkData`).
- Output: a control panel sharing the session with out-of-app playback — artwork, title, artist/album, progress and times, shuffle/previous/play/next/repeat, speed, and Stop (`stop`, `clearMediaItems`, then dismiss).

### `feature/media/PlaybackService.kt` · 2569 B
- Entry: the system starts it from the `MediaSessionService` declaration; the music sheet's `SessionToken` connects to it.
- Flow: `onCreate` builds an `ExoPlayer` (`USAGE_MEDIA` with music content type, `setHandleAudioBecomingNoisy` for headphone unplug) and a `MediaSession` whose `sessionActivity` points at `MainActivity` (`SINGLE_TOP`); `onConnect` grants all commands to this app and trusted controllers, while others lose `COMMAND_SET_MEDIA_ITEM` and `COMMAND_CHANGE_MEDIA_ITEMS` and cannot rewrite the queue.
- Output: a background music session with notification and lock-screen controls; `onTaskRemoved` pauses and stops the service, `onDestroy` releases player and session.

### `feature/media/SystemBars.kt` · 925 B
- Entry: dark full-screen pages such as the image and video viewers call `LightSystemBarIcons()`.
- Flow: a `DisposableEffect` remembers the light status/navigation bar flags, sets both to `false` (white icons) and restores the recorded values on dispose.
- Output: visible system-bar icons on dark pages without touching the page's own layout or insets.

### `feature/media/FontViewerScreen.kt` · 10298 B
- Entry: `Opener.FONT_VIEWER` pushes `Route.Font(item)`; `AppShell` passes only the item and the back callback.
- Flow: `MediaFiles.readable` gives a local path, and one IO task runs `FontInfoReader.read` for the metadata and builds `FontFamily(Font(local))` to load the font. A top card lists family, style, format (with the count for collections), glyph count, version, designer and copyright; below it an editable sample is rendered at 12/16/20/28/36/48/64 sp, and Latin upper/lower case, digits and punctuation, and Persian letters follow to show coverage.
- Output: font metadata plus a live type specimen; a parse or load failure replaces the page with the error text and falls back to the file name in the title.

## 68.3 FFmpeg, CHM and media notifications

### `core/media/FfmpegCommands.kt` · 13096 B
- Entry: `FfmpegScreen` builds an `FfmpegRequest` and calls `outputExtension`, `imageSequence` and `arguments`; custom command text is split by `tokenize`.
- Flow: `FfmpegFormat` covers video, audio, image and subtitle outputs plus `KEEP`; `arguments` maps the format, stream copy, resolution, quality, speed, rotate/flip, crop, fps, audio extraction, mute, audio bitrate/channels/volume, trim start/end/duration, concatenation list and custom arguments to FFmpeg argv. Audio-only or image inputs adjust the generated flags (video filters are omitted for audio, images produce a single output), and the request keeps `audioOnlyInput` / `imageInput` for that decision.
- Output: an argument list, output extension and image-sequence flag; failures to tokenize are reported as command errors.

### `core/media/FfmpegEngine.kt` · 3116 B
- Entry: `FfmpegViewModel` calls `supported`, `execute`, `cancelCurrent`, `probe` and `describe`.
- Flow: only `arm64-v8a` and `x86_64` are accepted, keeping FFmpegKit class loading behind the ABI check; `execute` cancels the previous session, runs FFmpegKit asynchronously with statistics and routes success/output text to the callback; `probe` runs FFprobeKit; `describe` formats format, duration, bitrate, size, tags and per-stream details.
- Output: completion callbacks and media-info text; unsupported ABIs fail cleanly without loading the native library.

### `feature/ffmpeg/FfmpegScreen.kt` · 21958 B
- Entry: `AppShell` maps `Route.Ffmpeg(paths)` here; system back is handled by `BackHandler(onBack)` and returns directly.
- Flow: the screen exposes format, stream copy, resolution, quality, speed, rotate/flip, crop, fps, mute, audio bitrate/channels/volume, trimming, audio extraction, merging, output name and custom arguments, hiding or disabling options that do not apply to audio-only or image inputs; it shows the staged input list, probe info, progress, output path and FFmpeg's last output, and offers run and cancel.
- Output: a scrollable tool form; it only edits local request state and delegates probe/run/cancel to the view model, showing messages through a snackbar.

### `feature/ffmpeg/FfmpegViewModel.kt` · 7362 B
- Entry: created by `FfmpegScreen`; `load(paths)` stages the selected files.
- Flow: inputs are made readable through `MediaFiles.readable` using local, root or Shizuku access and copied under `cache/ffmpeg-inputs`; audio-only and image-only input flags are derived once. `run` computes the target name and extension, writes a concat list when merging, chooses the source directory or Downloads as destination, keeps the first image of a sequence, calls `FfmpegEngine.execute` and records the output or a localized error; `cancel` and `onCleared` cancel the engine.
- Output: `FfmpegUiState` with loading, inputs, running, output, info, message and progress fields; temporary concat files are deleted after completion.

### `feature/chm/ChmReaderScreen.kt` · 13223 B
- Entry: `Opener.CHM_READER` pushes `Route.Chm(path)`; `AppShell` passes the path, root-enabled flag and back callback.
- Flow: the reader opens a modal drawer listing the flattened topic tree (indented by depth) and shows a WebView for the home page or first topic. Requests to `https://chm.local/` are intercepted and served from `ChmReaderViewModel` with extension-based MIME types; text, CSS, JS and XML get a charset from `charsetFor` (BOM, HTML meta, XML/CSS declaration, strict UTF-8, then the CHM LCID fallback) while binary assets get none; missing objects return 404, and links to other hosts are opened with `ACTION_VIEW`.
- Output: a read-only CHM browser with a table of contents; WebView file and content access are disabled.

### `feature/chm/ChmReaderViewModel.kt` · 9029 B
- Entry: `ChmReaderScreen` calls `load(path, rootEnabled)` and `read(requestPath)` while serving intercepted requests.
- Flow: `ChmFile` from `org.jchmlib` is opened on IO, staging unreadable files through root, Shizuku or `FileAccess` into `cache/chm-reader`; the library's string decoder (`ByteBufferHelper`/`TagReader`) prefers strictly valid UTF-8 over the LCID fallback, so UTF-8 titles and TOC entries inside a GBK-declared CHM decode correctly. `charsetFor` applies the same BOM/meta/declaration/UTF-8/fallback order to each served object; the topics tree is flattened (up to 5000 entries) and objects are resolved and read under a lock.
- Output: `ChmUiState` (title, home path, encoding, topics), object bytes and a per-object charset; the book is closed in `onCleared`.

### `feature/media/MediaNotification.kt` · 2509 B
- Entry: `VideoPlayerScreen` shows it while a local video plays and clears it on pause, end or dispose.
- Flow: creates the low-importance `strata_media` channel, checks `POST_NOTIFICATIONS` on Android 13+, posts an ongoing transport-category notification with the video title and playback text, and opens `MainActivity` with single-top flags when tapped.
- Output: update/clear notifications only; it holds no playback state.

## 68.4 PNG and NinePatch

### `core/image/PngChunks.kt` · 4397 B
- Entry: the NinePatch editor reads through it and writes back through it.
- Flow: `read` validates the 8-byte signature and slices "length + type + data + CRC" chunks, stopping at `IEND` and rejecting a length that overruns; `encode` writes an 8-bit RGBA `IHDR`, lays pixels out as rows prefixed with a zero filter byte, deflates them with `BEST_COMPRESSION` into `IDAT`, and appends the caller's extra chunks plus `IEND`; `write` recomputes each chunk's CRC32.
- Flow: `hasNpTc` and `head` support streaming probes that avoid a full read — scanning stops as "no `npTc`" at `IDAT`/`IEND`, and `skipFully` skips chunk bodies.
- Output: chunk lists, writable PNG bytes and a boolean verdict; `int`/`be` provide big-endian reads and writes.

### `core/ninepatch/NinePatch.kt` · 13150 B
- Entry: loading, editing and previewing all use it as the single model; `NinePatchViewModel` builds it and writes it out.
- Flow: the model stores the pixels without their border, the horizontal/vertical stretch ranges, the content `padding`, whether that padding is explicit, and an optional `layoutBounds`; construction validates that ranges are paired, increasing and inside the image. `fromSource` derives the "neutral" colour from the top-left pixel (transparent or pure white) and scans the four edges: top/left allow only black, bottom/right allow black and red; black runs become stretch ranges, each of the bottom/right edges allows one black run as padding, and red runs touching either end become layout bounds. `fromCompiled` rebuilds the same model from `npTc`/`npLb`. `layout` splits both axes into fixed and stretchable segments: when the target is too small the fixed segments shrink proportionally and stretchable ones collapse, otherwise the extra length is distributed proportionally.
- Output: a `Piece` list that can be drawn block by block; `npTc` writes the ranges and region colours (kept only when a region is uniform, transparent recorded as 0), `npLb` writes the layout bounds, and `toSource` paints the model back into a bordered source image; `NinePatchException` carries the failing pixel for the UI.

### `feature/ninepatch/NinePatchScreen.kt` · 21273 B
- Entry: `AppShell` pushes `Route.NinePatch(path)` for `Opener.NINE_PATCH_EDITOR`, passing the path, whether root is enabled and the back callback.
- Flow: `LaunchedEffect(path)` triggers the load and state comes from `NinePatchViewModel`; the title shows the file name, form (source/compiled) and size, while the actions are Save and a menu (save as the other form, clear stretch, reset content). The body holds a Stretch/Content segmented control, four draggable rails (top/left for stretch columns/rows, bottom/right for content rows/columns) with tick marks, the pixels on a checkerboard with stretch bands and the content box, then a summary line and three previews.
- Flow: a rail press snaps to a pixel cell, and dragging hands the continuous range to `setStretch`/`setContent`; content rails stay anchored at the press point, stretch rails clear the covered range before painting a new one; previews call `layout` at 2.6×1, 1×2.2 and 1.8×1.8 and draw each piece.
- Output: an editable NinePatch workbench; going back with unsaved changes opens a save/discard/cancel dialog, and messages go through the Snackbar.

### `feature/ninepatch/NinePatchViewModel.kt` · 9484 B
- Entry: created with a fixed key by `NinePatchScreen`, which calls `load` on entry.
- Flow: `load` picks a `FileAccess` from readability/writability and the root switch (local or `RootManager`), reads all bytes and looks for `npTc` via `PngChunks.read`: when present it rebuilds the compiled form, otherwise `fromSource` parses the source form; on failure it keeps the raw pixels and the pixel-coordinate error so the UI can offer "restart from the border" or "whole picture".
- Flow: edits go through `edit`, which refills the default padding from the stretch ranges when padding is no longer explicit and tracks `dirty` by structural comparison; `save` encodes in the current form — the source form writes the bordered pixels, the compiled form writes the borderless pixels plus `npTc`/`npLb` — and saving as the other form produces a unique `.source.9.png`/`.compiled.9.png` sibling through the same `FileAccess`.
- Output: `NinePatchUiState` drives the screen; a successful save clears the dirty flag and posts a message, a failure only posts a message and keeps the edits.

## 68.5 Cross-volume note
The readable copies from `MediaFiles` also serve file rows, sharing and search (`22`, `30`); `ApkIcons`/`BundleIconLoader` only draw icons, while APK and split recognition live in `45`; viewers are dispatched by `Opener` in `10`.

## 68.6 Lyrics, audio tags and font library (v2.3.0)

### `core/media/Lyrics.kt` · 5338 B
- Entry: `MusicPlayerSheet` calls `Lyrics.load` when the current song changes; LRC parsing is also reused for embedded lyrics.
- Flow: prefers a same-named `.lrc` file next to the song (512 KB cap), otherwise parses embedded lyrics; supports multiple `[mm:ss.xx]` stamps, `[offset:]`, karaoke `<mm:ss.xx>` tags and ignores metadata tags; untimed lines inherit the previous timestamp and same-timestamp lines are merged as bilingual text; all-untimed files are returned as unsynced plain lines.
- Output: `ParsedLyrics(lines, synced)` consumed by the player panel for highlighting, pausing follow while dragging and tap-to-seek.

### `core/media/AudioTags.kt` · 7151 B
- Entry: `AudioTagsScreen` and the `AudioArtwork` fallback call `read`/`write`; covers MP3, FLAC, M4A, OGG, WAV and other containers.
- Flow: reads title, artist, album, album artist, composer, genre, year, track, disc, comment, lyrics and artwork through jaudiotagger; writes each field with `setField`/`deleteField` and replaces artwork via `ArtworkFactory`.
- Output: `AudioTags.Data`; failures are reported to the caller.

### `core/media/FontLibrary.kt` · 1812 B
- Entry: import action in `FontViewerScreen` and import/delete actions in `FontsScreen`.
- Flow: fonts live in `files/fonts`; import validates with `FontInfoReader` and resolves duplicate names with a `(1)` suffix; delete is restricted to files inside the library directory.
- Output: local font list and add/delete results.

### `feature/media/AudioTagsScreen.kt` · 12150 B
- Entry: `AppShell` route `Route.AudioTags(item)`, opened from the long-press/more audio tag actions.
- Flow: top-bar save writes tags back; header shows artwork and audio info; fields cover title, artist, album, album artist, composer, genre, year, track, disc, comment and lyrics; artwork can be replaced or removed; read-only files disable editing; leaving with unsaved edits asks for confirmation.
- Output: edited tag data handed to `AudioTagsViewModel.save`.

### `feature/media/AudioTagsViewModel.kt` · 4569 B
- Entry: created by `AudioTagsScreen`, calls `load(item, rootEnabled)` and `save(data)`.
- Flow: non-writable files are materialized through `MediaFiles.readable` and copied to a `cache/audio_tags` working copy, then written back through `FileAccess.openOutput`; writable files are saved in place.
- Output: `AudioTagsUiState` (loading/saving/error/readOnly/data/message).

### `feature/media/FontsScreen.kt` · 10779 B
- Entry: drawer Fonts entry via `Route.Fonts`.
- Flow: lists fonts from `FontLibrary` with name, file name, size and a live sample; tap opens the font viewer; the top import button uses the built-in picker and deletion asks for confirmation.
- Output: font library management screen.

## 68.7 Second test-round fixes (v2.3.0)

- `feature/media/MusicPlayerSheet.kt`: cover and lyrics now switch through a `HorizontalPager` with tappable dots instead of text buttons; tap-to-seek, drag-to-pause-follow and "Back to current" remain.
- `feature/media/FontsScreen.kt`: adds a System font entry and an enable radio for each font; enabling writes the setting and takes effect app-wide through the theme.
- `ui/theme/Theme.kt`: new `activeFont` parameter loads the enabled font from `files/fonts` into a `FontFamily` and overrides both `Typography` and `LocalTextStyle`, so UI text uses the enabled font.
- `core/media/AudioArtwork.kt`: tries the system artwork first and falls back to explicit APIC parsing through `AudioTags` without decoding twice.

## 68.8 Third test-round fixes (v2.3.0)

- `feature/media/MusicPlayerSheet.kt`: disables `HorizontalPager` overscroll rebound and determines the current page via `settledPage`, so lyric auto-scroll starts only after the swipe settles and the post-swipe bounce is gone.
