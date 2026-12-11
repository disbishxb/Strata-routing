# 65 · PDF

> Scope: `core/pdf/`, `feature/pdf/`.
> Parsing and writing are a standalone pure-Kotlin stack; rendering and text extraction go through the pdfium JNI. The reader's routing entry lives in `10`; reading memory and settings persistence in `52`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 65.1 Parsing and object model

### `core/pdf/PdfObjects.kt` · 4518 B
- Entry: every value the parser produces implements `PdfObject`; `PdfFile` reaches bytes only through random reads on a `PdfSource`.
- Flow: the type set covers null, boolean, number, string, name, array, dictionary, reference and stream; `PdfNumber` keeps its original text and falls back to a finite double truncation when `long` fails; `PdfDictionary` preserves key order with a `LinkedHashMap`; `PdfStream` data is either in-memory bytes or a file range plus its owning reference (for per-object decryption).
- Reading: `BytesSource` wraps an array, `ChannelSource` wraps a `SeekableByteChannel` in 64 KiB blocks with a 64-block LRU; `readFully` loops over short reads.
- Output: `PdfException` / `PdfPasswordException` as the shared error types that upper layers map to UI text.

### `core/pdf/PdfLexer.kt` · 10384 B
- Entry: `PdfFile` creates a lexer at an arbitrary offset and reads tokens sequentially from there or builds an object directly.
- Flow: an 8 KiB buffer refills on demand; `skipSpace` skips whitespace and `%` comments; `nextToken` recognizes names (with `#XX` escapes), literal strings (nested parentheses, escaped newlines, three-digit octal), hex strings, `<<`/`>>`, `[`/`]` and bare words, classifying a bare word as `Num` when it matches the number regex and as `Word` otherwise.
- Objects: `readObject` assembles recursively, rolling back and re-reading as a reference when a number is followed by “number then R”; arrays and dictionaries roll back and close on stop words such as `endobj`/`stream`/`xref`/`trailer`; nesting beyond 200 levels throws.
- Output: the `Token` sequence and the `PdfObject` tree; the whitespace, delimiter and hex helpers are reused by the writer.

### `core/pdf/PdfFile.kt` · 21487 B
- Entry: callers open with `PdfFile.open(source, password)`; `header` looks for `%PDF-` in the first 1 KiB for the version and treats a miss as “not a PDF”.
- Cross-reference and object lookup: `readXref` finds `startxref` in the last 4 KiB and follows `Prev`/`XRefStm` through tables or streams, with the first section becoming the trailer and later sections only filling missing keys; `readIndirect` verifies the “number generation obj” header, then checks for a following `stream`, trusting `/Length` when possible and otherwise scanning for `endstream`; a bad offset rebuilds the table once and retries.
- Repair: `repair` scans `N G obj` in 4 MiB chunks with overlap to rebuild the offset table, merges every `trailer` into a new dictionary, then adds compressed-object offsets from `ObjStm` and `Root`/`Info`/`ID`/`Encrypt` from `XRef` streams, falling back to a reverse search for `Type/Catalog` when `Root` is still missing.
- Pages and streams: `pages()` walks `Root/Pages` depth-first, inheriting `Resources`/`MediaBox`/`CropBox`/`Rotate`, records intermediate nodes in `pageTreeNodes`, falls back to `Type/Page` scans for an empty tree and gives pages without a box an A4 default; `streamBytes` decrypts a range stream by its owner, `decoded` then applies filters, and `copyRaw`/`rawLength` let unencrypted streams pass through with zero copies.

### `core/pdf/PdfFilters.kt` · 6593 B
- Entry: `PdfFile.decoded` and cross-reference-stream reading call `decode`, which applies the `/Filter` array layer by layer.
- Flow: `FlateDecode` first tries a zlib-aware `Inflater` and falls back to raw nowrap deflate; it then applies the predictor from `DecodeParms` — `2` for TIFF byte-wise accumulation, ≥10 for PNG row filters (None/Sub/Up/Average/Paeth).
- Others: `ASCIIHexDecode` stops at `>` or the end and shifts a lone nibble; `ASCII85Decode` accepts `<~ ~>` wrapping, `z` for four zero bytes and pads the last group with 84; `Crypt` passes through.
- Output: decoded bytes; an unknown filter throws `PdfException` and a failure never writes back to the object cache.

## 65.2 Writing, merging and security

### `core/pdf/PdfWriter.kt` · 4725 B
- Entry: `PdfMerger` builds a writer over the output stream, wrapping it in a 64 KiB buffer and counting bytes.
- Flow: `header` writes `%PDF-version` plus a binary marker line; `write` records the offset and writes “number 0 obj / value / endobj”, rejecting a second write of the same number; `writeStream` hands `/Length` to the body callback and rejects a mismatch with the declared length; `value` serializes each type, escaping out-of-range characters and delimiters in names as `#XX` and parentheses, backslashes and newlines in literal strings.
- Output: `finish(root, size, id)` writes the xref table (10-digit offsets with generation and `n`/`f` flags), a trailer with `Size`/`Root`/a doubled `ID`, then `startxref` and `%%EOF`.

### `core/pdf/PdfMerger.kt` · 10597 B
- Entry: the explorer's multi-select and split-part “merge” actions call `merge`, which returns `Flow<OpProgress>`; fewer than two inputs, an existing output, or an output equal to an input is rejected up front.
- Flow: it reads every header to pick the highest version (1.4 minimum) and reserves object 1 for the catalog, 2 for pages and 3 for outlines, allocating from 4 upward; after `PdfFile.open` per file, `Copier` keeps page numbers, copies page dictionaries (dropping `Parent`/`StructParents`/`B`) and remaps every reference, recomputes stream `/Length`, decrypts encrypted streams before writing and strips the `/Crypt` filter; progress accumulates by input length.
- Bookmarks: each source file gets an item under `Outlines`, titled in ASCII or UTF-16BE with a `FEFF` prefix, with `Dest` pointing at that file's first page in `Fit`.
- Output: a catalog with `Pages` and optional `Outlines` plus a random `ID`; any exception deletes the partial file before rethrowing. `isPdf` checks the magic in the first 1 KiB and `outputName` produces `-merged.pdf`.

### `core/pdf/PdfSecurity.kt` · 10758 B
- Entry: `PdfFile.setupSecurity` calls `open(dict, first ID, password)` when it finds `/Encrypt`; only `Filter` `Standard` is accepted.
- Flow: V≥5 or R≥5 uses AES-256 — a UTF-8 password (truncated to 127 bytes) is hashed with SHA-256 against the salts in `U`/`O`, and `UE`/`OE` are decrypted into the file key; older revisions derive the key length from `R` and `Length`, run the padding-constant MD5 derivation and check `U`, retrying with the user password recovered from `O`, and throwing `PdfPasswordException` when that also fails.
- Encryption methods: `/CF` entries `V2`/`AESV2`/`AESV3`/`None` map to RC4, AES-128, AES-256 and no encryption, with separate methods for strings and streams; RC4 and AES-128 derive per-object keys from “file key + object number/generation + `sAlT`”, AES takes the first 16 bytes as the IV, and invalid padding leaves the bytes untouched.
- Output: `decryptString`/`decryptStream`/`encryptsStreams`; the `P` permission bits only feed key derivation and never block an operation.

## 65.3 Rendering layer

### `core/pdf/view/Pdfium.kt` · 1674 B
- Entry: the single native bridge for the app; `PdfDocument` calls `ensure()` before any `external` function.
- Flow: `ensure` is synchronized and tries once, preferring the host library named by the `strata.pdfium` system property, otherwise `loadLibrary("pdfium")`, then loads `strata_native` and calls `nInit`; any failure marks the engine unavailable for good.
- Threading and cancellation: `dispatcher` is a daemon single-thread dispatcher named `pdfium` on which every native call runs serially; `cancelRender` uses `nCancel` to interrupt a running render.
- Output: JNI entry points for opening (path or fd), page sizes, rendering a rectangle into a direct buffer, page transform, character data, links, outline, page labels and metadata.

### `core/pdf/view/PdfDocument.kt` · 8540 B
- Entry: `PdfDocument.open(file|fd, password)`; a non-positive native result maps its negative code to a `PdfError` (file, format, password, security, page, engine, unknown).
- Flow: a successful open reads every page size at once, and `pageCount`/`pageWidth`/`pageHeight` all come from that array; `render` takes the target buffer, full page size and clip rectangle and returns `DONE`/`CANCELLED`/`FAILED`; `transform` returns the page matrix and `displayTarget` converts in-page coordinates into display coordinates.
- Data structures: `chars` wraps the fixed-stride array from `nPageText` as `PageChars` (stride 12: codepoint, flags, four bounds, origin, size, direction), `links` decodes 9-field records (0 internal jump, 1/2 external and text links) and `outline` decodes 5 fields (depth, page, has-y, y, expanded).
- Output: `PdfMeta` summarizing title, author, subject, keywords, creator, version, permission bits, security revision and tagged-PDF state; `close` is idempotent.

### `core/pdf/view/DocLayout.kt` · 5109 B
- Entry: the reader rebuilds the layout whenever the viewport size or insets change, from the page-size array and viewport width.
- Flow: the base scale comes from the widest page plus side margins; page tops accumulate height plus gap and pages are centred horizontally; `pageAt` binary-searches, `visible` returns the visible page range and `pointAt` maps content coordinates back into a page.
- Viewport: `clamp` limits zoom to 0.5–12 and centres content smaller than the viewport; `zoomAround` changes zoom while holding the focus point; `position` and `viewportFor` swap a scroll offset with “page + in-page fraction + zoom”; `reveal` scrolls a box into view.
- Output: `tileLevel` returns the first usable level among 1.5/2/3/4/6/8/12 once zoom exceeds 1.15.

### `core/pdf/view/PdfTextLayout.kt` · 21773 B
- Entry: the reader fetches `PageChars` on the pdfium thread and runs `build` into a `PageText` on the Default dispatcher.
- Flow: it derives the angle and baseline from each character's direction vector and drops generated characters, controls and bidi marks; spaces only produce “there may be a space here” hints by width instead of becoming glyphs; glyphs are projected onto the line axis and grouped into lines by a 0.6× font-size baseline tolerance and ±2° angle tolerance.
- Lines and direction: left/right margin voting infers the page's RTL/LTR style, which decides each line's direction; duplicate glyphs at one position merge by overlap ratio, combining marks attach to the nearest base glyph, a gap larger than the threshold or a matching space hint inserts a space, and a simplified bidi algorithm assigns levels and reverses runs, with RTL lines mirroring bracket pairs.
- Output: `PageText` — text, per-character boxes, line starts, per-line RTL flags and soft-hyphen positions; it exposes `rects` (merging adjacent glyph boxes per line for highlights) and `indexAt` (nearest character by line distance, then by horizontal distance).

### `core/pdf/view/PdfSearch.kt` · 7201 B
- Entry: the view model folds the query first, then matches each folded page text; `snippet` feeds the results list.
- Flow: `fold` walks codepoints — dropping zero-width and bidi controls, collapsing whitespace to single spaces, stripping combining marks after NFKD, normalizing Arabic/Persian letter variants, digits and punctuation to a common form, and skipping lowercasing when `matchCase` is set.
- Hits: `find` slides the folded query over the folded page, maps back to the original start, extends over trailing marks and the tatweel, and checks boundaries on both sides only for `wholeWords`; `snippet` takes 36 characters of context and aligns to word edges.
- Output: `SearchHit(page, start, end)` and `Snippet`; decompositions are cached per codepoint.

### `core/pdf/view/ReaderMemory.kt` · 3051 B
- Entry: the settings repository reads and writes reading positions and bookmarks here, keyed by `ReaderSource.key` (path or Uri).
- Flow: `ReadingSpot` encodes as `page:fraction:zoom` and decoding validates and clamps the ranges; `remember` copies into an ordered map, moves the key to the end and drops the oldest entry; `toggle` flips one page's bookmark and keeps the list sorted.
- Output: the whole table persists as a JSON object with 300 positions and 200 bookmarks as caps; a decode failure yields an empty table.

## 65.4 Reader

### `feature/pdf/PdfReaderViewModel.kt` · 13029 B
- Entry: the reader obtains it with `viewModel()`; `open(source, rootEnabled, password)` is idempotent, and progress moves through loading, password, failed and ready.
- Flow: the title comes from the path name or `OpenableColumns.DISPLAY_NAME`; a Uri opens through `openFileDescriptor`, a readable path goes straight to pdfium, and an unreadable path with root enabled is copied into `cache/reader` first; on success it assembles the `ReaderDoc` (page sizes, labels, outline, metadata, last position) and creates `PageImages`.
- Text and search: `text(page)` caches both the `PageText` and its plain text for 40 pages; search debounces 220 ms, then sweeps the whole document starting at the current page, folding and matching page by page and publishing results incrementally (on a hit or every 8 pages) while trying to keep the current selection.
- Output: the `phase`/`doc`/`search`/`title`/`marks` state flows; `saveSpot` debounces 600 ms and writes under `NonCancellable`, and `onCleared` cancels rendering, closes the document and deletes the temporary copy.

### `feature/pdf/ReaderViewport.kt` · 17536 B
- Entry: the reader builds a `ReaderViewportState` from the page sizes and hands it the size, insets, zoom and scroll offset.
- Flow: `resize` records the current “page + fraction” and restores it against the new layout, while `restore` parks the request until a layout exists; `panBy`/`zoomBy`/`set` all pass through `clamp`, and a gesture end calls `settle` to pin the sharp zoom; `fling` decays into continuous panning and stops at the edge; `animateTo` springs both zoom and offset.
- Gestures: `readerGestures` runs its own recognizer loop — it waits for the long-press timeout, switching to pan once travel passes the slop, zooming around the centroid with two fingers, dragging a selection handle when one is hit, and otherwise entering selection; release flings by velocity, and tap versus double-tap is decided by the double-tap timeout.
- Drawing and prefetch: `drawPages` draws shadow and paper per visible page, blits the whole-page image (paper colour plus night/sepia filters), overlays 512 px tiles once zoom settles, then paints search hits, the current hit, the selection and the flash box; `wanted` orders keys by distance from the screen centre and prefetches one page either side.

### `feature/pdf/PageImages.kt` · 6458 B
- Entry: the reader and the thumbnail grid declare what they want with `wantView`/`wantThumbs` and repaint when `version` changes.
- Flow: one coroutine loops on the pdfium thread, rendering the first wanted key that is neither cached nor failed, and blocks on a conflated channel when idle; if a new request arrives and the running key is no longer wanted, it calls `cancelRender`.
- Caches: three byte-sized LRUs (whole pages 1/2, tiles 7/20, thumbnails 3/20 of a budget of `memoryClass/3` clamped to 48–192 MB); whole pages and thumbnails are requested by width with a 4096 long-side cap, tiles are fixed 512 px on a grid scaled by level; failed keys are blacklisted.
- Output: `ImageBitmap` values and `bestWhole`; a single direct `ByteBuffer` is reused as the render target.

### `feature/pdf/PdfReaderScreen.kt` · 44732 B
- Entry: `AppShell` mounts it for `Route.Pdf` or a directly opened external PDF with a `ReaderSource`, the root flag, a back callback and an optional “open with” callback; `BackHandler` takes over back.
- Flow: it renders by phase — a spinner while loading, the password dialog when locked, a failure page offering “open with”, and the content when ready; the content builds the layout with each system-bar inset plus 64 dp as top and bottom padding and restores the last position; viewport and size changes become image requests through `snapshotFlow`, and position changes are debounced 700 ms before saving; a tap toggles immersive mode and `keepScreenOn` follows settings and is reset on dispose.
- Interaction and search: tapping a link flashes its bounds before jumping or showing the link dialog; a long press selects a word and dragging a handle extends it, with a toolbar for copy, share, search-the-selection and select-page; a bottom pill shows the page label and opens go-to-page, a scroller appears past three pages, and a “back to previous position” control sits alongside; the search bar has previous/next, a hit counter and a results sheet; the menu covers theme, keep-screen-on, save text, save page image, share, print and document info.
- Output: the assembly point of the whole reader; it holds only UI state, while the document, search and persistence live in the view model and the settings repository.

### `feature/pdf/ReaderSheets.kt` · 24439 B
- Entry: the reader mounts these by `sheet`/`dialog` state — the contents/pages/bookmarks sheet, the search results sheet, and the password, go-to-page, info and link dialogs.
- Flow: `ContentsSheet` has three tabs; the outline indents by depth, builds a visible list from the collapse state and scrolls to the nearest target of the current page; the thumbnail grid requests thumbnails by width and prefetches only visible items plus the next two.
- Forms: the password field autofocuses, shows an error state and submits on the IME done action; `PageInput` accepts Persian/Arabic digits, trying an exact page label first and falling back to a page number; `InfoDialog` lays metadata out as key/value rows and localizes PDF dates.
- Output: `SearchResultsSheet` shows page labels and renders snippets asynchronously with the hit range bolded; every sheet clears its thumbnail requests when disposed.

### `feature/pdf/ReaderActions.kt` · 4873 B
- Entry: the reader menu's share, print, save-text and save-page-image actions, plus sharing a selection and opening a link.
- Flow: the output directory is the source file's own directory when writable and the public downloads directory otherwise; names drop the extension and gain a suffix, with `FsUtil.uniqueName` resolving collisions; text is written as UTF-8 and page images are saved as maximum-quality PNG.
- Printing: `PrintManager` gets a `PrintDocumentAdapter` that reports the whole document at layout time and copies the source file (path or Uri stream) verbatim into the destination descriptor at write time.
- Output: a `File` so callers can report where it went; `safeLink` allows only http, https, mailto and tel, keeping schemes such as `intent:` out.
