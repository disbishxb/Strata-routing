# Strata Routing and Work-Logic Docs · Overview

## 1. What this documentation set is
- A navigation map for AI and humans: see a file or feature and immediately know where to look and how it behaves from trigger to output.
- It records responsibilities, flows, data flow and dependencies only; it does not copy Kotlin source or cite line numbers.

## 2. Scope
- It documents the current working copy: `app/src/main/java/dev/cluvex/strata/` and `native/`.
- It describes the current code only. There is no version comparison, no baseline and no change history (history belongs in commit messages).
- Unless stated otherwise, paths are relative to `app/src/main/java/dev/cluvex/strata/`; native and build files are relative to the repository root.
- Byte sizes are those of the working copy at the time of this rewrite; after changing code, sync them per the meta-rules in §5.

## 3. Directories and volumes
| File | Covers |
|---|---|
| `00-overview.md` | This file: scope, layout, meta-rules, query commands |
| `01-routing-index.md` | Lookup table of every source file: path, bytes, one-line responsibility |
| `02-work-logic-index.md` | Topic index: which volume and file handles a feature or flow |
| `10-entry-and-shell.md` | `MainActivity`, `StrataApp`, `AppShell`, route stack, drawer, theme, expressive components, i18n entry, app lock/biometrics, UI sounds, drawer-box screen |
| `15-models-and-utils.md` | `core/model`, `core/util`, `core/i18n`, `core/permission`, `core/open` and the open-with dialog, color codec/picker, duotone |
| `20-explorer-screen.md` | `ExplorerScreen`, `ExplorerViewModel`, `ExplorerState` |
| `22-explorer-components.md` | Explorer rows/panes/bottom bar/dialogs/bookmarks/drag-and-drop components |
| `25-browser-tools.md` | Picker, search, compare, export, properties, batch rename, file split, file cipher, bookmark store, checksums |
| `30-filesystem-and-remote.md` | `core/fs`, `core/remote`, remote screen, network tools |
| `40-apk.md` | `core/apk` (parsing, signing, keystores, cloning, install backends) and APK UI |
| `45-apps-keys-resources.md` | App management, signing keys, device control (Dhizuku/app control), ARSC/AXML resource editing, build log |
| `50-settings.md` | All `feature/settings` pages and components |
| `52-data-updates.md` | Settings repository, backup, start folders, password memory, update checks, donation data |
| `60-archive.md` | Archive creation, reading, extraction, editing, split volumes, 7z header encryption |
| `62-dex-and-hex.md` | DEX index/search/decompile/smali tools, hex documents and editor |
| `65-pdf.md` | PDF parsing, writing, merging, encryption and the reader |
| `68-media-and-images.md` | Image/video/audio/font viewers, PNG chunks, NinePatch editor |
| `70-root-and-termux.md` | root, Shizuku, Termux session/runner/projects/languages |
| `72-plugins-and-sharing.md` | Plugin manifest/runtime/install/run, LAN FTP and HTTP sharing |
| `80-editor-and-markdown.md` | Text editor, grammar management, encoding/paging, Markdown viewer |
| `90-vault-and-trash.md` | Vault, recycle bin |
| `95-api-tasks-so.md` | File API, tasks, update history, Base64 and SO editor |
| `A0-native-and-build.md` | `native/`, Gradle build, manifest, resources and AIDL |

## 4. How to look things up
1. "Which file handles feature X": consult `01`.
2. "How does flow Y run": consult `02`, then read the file's entry in the listed volume.
3. "What does file Z do from start to finish": search the corresponding volume for `### \`path\``.
4. Adding, deleting or renaming a file: update `01` first, then the volume; update `02` when topics change.

## 5. Meta-rules
- **M0** New documents may be added and volumes split or merged, as long as each volume keeps a single responsibility.
- **M1** After changing any source file, update that volume's byte size and work logic for the file; sync additions/deletions/renames to `01` and `02`.
- **M2** Byte sizes are always in bytes; verify with `stat -c '%s  %n' <path>` or `find ... -printf '%s\t%p\n'`.
- **M3** Routing answers only "which file handles what"; work logic answers only "how it runs from trigger to output". Do not paste Kotlin source, cite line numbers, or compare against older versions.
- **M4** `01`/`02` are the entry points and volumes are the details; `01` must list every source file, with no unregistered file.
- **M5** Each volume is organized as "scope → submodule sections → per-file entries". Every file entry starts with `### \`path\` · N B` and then describes the full chain as "Entry / Flow / Output". Pure models or very small files may omit the labels, but must still say what they carry and who uses them.

## 6. Volume skeleton

```markdown
# NN · Volume name

> Scope: directories or features this volume covers.
> Meta-rule: after changing source, update this volume's byte sizes (`stat -c '%s %n' <path>`).

## NN.1 Submodule
### `path/File.kt` · 1234 B
- Entry: who calls it, when, or what event triggers it.
- Flow: what it does in order, key branches and other files it calls.
- Output: what is produced, where it is written, which state is consumed by whom.
```

## 7. Common query commands

```bash
# All Kotlin files with byte sizes
find app/src/main/java/dev/cluvex/strata -name '*.kt' -printf '%s\t%p\n' | sort -k2

# Byte size of one file
stat -c '%s  %n' app/src/main/java/dev/cluvex/strata/ui/AppShell.kt

# Find a type/function definition
grep -rn 'object Vault\|class ExplorerViewModel' app/src/main/java/dev/cluvex/strata

# Find callers
grep -rn 'VaultStore' --include='*.kt' app/src/main/java/dev/cluvex/strata

# Resource directories
find app/src/main/res -maxdepth 1 -type d | sort
```

## 8. Relationship to other docs
- `docs/rule/ai-rule.md`, `ai-rule_rCN.md`: development rules; their "documentation sync" section points at this set.
- `docs/release-notes/`: release notes, user- and developer-facing change summaries.
- `docs/stgx/`: topic notes on STGX grammars.
- This set is authoritative for routing and work logic; on conflict with topic notes, the source and this set win.
