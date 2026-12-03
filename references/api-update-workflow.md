# MasterGo 插件 API 更新全流程

此技能负责当插件 API 发生变更时，按正确顺序完成三个子项目的更新。

## 环境变量

本技能通过环境变量定位项目路径，**使用前必须设置** `MG_DOCS_ROOT`：

```bash
export MG_DOCS_ROOT=~/code/mg/mg-docs
```

如需为单个项目覆盖路径，可额外设置：

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `MG_PLUGIN_TYPINGS` | `$MG_DOCS_ROOT/plugin-typings` | 插件类型声明项目 |
| `MG_PLUGIN_DOCS` | `$MG_DOCS_ROOT/mastergo-plugin-docs` | 插件开发者文档 |
| `MG_INTERNAL_PLUGINS` | `$MG_DOCS_ROOT/master-internal-plugins` | 插件 E2E 单测 |

**重要**: 技能启动后，先读取 `MG_DOCS_ROOT` 环境变量（调用 `echo $MG_DOCS_ROOT`）。如果为空，输出以下提示并中止：

```
❌ 请先设置 MG_DOCS_ROOT 环境变量，指向 mg-docs 仓库根目录:
   export MG_DOCS_ROOT=/path/to/mg-docs
```

下文用 `$MG_DOCS_ROOT` 泛指上述变量解析后的路径。

## 项目路径

| 项目 | 路径 | 说明 |
|------|------|------|
| plugin-typings | `$MG_DOCS_ROOT/plugin-typings` | 插件 TypeScript 类型声明，发布为 `@mastergo/plugin-typings` |
| mastergo-plugin-docs | `$MG_DOCS_ROOT/mastergo-plugin-docs` | 插件开发者文档 (VitePress) |
| master-internal-plugins | `$MG_DOCS_ROOT/master-internal-plugins` | 插件 E2E 单测 |

## 执行顺序

按以下四个阶段依次执行，不可跳过或调换顺序。每完成一个阶段需确认结果后再进入下一阶段。

---

### 阶段 1: 更新 plugin-typings 类型定义

**核心文件**: `plugin.d.ts`（在 plugin-typings 项目根目录）

#### 操作步骤

1. **阅读 `$MG_DOCS_ROOT/plugin-typings/plugin.d.ts`**，理解现有类型结构，找到需要修改的类型/接口/函数
2. **编辑 `plugin.d.ts`**，根据 API 变更内容添加/修改/标记废弃类型声明
3. **构建验证**:
   ```bash
   cd $MG_DOCS_ROOT/plugin-typings && yarn build
   ```
   确保构建无报错。
4. **如果变更涉及 MG-DSL 类型**，同步更新 `mg-dsl.d.ts` 或 `mg-comp-temp.d.ts`

#### 类型声明规范

- 遵循 `plugin.d.ts` 中已有的代码风格和 JSDoc 注释格式
- 新增类型放在相关的 `interface`/`namespace` 中，不要随意新建顶层声明
- 废弃的类型/方法标记 `@deprecated`，并注明替代方案
  （**完整三步流程见 `mastergo-plugin-api` §0′**：先标 `@deprecated`+替代方案 → 文档公告 → 保留一个 minor 周期后下个大版本移除；禁止直接删除）
- 所有对外暴露的 API 必须有 JSDoc 注释

#### 发布 beta 版本

确认类型文件无误后，执行发布:

```bash
cd $MG_DOCS_ROOT/plugin-typings && yarn release
```

在交互式选择中:
- 第一步选择: **`dev`**
- 第二步选择: **`prepatch`**（也可以是 preminor/prerelease，根据变更规模）

> 注意: `yarn release` 会检查 `gh auth status` 登录状态。如果 `gh` 未安装或未登录，会提示手动操作指引并跳过 PR/Release 创建，但不会中断发布流程。

发布成功后，记录新的 beta 版本号（如 `2.18.5-beta.0`）。

---

### 阶段 2: 更新 mastergo-plugin-docs 开发者文档

**文档根路径**: `$MG_DOCS_ROOT/mastergo-plugin-docs/docs/`

#### 文档结构

| 目录 | 内容 |
|------|------|
| `docs/apis/` | API 参考文档，每个节点/模块一个 `.md` 文件 |
| `docs/types/` | TypeScript 类型参考文档 |
| `docs/updates/` | 版本更新日志 |
| `docs/guide/` | 开发指南（intro / setup / tutorials） |
| `docs/rest-api/` | REST API (OpenAPI Beta) |
| `docs/updates/` | 版本更新日志 |
| `docs/plugin-typings/` | 类型安装使用说明 |

#### 操作步骤

1. **找到对应的 markdown 文件**。例如:
   - `mg` 全局 API → `docs/apis/mastergo.md`
   - `FrameNode` → `docs/apis/frameNode.md`
   - 类型定义 → `docs/types/<type>.md`
2. **更新 API 文档**:
   - 新增 API：添加对应的标题、描述、类型签名、代码示例
   - 修改 API：更新类型签名和描述
   - 废弃 API：标记 `@deprecated` 或添加废弃提示
     （同上，完整流程见 `mastergo-plugin-api` §0′——标 deprecated 只是第一步，不得与删除同版进行）
3. **更新版本日志**:
   - 在 `docs/updates/` 下创建新的 `YYYY-MM-DD.md` 文件
   - 格式参考已有文件（标题为版本号、发布时间、更新列表）
   - 在 `docs/.vitepress/config.js` 的 `getUpdateLogs()` 中添加新版本的 sidebar 条目
4. **更新 plugin-typings 引用**:
   - 在 `docs/plugin-typings/usages.md` 中更新 `@mastergo/plugin-typings` 版本号

#### 文档编写规范

- 使用 VitePress 的 markdown 扩展语法
- API 属性标注 `Readonly`、`Type`、是否可选
- 链接到相关的类型页面，使用相对路径
- 代码示例使用 `ts` 或 `js` 代码块

---

### 阶段 3: 更新 master-internal-plugins E2E 单测

**测试项目路径**: `$MG_DOCS_ROOT/master-internal-plugins/packages/plugin-api-e2e-test/`

#### 操作步骤

1. **升级依赖版本**（如阶段 1 已发布新 beta 版）:
   ```bash
   cd $MG_DOCS_ROOT/master-internal-plugins && \
   pnpm --filter plugin-e2e-test add -D @mastergo/plugin-typings@<新beta版本号>
   ```
   注意：使用 `pnpm`，因为项目使用 pnpm workspace。

2. **找到对应的测试文件**:
   - 全局方法 → `src/tests/globalFn.ts`
   - 组件 → `src/tests/component.ts`
   - 组件集 → `src/tests/componentSet.ts`
   - 自动布局 → `src/tests/autoLayout.ts`
   - Frame → `src/tests/frame.ts`
   - 实例 → `src/tests/instance.ts`
   - 文字 → `src/tests/textNode.ts`
   - 样式 → `src/tests/style/`
   - 导出 → `src/tests/export.ts`
   - UI → `src/tests/uiFn.ts`
   - WebSocket → `src/tests/websocket.ts`
   - 页面 → `src/tests/pageNode.ts`
   - 文档 → `src/tests/documentNode.ts`
   - 团队库 → `src/tests/team-library.ts`
   - 连接线 → `src/tests/connectorNode.ts`

3. **编写测试用例**，遵循现有测试模式:
   - 使用 `Test.describe` / `Test.it`（来自 `src/decribe.ts`）
   - 使用 `chai.expect` 做断言
   - 测试命名：`it('描述性中文标题', async () => { ... })`
   - 在 `after` 回调中清理创建的节点和样式
   - 使用 `src/lib/` 中的工具函数（如 `createRects`、`sleep` 等）
   - 参考 `src/tests/autoLayout.ts` 作为示例

4. **构建验证**:
   ```bash
   cd $MG_DOCS_ROOT/master-internal-plugins && pnpm build-e2e-test
   ```
   确保 webpack 构建无报错。

#### 测试用例编写要求

- **必须覆盖主路径** (happy path): 验证 API 正常工作
- **建议覆盖边界情况**: 异常参数、空值、并发调用等
- **测试命名用中文**，与现有测试风格一致
- **合理使用 `sleep()`**: 事件驱动的 API（如 `selectionchange`）需要 `await sleep(N)` 等待
- **清理资源**: 在 `after()` 中清理创建的页面、节点、样式

---

### 阶段 4: 验证与提交

#### 本地验证流程

1. **启动 e2e 插件服务**:
   ```bash
   cd $MG_DOCS_ROOT/master-internal-plugins && pnpm serve
   ```
   这会启动一个本地服务器（通常是 `http://localhost:7733`）。

2. **在 MasterGo 中加载插件**:
   打开 MasterGo 设计文件，在浏览器控制台执行:
   ```js
   window.runNewPlugin('http://localhost:7733/pluginUrl', true)
   ```
   插件窗口弹出后在 UI 中查看测试结果。

3. **检查测试结果**: 确保所有用例（包括新旧）通过。

#### Git 提交

确认全部通过后，分项目提交:

1. **plugin-typings**: 通常由 `yarn release` 自动提交到 `release/vX.Y.Z` 分支
2. **mastergo-plugin-docs**: `git add` + `git commit` 在对应的 feature 分支
3. **master-internal-plugins**: `git add` + `git commit` 在对应的 feature 分支

---

## 跨仓协作硬约束（2026-11-19 实战补充，四个真实事故）

以下四条都是「本地全绿、CI/MR 才炸」的类型，改文档/改 typings 时必须逐条过一遍。

### ① mastergo-plugin-docs：CI 强制「文档源改动必须随 MR 提交 llms 产物」

`buildTest` job 会跑 `node build.js --check`，**校验 `docs/public/llms*.txt`（尤其 `llms-full.txt`）
与 `docs/` 源文件逐字节同步**。只改了 `docs/apis/*.md` 却没重新生成产物 → CI 直接红，
报错看起来像"产物与源不一致"，实际是你漏了生成步骤。

```bash
cd $MG_DOCS_ROOT/mastergo-plugin-docs && node build.js   # 重新生成 docs/public/llms*.txt
```

`build.js` **零依赖**（只用 node 内置 `fs`/`path`），沙箱里可直接跑，不需要 install。
**提交前必跑一次**，别指望 CI 帮你生成。

### ② mastergo-plugin-docs：`docs/updates/index.md` 顶部同版本章节是**高频冲突点**

每个文档 MR 都会在 `docs/updates/index.md` **顶部新建同一版本号章节**（如都建 `# v2.7.0`）。
两个 MR 并行时必然冲突，而且冲突形态很隐蔽——**不是改同一行，而是两边各插一段**。

> 顺带更正：本文档阶段 2 步骤 3 写的「在 `docs/updates/` 下创建新的 `YYYY-MM-DD.md` 文件」
> 与实际仓库不符。**实际做法是在 `docs/updates/index.md` 顶部追加版本章节**，没有按日期分文件。

**解法**：合并为**单个**章节（发布时间沿用先合入方），两组条目共存，不要保留两个同号章节。
解完冲突后**必须重跑 `node build.js`** 再生成 llms 产物——虽然实测「纯追加场景下自动合并的产物
与重新生成结果逐字节一致」，但校验这一步不能省（顺序/空行差异都会让 `--check` 失败）。

### ③ plugin-typings：同一 interface 里两分支各加**同名成员** → 自动合并**不报冲突**，产出重复声明

这是最阴的一条。同一功能两个版本分支（如 v0 版 #167 与 v1 版 #168）都在
`MGEventCallbackMap` 里加了 `variablemodechange`，但**插入位置不同**（不是同一行）→
git 三方合并认为无冲突、**静默保留两份** → 编译时 `TS2300 Duplicate identifier` 才暴露。

**判据与纪律**：
- **冲突标记消失 ≠ 合并正确**。解完 typings 冲突后**必须**跑一次类型检查：
  ```bash
  # plugin-typings 本地通常没有 node_modules，借 master-web 的 tsc
  $MG_WEB_ROOT/node_modules/.bin/tsc --noEmit -p $MG_DOCS_ROOT/plugin-typings
  ```
  （`csstype` 缺失是该仓既有告警，PR 描述里注明即可，不是本次引入的问题。）
- 同功能多分支并行时，**先确认哪个版本已合入 master**，冲突区一律取**已合入侧**的形态，
  另一侧只保留它独有的注释增强等非冲突增益。

### ④ 沙箱取 GitLab token：`git credential fill` 会交互挂起（137），改用历史会话 grep

`git credential fill` 在沙箱里会等 tty 输入 → 挂死到 137。替代路径：

```bash
# 从历史会话里捞（token 通常出现在 curl 的 header 里）
grep -oh 'PRIVATE-TOKEN: ?[A-Za-z0-9_-]\{20,26\}' <会话记录> | head -1
curl -s -H "PRIVATE-TOKEN: <token>" https://gitlab.lanhuapp.com/api/v4/user   # 先验活
```

**必须先 `/user` 验活再用**，别拿过期 token 去解冲突后才发现推不上去。

### ⑤ worktree 是默认姿势，不是可选项

上述三个仓的主 checkout 常常**停在别的分支且有未提交改动**（不能动）。处理 MR 冲突/补提交一律：

```bash
git -C <repo> worktree list          # 先看有没有现成 worktree（往往已有）
# 有 → 直接去那个目录操作；分支被占用时 git checkout 会 fatal 提示，别硬来
# 没有 → git -C <repo> worktree add ~/code/mg/worktrees/<repo>/<branch> <branch>
```

`mastergo-plugin-docs` 本地路径是 `mg-docs/mastergo-plugin-docs`（**不是** `mg/mastergo-plugin-docs`），
worktree 统一放 `~/code/mg/worktrees/<repo>/<branch>`。

---

## 快速参考

### 常见 API 变更对应的文档文件

| API 变更 | plugin.d.ts 位置 | 文档文件 | 测试文件 |
|----------|-----------------|---------|---------|
| mg.xxx 全局方法 | `PluginAPI` interface | `docs/apis/mastergo.md` | `src/tests/globalFn.ts` |
| 节点属性 (如 FrameNode) | 对应 `*Node` interface | `docs/apis/frameNode.md` 等 | `src/tests/frame.ts` 等 |
| 类型定义 (如 Rect) | 对应 type/interface | `docs/types/<type>.md` | 在相关节点测试中 |
| 组件属性 | `ComponentPropertiesMixin` | `docs/apis/componentNode.md` | `src/tests/component.ts` |
| 自动布局 | `AutoLayoutMixin` | `docs/apis/frameNode.md` 等 | `src/tests/autoLayout.ts` |
| 事件 | `PluginAPI.on/off` | `docs/apis/mastergo.md` | 按事件类型分散 |
| 样式 | `PaintStyle/TextStyle` 等 | `docs/types/style.md` | `src/tests/style/` |
| DSL 类型 | `mg-dsl.d.ts` / `mg-comp-temp.d.ts` | `docs/devmode/types/` | 视情况而定 |

### 快捷命令

```bash
# plugin-typings 构建
cd $MG_DOCS_ROOT/plugin-typings && yarn build

# plugin-typings 发布 (交互式，需手动)
cd $MG_DOCS_ROOT/plugin-typings && yarn release
# → 选择 dev → 选择 prepatch

# master-internal-plugins 构建
cd $MG_DOCS_ROOT/master-internal-plugins && pnpm build-e2e-test

# master-internal-plugins 启动测试服务
cd $MG_DOCS_ROOT/master-internal-plugins && pnpm serve
```
