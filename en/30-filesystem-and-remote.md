# 30 · Filesystem and Remote

> Scope: `core/fs/`, `core/remote/`, `feature/remote/`, `core/net/`.
> Explorer panes and page wiring are covered in `10` and `20`, the vault filesystem in `90`, remote-connection persistence in `50`.
> Meta-rule: after changing source, update the byte sizes in this volume (`stat -c '%s %n' <path>`).

## 30.1 Local filesystem (core/fs)

### `core/fs/DirectoryLister.kt` · 1596 B
- Entry: assembled by `ExplorerViewModel` at construction; five callbacks cover local listing, the privileged channel, missing-path checks, `/` probing and remote listing.
- Flow and output: a `remote://` path goes straight to the remote callback; a restricted shared folder tries the privileged channel and then falls back to local, failing only when both do. It returns `Listing(items, viaRoot)`, and `viaRoot` decides whether later writes in that pane take the privileged channel.

### `core/fs/DropRules.kt` · 1823 B
- Entry: the drag layer (`FileDrag.kt`) registers drop spots and calls `pick`; `PaneColumn` uses `parentOf` for the level above.
- Flow and output: `verdict` returns MOVE / SAME_FOLDER / INTO_ITSELF and `pick` takes the smallest non-pane spot and only accepts MOVE; it yields a `DropSpot` for highlight and release.

### `core/fs/FileAccess.kt` · 2734 B
- Entry: every local action streams through here; `LocalFileAccess` is the default, root and Shizuku each supply one, and `ExplorerViewModel` picks by path and switch.
- Flow: the interface is only `File` lookup, symlink checks, opening streams, read/write channels and symlink creation; `materialize` first tries a plain `File` and copies into the cache only for restricted folders.
- Output: byte streams and readable copies; `sameProcessAs` compares `isRoot`, which tells `FsUtil.move` whether a rename will do.

### `core/fs/FileBackup.kt` · 4259 B
- Entry: `TextEditorViewModel` calls `beforeSave` before writing, the explorer's restore path calls `restore`, and lists mark backups via `isBackup`.
- Flow: extension-less names, `.txt` and backups themselves are skipped; per settings the copy becomes `<name>.bak` or a timestamped suffix, written through `FileAccess` and keeping the original modification time.
- Output: the backup file or null; `restore` swaps names via a temporary and keeps the current file as the new backup.

### `core/fs/FileOperations.kt` · 11860 B
- Entry: the explorer's create-folder, new-file, rename, delete, copy and move plus time changes and name validation in dialogs all land here.
- Flow: `validateName` rejects blank names, `.`/`..`, `/`, NUL and anything over 255 bytes; under root a delete collapses into one `rm -rf`; copy and move share `transfer`, which totals bytes first and then resolves nesting and conflicts.
- Output: `Flow<OpProgress>` with `Running` (current name, bytes, counts) and `Finished` (ok, failed, skipped, created).

### `core/fs/FsUtil.kt` · 8068 B
- Entry: `FileOperations`, `FileBackup`, `RemoteTransfers` and per-feature copy logic all use this set of plain file helpers.
- Flow: `copyTree` recurses with a 256 KiB buffer, two local channels use `FileChannel.transferTo` so bytes never cross the heap, `move` renames in-process, and symlinks try NIO before `Os.symlink`.
- Output: `uniqueName`/`uniqueSibling` build `name (1).ext`, `isSameOrDescendant` detects nesting, and `exists` counts dangling symlinks.

### `core/fs/Mounts.kt` · 2052 B
- Entry: `ExplorerViewModel` parses `/proc/mounts` and caches it; `ExplorerScreen` uses it to decide whether a system partition can be remounted.
- Flow and output: lines are split into device, mount point, type and options, `mountOf` takes the longest match, and a read-only mount whose type is not fuse/sdcardfs counts as read-only. `canRemountRw` only allows system partitions that are not erofs/squashfs.

### `core/fs/RestrictedDirs.kt` · 922 B
- Entry: `ExplorerViewModel.openPath` blocks `Android/data` and `Android/obb`; sharing and `PaneColumn` also check before acting.
- Flow and output: only those two folders (or paths inside them) match, and `ownAppDirsInRestricted` returns this app's own external folder. The output is a restricted flag plus the app's own listable folder.

### `core/fs/SplitChannel.kt` · 2747 B
- Entry: `ArchiveReader` reads a split archive by joining `name.001`, `name.002`… into one channel.
- Flow and output: parts are found by increasing number until one is missing, each opens a channel and accumulates its offset, and `read` locates the part and stops at its end before moving on. The output is a read-only channel so the extractor sees a single stream.

### `core/fs/TopLevel.kt` · 2476 B
- Entry: the `fallback` of `DirectoryLister` — used when browsing `/` and the local listing fails.
- Flow and output: a fixed name list probes root entries, skipping anything absent that is not a symlink, and unreadable directories are still filled in with size 0. The output is a static listing of `/` so non-root devices still see the top level.

## 30.2 Remote abstraction and protocols (core/remote)

### `core/remote/CryptoProviders.kt` · 484 B
- Entry: called by `SftpFileSystem.connect` before it opens SSH.
- Flow and output: it checks whether BouncyCastle is already registered and replaces the old instance. The output is the algorithm provider SSH needs, and repeat calls are harmless.

### `core/remote/FtpFileSystem.kt` · 7008 B
- Entry: `RemoteFileSystems.create` returns it for FTP/FTPS; FTPS uses explicit TLS.
- Flow: connect sets a 15 s timeout and UTF-8, and a failed login raises an auth error; after FTPS login it sends `PBSZ 0`/`PROT P`, then switches to passive mode and binary transfer.
- Output: `list`/`stat`/`mkdir`/`delete`/`rename`; uploads and downloads report running totals through `onBytes` from counting wrappers.

### `core/remote/LocalRemoteFileSystem.kt` · 4403 B
- Entry: `RemoteFileSystems.create` returns it for a `SAF` connection whose host is an absolute path (or an old Strata tree URI); the remote screen's "add local folder" stores that path.
- Flow: the host is the root, `resolve` normalizes a path and rejects escapes from the root, and list, upload, mkdir, delete and rename all map to `File`.
- Output: the full local-folder implementation; access to restricted folders matches ordinary local access.

### `core/remote/RemoteConnectionRepository.kt` · 1316 B
- Entry: `ExplorerViewModel` and `RemoteViewModel` each create one, so the drawer and the remote screen list storages from it.
- Flow and output: the DataStore (`strata_remotes`) holds one `connections` key and `edit` does the read-modify-write inside a transaction. The output is `Flow<List<RemoteConnection>>` plus save and remove.

### `core/remote/RemoteConnections.kt` · 1217 B
- Entry: the repository's save path and the remote screen's editing actions.
- Flow and output: `upsert` mints a UUID for a blank id, clears the password when saving is off, and replaces or appends by id. The output is the new list, the JSON text and `find` by id.

### `core/remote/RemoteFileSystem.kt` · 2789 B
- Entry: the default factory of `RemoteSessions` and `RemoteViewModel` both get an implementation from `RemoteFileSystems.create`.
- Flow: the interface covers connect/list/stat/streams/mutations plus `newlyTrustedHostKey`; the factory dispatches by protocol to FTP, SFTP, SMB, WebDAV, SAF and the vault; a SAF host that is an absolute path or an old local tree URI goes to `LocalRemoteFileSystem`, otherwise to `SafFileSystem`.
- Output: one interface and four exceptions — auth failure, connect failure, password needed and host-key change.

### `core/remote/RemoteModel.kt` · 2916 B
- Entry: connection editing, storage lists and every protocol implementation share these models.
- Flow and output: `RemoteProtocol` supplies the default ports (21/22/445/80/443) and `displayAddress` renders `ftp://user@host:port`. The output is `RemoteEntry` plus the `RemotePaths` helpers.

### `core/remote/RemoteSessions.kt` · 3205 B
- Entry: built by `ExplorerViewModel`; `lookup` resolves a connection by id (the vault goes through `Vault.connection()`) and `onTrusted` stores a first-seen fingerprint.
- Flow: one session per connection (connection, nullable filesystem, mutex); `use` reuses or creates under the lock, retries once after a dropped-connection error, and raises `RemotePasswordNeededException` when a password is missing.
- Output: serialized session reuse; `unlock`/`trust` disconnect on change, and `forget`/`closeAll` release.

### `core/remote/RemoteTransfers.kt` · 10729 B
- Entry: the explorer's copies, moves, drops and deletes across local and remote all call `transfer`/`delete`.
- Flow: `measure` totals bytes and files first, then each item is uploaded or downloaded; a remote-to-remote move on the same connection renames directly and anything else goes through a temp folder, reporting every 256 KiB.
- Output: `Flow<OpProgress>`; `Place` says whether the target is local or on a connection, and `Source` is decided by a `remote://` path.

### `core/remote/RemoteUri.kt` · 1594 B
- Entry: the explorer, the picker, the vault and `RemoteTransfers` address remote locations with `remote://<connection id>/<path>`.
- Flow and output: `of` validates the id and joins a normalized path, and `parse` takes the first segment as the id. The output is the `isRemote` check and the `name:/path` display text.

### `core/remote/SafFileSystem.kt` · 8988 B
- Entry: `RemoteFileSystems.create` returns it for a non-local `SAF`; `appContext` is injected by `StrataApp.onCreate`.
- Flow: the tree Uri is the root, `connect` queries the root document to prove access and caches path-to-document-id; an upload overwrites an existing file, and a cross-folder rename moves first.
- Output: the full implementation plus the statics `termuxHome`, `label` (document name first) and `release` (drops the grant when a storage is deleted).

### `core/remote/SftpFileSystem.kt` · 6971 B
- Entry: `RemoteFileSystems.create` returns it for SFTP.
- Flow: it installs BouncyCastle and connects with sshj; the host key is checked against a SHA-256 fingerprint — recorded when unknown, otherwise a mismatch raises a host-key-change error — then password auth opens the SFTP client.
- Output: `newlyTrustedHostKey` hands up the first fingerprint; transfers report bytes on a 64 KiB buffer; folder deletes recurse before rmdir.

### `core/remote/SmbFileSystem.kt` · 9830 B
- Entry: `RemoteFileSystems.create` returns it for SMB.
- Flow: connect uses 30/60 s timeouts, anonymous maps to guest and accounts accept `domain\user`; paths split into a share name and an inner path with shares cached; errors are translated to denied, missing and in-use.
- Output: `list`/`stat`/`openInput`/`upload`/`mkdir`/`delete`/`rename`, with renames kept inside one share.

### `core/remote/WebDavFileSystem.kt` · 12891 B
- Entry: `RemoteFileSystems.create` returns it for WebDAV/WebDAVS.
- Flow: it builds an OkHttp client and, when not anonymous, registers cached Basic/Digest auth; HTTPS trusts the system chain first and falls back to the stored SHA-256 pin; once connected it probes the initial path with PROPFIND.
- Output: `list` (depth 1), streaming PUT, MKCOL, MOVE and DELETE; the multistatus parser yields folder markers, sizes and modification times.

## 30.3 Remote screen (feature/remote)

### `feature/remote/RemoteDialogs.kt` · 4101 B
- Entry: `RemoteScreen` shows these two dialogs when a password is missing or the host key changed.
- Flow and output: the password prompt is a plain dialog, while the fingerprint prompt is an expressive dialog with error tone and a sound that lists old and new fingerprints in monospace LTR. Confirming returns the password or trusts the new key.

### `feature/remote/RemoteScreen.kt` · 30357 B
- Entry: created by `AppShell` for `Route.Remote`, reached from the drawer's network entry, with back, open-local-file, locate and the current local folder.
- Flow: without a session it lists connections (tap to connect, SFTP into a terminal, edit, delete); with one it shows breadcrumbs and entries, where a folder navigates and a file downloads to the cache before opening externally.
- Sheets and lifecycle: the editor switches default port and hints per protocol; returning to the foreground calls `checkModified` and offers upload or discard; the `onLocate` parameter is currently unused.
- Output: the full connection-management and single-session browser UI, with the work delegated to `RemoteViewModel`.

### `feature/remote/RemoteViewModel.kt` · 13349 B
- Entry: obtained by `RemoteScreen` through `viewModel()`, one instance per page.
- Flow: `connect` sets `needsPassword` when a password is missing, otherwise builds the implementation on a single-parallelism IO dispatcher and lists the initial path; a new fingerprint is saved back, while a mismatch becomes `hostKeyChange`.
- Open and write back: opening downloads to `cacheDir/remote/<connection id>` and records the stamp and length; edited copies land in `pendingUploads` and upload refreshes the listing.
- Output: `RemoteUiState` (connections, session, busy label, password prompt, pending uploads, host-key change, message) drives the page, and `onCleared` closes the connection.

## 30.4 Network tools (core/net)

All ten tools in this section currently have no caller: apart from references inside the package, nothing in the repository uses them.

### `core/net/DnsLookup.kt` · 1548 B
- Entry: currently no caller.
- Flow and output: `lookup` builds a `SimpleResolver` on IO and sends one query, mapping an address to a reverse name for PTR; the output is the ANSWER `DnsRecord`s.

### `core/net/HttpTool.kt` · 2162 B
- Entry: currently no caller.
- Flow and output: each request builds a non-redirecting client and reads at most 1 MiB with `peekBody`; the output is an `HttpResult` with status, protocol, headers, elapsed time and TLS suite.

### `core/net/IcmpEcho.kt` · 1746 B
- Entry: currently no caller.
- Flow and output: `request` assembles IPv4/IPv6 echo packets, computing the checksum for IPv4 and leaving IPv6 to the kernel; the output is `Reply` and `isEchoReply`, packing only, no socket.

### `core/net/MagicPacket.kt` · 999 B
- Entry: currently no caller.
- Flow and output: `build` emits six `FF` bytes followed by 16 repetitions of the MAC (`parseMac` accepts `:` and `-`); `send` broadcasts over UDP to `255.255.255.255:9`.

### `core/net/Nbns.kt` · 1862 B
- Entry: currently no caller.
- Flow and output: `nodeStatusRequest` builds a node-status query and `parseNodeStatus` skips the header and sections before reading 18-byte records; the output is `NbName(name, suffix, group)`.

### `core/net/PortScanner.kt` · 1363 B
- Entry: currently no caller.
- Flow and output: `scan` runs `Socket.connect` per port behind a semaphore (256 by default) with a 600 ms timeout; the output is `PortResult(port, open, service)`.

### `core/net/ServiceNames.kt` · 1945 B
- Entry: the default scan list and service-name source for `PortScanner`; nothing outside the package uses it.
- Flow and output: it maps seventy-odd common ports to service names; the output is `COMMON_PORTS` and `of(port)`.

### `core/net/Subnet.kt` · 2007 B
- Entry: only `DnsLookup` borrows `ipToInt` to detect IPv4; it has no UI entry of its own.
- Flow and output: dotted-quad and integer converts both ways, `parse` takes `a.b.c.d/len` or a bare address, and `hosts` skips network and broadcast; the output is mask, network, broadcast and the host list.

### `core/net/TlsInspector.kt` · 3540 B
- Entry: currently no caller.
- Flow and output: an all-trusting `SSLContext` handshakes with SNI and the certificate fields are extracted; the output is `TlsReport` (protocol, suite, chain) with SANs, validity and fingerprints — display only, no trust decision.

### `core/net/Whois.kt` · 1369 B
- Entry: currently no caller.
- Flow and output: the lookup starts at `whois.iana.org` and follows `refer` and `whois server` lines for up to three hops with de-duplication; the output is a list of `Hop(server, text)`.

## 30.5 Call relationships
Local actions have one landing point: `ExplorerViewModel` chooses the channel, `FileOperations` only knows `FileAccess`, and `FsUtil` covers cross-channel work. On the remote side `RemoteSessions` holds connections and `RemoteTransfers` moves data, while the `remote://` URI lets the explorer, the picker and the vault share one model.

### `core/fs/LocalStat.kt` · 1230 B
- Entry: called by `FileItem.of` for local access.
- Flow: one `Os.lstat` call obtains the type, size and modification time; symlinks follow with one stat, and failures fall back to the generic `File` path.
- Output: a `FileItem` for directory listings with fewer syscalls per entry.
