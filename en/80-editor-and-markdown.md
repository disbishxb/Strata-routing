# 80 · Text Editor, Grammar and Markdown

> Scope: `feature/editor/`, `feature/grammar/`, `core/text/`, `core/markdown/`, `feature/markdown/`.
> Routing and open policy are in `10`, shared models such as `FileItem` in `15`, and persistence of the `EditorPrefs` editor preferences in `52`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 80.1 Editor

### `feature/editor/TextEditorScreen.kt` · 63977 B
- Update: vertical/horizontal progress bars only appear when that axis has a scroll range; their thumbs can be dragged to scroll, and indicator visibility is driven by the live scroll state.
- Update: the statistics bar sits directly below the top bar and is clickable (opening a file-information dialog); the file name is shown in that bar instead of the top-bar title. The editor keeps its symbol bar, adds scroll progress bars, and offers the preview action for HTML files as well as Markdown.
- Entry: assembled by `AppShell` for `Route.Editor(path)`, injected with the path, root switch, `EditorPrefs` and a write-back callback; the "Edit" action of the Markdown preview pushes the same route, and opening a `.md` file also carries a "Preview" callback.
- Flow: after `vm.load`, every change of `loadSeq` hands `vm.takeText()` to `EditorController.setText` and then applies the line ending and any pending jump line; eight separate `LaunchedEffect`s for theme, language, word wrap, line numbers, whitespace, text size, `EditorPrefs` and read-only each affect only an already-mounted editor, falling back to `EmptyLanguage` when no grammar is selected. The selected `EditorLanguage` scope decides the grammar: `source.mtsx.<grammar>` entries are TextMate grammars translated from the MT assets, so the same TextMate pipeline colors MT files and no separate analyzer runs.
- Lifecycle and leaving: `LifecycleResumeEffect` checks for external changes on every return to the foreground; `DisposableEffect` hides the keyboard and `stash`es the current text back into the view model; back first closes the find bar, and with unsaved changes it opens a three-button dialog (save / discard / cancel).
- Output: the top bar title shows only the file name, so the bar keeps room for undo/redo, save (only when dirty and not read-only), the run button for runnable files, the find toggle and the overflow menu (go-to-line, color picking, process text, syntax, theme, text size, encoding, line endings, reload and hex); a bottom statistics bar joins the cursor position (with the first-line offset when paged), page number, line count, file size, encoding and BOM, line ending, grammar and read-only mark, above the page bar and symbol bar. When the content scrolls, thin progress bars on the right and bottom edges show the vertical and horizontal scroll position.

### `feature/editor/TextEditorViewModel.kt` · 23124 B
- Entry: owned from the moment the screen is created; `load(path, rootEnabled, charset, force)` is the only load entry, a repeat call on the same path merely increments `loadSeq` to replay the buffered text, and only a forced load re-reads the disk.
- Flow: the IO thread runs `TextMateEngine.init` first, picks `LocalFileAccess` or `RootManager.access` by local writability and the root switch, and reads a 1 MB head sample; `resolveLanguage` asks `MtsxLanguages.languageFor` first, then falls back to the TextMate catalog and finally to a STGX entry, so an MT grammar always wins over a built-in TextMate language; `shouldPage` enables paging above 1 MB, or above 128 KB when the longest line exceeds 32 KB, while binary XML and resource tables never page; pageable charsets index with `TextPager.index`, otherwise files above 20 MB are marked `tooLarge` and the rest are read whole. A whole read first tries `BinaryResources` to turn binary XML into editable text and `resources.arsc` into a read-only dump, and only on failure goes through `TextEncoding.decode` for charset, BOM and line ending; a paged open decodes just the first page and sums page line counts for the total.
- Output: `EditorUiState` drives the whole UI; `save` performs line-ending conversion, an encodability check (setting `encodingProblem` on failure), `FileBackup.beforeSave`, the write, a new `stamp` and an `EditTracker` reset, while a paged save streams edited and transcoded pages into a cached temp file, replaces the file wholesale and rebuilds the index.
- Paging cache: the most recent decoded pages are kept in a small LRU and the next/previous page is prefetched after each open or page switch, so repeated page moves avoid disk reads and slow codecs.
- External change: `checkExternalChange` compares `lastModified` and length against `stamp` and sets `externallyModified` when they differ; `ignoreExternalChange` only records the current on-disk stamp as the new comparison stamp without re-reading content.

### `feature/editor/EditorController.kt` · 12216 B
- Update: per-frame pre-draw scroll sampling keeps the progress bars synchronized during fling, layout listeners refresh scroll ranges, and `scrollToFraction` moves the editor scroller for thumb dragging.
- Update: scroll events update the observed scroll position/range used by the progress bars; the Sora editor built-in scrollbars are disabled so only the overlaying blue thumb and gray track remain.
- Entry: the screen `remember`s one instance, `CodeEditorView` calls `attach` in its factory and `detach` when the view is released.
- Flow: `attach` subscribes to content changes (refreshing undo/redo and the line count, and calling `onEdited` except for whole-document sets), selection changes (line/column and match index), scroll events (updating `scrollX`/`scrollY` and the max ranges read by the progress bars) and search-result publication; search supports plain, regex and whole-word modes, compiles the regex itself first so it can report an error message, and delegates replace and replace-all to `EditorSearcher`.
- Extra actions: symbol insertion (tabs go through `indentOrCommitTab`), reading the color under the cursor and rewriting it in place, taking a selection snapshot and replacing it only when the content still matches, and selecting a line/column range and scrolling it into view.
- Output: `applyOptions` writes tab width, auto indent, bracket completion, sticky scroll, bracket highlight, current line, pinch zoom, indent guides, pinned line numbers and cursor animation into Sora in one pass; `setLineEnding`, `setTypeface` and `setShowWhitespace` sync the line separator, typeface and non-printable-character painting.

### `feature/editor/TextMateEngine.kt` · 9371 B
- Entry: preloaded by `StrataApp.onCreate` and by the first view-model load, and initialised by the grammar screen and theme changes; a lock plus `ready` guarantees a single initialisation.
- Flow: after registering `AssetsFileResolver` it parses the three manifests under `textmate/` for languages, file types and themes, loads each `ThemeModel` and defaults to the first; it then runs `StgxRegistry.load` to compile every highlight-enabled STGX grammar into TextMate JSON, injects them into the grammar registry and records their scopes as loaded. Since 3.0.0 the MT grammars handle the bundled file types; TextMate still serves languages that have no `.mtsx` counterpart and the theme/preview-color lookups.
- Flow (on demand): `language(scope)` expands include and embedded-language dependencies through `GrammarCatalog.closure`, loads only the grammars not loaded yet, syncs the current theme to the grammar registry, and finally calls `TextMateLanguage.create`.
- Output: `catalog`, `themes`, `theme(id)`, `activateTheme`, `loadDynamicGrammar` (used when a plugin registers dynamic grammars) and `previewColorsFor`, which extracts keyword, string, comment and number colors from the current theme's `tokenColors` for the grammar screen's swatches.

### `core/text/MtsxLanguages.kt` · 1407 B
- Entry: `TextEditorViewModel.resolveLanguage` asks it first for every opened file, and the syntax picker lists `all()`.
- Flow: it matches the file extension against `MtsxCatalog` and returns a plain `EditorLanguage`; the grammar itself is a TextMate grammar, so no separate MT editor language is built.
- Output: `languageFor(name)` and `all()` entries whose scope is `source.mtsx.<grammar>`.

### `core/text/mtsx/MtsxCatalog.kt` · 5578 B
- Entry: `MtsxLanguages.init` / `StrataApp` warm up plus the first editor load; one `synchronized` guard keeps it idempotent.
- Flow: two passes over `assets/mtsx/*.mtsx`; the first parses every file with `MtsxParser`/`MtsxCompiler` and builds title and extension lookup tables, the second translates each grammar with `MtsxTextMate.grammar` and resolves `childrenSyntax` names (`.js`, `PHP-Code`, ...) through those tables so embedded grammars point at real scopes; hidden and extension-less definitions are registered but stay out of the picker, and a broken file is skipped instead of thrown.
- Output: `all()` TextMate grammar entries, `scopeFor`/`titleFor`/`extensions` lookups, and `styledScopes(dark)` which merges every grammar's style table for the current theme.

### `core/text/mtsx/MtsxGrammar.kt` · 32005 B
- Update: inherited style entries (`child > parent, @B`) keep their parent name and flag tokens, inline block start/end patterns resolve `include` references, Java/PCRE inline flags are translated for Oniguruma, blocks retain `childrenStyle`, and guarded `mustMatchEnd` inline rules require a same-line end (with a line-end fallback) so unmatched emphasis cannot swallow the following document. The theme also includes tag/attribute/property-key builtins.
- Entry: built by `MtsxCatalog` once per asset, then reused for every line of a file.
- Flow: `MtsxCompiler.compile` reads `name`, `hide`, `ignoreCase`, the `styles` groups and the `defines`/`contains` rule trees; `indexDefines` builds a name-to-regex table (rebuilt four times so forward `include()` references settle), `readDefines`/`readRules` resolve `include` and `{include: "x"}` references with cycle-safe depth limits, `childrenSyntax` is carried on the rule for embedded languages, and `patternOf` first normalizes each pattern in `compilePattern` (Java-only `\p{java...}` properties and `\uXXXX` escapes are rewritten into Oniguruma-compatible forms) and then validates it through `java.util.regex.Pattern` (an invalid pattern is dropped, not thrown).
- Output: `MtsxRule` (match/start/end patterns, styles, group styles, `fail`, `childrenStyle`, `childrenSyntax`, `lineBackground`), `root` rules, extensions, `stylesOf` for the theme, and `MtsxStyleTable` with light/dark colours plus `@B`/`@I`/`@U`/`@S` flags.

### `core/text/mtsx/MtsxTextMate.kt` · 7442 B
- Update: the theme token colors emitted for resolved MT styles carry fontStyle as well as foreground/background, so bold, italic and underline reach the editor spans; unresolved embedded grammars are skipped instead of emitting a missing scope, and the Markdown asset excludes `)` from URL runs and uses explicit fence end patterns.
- Entry: `MtsxCatalog.ensureLoaded` translates every grammar and `TextMateEngine.themeWithMtsx` asks for the colours.
- Flow: rules become TextMate JSON — `match` rules keep their `name` and `captures`, block rules keep `begin`/`end` with `beginCaptures`/`endCaptures` and nested `patterns`, and `childrenSyntax` adds an `include` of the embedded grammar; every MT style maps to the scope `mtsx.<id>.<style>`, and `themeTokenColors` turns the style table into `tokenColors` entries with `foreground`, `background` and `fontStyle` (`bold`, `italic`, `underline`, `strikethrough`); `match` rules that can succeed on zero characters are skipped so the TextMate tokenizer cannot stall.
- Output: grammar JSON strings, the `idOf`/`scopeOfGrammar`/`scopeOfStyle` helpers and the theme colour list.

### `core/text/mtsx/MtsxParser.kt` · 17727 B
- Entry: `MtsxCompiler.compile` and `stylesOf` parse the same source; MT exports exactly this DSL.
- Flow: recursive descent over the brace document. Entries may be separated by commas, newlines or nothing at all, keys accept `:` or `=>`, `styles` groups are read line by line (each line is one style), arrays accept `"name": value` pairs, and values cover strings, `#RRGGBB#AARRGGBB` colours, `/regex/` literals, `@BIUS` flags, `<Marker>` identifiers, `keywordsToRegex(...)` and the `+`/`>`/`=> FAIL` operators; `include("x")` and `var("x")` stay unresolved nodes that the compiler resolves. Only `//` comments exist, so `/*/` remains a regular expression.
- Output: an immutable `MtsxValue` tree (`Obj`, `Arr`, `Text`, `Regex`, `Color`, `Num`, `Ident`, `Builtin`, `Flags`, `Inherit`, `Fail`, `Concat`, `Include`, `Var`); failures raise `MtsxParseException` with a character offset.

### `feature/editor/EditorColors.kt` · 4410 B
- Entry: `TextEditorScreen` builds the color scheme when the theme or light/dark mode changes.
- Flow: `EditorChrome.from` maps the M3 scheme onto background, gutter, current line, selection, cursor, block line, scrollbar, completion popup, match, delimiter and non-printable slots with per-purpose alpha; `StrataColorScheme` extends `TextMateColorScheme` and re-applies the chrome colors after `applyDefault`, so the TextMate theme and the app surfaces agree.
- Output: the editor chrome for automatic theme mode; `autoThemeId` returns `light-plus` or `dark-plus` by mode, and `isDarkBackground` uses a weighted luminance test.

### `feature/editor/CodeEditorView.kt` · 1920 B
- Update: the Sora built-in scrollbars are disabled, leaving the component scroll-progress overlay as the only vertical/horizontal indicator; the overlay also disables dragging while the editor is loading.
- Entry: the sole implementation of the editing surface in `TextEditorScreen`, hosting Sora through `AndroidView`.
- Flow: the factory creates a `CodeEditor` with fixed LTR layout and text direction, a monospace typeface, current-line highlight, cursor animation, pinch zoom, sticky scroll, auto indent, bracket completion and matching-bracket highlight, then hands it to `controller.attach`; `onRelease` calls `detach` and `release()` to free the native resources.
- Output: a native view tagged `strata-code-editor` for tests and UI lookups.

## 80.2 Grammar

### `feature/grammar/GrammarScreen.kt` · 30616 B
- Entry: `Route.Grammar`, dispatched by `AppShell`, also reachable from the `.stgx` action sheet; incrementing `refreshKey` reloads `StgxRegistry`.
- Flow: two segmented tabs, "Extensions / Built-in", each with its own search field and sort enum (imports by name, extension or source; built-ins by name or extension count); importing uses `rememberStrataPicker` to pick a file, copies it into `files/stgx_extensions`, then reloads and refreshes the list.
- Cards and actions: `GrammarCardShell` unifies the icon, title, subtitle, extension badges and a four-color preview row; an imported card can be exported (`StgxParser.toJson` written into Downloads) or deleted (files matched by id are deleted, then a reload), while a built-in card can only export its `.tmLanguage.json`.
- Output: files that failed to parse are folded into an error-tinted card showing the reason and offering per-file deletion; an empty list falls back to `ExpressiveEmptyState`, and loading shows `MorphLoader`.

### `core/text/GrammarCatalog.kt` · 4612 B
- Entry: `TextMateEngine.init` parses the language, file-type and theme manifests in assets.
- Flow: a language entry records name, scope, grammar path, optional language configuration and embedded-language map; the file-type manifest supplies three tables — extensions, full filenames and name-to-scope — while `EditorLanguage` turns jsonc and a set of common language names into display labels.
- Flow (lookup): `languageFor` matches the full filename first and then the extension; `closure` runs a marked depth-first walk that expands include dependencies and embedded languages into an ordered, de-duplicated load sequence.
- Output: the display-name-sorted `languages` candidate list, `extensionsOf(scope)` reverse lookup, and `includedScopes`, which accepts both JSON and plist include spellings.

### `core/text/StgxRegistry.kt` · 5182 B
- Entry: `reload` from `StrataApp.onCreate`, `load` from `TextMateEngine.init`, and reloads triggered by the grammar screen and the plugin store after installs or removals.
- Flow: it reads `assets/grammars/*.stgx` as built-ins, then `files/stgx_extensions/*.stgx` as imports; every package is validated by `StgxParser.parse` and compiled by `StgxCompiler` into a scope and TextMate JSON; on an id clash the user package replaces a built-in, and every other clash or parse failure lands in the failure list.
- Output: the four query surfaces `allEntries`, `importedGrammars`, `builtInGrammars` and `failedEntries`, plus an extension-to-entry index that lets file lists obtain `iconForExtension`, `tintOfExtension`, `hueOfExtension` and the three-color `colorsOfExtension`. `revision` is a Compose `mutableIntStateOf` bumped at the end of every load, so a file row that reads it recomposes as soon as a newly installed `.stgx` brings its icon. 
- Output (fault tolerance): a bad package never throws, it only records a `StgxFailure` and logs; `isLoaded` lets callers skip duplicate loads.

### `core/text/StgxParser.kt` · 4569 B
- Entry: `StgxRegistry` parses built-in and user packages; the grammar screen re-serializes on export.
- Flow: JSON parsing rejects unknown keys, then validates that the id contains only letters, digits, `-` and `_`, that extensions are non-empty without dots, that rules are non-empty, that the hue is within 0–360 and that `iconTint` is one of 16 file kinds; a rule needs exactly one of `match` or `begin+end`, and child patterns are allowed only on begin/end rules and are validated recursively.
- Output: `StgxGrammar` (icon foreground, background and dark background, id, name, extensions, icon spec, tint, hue, highlight switch, comment config, rule tree, optional scope) with `toJson` for export; `StgxCompiler.compile` turns the rule tree into a TextMate grammar of `name`/`scopeName`/`fileTypes`/`patterns`, defaulting the scope to `source.stgx.ext.<id>`.

### `core/text/StgxIcons.kt` · 3011 B
- Entry: file lists and grammar cards resolving an icon by extension or by spec string.
- Flow: a built-in `ImageVector` table maps terminal, json, description, code, image, video, audio, pdf, font and apk aliases onto Material icons, with Python going through a drawable; any other spec is decoded as a bitmap only when it qualifies as base64 data.
- Output: the three resolvers `vectorOf`, `drawableOf` and `bitmapOf` with `defaultVector` as the fallback; `*OfExtension` and `drawableOfFile` query `StgxRegistry` directly.

### `core/text/StgxIconLoader.kt` · 1246 B
- Entry: called by `StgxIcons.bitmapOf` for non-built-in specs.
- Flow: it checks a 32-entry `LruCache` first; `isBase64Spec` accepts a `data:image/` prefix or a string longer than 64 characters made only of base64 characters; decoded output above 1 MB is dropped and failures are only logged.
- Output: `ImageBitmap?`; both hits and failures are cached so a broken spec is not decoded repeatedly.

## 80.3 Text and Markdown

### `core/text/TextPager.kt` · 5594 B
- Entry: called after `TextEditorViewModel.shouldPage` decides to page, and again for page reads and save reassembly.
- Flow: the charset selects single-byte, UTF-8, UTF-16LE/BE or "newline only" mode, and 64 KB chunks are scanned in order; a page closes near 256 KB at a newline, and past 512 KB without a newline it force-cuts at a position that does not split a multi-byte sequence or surrogate pair; each page records its start, end, first line and line count.
- Flow (I/O): `readPage` seeks and reads one whole page, `decode` decodes with replacement and re-encodes to detect losslessness, and `assemble` writes replacement content per page or copies untouched pages verbatim.
- Output: `pageOfLine` maps a global line number to a page, and `pageable` sends charsets that cannot be paged back to a whole read.

### `core/text/TextEncoding.kt` · 9805 B
- Update: batch-like script files default to ASCII only when their bytes are ASCII; legacy Chinese batch files that decode as GB18030 keep that encoding so their Chinese paths are not corrupted.
- Entry: every decode in the editor and Markdown reader, plus encoding and line-ending conversion on save.
- Flow: `detect` checks the UTF-8/UTF-16 BOMs, then strictly validates UTF-8, then uses the ratio of high bytes and double-byte pairs to rule in or out windows-1252, and finally asks juniversalchardet (falling back to a strict GB2312 decode below 256 bytes).
- Flow (saving): `encode` appends a BOM per charset, `canEncode` tests whether the target encoding can represent the text, and `convertLineEndings` unifies the line separator; `lineEnding` counts CRLF versus lone LF and CR and takes the majority.
- Output: `choices` with 15 selectable encodings and a stable `labelOf`; `looksBinary` uses a BOM exception plus NUL bytes within 8 KB; `detectSample` offers a prefix-safe variant for head-only samples.

### `core/text/EditTracker.kt` · 1403 B
- Entry: called by the view model on load, on text change, on page turns and on save.
- Flow: `reset` records the clean text of the current page, the on-disk format and the page number; `changed` only compares length and content to set the dirty flag; `leave` stores the page's edits when leaving it (removing them when clean), and `enter` restores them and the dirty flag.
- Output: `dirty(format)` combines "current page edited", "other pages edited" and "format differs from disk"; `edits(current)` returns the edit map including the current page, which drives writing only edited pages on a paged save.

### `core/markdown/MarkdownOutline.kt` · 1275 B
- Entry: called by `MarkdownScreen` once the document parses, feeding the outline drawer.
- Flow: it walks only the direct children of the document root, mapping ATX 1–6 and setext 1–2 to levels and skipping every other node; the title is the first non-blank line with leading and trailing `#` removed.
- Output: a `MarkdownHeading(title, level, index)` list where `index` is the child index, used to scroll the list precisely.

### `core/markdown/MarkdownLinks.kt` · 2909 B
- Entry: link taps and image loads inside rendered Markdown.
- Flow: empty strings and unknown schemes are unsupported, a leading `#` is an in-page anchor, and http, https and mailto go to an external app; `file:` and relative paths are joined to the document's folder, with the query string dropped, percent escapes decoded, `.` and `..` normalized, and a trailing fragment preserved.
- Output: the four-state `MarkdownLink` (Web, LocalFile, Anchor, Unsupported); `imagePath` returns a path only for the local-file form so image rendering knows when to load.

### `feature/markdown/MarkdownScreen.kt` · 13749 B
- Entry: `Route.Markdown(path)` from the file openers, the editor's preview button, or another preview; parameters carry the root switch, an edit callback and a local-file open callback.
- Flow: `vm.load(path, rootEnabled, dark)` runs on entry and whenever the theme flips, and the resulting HTML is handed to `PreviewWebView`, which renders it in a WebView instead of a Compose list; the outline drawer keeps the converted heading list, tapping a heading calls `controller.scrollToAnchor("h<line>")`, and the text-size menu drives `settings.textZoom` between 50 % and 200 %.
- Interaction: the WebView client reports every `http`/`https` navigation to `onExternalUrl`, where `MarkdownLinks.resolve` splits web links (external Activity) from local files (existence check, root fallback, `onOpenLocal`); back closes the outline drawer before leaving; the top bar offers outline, text size and edit.
- Output: on failure the screen shows the error plus an "Open in editor" button instead of going blank; the preview keeps its own scroll position through the WebView's `localStorage` keyed by document path.

### `feature/markdown/MarkdownViewModel.kt` · 2869 B
- Entry: obtained by `MarkdownScreen` under the fixed key `markdown`; a path or theme change reloads.
- Flow: on the IO thread it picks `FileAccess` by local readability or root, throws `TooLarge` above 8 MB, otherwise reads the file whole and runs `TextEncoding.decode`, then `MarkdownHtml.render(text, dark)` on the Default dispatcher; before publishing it discards stale requests by comparing paths.
- Output: `MarkdownUiState(path, loading, html, title, outline, error)`; reloading the same path keeps the old HTML so a refresh does not flash blank.

### `core/markdown/MarkdownHtml.kt` · 22919 B
- Entry: `MarkdownViewModel` converts a document, `PreviewWebView` uses its `ASSET_BASE` for the bundled CSS/JS, and `MarkdownLinks.safeUrl` shares the link policy.
- Flow: a line cursor walks the source and emits blocks — fenced code with an optional language class, a leading front-matter block, ATX and setext headings with `id="h<line>"`, thematic breaks, blockquotes (rendered recursively), nested ordered/unordered lists with task checkboxes, tables with alignment, and paragraphs; every block carries `data-source-start`/`data-source-end` so the preview can map an element back to a source line and restore the scroll position.
- Flow (inline): code spans, images, links, autolinks, bold, italic, strikethrough and backslash escapes are rendered by one scanner; HTML is escaped before insertion, and `safeUrl` allows only `#`, relative paths, `http`, `https`, `mailto` and `data`, replacing any other scheme with `https://markdown.invalid/`.
- Output: `Rendered(html, outline, title)` where the HTML is a complete document (`data-theme`, viewport meta, `preview.css` and `preview.js`), the outline drives the drawer and the title fills the top bar.

### `feature/markdown/PreviewWebView.kt` · 13305 B
- Update: HTML main documents load through the `strata.file` URL again (restoring normal rendering); `openPreviewFile` still falls back to root and Shizuku access for the main document and relative resources in restricted directories.
- Entry: both preview screens mount it as an `AndroidView`; a `PreviewController` exposes `scrollToLine`, `scrollToAnchor` and `find`.
- Flow: JavaScript and DOM storage are on, while network loads, file access and content access are off; `shouldInterceptRequest` answers two pseudo hosts — `_assets_` URIs map to `assets/preview/preview.css|preview.js` and `strata.file` URIs map back to the file system via `Uri.encode(path, "/")`, serving only GET and HEAD and returning 405, 403 or 404 otherwise. Relative images therefore resolve against the document folder, and a caller may pass `allowedRoot` to fence a subtree, though the shipped previews leave it open on purpose.
- Flow (modes): Markdown passes `html` plus `baseDir` and loads through `loadDataWithBaseURL`; the HTML screen passes `filePath` plus `baseDir`, and the implementation reads the main document through `openPreviewFile` and loads it as base64 data with the folder URL as base, so WebView still sniffs its meta charset while relative scripts/styles/images resolve against the original folder. `openPreviewFile` falls back from a plain read to root and then Shizuku access, which makes restricted directories work for the main document and its relative resources; when the file cannot be read it falls back to the `strata.file` URL. `shouldOverrideUrlLoading` sends web links to `onExternalUrl` and local files to `onLocalFile`.
- Output: `mimeOf(file)` for resource responses, and `textZoom` applied on every recomposition so the text-size menu works without a reload.

### `feature/markdown/HtmlPreviewScreen.kt` · 5284 B
- Update: the original document path is passed straight to the preview; restricted directories rely on the interceptor privileged fallback instead of a cached main-file copy.
- Entry: `Route.HtmlPreview(path)` pushed by the HTML opener and by local links inside either preview.
- Flow: the file is opened through `MediaFiles.readable` when it is unreadable directly, trying root and then Shizuku, then served by `PreviewWebView` with the original document folder as the base; scripts, styles and images inside the folder work, and links to another `.html` open a new preview while other links follow the same Markdown link policy.
- Output: a top bar with the file name, back and edit; there is no directory restriction, matching the MT behaviour the requirement asked for.

## 80.4 Multi-file editing and paging standard (v2.3.0)

### `feature/editor/EditorWorkspace.kt` · 1500 B
- Entry: `TextEditorScreen` calls `open` when opening a file; the files panel lists the sessions.
- Flow: keeps an `EditorSession` per path (`TextEditorViewModel`, minimized and keep flags); closing releases the ViewModel; leaving the editor removes sessions that are neither minimized nor kept and have no unsaved changes.
- Output: multi-file state that survives screens and supports minimize, keep, switch and close.

### `feature/editor/TextEditorScreen.kt` · 63977 B
- Update: a top-bar "Open files" action opens a left panel listing all sessions with dirty/minimized markers and keep pins; supports switching files, minimizing the current file, closing sessions and opening more files with the built-in picker; switching stashes the current text and restores the target session text.
- Update: `onOpenHex` and preview callbacks receive the active file path; paging follows MT (only files over 20,000,000 characters are paged).

### `feature/hex/HexWorkspace.kt` · 1227 B
- Entry: `HexEditorScreen` calls `open` when opening a file.
- Flow: keeps a `HexEditorViewModel` session per path with minimized/keep flags; closing closes the document then cancels the ViewModel scope.
- Output: multi-file hex sessions that preserve edits, undo history and selection per file.

### `feature/hex/HexEditorScreen.kt` · 37266 B
- Update: a top-bar files action opens a panel to switch, minimize, keep, close sessions and open more files; switching uses the target ViewModel's document state; leaving or discarding removes sessions according to minimized/keep flags.

## 80.5 Second test-round fixes (v2.3.0)

- `feature/editor/TextEditorScreen.kt`: the open-files panel gains a close button and selected-row highlight; switching/minimizing/leaving stores the current text in both the session draft and ViewModel, and disposal only stashes when the editor is still attached, preventing an empty `stash("")` from blanking a restored file; a `LaunchedEffect(activePath)` restores the session draft.
- `feature/hex/HexEditorScreen.kt`: the files panel also gains a close button and selected-row highlight.
- `feature/explorer/ExplorerScreen.kt`: a top-bar text editor button opens an existing editor session or picks a file; the shortcut action now opens a choice dialog.

## 80.6 Third test-round fixes (v2.3.0)

- `feature/editor/TextEditorScreen.kt` and `feature/hex/HexEditorScreen.kt`: selected rows in the open-files panel get horizontal padding so the highlight no longer touches the file name.

## 80.7 Font following (v2.3.0)

- `ui/theme/Theme.kt`: adds `LocalActiveFontFile` to expose the enabled font file path to the editor.
- `feature/editor/CodeEditorView.kt`: editor text and line numbers use the enabled font (falling back to monospace) and update when the font changes.
- `feature/markdown/PreviewWebView.kt`: serves the enabled font file via `strata.preview/_font_/` and injects `@font-face` plus a global font style after page load; the Markdown preview reloads when the font changes.
