---
name: mastergo-plugin
description: MasterGo 插件开发与 API 维护一体化 skill。(A) 插件开发：项目结构、mg API 参考、自动布局(flexMode)、组件/样式/团队库/字体/图片、DevMode 代码生成、UI 通信与调试；(B) API 变更同步：按序跨三仓库更新 plugin-typings、mastergo-plugin-docs、master-internal-plugins E2E 单测。
version: 0.10.2
---

# MasterGo 插件开发与 API 维护

本 skill 整合原 `mastergo-plugin-developer`（插件开发）与 `mastergo-plugin-api-update`（API 变更同步）。

## 场景路由

- **场景 A：开发 MasterGo 插件**（新建项目 / 查 mg API / 节点类型 / 自动布局 / 组件 / 样式 / DevMode 代码生成 / 调试 / 最佳实践）→ 见下方「# MasterGo 插件开发助手」
- **场景 B：插件 API 变更同步**（API 新增/修改/废弃 → 同步 typings 类型发布 + 开发者文档 + E2E 单测）→ 先读独立 skill **`mastergo-plugin-api`**（发版顺序、e2e 硬约束、必测五条在那里维护），再回到下方「# MasterGo 插件 API 更新全流程」查整体流程
- **场景 C：插件运行期错误日志与上报**（插件报错查不到日志 / 要加错误上报 / `plugin_runtime_error` 字段与 Kibana 查询）→ 读独立 skill **`mastergo-plugin-error-logs`**

> 辅助资料：`assets/`（main.ts / manifest.json / ui.html 模板）、`references/`（api-quick-reference / common-patterns / development-guide / node-types）按需读取。

---

<!-- ==================== Part A：插件开发指南（原 mastergo-plugin-developer） ==================== -->

# MasterGo 插件开发助手

## 概述

本 skill 基于 MasterGo 官方插件文档编写，辅助 MasterGo 插件开发。插件采用双线程架构（主线程 + UI 线程），主线程运行在沙箱中可访问 MasterGo API，UI 线程运行在 iframe 中可访问浏览器 API。

## 节点类型一览

| 节点类型 | type 字段值 | 创建方法 | 特殊属性 |
|---------|-----------|----------|---------|
| 文档 | DOCUMENT | - | children, currentPage |
| 页面 | PAGE | mg.createPage() | selection, label, bgColor |
| 画框 | FRAME | mg.createFrame() | children, flexMode |
| 矩形 | RECTANGLE | mg.createRectangle() | cornerRadius, 独立描边宽度 |
| 椭圆 | ELLIPSE | mg.createEllipse() | arcData |
| 直线 | LINE | mg.createLine() | height=0, leftStrokeCap |
| 多边形 | POLYGON | mg.createPolygon() | pointCount |
| 星形 | STAR | mg.createStar() | pointCount, innerRadius |
| 文本 | TEXT | mg.createText() | characters, textStyles |
| 画笔 | PEN | mg.createPen() | penPaths, penNetwork |
| 切图 | SLICE | mg.createSlice() | 仅布局+导出 |
| 连接线 | CONNECTOR | mg.createConnector() | connectorStart/End |
| 编组 | GROUP | mg.group(nodes) | children |
| 布尔运算 | BOOLEAN_OPERATION | mg.union/subtract/intersect/exclude | booleanOperation |
| 组件 | COMPONENT | mg.createComponent() | createInstance(), ukey |
| 组件集 | COMPONENT_SET | mg.combineAsVariants() | variantProperties |
| 实例 | INSTANCE | component.createInstance() | mainComponent |
| Section | SECTION | mg.createSection() | children |
| 智能容器 | INTELLIGENT_CONTAINER | mg.createIntelligentContainer() | shaderCode, isPlaying (GLSL shader) |
| 文本子图层 | TEXT_SUBLAYER | -（连接线/组件文本子层） | characters, fills（只读 align/autoResize 固定 CENTER） |

## 全局 mg 对象命名空间

```
mg
├── 属性
│   ├── apiVersion             # API 版本（只读）
│   ├── document               # 当前文档 DocumentNode
│   ├── documentId             # 文档 ID（只读）
│   ├── command                # 子菜单命令值（只读）
│   ├── mixed                  # 混合值标记（只读）
│   ├── ui                     # UI 控制对象
│   ├── themeColor             # 'dark' | 'light'（只读）
│   ├── viewport               # 视口控制对象
│   ├── clientStorage          # 客户端存储
│   ├── currentUser            # 当前用户 User | null
│   ├── codegen                # DevMode 代码生成（只读）
│   └── documentCookie         # 文档 Cookie（私有化）
│
├── 插件控制
│   ├── showUI(html?, options?) # 显示 UI（支持 width/height/x/y/withoutHeader）
│   ├── closePlugin()          # 关闭插件
│   ├── commitUndo()           # 提交撤销点
│   ├── triggerUndo()          # 触发撤销
│   ├── on(event, cb)          # 事件监听（selectionchange|layoutchange|close|currentpagechange|themechange|drop|run）
│   ├── once(event, cb)        # 单次事件
│   └── off(event?, cb?)       # 移除监听
│
├── 用户交互
│   ├── notify(message, options?) # Toast 通知
│   ├── showGrid(show)         # 显示/隐藏网格
│   └── saveVersionHistoryAsync(desc, title?) # 保存版本历史
│
├── 工具方法
│   ├── hexToRGBA(hex)         # hex 转 RGBA
│   └── RGBAToHex(rgba)        # RGBA 转 hex
│
├── 创建节点
│   ├── createFrame(children?)    # FrameNode
│   ├── createComponent(children?) # ComponentNode
│   ├── createSection()           # SectionNode
│   ├── createRectangle()         # RectangleNode
│   ├── createEllipse()           # EllipseNode
│   ├── createLine()              # LineNode
│   ├── createPolygon()           # PolygonNode
│   ├── createStar()              # StarNode
│   ├── createText()              # TextNode
│   ├── createPen()               # PenNode
│   ├── createSlice()             # SliceNode
│   ├── createConnector()         # ConnectorNode
│   ├── createPage()              # PageNode
│   ├── createNodeFromSvgAsync(svg) # Promise<FrameNode>
│   └── createImage(data)         # Promise<Image>
│
├── 节点查找
│   ├── getNodeById(id)        # SceneNode | null
│   ├── getNodeByPosition({x,y}) # SceneNode | null
│   └── getHoverLayer()        # SceneNode | PageNode
│
├── 组合操作
│   ├── group(nodes)           # GroupNode
│   ├── union(nodes)           # BooleanOperationNode
│   ├── subtract(nodes)        # BooleanOperationNode
│   ├── intersect(nodes)       # BooleanOperationNode
│   ├── exclude(nodes)         # BooleanOperationNode
│   ├── flatten(nodes)         # PenNode
│   └── combineAsVariants(nodes) # ComponentSetNode
│
├── 样式管理
│   ├── getStyleById(id)       # Style | null
│   ├── getLocalPaintStyles()  # PaintStyle[]
│   ├── getLocalTextStyles()   # TextStyle[]
│   ├── getLocalEffectStyles() # EffectStyle[]
│   ├── getLocalGridStyles()   # GridStyle[]
│   ├── createFillStyle({id, name, description?})    # PaintStyle
│   ├── createStrokeStyle({id, name, description?})   # PaintStyle
│   ├── createEffectStyle({id, name, description?})   # EffectStyle
│   ├── createTextStyle({id, name, description?})     # TextStyle
│   └── createGridStyle({id, name, description?})     # GridStyle
│
├── 团队库
│   ├── getTeamLibraryAsync()  # Promise<TeamLibrary[]>
│   ├── importComponentByKeyAsync(ukey)      # Promise<ComponentNode>
│   ├── importComponentSetByKeyAsync(ukey)   # Promise<ComponentSetNode>
│   └── importStyleByKeyAsync(ukey)          # Promise<BaseStyle>
│
├── 字体管理
│   ├── listAvailableFontsAsync()    # Promise<Font[]>
│   ├── loadFontAsync(fontName)      # Promise<void>
│   └── getTitleByFontFamilyAndStyle(family, style) # FontAlias | null
│
├── 图片管理
│   ├── createImage(data)      # Promise<Image>（PNG/JPEG/GIF/WebP）
│   └── getImageByHref(href)   # Image（同步）
│
├── 变量系统 (mg.variables)
│   ├── 集合管理
│   │   ├── getCollections(includeExternal?)       # Collection[]
│   │   ├── getCollectionById(id?)                 # Collection | null
│   │   ├── createCollection(name?)                # Promise<Collection>
│   │   ├── renameCollection(id, name)             # void
│   │   ├── deleteCollection(id)                   # void
│   │   └── moveCollection(id, {afterId?, index?}) # void
│   ├── 模式管理
│   │   ├── getModes(collectionId?)       # Mode[]
│   │   ├── getModeById(id?, modeId?)     # Mode | null
│   │   ├── addMode(id, name?)            # Promise<Mode>
│   │   ├── renameMode(cId, mId, name)    # void
│   │   ├── deleteMode(cId, mId)          # void
│   │   ├── setVariableMode(cId, mId)     # void
│   │   ├── setPageVariableMode(cId, mId, pageId?) # void
│   │   └── getLayerVariableModes(layerId) # LayerVariableMode[]
│   ├── 变量管理
│   │   ├── getVariables(options?)          # Variable[]
│   │   ├── getVariableById(id)             # Variable | null
│   │   ├── createVariable(options)         # Promise<Variable>
│   │   ├── renameVariable(id, name)        # void
│   │   ├── deleteVariable(id)              # void
│   │   ├── moveVariable(id, options?)      # Promise<void>
│   │   ├── addVariableValue({id, value?, modeId})  # Promise<Variable|null>
│   │   ├── deleteVariableValue({id, index, modeId}) # Promise<Variable|null>
│   │   └── getVariableIndexes(id, modeId?) # string[]
│   ├── 变量值
│   │   └── setVariableValue({id, value, modeId?}) # Variable | null
│   ├── 变量绑定与解绑
│   │   ├── setVariableReference(options)  # void
│   │   └── unlinkVariable({id, modeId?})  # Promise<void>
│   ├── 图层属性绑定
│   │   ├── setVariableReferenceInLayer(options)    # Promise<void>
│   │   ├── unlinkVariableReferenceInLayer(options) # Promise<void>
│   │   └── createVariableInLayer(options)          # Promise<Variable>
│   ├── 组件属性变量
│   │   ├── setVariableInComponent({id, propertyId, type}) # void
│   │   ├── unlinkVariableInComponent({propertyId, type})  # void
│   │   └── createVariableInComponent(options)              # Promise<string|null>
│   ├── 变量作用域
│   │   ├── getVariableScopes(id)          # string[]
│   │   └── setVariableScopes(id, scopes)  # Promise<Variable>
│   ├── 变量描述与别名
│   │   ├── getVariableDescription(id)       # string
│   │   ├── setVariableDescription(id, desc) # Promise<Variable>
│   │   ├── resetVariableDescription(id)     # Promise<Variable>
│   │   ├── getVariableAlias(id)             # string
│   │   ├── setVariableAlias(id, alias)      # Promise<Variable>
│   │   └── resetVariableAlias(id)           # Promise<Variable>
│   ├── 代码语法
│   │   ├── getCodeSyntax(id)     # {web?,android?,ios?}|null
│   │   ├── setCodeSyntax(id, syntax) # Promise<Variable>
│   │   └── resetCodeSyntax(id, platform?) # Promise<Variable>
│   ├── 变量分组
│   │   ├── getGroupList(collectionId?)  # GroupNode[]
│   │   ├── createGroup(cId, varIds, name?)  # void
│   │   ├── addVariablesToGroup(cId, path, ids) # void
│   │   ├── removeVariablesFromGroup(cId, path, ids) # void
│   │   ├── renameGroup(cId, name, path?, ids?) # void
│   │   ├── disbandGroup(cId, path?, ids?) # void
│   │   └── deleteGroup(cId, path?, ids?)  # void
│   └── 字体
│       ├── getFontFamilies()            # FontFamilyInfo[]
│       └── getFontWeights(family)       # FontWeightInfo[]
│
├── WebSocket (mg.WebSocket)
│   ├── CONNECTING: 0 / OPEN: 1 / CLOSING: 2 / CLOSED: 3  # 静态常量
│   ├── connect(url, protocols?)                            # WebSocketHandle
│   └── WebSocketHandle: { readyState, url, protocol, onopen, onmessage, onclose, onerror, send(), close() }
│
└── 样式代码导出
    ├── getStyleCodeById(id, options?)     # CodeString | null
    ├── getWebStyleCodeById(id, options?)  # CodeString | null
    ├── getIOSStyleCodeById(id, options?)  # CodeString | null
    └── getAndroidStyleCodeById(id, options?) # CodeString | null
```

## 自动布局（关键）

### 容器级属性（Frame、Component、ComponentSet、BooleanOperation、Group）

| 属性 | 类型 | 值 | 说明 |
|------|------|-----|------|
| `flexMode` | string | `'NONE' \| 'HORIZONTAL' \| 'VERTICAL'` | **自动布局开关**（不是 `layoutMode`） |
| `flexWrap` | string | `'NO_WRAP' \| 'WRAP'` | 换行（仅 HORIZONTAL 生效） |
| `itemSpacing` | number | - | 子元素间距 |
| `crossAxisSpacing` | number \| null | - | 换行行间距（null 同步 itemSpacing） |
| `mainAxisAlignItems` | string | `'FLEX_START' \| 'FLEX_END' \| 'CENTER' \| 'SPACING_BETWEEN'` | 主轴对齐 |
| `crossAxisAlignItems` | string | `'FLEX_START' \| 'FLEX_END' \| 'CENTER'` | 交叉轴对齐 |
| `mainAxisSizingMode` | string | `'FIXED' \| 'AUTO'` | 主轴尺寸模式 |
| `crossAxisSizingMode` | string | `'FIXED' \| 'AUTO'` | 交叉轴尺寸模式 |
| `crossAxisAlignContent` | string | `'AUTO' \| 'SPACE_BETWEEN'` | 换行行分布 |
| `itemReverseZIndex` | boolean | - | true = 首个子元素在最上层 |
| `strokesIncludedInLayout` | boolean | - | true = 描边计入布局（类似 box-sizing） |
| `paddingTop/Right/Bottom/Left` | number | - | 内边距 |
| `resizeToFit()` | method | - | 适配内容尺寸 |

### 子元素级属性

| 属性 | 类型 | 值 | 说明 |
|------|------|-----|------|
| `flexGrow` | 0 \| 1 | - | 是否填充主轴 |
| `alignSelf` | string | `'STRETCH' \| 'INHERIT'` | 交叉轴填充 |
| `layoutPositioning` | string | `'AUTO' \| 'ABSOLUTE'` | 绝对/自动定位 |
| `maxWidth/minWidth/maxHeight/minHeight` | number | - | 尺寸约束 |

### 约束（非自动布局时）

```typescript
node.constraints = {
  horizontal: 'START' | 'END' | 'STARTANDEND' | 'CENTER' | 'SCALE',
  vertical: 'START' | 'END' | 'STARTANDEND' | 'CENTER' | 'SCALE'
};
```

## 核心 API 使用示例

> 完整正文（示例 1–12：节点创建与操作、自动布局、文本节点操作、样式管理、组件系统、团队库、UI 通信、客户端存储、通知、特效类型、视口控制、字体与图片）已迁移至 [references/core-api-examples.md](references/core-api-examples.md)，按需读取。

## DevMode（设计转代码）

> 完整正文已迁移至 [references/devmode-codegen.md](references/devmode-codegen.md)（manifest.json 配置、mg.codegen API、DSL 数据结构、设计变量系统 mg.variables、WebSocket 通信、原型交互类型、智能容器节点、文本子图层节点、连接线 ConnectorNode 与已知缺口），按需读取。

## 开发指南补遗

Skill 正文已覆盖从零搭建插件项目、manifest.json 配置、TypeScript 支持、调试等基础流程（参见 `assets/` 模板和 `references/development-guide.md`）。以下是官方文档中 Skill 正文未展开但值得了解的补充主题：

### 插件发布流程

- 打开 MasterGo 客户端 → 插件 → 管理插件 → 开发中 → 点击右侧"发布"
- 社区发布需审核，审核通过后可在插件社区搜索到；团队发布无需审核
- 开发中的插件可选择移除（不会删除本地代码）

### 网络请求注意事项

- 网络请求需在 UI 线程（iframe）中进行，主线程沙箱不支持 fetch/XHR
- MasterGo 为 HTTPS 环境，插件发出的网络请求也必须是 HTTPS
- 插件 iframe 的 origin 为 `null`，因此只能调用 `Access-Control-Allow-Origin: *` 的 API

### Vue / React 模板

MasterGo 官方提供 Vue 和 React 插件模板，通过 "插件 → 开发者模式 → 创建/添加插件" 选择模板创建。模板项目构建后生成 `dist/` 目录，`manifest.json` 的 `main` 和 `ui` 指向构建产物。

### 动画 (requestAnimationFrame)

主线程沙箱支持 `requestAnimationFrame`，可实现简单的帧动画。注意 `node.rotation` 取值范围是 `[-180, 180]`。

```typescript
function rotate() {
  node.rotation = (angle % 360) - 180;
  requestAnimationFrame(rotate);
}
requestAnimationFrame(rotate);
```

### UI 侧触发 Drop 事件

要将插件 UI 中的图标/元素拖入画布，UI 侧 `postMessage` 携带 `pluginDrop` 字段时会触发主线程 `drop` 事件（而非 `mg.ui.onmessage`），回调参数含 `absoluteX`/`absoluteY` 等经过坐标换算的信息。

```typescript
// UI 侧
parent.postMessage({ pluginDrop: { clientX, clientY, dropMetadata: { svg: '...' } } }, '*');
// 主线程
mg.on('drop', (dropEvent) => {
  const frame = await mg.createNodeFromSvgAsync(dropEvent.dropMetadata.svg);
  frame.x = dropEvent.absoluteX - frame.width / 2;
  frame.y = dropEvent.absoluteY - frame.height / 2;
});
```

### 图片数据处理

图片填充的操作流程：`fills` 取出 `IMAGE` 类型 → `mg.getImageByHref(href)` → `image.getBytesAsync()` → 发送到 UI 线程用 Canvas 处理 → 发回主线程 → `mg.createImage(data)` 创建新图片引用 → 重新设置 fills。

---

## REST API（服务端接口）

MasterGo 提供 OpenAPI 用于服务端集成（Beta）。

```bash
# 获取 AccessToken
curl -L -X POST "https://mastergo.com/openapi/v1/organization/application/token" \
  -H "Content-Type: application/json" \
  -d '{"app_id": "your_app_id", "app_secret": "your_app_secret"}'

# 后续请求
curl -L "https://mastergo.com/openapi/v1/..." \
  -H "X-MG-Authentication: your_access_token"
```

标签：`Private`（私有部署）、`Deprecated`（已废弃）、`Beta`（测试中）

## 开发流程

### manifest.json 配置

**普通插件：**
```json
{
  "name": "我的插件",
  "api": "1.0.0",
  "main": "main.js",
  "ui": "ui.html",
  "permissions": ["currentuser"]
}
```

**DevMode 代码生成插件：**
```json
{
  "name": "代码生成插件",
  "api": "1.0.0",
  "main": "main.js",
  "ui": "ui.html",
  "editor_type": "devMode",
  "capabilities": ["codegen"]
}
```

**带菜单的插件：**
```json
{
  "name": "带菜单插件",
  "api": "1.0.0",
  "main": "main.js",
  "ui": "ui.html",
  "menu": [
    { "name": "功能一", "command": "feature1" },
    { "name": "功能二", "command": "feature2" }
  ]
}
```

### ⚠️ MasterGo vs Figma manifest 差异

| 平台 | 网络权限字段 | 格式 |
|------|------------|------|
| MasterGo | `permissions` | 数组：`["currentuser"]` |
| Figma | `networkAccess` | 对象：`{"allowedDomains": ["*"]}` |

MasterGo **不支持** `networkAccess` 字段。Figma **不支持** `permissions` 为嵌套对象。

### TypeScript 支持

```bash
yarn add @mastergo/plugin-typings
```

```json
// tsconfig.json
{ "compilerOptions": { "types": ["@mastergo/plugin-typings"] } }
```

### 调试

- 快捷键：`Ctrl+Alt+P` (Windows) 或 `Cmd+Option+P` (Mac)
- 主线程沙箱支持：`setTimeout`、`setInterval`、`requestAnimationFrame`、`console.log/error/warn`

## 常见陷阱

| 问题 | 错误做法 | 正确做法 |
|-----|---------|---------|
| 自动布局 | `frame.layoutMode = 'VERTICAL'` | `frame.flexMode = 'VERTICAL'` |
| 主轴对齐 | `frame.primaryAxisAlignItems = 'MIN'` | `frame.mainAxisAlignItems = 'FLEX_START'` |
| 交叉轴对齐 | `frame.counterAxisAlignItems = 'MIN'` | `frame.crossAxisAlignItems = 'FLEX_START'` |
| 创建样式 | `mg.createFillStyle({name, fills: [...]})` | `mg.createFillStyle({id, name})` → 设置 `.paints` |
| 修改 fills | `node.fills[0].color.r = 1` | 完全替换整个 fills 数组 |
| 修改文本 | 直接修改 `characters` | 先调用 `mg.loadFontAsync()` |
| 发送请求 | 在主线程使用 fetch | 在 UI 线程使用 fetch |
| 菜单配置 | `{"name": "x", "use": "y"}` | `{"name": "x", "command": "y"}` |
| 通知位置 | `position: 'BOTTOM'` | `position: 'bottom'`（小写） |
| 通知加载 | `loading: true` | `isLoading: true` |
| 超链接 | `text.setRangeSuperLink()` | `text.setRangeHyperlink()`（前者已废弃） |
| 判顶层节点 | `getRootNodeById(id) === null` | **只有 id 不存在时才返回 null**；顶层节点的「顶级父图层」是它**自身**。要判顶层就 `getRootNodeById(id).id === id`（2026-12-02 文档修正，e2e 用例 `getRootNodeById对顶层节点返回自身` 实证） |

## 最佳实践

- ✅ 修改文本前先 `mg.loadFontAsync()`
- ✅ 复杂属性（fills、effects 等）完全替换
- ✅ 操作完成后调用 `mg.commitUndo()`
- ✅ 使用 `mg.notify()` 提供用户反馈
- ✅ 验证选择：`selection.length > 0`
- ❌ 不要在主线程使用 fetch/XHR
- ❌ 不要直接修改复杂对象内部属性
- ❌ 不要假设节点存在（检查 `node.removed`）

---

<!-- ==================== Part B：插件 API 更新全流程（原 mastergo-plugin-api-update） ==================== -->

# MasterGo 插件 API 更新全流程

> 完整正文已迁移至 [references/api-update-workflow.md](references/api-update-workflow.md)（环境变量、项目路径、执行顺序，阶段 1–4：plugin-typings 类型定义 → mastergo-plugin-docs 开发者文档 → master-internal-plugins E2E 单测 → 验证与提交，快速参考），按需读取。

## ⚠️ 跨仓协作硬约束（2026-11-19 四起真实事故，改文档/typings 前必读）

这四条全是「本地全绿、CI 或 MR 才炸」的类型，逐条对照执行，详见 `references/api-update-workflow.md` 同名章节：

1. **mastergo-plugin-docs 的 `buildTest` 强制「文档源改动必须随 MR 提交 llms 产物」**：CI 跑 `node build.js --check` 校验 `docs/public/llms*.txt` 与 `docs/` 逐字节同步。只改 `docs/apis/*.md` 不重新生成 → CI 红，报错像"产物与源不一致"。`build.js` **零依赖**（node 内置 fs/path），沙箱可直接跑，**提交前必跑一次**。
2. **`docs/updates/index.md` 顶部「同版本号章节」是高频冲突点**：每个文档 MR 都在顶部新建 `# vX.Y.Z` 章节，两个 MR 并行必然冲突，且形态隐蔽（两边各插一段，不是改同一行）。解法=合并为**单个**章节（发布时间沿用先合入方），两组条目共存。⚠️ 另更正本文档阶段 2 的旧描述：**实际是往 `docs/updates/index.md` 顶部追加，没有按日期分文件**。
3. **plugin-typings 同一 interface 里两分支各加「同名成员」→ 自动合并不报冲突、静默产出重复声明**：插入位置不同（不是同一行）时 git 三方合并认为无冲突，两份都留下，编译时 `TS2300 Duplicate identifier` 才暴露。**冲突标记消失 ≠ 合并正确**，解完必须 `tsc --noEmit`（借 master-web 的 tsc，`csstype` 缺失是该仓既有告警）。同功能多分支并行时先确认哪版已合入 master，冲突区一律取**已合入侧**形态。
4. **沙箱里 `git credential fill` 会交互挂起（137）**：改从历史会话 grep `PRIVATE-TOKEN: ?[A-Za-z0-9_-]{20,26}` 取 token，**先 `curl /user` 验活再用**。

配套：三个仓的主 checkout 常停在别的分支且有未提交改动 → **worktree 是默认姿势**（`git -C <repo> worktree list` 先看有没有现成的）；`mastergo-plugin-docs` 本地路径是 `mg-docs/mastergo-plugin-docs`（不是 `mg/`），worktree 放 `~/code/mg/worktrees/<repo>/<branch>`。


---

## 附录 A · 插件 API 同步维护工作流（原 mastergo-plugin-api）

> 完整正文（原文标题「MasterGo 插件 API」：Overview、配置、工作流程 0–4、关键类型/文档对照表、案例、测试命令）已迁移至 [references/api-sync-appendix.md](references/api-sync-appendix.md)，按需读取。


---

## 附录 B · 插件社区审核工作流（原 mastergo-plugin-audit）

> 完整正文（原文标题「MasterGo 插件审核」：Overview、前置条件、工作流程 1–6、审查红线、脚本清单、常见问题）已迁移至 [references/plugin-audit.md](references/plugin-audit.md)，按需读取。

## 参考资料

按需逐个读取，正文均按原章节逐字迁移：

- [references/core-api-examples.md](references/core-api-examples.md) — 核心 API 使用示例 1–12：节点创建与操作、自动布局、文本节点操作、样式管理、组件系统、团队库、UI 通信、客户端存储、通知、特效类型、视口控制、字体与图片。
- [references/devmode-codegen.md](references/devmode-codegen.md) — DevMode 设计转代码：manifest.json 配置、mg.codegen API、DSL 数据结构、设计变量系统（mg.variables）、WebSocket 通信、原型交互类型（Reaction / Trigger / Action / Transition / Easing）、智能容器节点、文本子图层节点、连接线（ConnectorNode）。
- [references/api-update-workflow.md](references/api-update-workflow.md) — 插件 API 更新全流程：环境变量、项目路径、执行顺序，阶段 1–4（plugin-typings 类型定义 → mastergo-plugin-docs 开发者文档 → master-internal-plugins E2E 单测 → 验证与提交）、**跨仓协作硬约束五条**（llms 产物 CI 门禁、版本日志同版本章节冲突、同名成员静默重复声明、沙箱 token 取法、worktree 默认姿势）、快速参考（常见 API 变更对应的文档文件、快捷命令）。
- [references/api-sync-appendix.md](references/api-sync-appendix.md) — 附录 A 正文「MasterGo 插件 API」：三仓库同步维护工作流（准备分支 → 更新插件 API 类型 → 更新开发者文档 → 更新插件单测 → 提交并创建 MR/PR）、关键类型/文档对照表、案例、测试命令。
- [references/plugin-audit.md](references/plugin-audit.md) — 附录 B 正文「MasterGo 插件审核」：插件社区审核工作流（拉取待审核列表 → 查看插件基本信息 → 静态代码审查 → dev 环境运行验证 → 输出运行验证结果 → 执行审核操作）、审查红线、脚本清单、常见问题。
- [references/api-quick-reference.md](references/api-quick-reference.md) — MasterGo API 快速参考。
- [references/common-patterns.md](references/common-patterns.md) — MasterGo 插件开发常见模式和最佳实践。
- [references/development-guide.md](references/development-guide.md) — MasterGo 插件开发指南。
- [references/node-types.md](references/node-types.md) — MasterGo 节点类型快速参考。
