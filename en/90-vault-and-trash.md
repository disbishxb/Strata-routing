# 90 · Vault and Recycle Bin

> Scope: `core/vault/`, `core/trash/`, `feature/vault/`, `feature/trash/`.
> The lock screen and biometric entry point are in `10`; the explorer's vault entry is in `20`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 90.1 Vault core

### `core/vault/Vault.kt` · 1437 B
- Entry: `StrataApp.onCreate` calls `Vault.init(filesDir, cacheDir)` to install the process-wide singleton; the explorer and settings reach it through `Vault.ready` / `store` / `connection()` / `root` / `isVault()`.
- Flow: `init` builds a `VaultStore` on `File(filesDir, "vault")`, registers an `onLock` callback that wipes `cacheDir/remote-panes/vault` and wipes it once immediately; `store` throws `IOException` before init; `isVault` checks whether the `RemoteUri` protocol segment is `vault`.
- Output: one `VaultStore`; `connection()` produces an anonymous `RemoteProtocol.VAULT` connection that `RemoteFileSystems.create` maps to `VaultFileSystem`; a lock clears the cached directory so the explorer can drop open remote copies.

### `core/vault/VaultCipher.kt` · 6971 B
- Entry: `VaultStore.write` calls `encrypt`, `openInput` constructs `DecryptingStream`, `saveIndex` / `wrap` call `seal`, and `loadIndex` / `unwrap` call `open`.
- Flow: encryption writes a 64-byte header (`STRAVLT1`, version, chunkLog2, 16-byte file id, 19-byte random prefix), reads in chunks and seals each through `NativeBridge.seal`, building the nonce from prefix, chunk index and last-block flag; `atEnd` probes the final block with mark/reset. The decrypting stream validates magic, version, chunk-size range and id in its init, opens chunk by chunk, and zeroes plaintext and ciphertext buffers on close.
- Output: the write path drops ciphertext straight into a `.part` file; the read path is an `InputStream` that the store wraps so the session key is zeroed on close; the `seal`/`open` nonce layout also serves files, the index and key wrapping.

### `core/vault/VaultFileSystem.kt` · 1442 B
- Entry: `RemoteFileSystems.create` constructs it from `Vault.store` in the `VAULT` branch, and the explorer calls it like any remote storage.
- Flow: `connect` only asserts `store.isUnlocked` and otherwise raises `VaultLockedException`; `list`/`stat`/`mkdir`/`delete`/`rename` forward directly; `download`/`upload` go through the progress-aware `store.read`/`store.write`; `openInput` returns `store.openInput`.
- Output: `entry()` converts `VaultEntry` to `RemoteEntry` (empty root name, zero directory size); `isConnected` follows the unlock state and `close()` is a no-op because the store session owns the lifetime.

### `core/vault/VaultModel.kt` · 1727 B
- Entry: referenced by `VaultStore`, `VaultCipher`, `VaultFileSystem` and `VaultTransfers`.
- Flow: `VaultEntry` is one index record (path, directory flag, blob name, size, timestamps, origin path); `VaultIndexFile` is the JSON root decrypted from `index.bin`; `VaultKeyFile` stores KDF parameters, salt, the password wrap and optional biometric iv/key.
- Output: `VaultLockedException`, `WrongVaultPasswordException` and `VaultDamagedException` carry error semantics to the UI; the internal `Hex` encodes blob names and `isBlobName` lets garbage collection spot orphans.

### `core/vault/VaultStore.kt` · 19305 B
- Entry: constructed by `Vault.init`; `VaultAccess` calls create/unlock/lock/destroy; `VaultFileSystem` and `VaultTransfers` call file operations; the explorer collects `state` and calls `trackOpened`/`saveOpened`/`summary`.
- Flow (create and unlock): `create` generates a 32-byte data key and salt, derives the wrapping key with `NativeBridge.deriveKey`, seals it into `vault.json` through `VaultCipher.seal`, and persists the index via temp file plus rename before switching to `UNLOCKED`; `unlock` range-checks the KDF parameters, unwraps the key, reads `index.bin` then falls back to `index.bin.bak`, and cleans unreferenced blobs afterwards.
- Flow (read and write): `write` mints a random blob name, writes `.part`, renames, updates the in-memory `TreeMap` and calls `saveIndex` inside the synchronized block; an index failure rolls the entry back and deletes the new blob, and the old blob is removed last. `delete`/`rename` mutate memory first and roll back on failure; renaming a folder rewrites every descendant prefix.
- Flow (lock and credentials): `lock` first runs `saveOpened` to write back locally edited copies, clears entries, session and key, switches to `LOCKED`/`NONE` and fires listeners; `changePassword` unwraps the data key with the old password and re-wraps it; `setBiometric`/`clearBiometric` only edit two fields of `vault.json`.
- Output: `state: StateFlow<State>` drives the explorer's vault exit and the settings page; `summary()` reports file/folder/total bytes to settings; `openInput` uses `session === s` as its liveness test, so reads after a lock raise an exception.

### `core/vault/VaultTransfers.kt` · 8501 B
- Entry: the explorer's `runVaultMove` calls `moveIn`, and `restoreFromVault` calls `restore`; both run on IO and return `Flow<OpProgress>` from a `channelFlow`.
- Flow (moving in): it totals source size and file count, computes each target per `Conflict` (skip / overwrite / keep both), recurses over `store.mkdir` and `store.write` (carrying the origin path and modified time), and deletes the source recursively only after everything succeeded.
- Flow (restoring): each top-level path is expanded with `store.tree`; targets prefer `origin`, falling back to `fallback` while preserving the relative path; every file is written as `.part`, renamed, re-stamped with its time and deleted from the vault, and the folder is removed only when its whole subtree is clean.
- Output: progress is emitted at most once per 256 KiB and finishes with `Finished(ok, failed, skipped, created)`; the `vault:/…` or local paths in `created` let the explorer refresh panes and report counts.

## 90.2 Vault UI

### `feature/vault/VaultAccess.kt` · 5828 B
- Entry: the four dialogs in `VaultDialogs` and the vault rows in settings call it; `biometricReady` decides whether the fingerprint entry appears.
- Flow: create/unlock/lock/destroy switch to IO, and password methods zero the `CharArray` in `finally`; `unlockWithBiometric` reads `biometricWrap`, builds a Cipher with the `VaultKeystore` decrypter, authenticates through `DeviceAuth`, recovers the data key with `doFinal` and unlocks; a failed build or damaged data clears the biometric record and Keystore entry.
- Output: an `Outcome` (done / use password / canceled / error) drives the dialog; `MIN_PASSWORD = 6` is the shared lower bound for setup and change-password.

### `feature/vault/VaultDialogs.kt` · 15853 B
- Entry: the explorer opens the setup or unlock dialog based on the situation, and settings opens the change-password and destroy dialogs.
- Flow (create): it validates password length and confirmation locally, creates the vault, plays the lock sound, and when biometrics are ticked enables them and calls `onReady` from that callback.
- Flow (unlock): with a biometric record and an available device it waits for `RESUMED` and prompts automatically; a wrong password maps to a fixed message and the error sound, and success plays the unlock sound.
- Flow (change/destroy): change-password calls `store.changePassword`; destroy verifies with `checkPassword`, then `VaultAccess.destroy()` and the trash sound. All four dialogs disable their buttons while busy and block outside dismissal.

## 90.3 Recycle bin

### `core/trash/RecycleBin.kt` · 7173 B
- Entry: the explorer calls `moveToTrash` on delete and `purgeOlderThan` when settings change; the recycle-bin UI calls `list`/`restore`/`purge`/`empty`.
- Flow (moving in): `ensureDirs` creates the data directories plus `.nomedia`, rejects the bin itself and missing paths, mints a "timestamp + short UUID" id, moves the payload to `files/<id>` and then writes `info/<id>.json`; a failed metadata write moves the payload back and records a failure.
- Flow (restore and purge): restore recreates the parent from the original path, resolves conflicts as skip/keep-both/overwrite, and deletes the metadata on success; permanent deletion removes payload and metadata and calls `PasswordStore.forgetForFile`; auto-clean only touches entries older than the cutoff.
- Output: `list()` returns entries newest-first (orphan metadata is cleaned on the way), `totalSize()` sums sizes; move-in/restore/purge all emit `Flow<OpProgress>`, and `contains()` lets callers test whether a path already lives in the bin.

### `feature/trash/RecycleBinViewModel.kt` · 4406 B
- Entry: built by `RecycleBinScreen` via `viewModel()`, defaulting to the external storage root; `init` calls `load()` immediately.
- Flow: `load` fetches the list on IO and drops selections that no longer exist; selection operations only touch the set; restore/purge/empty all funnel into `run`, which sets an indeterminate task, converts `Running` into a file fraction, and on `Finished` plays the matching sound, joins the message, clears the selection and reloads.
- Output: `RecycleBinUiState` (entries, selection, loading, task, message and derived total size); the screen clears `message` via `consumeMessage()` after showing it.

### `feature/trash/RecycleBinScreen.kt` · 12146 B
- Entry: `AppShell` renders it for `Route.RecycleBin`, passing the back action and a "changed" callback.
- Flow: it loads on entry; the top bar shows the entry count and total size, offering select-all and empty-bin when the list is non-empty; rows toggle selection via `combinedClickable`, their overflow menu offers single restore/delete, and a non-empty selection raises bottom restore/delete buttons. Emptying and permanent deletion first show a confirmation, and only a confirmation reaches the view model.
- Output: when a message arrives it first notifies the explorer to refresh, then shows the snackbar and consumes it; a task overlays `TaskOverlay`; an empty list shows the empty state; each row converts its trash info into a read-only `FileItem` to reuse file-type icons.
