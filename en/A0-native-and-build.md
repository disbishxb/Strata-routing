# A0 · Native and Build Resources

> Scope: `native/`, the Gradle configuration at the repository root and in `app`, `AndroidManifest.xml`, `res/`, `assets/`, `aidl/`, `jniLibs/`, `.github/workflows/build.yml`, `.github/scripts/`; the Kotlin side of `core/nativebridge/` is also covered here.
> Meta-rule: after changing source or resources, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## A0.1 Rust native core

### `native/src/lib.rs` · 14677 B
- Entry: the Java `external` methods of `core/nativebridge/NativeBridge` call in over JNI; the library is `strata_native` (cdylib).
- Flow: declares the `crypt`, `hexio`, `pdfium` and `rar` modules; implements version query, file hashing (CRC32/MD5/SHA-1/SHA-256, streamed), file size, range reads, forward/backward byte search and range writes; encryption delegates to `crypt` and RAR to `rar`.
- Output: 12 `Java_dev_cluvex_strata_core_nativebridge_NativeBridge_*` symbols; on failure it returns null / -1 or throws a Java exception.

### `native/src/crypt.rs` · 6177 B
- Entry: `encDeriveKey`, `encSeal` and `encOpen` in `lib.rs`.
- Flow: `derive_key` runs Argon2id (v0x13) for a 32-byte key and bounds the salt length and m/t/p costs; `seal` / `open` use XChaCha20-Poly1305 (24-byte nonce, 16-byte tag) with optional AAD; key copies are zeroed after use.
- Output: `CryptError::BadParams/BadLength/Auth` surface as JNI failures; tests cover the libsodium test vectors and tamper detection.

### `native/src/hexio.rs` · 8388 B
- Entry: the size, range-read, search and range-write calls from `lib.rs`.
- Flow: `read_range` reads by offset and length, truncated at end of file; `index_of` / `last_index_of` search with `memmem` over 1 MiB chunks while keeping a `pattern-1` overlap so matches are not missed across boundaries; `write_bytes` opens read-write and writes at an offset.
- Output: low-level I/O for the hex editor and on-demand reads; errors use `io::Result`.

### `native/src/rar.rs` · 12473 B
- Entry: `rarList` / `rarExtract` in `lib.rs`, backing RAR browsing and extraction in Kotlin.
- Flow: opens an archive with `unrar_sys` and registers callbacks: a password request is filled from a C string into wide chars, volume changes are acknowledged, and data callbacks stream bytes into a `Sink` (`begin`/`data`/`end`); a global `Mutex` serializes unrar calls; `list` returns entry headers (name, flags, size, packed size, time, CRC) and `extract` streams through the sink.
- Output: directory/link flags, cancel code 100, sink error 101, path error 102; the Kotlin `RarSink` implementation writes files or cancels.

### `native/src/pdfium.rs` · 36403 B
- Entry: the JNI methods of `core/pdf/view/Pdfium`.
- Flow: declares pdfium's C ABI structs for library config, file access, matrix, pause and form handling; opens by path or file descriptor and caches document and page handles; exposes page sizes, rendering into a byte buffer, page transforms, text, links, outline, page labels and metadata, with an atomic flag for cancellation.
- Output: 13 `Java_dev_cluvex_strata_core_pdf_view_Pdfium_*` symbols; handles are released on close and render results return as Java arrays/buffers.

### `native/build.rs` · 498 B
- Entry: runs during the cargo build.
- Flow: only on Android targets it writes an empty `libpthread.a` into `OUT_DIR`, adds the link search path and links `c++_static` and `c++abi` (needed by unrar/pdfium).
- Output: working link flags for the Android cross-build; no-op on other platforms.

### `native/Cargo.toml` · 682 B
- Entry: read by cargo.
- Flow: package `strata_native`, `cdylib`; dependencies `jni`, `memchr`, `crc32fast`, `md-5`, `sha1`, `sha2`, `argon2`, `chacha20poly1305`, `zeroize`, `unrar_sys` (pinned 0.5.8), `libc`; release profile uses `opt-level="z"`, LTO, one codegen unit, strip and panic=abort.
- Output: a size-first native build configuration.

### `native/Cargo.lock` · 16088 B
- Entry: read by cargo when resolving dependencies.
- Flow: pins the exact versions of the dependencies above and their transitive graph.
- Output: a reproducible native dependency graph.

### `native/build.sh` · 694 B
- Entry: run manually by a developer or by CI.
- Flow: when `ANDROID_NDK_HOME` is unset it picks the newest NDK under `ANDROID_HOME`/`ANDROID_SDK_ROOT`; sets `_POSIX_C_SOURCE` for the three targets; cross-compiles for arm64-v8a, armeabi-v7a and x86_64 with `cargo ndk`, outputting to `app/src/main/jniLibs`.
- Output: one `libstrata_native.so` per ABI.

### `native/fetch-pdfium.sh` · 1933 B
- Entry: first build or the CI preparation step.
- Flow: downloads the pinned pdfium-binaries release for Android arm64/arm/x64 and Linux x64, verifies each SHA-256, then unpacks; Android libraries go into the matching `jniLibs` ABI, the Linux library into `native/third_party/pdfium/linux-x64` for JVM tests, and licenses into `native/third_party/pdfium` and `assets/licenses/pdfium`.
- Output: the prebuilt `libpdfium.so` files plus license files.

## A0.2 The Kotlin/native bridge

### `core/nativebridge/NativeBridge.kt` · 4180 B
- Entry: checksums, hex editing, vault encryption, RAR browsing and similar features call it.
- Flow: `ensureLoaded` lazily loads `strata_native` and sets `available=false` on failure; it wraps version, hashing, size, range read/write, forward/backward search, Argon2 derivation, seal/open and RAR list/extract; `find` / `findLast` / `seal` / `open` throw a localized exception when the library is missing, while the rest return null/false.
- Output: the single JNI facade for the app; the `HashAlgo` enum passes algorithm codes to native code.

### `core/nativebridge/RarSink.kt` · 210 B
- Entry: the callback receiver of `NativeBridge.rarStream`.
- Flow: `begin(name, size, flags)` decides whether to accept an entry, `write(buffer, length)` receives streamed data, and `end(ok)` finishes.
- Output: connects native RAR extraction to Kotlin's file writing or cancellation.

## A0.3 Gradle and build configuration

### `build.gradle.kts` · 176 B
- Entry: the Gradle root project.
- Flow: only declares the Android application, Kotlin Compose and Kotlin serialization plugins with `apply false`.
- Output: the shared plugin version entry for submodules.

### `settings.gradle.kts` · 734 B
- Entry: Gradle initialization.
- Flow: restricts plugin repositories to google (group-filtered), mavenCentral and gradlePluginPortal; enables the foojay toolchain resolver; restricts dependency repositories to google, mavenCentral and jitpack (libsu only); names the root project `Strata` and includes only `:app`.
- Output: the module and repository layout.

### `gradle.properties` · 402 B
- Entry: read by Gradle and the Android plugin.
- Flow: sets JVM args, configuration and build caching, AndroidX, non-transitive R classes, R8 full mode and the Kotlin code style, and suppresses experimental project-option warnings with `android.sync.suppressAgpWarnings=UNSUPPORTED_PROJECT_OPTION_USE`; `strata.versionName` / `strata.versionCode` are read by `app/build.gradle.kts`. Local-only overrides such as `android.aapt2FromMavenOverride` or JDK paths are not part of this file; the CI step strips them if a local checkout has added them.
- Output: build behavior and the version source.

### `local.properties` · 26 B
- Entry: read by the Android Gradle plugin.
- Flow: only writes `sdk.dir` pointing at the local Android SDK.
- Output: the local SDK path (not meant for version control).

### `app/build.gradle.kts` · 10649 B
- Entry: builds the `app` module.
- Flow: sets `namespace` / `applicationId` to `dev.cluvex.strata`, `compileSdk 37`, `minSdk 24`, `targetSdk 36`, with versions from gradle.properties; when `keystore.properties` exists it creates the release signing config (otherwise release falls back to debug signing); defines debug, release (minified, resources shrunk) and minified build types; ABI splits depend on `strata.splitApks`; Java 17 plus desugaring; enables Compose, BuildConfig and AIDL; sets packaging excludes; registers `cargoHostBuild` so JVM tests build the host native library and pass `java.library.path` and the pdfium path; finally declares Compose, Coil, SMB/SFTP/FTP/WebDAV, media playback including FFmpegKit full, jadx/smali/apksig, BouncyCastle, the editor, libsu/Shizuku/Dhizuku/Ackpine and other dependencies.
- Output: APK build, signing, splits, tests and the dependency set.

### `gradle/libs.versions.toml` · 10964 B
- Entry: the Gradle version catalog.
- Flow: centrally declares AGP, Kotlin, the Compose BOM/Material3 Expressive, AndroidX, coroutines, serialization, Coil, compression and network libraries, Media3, FFmpegKit full, apksig/BouncyCastle, the Sora editor, jadx/smali, libsu/Shizuku and their versions and coordinates.
- Output: the shared dependency version source for all modules.

### `app/proguard-rules.pro` · 3284 B
- Entry: R8 for release/minified builds.
- Flow: silences missing-class warnings from third-party libraries; keeps serialization companions and serializers; keeps the libsu root service, the 7z coder map, apksig, BouncyCastle, jadx plugins, smali, dex2jar and other reflection entry points.
- Output: classes that still work after obfuscation.

### `app/proguard-minified-test.pro` · 373 B
- Entry: the `minified` test build.
- Flow: adds test-only keep rules on top of the production rules.
- Output: an installable package for verifying obfuscated builds.

## A0.4 Manifest and components

### `AndroidManifest.xml` · 14960 B
- Quick transfer uses a non-exported dataSync foreground service.
- Entry: install-time and system component resolution.
- Flow: declares storage, media-read, package install/uninstall, query-all-packages, network and Wi-Fi state, foreground services (specialUse / mediaPlayback), notifications, vibrate, wake lock, Termux command, component enable/force-stop/suspend-app and installed-app permissions; `queries` lists Termux, plugin file intents and text processing; `application` uses `StrataApp`, enables the large heap, RTL, the locale list, back callbacks and the modern theme, and keeps the legacy external-storage flag.
- Aliases: `OpenFileActivity` (label "Locate file") handles `VIEW`/`EDIT`/`SEND`/`SEND_MULTIPLE`; `ImageViewerActivity`, `VideoPlayerActivity`, `MusicPlayerActivity`, `TextEditorActivity`, `MarkdownPreviewActivity` and `PdfViewerActivity` register per-MIME open handlers so the system resolver groups them with the locate entry into a dropdown.
- Components: `MainActivity` handles LAUNCHER; external file entry points live in the activity aliases above; `PickerActivity` is not exported; `ApiPermissionActivity` is not exported, excludes itself from recents and sets an empty task affinity so its fallback card does not join the caller's task; `PlaybackService` is exported as a media session service; `ShareService` is an exported specialUse foreground service with a purpose property; the install-result and Termux-result receivers are registered; three providers are declared — Shizuku, plugin share and FileProvider — each with its own permission and authority.
- Output: the app's permission surface, entry points and exposed components.

### `app/src/main/aidl/dev/cluvex/strata/core/shizuku/IShizukuFileService.aidl` · 179 B
- Entry: the cross-process interface of the Shizuku file service.
- Flow: declares the method signatures the file service exposes to clients.
- Output: generated Stub/Proxy used by `ShizukuFsService` and its callers.

## A0.5 Resource and asset index

### `app/src/main/res/` · see the directories
- `values/`: 20 XML files — 17 string files (common, explorer, files, apk, pdf, editor, grammar, network, security, settings, export, format, model, devtools, ffmpeg and so on) plus `colors.xml`, `colors_python.xml` and `themes.xml`.
- `values-zh-rCN/`, `values-ru/`, `values-fa/`, `values-ja/`: 17 string files each, including `strings_ffmpeg.xml`, matching the default locale item by item.
- `values-night/`: 2 files for the dark palette.
- `xml/`: `backup_rules.xml`, `data_extraction_rules.xml`, `file_paths.xml`, `locales_config.xml` (en/fa/ru/zh-CN/ja), `network_security_config.xml` (cleartext allowed for LAN services) and `plugin_share_paths.xml`.
- `drawable/`: 4 vectors — launcher foreground/monochrome, Python icon and share notification icon; `drawable-nodpi/`: 6 illustrations (welcome, empty folder, empty bin, unknown, warning, donation QR); `mipmap-anydpi-v26/`: 2 adaptive icons; `raw/`: 11 UI sound ogg files.
- Output: the source of all copy, colors, themes, icons, illustrations, sounds and XML config.

### `app/src/main/assets/` · 186 files
- `textmate/`: 40 language directories and 104 TextMate grammar/language-configuration files (including themes), loaded by the editor for syntax highlighting.
- `mtsx/`: 52 `.mtsx` grammar files; `preview/`: `preview.css` and `preview.js`.
- `licenses/`: 24 files, including the pdfium and R8 license trees plus the Aircompressor LICENSE/NOTICE for the GSHZ-bundled Zstd codec.
- `github_contributors.json` and `github_contributors/avatars/`: the About-page contributor roster and 3 local avatars.
- Output: runtime-readable grammar definitions and license notices.

### `app/src/main/jniLibs/` · 6 .so files
- One `libstrata_native.so` and one `libpdfium.so` per ABI (arm64-v8a, armeabi-v7a, x86_64).
- Output: the native libraries packaged into the APK.

## A0.6 CI build

### `.github/scripts/update_contributors.py` · 6540 B
- Entry: the workflow's "Refresh contributors roster, counts and avatars" step runs it before Gradle.
- Flow: requests the repository contributors API and default-branch commit list with `GITHUB_TOKEN`/`GH_TOKEN` (default repo `disbishxb/Strata`), drops bot accounts, recounts each contributor's contributions from the commit list and adds any missing contributors, sorts by contribution count, fetches profiles and 160 px avatars for up to 100 contributors, retries 403/429/5xx errors, and rewrites `app/src/main/assets/github_contributors.json` plus `github_contributors/avatars/`.
- Output: refreshed roster assets in the build workspace (not committed); an empty API response keeps the existing assets.

### `.github/workflows/build.yml` · 5317 B
- Entry: triggered only by pushes to `main` or `v*` tags (no workflow_dispatch or pull_request trigger); concurrency cancels an in-progress non-tag run for the same ref.
- Flow: checks out, refreshes the contributor roster, counts and avatars, tunes Gradle properties, installs JDK 17 with Gradle caching, Rust with the three Android targets plus cargo-ndk, fetches PDFium and builds the native core; non-tag pushes build and upload the debug APK; tag pushes restore `release.jks` and `keystore.properties` from secrets, verify the tag equals `v${strata.versionName}`, run `:app:assembleRelease -Pstrata.splitApks=true`, copy the four APKs (arm64-v8a, armeabi-v7a, x86_64, universal) to `dist/Strata-v{version}-{abi}.apk`, write `SHA256SUMS.md`, upload the release artifact plus mapping, and create or update the GitHub release with title `Strata v...` and notes from `docs/release-notes/{version}/RELEASE_NOTES.md`; signing files are removed at the end in all cases.
- Output: a debug APK on main pushes; on tags, signed release APKs, a checksum list and a published GitHub release.
