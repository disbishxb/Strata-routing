# Strata 路由与工作逻辑文档 · 总说明

## 1. 这套文档是什么
- 给 AI 和人用的导航图：看到某个文件或功能，立刻知道去哪个文件找、它从触发到产出按什么顺序运作。
- 只写职责、流程、数据流和依赖；不复制 Kotlin 源码，不写行号。

## 2. 适用范围
- 描述的对象是当前工作副本：`app/src/main/java/dev/cluvex/strata/` 与 `native/`。
- 只描述当前代码，不做版本对比，不写基线，不记录变更历史（变更历史归提交信息）。
- 除非另注，文档中的路径都相对 `app/src/main/java/dev/cluvex/strata/`；原生与构建文件相对仓库根目录。
- 字节数取自本次重写时的工作副本；改代码后按 §5 的元规则同步。

## 3. 目录与各册
| 文件 | 覆盖范围 |
|---|---|
| `00-overview.md` | 本文件：适用范围、目录、元规则、查询命令 |
| `01-routing-index.md` | 全部源码文件的查找表：路径、字节、一句话职责 |
| `02-work-logic-index.md` | 按主题索引：某个功能或流程去哪一册、哪个文件 |
| `10-entry-and-shell.md` | `MainActivity`、`StrataApp`、`AppShell`、路由栈、抽屉、主题、表现力组件、i18n 入口、应用锁/生物识别、界面音效、抽屉盒屏幕 |
| `15-models-and-utils.md` | `core/model`、`core/util`、`core/i18n`、`core/permission`、`core/open` 与打开方式弹窗、颜色编解码与取色器、双色调 |
| `20-explorer-screen.md` | `ExplorerScreen`、`ExplorerViewModel`、`ExplorerState` |
| `22-explorer-components.md` | 浏览器的行/栏/底栏/对话框/书签/拖拽等组件 |
| `25-browser-tools.md` | 选取器、搜索、比较、导出、属性、批量重命名、文件分割、加密文件、书签存储、校验和 |
| `30-filesystem-and-remote.md` | `core/fs`、`core/remote`、远程屏、网络工具 |
| `40-apk.md` | `core/apk`（解析、签名、密钥库、克隆、安装后端）与 APK 相关 UI |
| `45-apps-keys-resources.md` | 应用管理、签名密钥、设备控制（Dhizuku/应用控制）、ARSC/AXML 资源编辑、构建日志 |
| `50-settings.md` | `feature/settings` 全部设置页与组件 |
| `52-data-updates.md` | 设置仓库、备份、启动目录、密码记忆、更新检查与捐赠数据 |
| `60-archive.md` | 归档创建、读取、解压、编辑、分卷、7z 头加密 |
| `62-dex-and-hex.md` | DEX 索引/搜索/反编译/smali 工具，十六进制文档与编辑器 |
| `65-pdf.md` | PDF 解析、写入、合并、加密与阅读器 |
| `68-media-and-images.md` | 图片/视频/音频/字体查看、PNG 块、NinePatch 编辑 |
| `70-root-and-termux.md` | root、Shizuku、Termux 会话/运行器/项目/语言 |
| `72-plugins-and-sharing.md` | 插件清单/运行时/安装/运行，局域网 FTP 与 HTTP 分享 |
| `80-editor-and-markdown.md` | 文本编辑器、语法管理、编码/分页、Markdown 查看 |
| `90-vault-and-trash.md` | 保险库、回收站 |
| `95-api-tasks-so.md` | 文件 API、任务通知、更新历史、Base64 与 SO 编辑器 |
| `A0-native-and-build.md` | `native/`、Gradle 构建、Manifest、资源与 AIDL |

## 4. 怎么查
1. 找“哪个文件管某功能”：查 `01`。
2. 找“某条流程怎么走”：查 `02`，再按册内小节读对应文件。
3. 看“某文件从头到尾做什么”：在对应册里搜 `### \`路径\``。
4. 新增、删除或重命名文件：先改 `01`，再补对应册；主题变化同步 `02`。

## 5. 元规则
- **M0** 可以新增文档、拆分或合并分册、调整章节；拆分时保持每册职责单一。
- **M1** 改任何源文件后，更新对应册的字节数与该文件的工作逻辑；新增/删除/重命名同步到 `01` 和 `02`。
- **M2** 字节数一律用 byte；可用 `stat -c '%s  %n' <path>` 或 `find ... -printf '%s\t%p\n'` 核对。
- **M3** 路由只答“哪个文件管什么”；工作逻辑只答“从触发到产出怎样运作”；不贴 Kotlin 源码，不写行号，不写与旧版本的比较。
- **M4** `01`/`02` 是入口，分册是细节；`01` 覆盖所有文件，不允许有未登记的源码文件。
- **M5** 每册按“范围 → 子模块小节 → 逐文件条目”组织；每个文件条目先给 `### \`路径\` · 字节 B`，再用“入口 / 流程 / 产出”三条描述其完整链路。纯模型或极小的文件可以省略标签，但仍要说明它承载什么、被谁使用。

## 6. 每册骨架

```markdown
# NN · 分册名

> 范围：本册覆盖的目录或功能。
> 元规则：改源码后同步本册字节数（`stat -c '%s %n' <path>`）。

## NN.1 子模块
### `path/File.kt` · 1234 B
- 入口：谁在什么时机调用它，或什么事件触发。
- 流程：按顺序做了什么，关键分支与调用的其他文件。
- 产出：最终得到什么、写到哪里、什么状态被谁消费。
```

## 7. 常用查询命令

```bash
# 所有 Kotlin 文件与字节数
find app/src/main/java/dev/cluvex/strata -name '*.kt' -printf '%s\t%p\n' | sort -k2

# 单个文件的字节数
stat -c '%s  %n' app/src/main/java/dev/cluvex/strata/ui/AppShell.kt

# 找类型/函数定义
grep -rn 'object Vault\|class ExplorerViewModel' app/src/main/java/dev/cluvex/strata

# 找调用方
grep -rn 'VaultStore' --include='*.kt' app/src/main/java/dev/cluvex/strata

# 资源目录
find app/src/main/res -maxdepth 1 -type d | sort
```

## 8. 与其它文档的关系
- `docs/rule/ai-rule.md`、`ai-rule_rCN.md`：开发规范；其“文档同步”一节指向本套文档。
- `docs/release-notes/`：发行说明，面向用户与开发者的变更摘要。
- `docs/stgx/`：STGX 语法的专题说明。
- 本套文档是路由与工作逻辑的权威来源；与专题说明冲突时，以源码和本套文档为准。
