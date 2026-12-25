# 95 · 文件 API、任务与 SO 编辑器

> 范围：`core/api/`、`core/elf/`、`core/task/`、`core/text/Base64Tool.kt`、`core/update/UpdateDownloader.kt`、`feature/api/`、`feature/so/`、`feature/update/UpdateHistoryPage.kt`、`feature/update/UpdateHistoryViewModel.kt`、`feature/explorer/components/Base64Dialog.kt`、`feature/settings/ApiPage.kt`。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## 95.1 文件 API 与任务

### `core/api/ApiFileOps.kt` · 11314 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `core/api/ApiPermissionBroker.kt` · 1173 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `core/api/StrataApiProvider.kt` · 4315 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `core/elf/ElfParser.kt` · 10814 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `core/task/TaskNotifier.kt` · 6669 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `core/text/Base64Tool.kt` · 913 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `core/update/UpdateDownloader.kt` · 6801 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `feature/api/ApiPermissionActivity.kt` · 2174 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `feature/explorer/components/Base64Dialog.kt` · 4489 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `feature/settings/ApiPage.kt` · 26031 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `feature/so/SoEditorScreen.kt` · 11928 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `feature/so/SoEditorViewModel.kt` · 2535 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `feature/update/UpdateHistoryPage.kt` · 4787 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。
### `feature/update/UpdateHistoryViewModel.kt` · 1529 B
- 入口：由 `StrataApiProvider`、设置页、文件菜单或对应编辑器界面调用。
- 流程：按本文件职责处理入参、访问文件或网络并更新状态；受限目录先经 `FileAccess` 处理。
- 产出：对应的界面状态、文件结果或通过 ContentProvider 返回的 Bundle。

- 文件 API 的开关与按应用策略保存在 `SettingsRepository` 的 `API_ENABLED`/`API_POLICIES`；`StrataApiProvider` 在每次 `call` 时读取设置，按调用方 UID 对应包名决定询问、允许或拒绝，并在需要询问时启动 `ApiPermissionActivity` 等待用户选择。
- `TaskNotifier` 在 `ExplorerViewModel.runTask` 开始、进度更新与结束时显示/更新/清除通知；通知取消操作经 `TaskCancelReceiver` 调用当前任务的取消回调。

## 95.2 更新历史、Base64 与 SO

- `UpdateHistoryPage` 通过 `UpdateHistoryViewModel` 调用 `UpdateRepository.history` 拉取 GitHub releases，并用 `ReleaseNotes` 展示；`UpdateDownloader` 负责暂停/继续时的 HTTP Range 续传与完成后校验。
- `Base64Tool` 为长按菜单、多选工具栏和 `.base64` 打开流程提供后缀判断与编解码；`Base64Dialog` 以可滚动列表展示每个文件的单行 Base64 文本。
- SO 编辑器由 `ElfParser` 解析 ELF，经 `SoEditorViewModel` 加载；界面仅在布局上仿照 MT 管理器的 SO 编辑器，功能为只读分析。
