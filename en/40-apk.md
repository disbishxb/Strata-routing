# 40 · APK: Parsing, Signing and Install

> Scope: all of `core/apk/` (including `install/`) and `feature/apk/`.
> Open policy and dialog hosting are covered in `10`, the signing orchestration in `20`, install-backend and third-party-installer settings in `50`, and the root/Shizuku plumbing in `70`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 40.1 Parsing and installed apps

### `core/apk/ApkManifestInfo.kt` · 1759 B
- Entry: `ApkDialogViewModel.load` and `ApkInfoScreen` both call `ApkManifestReader(pm).read(path)`.
- Flow: `getPackageArchiveInfo` with `GET_PERMISSIONS`, pointing `sourceDir`/`publicSourceDir` back at the file first so `loadLabel` resolves the label; the version code comes from `longVersionCode` on API 28+.
- Output: `ApkManifestInfo` (package, label, version, the three SDK levels, `debuggable`, `installLocation`, permissions, `splitNames`); null means "not an APK".

### `core/apk/ApkExtractor.kt` · 2625 B
- Entry: `AppsViewModel.extract` calls `ApkExtractor.extract(app, destDir, pattern)` per app when exporting in bulk.
- Flow: `fileName` expands the `{A}`/`{P}`/`{V}`/`{C}` placeholders and strips illegal characters; a single APK is copied, while a split app goes through `bundle`, which writes every part as STORED into one `.apks`; `FsUtil.uniqueSibling` dedupes the target name.

### `core/apk/InstalledApps.kt` · 3332 B
- Entry: the APK dialog's installed/upgradable check, the split installer's version comparison, and the app list.
- Flow: `list(includeSystem)` takes every package with the `0x2000` flag so suspended apps are included, sorted by label; `toInstalled` collects the base APK, `splitSourceDirs`, data directories, UID, first-install and last-update times.
- Output: `InstalledApp`; `apkPaths` joins base and splits, `isSplit` picks the extract/install shape, and `VersionRelation.of` reports not installed/upgrade/same/downgrade.

### `core/apk/InstalledSigners.kt` · 2437 B
- Entry: the signer summary and details in the app list (`AppsViewModel.signerSummary`).
- Flow: on API 28+ it reads `GET_SIGNING_CERTIFICATES` — multiple signers come from `apkContentsSigners`, otherwise the last `signingCertificateHistory` entry is current and the rest are past; older versions use `GET_SIGNATURES`.
- Output: `AppSigners(current, past, multipleSigners)` plus `label` (CN, falling back to O), `shortHash`, `sha256` and `isDebugKey`.

### `core/apk/ProtectionDetector.kt` · 1444 B
- Entry: `ApkDialogViewModel.load` runs `detect(File)` on IO in parallel and shows the result on the dialog's protection row.
- Flow: a marker table matches zip entry names — `libjiagu`, `libDexHelper`, `libSecShell`, `libshell*`, `libmobisec`, `libnesec`, `libAPKProtect` and similar prefixes under `lib/`, plus `assets/ijiami.dat`.
- Output: vendor names deduplicated in table order (360 Jiagu, Bangcle, Ijiami, Tencent Legu and so on); an empty list means "none detected".

### `core/apk/AppIntents.kt` · 1022 B
- Entry: launch, info and uninstall actions in the APK dialog, the install result dialog and the apps screen.
- Flow: `launch` adds `NEW_TASK` to the launch intent and reports success; `details` sends `ACTION_APPLICATION_DETAILS_SETTINGS`, `uninstall` sends `ACTION_DELETE`.

## 40.2 Signatures and keystores

### `core/apk/ApkSignature.kt` · 2319 B
- Entry: the signature model, shared by `ApkSignatureInspector`, `ApkSigning`, the APK dialog and the info screen.
- Flow: `ApkSignature` records `verified`, the five scheme bits v1/v2/v3/v3.1/v4, certificates, errors and warnings; `schemes` lists the ones actually used in order; `toApkCertificate()` pulls subject, issuer, serial, validity and algorithms.
- Output: `Hashing` produces colon-separated fingerprints; `selfSigned` compares subject with issuer and `failure()` is the fallback.

### `core/apk/ApkSignatureInspector.kt` · 977 B
- Entry: the parallel verification in `ApkDialogViewModel.load`, the post-check in `ApkSigning.sign`, and `ApkInfoScreen`.
- Flow: `ApkVerifier.Builder(apk).build().verify()` maps `isVerifiedUsingV1/V2/V3/V31/V4Scheme` bit by bit and stringifies errors and warnings.
- Output: a complete `ApkSignature`; an exception degrades to `failure`, which the UI renders as "signature unreadable".

### `core/apk/ApkSigning.kt` · 2939 B
- Entry: `ExplorerViewModel.signApk` (after the sign dialog is confirmed) and the re-sign step of `cloneAndInstall`.
- Flow: it checks that the input is a file and the output a different path, builds an `ApkSigner.SignerConfig` from `KeyConfig.Jca(key.privateKey)`, toggles v1/v2/v3/v4 per `SignOptions` and forces `setAlignFileSize(true)`.
- Output: the signed APK; when `verify` is on it immediately `inspect`s, throwing `IOException` on failure and logging "Verified with v1 + v2 + v3" on success.

### `core/apk/KeystoreFile.kt` · 7610 B
- Entry: `KeyStoreFactory`, `SavedKeys`, the import-key dialog and the keys page.
- Flow: `detect` sniffs the magic — `0xFEEDFEED` is JKS, `0xCECECECE` reports unsupported JCEKS, `0x30` is PKCS12 and `1`/`2` is BKS; JKS goes through the in-house `JksFormat`, everything else through BouncyCastle's `KeyStore`.
- Flow: `export` writes the three formats back; `fromPk8` parses PKCS#8 first and falls back to encrypted PKCS#8 with a password, while `pk8Pair` pairs `.pk8` with `.x509.pem` by base name.
- Output: `OpenedKeystore` (format, entries, `keyAliases`, `key(alias, keyPassword)`); JKS keys are recovered on demand through `recoverKey`.

### `core/apk/JksFormat.kt` · 8439 B
- Entry: the JKS branch of `KeystoreFile`, bypassing the JCE `KeyStore`.
- Flow: `read` checks the magic and version 1/2, then walks private-key entries (alias, timestamp, protected key DER, chain) and trusted certificates; with a store password it compares `SHA-1(UTF-16 password + "Mighty Aphrodite" + bytes read)` against the trailing digest.
- Flow: `write` reassembles them, wrapping the key with the OID `1.3.6.1.4.1.42.2.17.1.1` protection — a 20-byte salt, a chained SHA-1 XOR keystream and a plaintext digest block.
- Output: `Entry` lists and `privateKey(pkcs8)` (RSA/EC/DSA chosen by OID).

### `core/apk/KeyStoreFactory.kt` · 4077 B
- Entry: `SigningKeys.default`, `SavedKeys`, and the sign dialog's "new key" and "existing keystore" paths.
- Flow: `generate` picks JKS/BKS/PKCS12 by `KeystoreSpec.type` (PKCS12 by default) and persists the `export` bytes; `generateKey` builds a self-signed X509v3 with BouncyCastle, with `notBefore` one day back.
- Output: `SigningKey(privateKey, certificates)`; `load`/`aliases` delegate to `KeystoreFile`, taking the first alias when none is given.

### `core/apk/SigningKeys.kt` · 1148 B
- Entry: every signing path that does not name a key (`defaultSigningKey`, re-sign after cloning).
- Flow: if `files/keystores/default.p12` exists it is `cached`; otherwise a key with CN=`Android` and password `android` is generated and registered; the cache stamp is `length:lastModified`.
- Output: the default `SigningKey`; `remember`/`forget` keep `SavedKeys` in sync.

### `core/apk/SavedKeys.kt` · 3949 B
- Entry: the sign dialog's saved-key list, the keys page, and the save step after importing a key.
- Flow: under `files/keystores` each key is a `<hex>.p12` plus a matching `.crt` and `.name`; `load` opens PKCS12 with alias `key` and password `android`.
- Flow: `save` picks a fresh id and writes the triple; `rename`/`delete` validate the id as pure hex and keep `default` immutable.

## 40.3 Cloning and splits

### `core/apk/ApkCloner.kt` · 10471 B
- Entry: once "clone side by side" is confirmed, `ApkDialogViewModel.cloneAndInstall` calls `ApkCloner.clone`.
- Flow: `validatePackage` only accepts a legal package name of at least two segments; `loadApkFile` is followed by `absolutizeComponents`, which expands `.Foo` and `Foo` component names into absolute classes, then provider `authorities` and own permissions are rebased by prefix and `setPackageName` runs last.
- Flow: `replaceIcon` finds a free name under `mipmap`/`drawable`, writes legacy, foreground and background PNGs, embeds an `anydpi-v26` adaptive icon XML that must share the legacy icon's resource id, and finally refreshes `icon`/`roundIcon`.
- Output: an unsigned APK and `CloneResult` (old/new package, label, icon resource); a failed write deletes the output.

### `core/apk/CloneIcon.kt` · 1646 B
- Entry: produced by `CloneIconRenderer.render`, consumed by `ApkCloner.replaceIcon`.
- Flow: `IconDensity` covers mdpi through xxxhdpi with its scale factor; `CloneIcon` holds legacy, foreground and background maps per density.
- Output: `LEGACY_DP=48`, `LAYER_DP=108`, `VIEWPORT_DP=72`; `edgeColor` averages the border pixels by alpha and falls back to white past half transparency.

### `core/apk/CloneIconRenderer.kt` · 2785 B
- Entry: once a new picture is picked in the clone dialog, `cloneAndInstall` hands its Uri bytes to `decode` and then `render`.
- Flow: `decode` reads the bounds, samples the long edge down to at most 1024 and decodes ARGB_8888; `render` crops to a centred square and emits legacies per density, a 72 dp viewport foreground inside a 108 dp layer, and a solid background.

### `core/apk/SplitBundle.kt` · 5862 B
- Entry: `SplitInstallViewModel.load` parses the bundle and `SplitBundles.select` seeds the default selection.
- Flow: `read` lists `.apk` and `.obb` entries and `kindOf` classifies them as Base, Abi, Density, Language or Feature; `readBaseInfo` parses the base manifest in memory and reads package, version and minSdk through apksig's `ApkUtils`.
- Flow: `select` takes the first matching ABI, the nearest density not below the device dpi and the system-language subset (with `en` as fallback), always keeping Base and Feature.
- Output: `SplitBundle`, `BaseInfo`, `DeviceConfig`; `obbTarget` only accepts entries under `Android/obb/` with no `..`.

## 40.4 Install backends

### `core/apk/install/InstallBackend.kt` · 4096 B
- Entry: `InstallAccess.probe()` runs before every install; `policyOf(settings)` folds the three privileged-install switches and `installPriority` into a policy.
- Flow: `InstallPolicy.resolve` walks the enabled backends in priority order and returns the first `available` one, falling back to `Session`; `PRIVILEGED_BACKENDS` sets the default order root → Shizuku → Dhizuku.
- Flow: `probe` reads `RootManager.isGranted`, `ShizukuManager.isReady` and `DhizukuBridge.isReady` and attaches a reason to every unavailable entry.
- Output: the `BackendAvailability` map and `ThirdPartyInstaller`; when its `active` is true the third party takes over.

### `core/apk/install/ApkInstaller.kt` · 15754 B
- Entry: `ApkDialogViewModel.runInstall` and `SplitInstallViewModel.install` probe backends and call `install(parts, packageName, backend, allowDowngrade)`, or `installByPolicy` directly.
- Flow: the Root branch materialises each `ApkSource` into `cache/install`, stages it through `PmInstall.stage` to `/data/local/tmp/strata-install-*`, then runs `install-create -r -t -g --bypass-low-target-sdk-block [-d]`, per-part `install-write` and `install-commit`, clearing the staging folder in `finally`.
- Flow: the Session branch builds `SessionParams(MODE_FULL_INSTALL)` (`INSTALL_REASON_USER` on 26+, `USER_ACTION_NOT_REQUIRED` on 31+, `PACKAGE_SOURCE_LOCAL_FILE` on 33+), writes each part with `openWrite`, commits and waits on `InstallEvents`.
- Flow: the Dhizuku branch uses Ackpine's `createSession(uri){ dhizuku() }` and `await()`, submitting only the first part; the third-party branch copies that part into `cache/thirdparty` and fires `ACTION_VIEW` at the chosen package through `FileProvider`.

### `core/apk/install/PmInstall.kt` · 2457 B
- Entry: the Root and Shizuku shell paths of `ApkInstaller`.
- Flow: `create` builds `pm install-create -r -t -g --bypass-low-target-sdk-block`, adding `-d` for downgrades and `-S` for the total size; `write` emits one `install-write` per part with every path passed through `RootCommands.quote`.
- Flow: `stage` builds a compound `mkdir`+`chmod`+`cp` command marked by `strata-staged`; `unstage` only deletes folders carrying the `strata-install-` prefix and no `..`.

### `core/apk/install/InstallResult.kt` · 4466 B
- Entry: three install paths and `PmInstall` output all land here for judging.
- Flow: `fromSession` maps `PackageInstaller` status codes and classifies first by any `INSTALL_*FAILED_*` code in the message; `fromPm` treats a line starting with `Success` as success.
- Flow: `classify` covers downgrade, signature conflict, SDK bounds, ABI mismatch, unsigned, test-only, storage, package conflicts, blocking and timeout, with remaining parse failures landing on invalid.
- Output: `Success`, `Failure(reason, detail)` and `ThirdPartyDispatched`.

### `core/apk/install/InstallResultReceiver.kt` · 2186 B
- Entry: the `PendingIntent` that `ApkInstaller.statusReceiver` creates per session, action `dev.cluvex.strata.action.INSTALL_STATUS`.
- Flow: `STATUS_PENDING_USER_ACTION` pulls `EXTRA_INTENT` and launches the system confirmation with `NEW_TASK`, emitting `BLOCKED` when it is missing or fails; every other status goes to `InstallStatus.fromSession`.
- Output: `InstallEvents.events` (replay 16), which `installWithSystem` awaits with `first { sessionId }`.

## 40.5 APK UI

### `feature/apk/ApkDialog.kt` · 30484 B
- Entry: `AppShell` shows `ApkDialog(path, policy, actions)` on `OpenDialog.Apk`; `policy` is composed from root mode, install-with-root and verify-before-install, and `ApkDialogActions` callbacks all take (readable path, original path).
- Flow: `LaunchedEffect(path)` loads and `LifecycleResumeEffect` refreshes the installed app on return; the body lists package, version, size, SDK, signature, protection, the installed version and jumpable paths.
- Flow: the "functions" menu offers clone, sign, app info, DEX tools and icon extraction, plus launch/info/uninstall once installed; the main button switches between install, update and reinstall by `VersionRelation`; results go to `InstallResultDialog`, which offers a downgrade retry when `viaRoot`.
- Output: `CloneApkDialog` (suggesting `package.clone` and picking the picture through `rememberStrataPicker`) and `BuildDialog`; tapping or long-pressing the icon opens a PNG / WEBP / ZIP export menu, and the functions menu's icon extraction saves PNG by default.

### `core/apk/ApkIconExtractor.kt` · 3512 B
- Entry: called first by `ApkDialogViewModel.loadIcon`, falling back to system `loadIcon` only on failure.
- Flow: reads the `applicationInfo.icon` resource id through `PackageManager.getPackageArchiveInfo`, resolves each configuration's file path for that resource with `ArscDocument` over the APK's `resources.arsc`, filters png/webp/jpg files, sorts by density (xxxhdpi down to ldpi), and reads and decodes them from the zip.
- Output: the original bitmap packaged in the APK (without system rounding/masking), used for the dialog display and for PNG/WEBP export; `writeIconZip` packs every original icon image (all densities) from the APK into a ZIP, falling back to a PNG bitmap when none are found.

### `feature/apk/ApkDialogViewModel.kt` · 16349 B
- Entry: `ApkDialog` and `SplitInstallDialog` share its `ApkDialogState` and `InstallPhase`.
- Flow: `load` checks readability first and, when unreadable, materialises through `RootManager.access()` (falling back to `ShizukuManager.access()`)/`LocalFileAccess` into `cache/apk_view`, cleaning up in `onCleared`; manifest and icon load together (the icon first comes from `ApkIconExtractor.rawIcon` reading the original bitmap inside the APK, falling back to system `loadIcon`), verification goes to `async(Default)` and protection detection runs on IO.
- Flow: `extractIcon` writes PNG or WEBP (lossless WEBP on Android 11+) beside the APK, falling back to Downloads when the folder is not writable, using a unique sibling name; the ZIP option calls `ApkIconExtractor.writeIconZip` and falls back to a PNG bitmap if the archive contains no icon images.
- Flow: `install` verifies first when `verifyFirst` is set and the call is not forced, moving to `NeedsSignature` on failure; `runInstall` renames `.apk.1` copies, hands over to the third-party installer when active, and otherwise resolves a backend through `probe()` + `policyOf`.
- Flow: `cloneAndInstall` drives `runBuild` through seven steps (read, rename, rebase, icon, write, sign, verify), installs from `cache/clones` and keeps a `<name>-clone.apk`.

### `feature/apk/ApkInfoScreen.kt` · 11290 B
- Entry: `AppShell`'s `Route.ApkInfo(path, originalPath)`, reached from the dialog's app info and from the archive and DEX pages.
- Flow: `produceState` loads manifest, `inspect` result, icon and length once on IO; the body is a manifest card (version/size/SDK/install location/`debuggable`/splits), a signature card (state, scheme chips, certificate subject, issuer, validity, copyable fingerprints) and a permissions card.
- Output: a read-only info page; the "sign APK" button hands the path back to `actions.signApk`.

### `feature/apk/SignApkDialog.kt` · 13428 B
- Entry: `AppShell`'s `OpenDialog.SignApk` (from the APK dialog, the info screen, the archive and DEX pages), returning to `ExplorerViewModel.signApk` on confirm.
- Flow: four modes — `QUICK` uses the default key, `SAVED` lists non-default `SavedKeys`, `CUSTOM` takes CN/alias/password and can also save a JKS, `KEYSTORE` takes path/store password/alias/key password; `PasswordStore` remembers store passwords and `keystoreType` guesses the format from the extension.
- Output: one of four `SignRequest` types plus `SignOptions`; types carrying passwords implement `wipe()` to clear the `CharArray`s, and the UI only exposes v1/v2/v3 toggles.

### `feature/apk/SplitInstallDialog.kt` · 13726 B
- Entry: `AppShell`'s `OpenDialog.SplitInstall` (when `Opener.SPLIT_APK_INSTALLER` matches), given `policy` and `onView`.
- Flow: `BasicAlertDialog` shows package and version, then every split — `SplitRow` labels each as ABI/density/language/Feature with its size, Base cannot be unchecked and everything is disabled while busy; a `.obb` note appears when the bundle carries them.
- Output: success shows the split count and copied OBBs with a launch action, failure offers uninstall for signature conflicts and downgrades, and a third-party hand-off says so.

### `feature/apk/SplitInstallViewModel.kt` · 7810 B
- Entry: `SplitInstallDialog`'s `load(path)`, `toggle(entry)` and `install(policy)`.
- Flow: `load` runs `SplitBundles.read` + `readBaseInfo` + `InstalledApps.find` on IO and seeds the selection from `deviceConfig()` (ABIs, densityDpi, system languages); a missing base becomes an error.
- Flow: `install` orders the selected splits base-first as `ApkSource.BundleEntry` values, hands the whole bundle to `installBundleWithThirdParty` when the third party is active, otherwise probes a backend for `ApkInstaller`, then copies OBBs via `obbTarget`.

## 40.6 Ownership note
`InstallPolicy` exists twice: the backend policy in `InstallBackend.kt` decides which backend is used, while the one in `ApkDialogViewModel.kt` only carries UI settings and is passed through. `KeystoreFile`, `SavedKeys` and `JksFormat` are shared with `feature/keys/`, and the callers of `ApkExtractor` and `InstalledSigners` live in `feature/apps/`.
