# MasterGo 插件 API

## Overview

当 MasterGo 插件 API 发生变更时，按以下流程同步更新三处内容：

1. 插件 API 类型定义（plugin-typings）
2. 插件开发者文档（mastergo-plugin-docs）
3. 插件单测（master-internal-plugins）

## 配置

项目路径通过环境变量配置，优先从环境变量读取，未设置时使用默认值：

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `MASTERGO_PLUGIN_TYPINGS_PATH` | `~/code/mg/mg-docs/plugin-typings` | 插件 API 类型项目 |
| `MASTERGO_PLUGIN_DOCS_PATH` | `~/code/mg/mg-docs/mastergo-plugin-docs` | 插件开发者文档项目 |
| `MASTERGO_INTERNAL_PLUGINS_PATH` | `~/code/mg/mg-docs/master-internal-plugins` | 插件单测项目 |

在执行脚本时使用以下方式读取路径：

```bash
PLUGIN_TYPINGS="${MASTERGO_PLUGIN_TYPINGS_PATH:-~/code/mg/mg-docs/plugin-typings}"
PLUGIN_DOCS="${MASTERGO_PLUGIN_DOCS_PATH:-~/code/mg/mg-docs/mastergo-plugin-docs}"
INTERNAL_PLUGINS="${MASTERGO_INTERNAL_PLUGINS_PATH:-~/code/mg/mg-docs/master-internal-plugins}"
```

## 工作流程

API 变更时按顺序执行以下步骤。

### 0. 准备分支

三个项目都基于最新 `origin/master` 创建新分支（分支名按变更主题命名，如 `feat_team_library_api_enhance`），不要在历史 feature 分支上继续提交，避免和未合并的旧改动混在一起。

```bash
for proj in plugin-typings mastergo-plugin-docs master-internal-plugins; do
  git -C "$MASTERGO_DOC_ROOT/$proj" fetch origin master
  git -C "$MASTERGO_DOC_ROOT/$proj" checkout -b <新分支名> origin/master
done
```

### 1. 更新插件 API 类型

项目地址：`$MASTERGO_PLUGIN_TYPINGS_PATH`（默认 `~/code/mg/mg-docs/plugin-typings`）

操作：
- 类型定义集中在根目录的 `plugin.d.ts`（不在 `src/` 下）
- 类型变更涉及新增/修改/删除接口、类型、枚举、常量等
- 确保类型定义与 MasterGo 插件运行时（master-web `apps/web/src/manager/plugin/typesForPlugin.ts`、`typesForCpp.ts`）保持一致
- 可选字段统一加 `?`，并在注释中标注「老库/旧版本可能缺省」

### 2. 更新插件开发者文档

项目地址：`$MASTERGO_PLUGIN_DOCS_PATH`（默认 `~/code/mg/mg-docs/mastergo-plugin-docs`）

操作：
- 同步更新文档中涉及 API 变更的部分
- 包括 API 说明、示例代码、变更日志等
- 文档中的代码示例与类型定义保持一致
- 涉及到的文档目录：
  - `docs/apis/mastergo.md` — API 说明（函数签名 + 简介）
  - `docs/types/<相关类型>.md` — 类型定义文档（与 plugin.d.ts 一一对应）
  - `docs/updates/index.md` — changelog（顶部追加新版本小节）

### 3. 更新插件单测

项目地址：`$MASTERGO_INTERNAL_PLUGINS_PATH`（默认 `~/code/mg/mg-docs/master-internal-plugins`）

操作：
- 更新单测用例以适配新的 API
- 确保测试覆盖新增/修改的 API 功能
- 运行 e2e 测试验证
- 若新增字段在老库可能缺省，断言时不要直接加入 `include.all.keys`，应单独判断存在性

### 4. 提交并创建 MR/PR

- 三个项目分别提交到各自的新分支并推送
- plugin-typings 托管在 **GitHub**（`mastergo-design/plugin-typings`），用 `gh pr create` 创建 PR 到 `master`
- mastergo-plugin-docs / master-internal-plugins 托管在 **GitLab**（`master/frontend/*`），用 GitLab API 创建 MR 到 `master`
- MR 描述中互相引用关联 MR/PR 链接

## 关键类型/文档对照表

常见 API 变更涉及的类型定义和文档位置（便于快速定位）：

| 变更主题 | plugin.d.ts 位置 | mastergo-plugin-docs 位置 |
|---|---|---|
| 团队库 `getTeamLibraryAsync` | `TeamLibrary` / `TeamLibraryComponent` / `TeamLibraryStyle` | `docs/types/teamLibrary.md` / `docs/apis/mastergo.md` |
| 组件属性 `componentPropertyValues` | `ComponentPropertyValue` / `ComponentPropertyType` | `docs/types/componentPropertiesRelated.md` |
| 变量 `variables` | `Variable` / `VariableAlias` / `VariableVariable` | `docs/types/variable.md` |
| 样式 `styles` | `PaintStyle` / `EffectStyle` / `TextStyle` / `GridStyle` | `docs/types/style.md` |
| 节点属性 | `ComponentNode` / `FrameNode` / `TextNode` 等 | `docs/types/node.md` |

## 案例：getTeamLibraryAsync 暴露 properties/textNodeNames/values

2026/07 的典型同步案例。master-web 为 `getTeamLibraryAsync` 增强返回结构后，三处同步更新：

| 改动项 | plugin-typings（plugin.d.ts） | mastergo-plugin-docs |
|---|---|---|
| 组件属性 | `TeamLibraryComponent` 加 `properties?: ComponentPropertyValue[]`、`textNodeNames?: string[]` | `types/teamLibrary.md` 的 TeamLibraryComponent 章节 |
| 样式值 | `TeamLibraryStyle` 加 `values?: ReadonlyArray<TeamLibraryStyleValue>`，新增 `TeamLibraryStyleValue` 接口 | `types/teamLibrary.md` 的 TeamLibraryStyle 章节 + value 形态对照表 |
| 组件属性变量绑定 | `ComponentPropertyValue` 加 `variableId?: string` | `types/componentPropertiesRelated.md` |
| API 说明 | — | `apis/mastergo.md` 的 getTeamLibraryAsync 章节 |
| changelog | — | `updates/index.md` 顶部新增版本小节 |

关键约定：
- `values` 中 `value` 字段类型用 `any`（与 master-web 运行时一致），文档中以表格形式说明各样式分类的 value 形态
- 老库可能缺省的字段在类型上加 `?`，文档中显式注明「老库可能缺省」
- 变量引用项或解析异常时 `value` 为 `undefined`，文档中需明确说明

## 测试命令

**前提：所有命令必须先进入 `$MASTERGO_INTERNAL_PLUGINS_PATH` 目录执行**（默认 `~/code/mg/mg-docs/master-internal-plugins`）：

```bash
cd "${MASTERGO_INTERNAL_PLUGINS_PATH:-~/code/mg/mg-docs/master-internal-plugins}"
```

启动单测服务需要执行**两个命令**（各占一个终端/后台）：

1. **构建并启动 e2e 测试服务**（构建测试插件 + 提供 HTTPS 插件托管）：
   ```bash
   pnpm build-e2e-test && pnpm serve
   ```
   - `build-e2e-test`：webpack 构建 `plugin-api-e2e-test` 包 → `dist/code.js` + `dist/ui.html`
   - `serve`：在 `https://localhost:7733/pluginUrl` 托管构建产物（express + TLS，使用 cert.pem/key.pem）

2. **启动 websocket 服务**（插件 ↔ 宿主通信通道，调试用）：
   ```bash
   pnpm serve-websocket
   ```
   - 在 `ws://localhost:50678` 启动 websocket 服务，自动通过 mkcert 签发证书（`ensure-ws-cert.mjs`）

3. **在画布中加载并运行测试插件**：上述两个服务都启动后，在 MasterGo 画布（浏览器 DevTools Console）中执行：
   ```js
   window.runNewPlugin('https://localhost:7733/pluginUrl', true)
   ```
   - 加载后插件 UI 面板出现，点击触发 `unit-test` 消息即可执行测试用例，结果通过 websocket 回传到面板。

**注意**：前两个命令是长期运行的服务进程，应使用后台任务（`run_in_background`）或独立终端运行，不要阻塞当前会话。改完代码后需重新 `pnpm build-e2e-test` 再重新 `pnpm serve` 才能生效（步骤 3 的 `window.runNewPlugin` 需在每次重新 serve 后重新执行）。
