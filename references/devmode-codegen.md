# DevMode（设计转代码）

DevMode 是 MasterGo 的开发者模式，插件可以在此模式下读取设计 DSL 并生成代码。

### manifest.json 配置

```json
{
  "name": "我的代码生成插件",
  "api": "1.0.0",
  "main": "main.js",
  "ui": "ui.html",
  "editor_type": "devMode",
  "capabilities": ["codegen"]
}
```

### mg.codegen API

```typescript
// 注册代码生成事件
mg.codegen.on('generateDSL', ({ data, callback }) => {
  callback(modifiedDsl);  // 拦截并修改 DSL
});

mg.codegen.on('generate', ({ data, callback }) => {
  callback({ data: { files: [{ name: 'index.vue', content: '...' }] } });
});

mg.codegen.on('codeChange', (data) => { /* 代码变更 */ });

// 获取 DSL/代码
const dsl = await mg.codegen.getDSL(layerId, 'VUE3');
const code = await mg.codegen.getCode(layerId, 'REACT');
const codeFromDsl = await mg.codegen.getCodeByDSL(dsl, 'VUE3');

// 组件模板
mg.codegen.setComponentTemplate({
  documentId: 'xxx', name: 'Ant Design',
  importType: 'npm', importPath: 'ant-design-vue', framework: 'VUE3',
  components: [{
    name: 'Button',
    props: [{ name: 'type', type: 'STRING', aliasName: 'variant' }],
    slots: [{ name: 'default', type: 'TEXT', relateNodeNames: ['文本'] }]
  }]
});
```

### DSL 数据结构

```typescript
interface MGDSLData {
  version: string;
  framework: 'REACT' | 'VUE2' | 'VUE3' | 'ANDROID' | 'IOS';
  nodeMap: Record<string, MGNode>;
  localStyleMap: Record<string, any>;
  fileMap: Record<string, MGDSLFile>;
  root: string;
  entry: string;
  settings: DSLSettings;
}
```

### 13. 设计变量系统 (mg.variables)

设计变量（Design Variables）是 MasterGo 的核心特性，允许创建和管理可复用的设计令牌（Design Tokens），支持集合（Collection）、模式（Mode）、变量（Variable）三级结构。

```typescript
// === 集合管理 ===

// 获取所有变量集合
const collections = mg.variables.getCollections();
const allCollections = mg.variables.getCollections(true); // 含外部集合

// 创建集合
const collection = await mg.variables.createCollection('我的颜色变量');

// 重命名 / 删除 / 排序集合
mg.variables.renameCollection('colId', '新名称');
mg.variables.deleteCollection('colId');
mg.variables.moveCollection('colId', { afterId: 'otherId' }); // 插入到指定集合之后
mg.variables.moveCollection('colId', { index: 0 });           // 插入到首位
```

```typescript
// === 模式管理 ===

// 获取模式
const modes = mg.variables.getModes('colId');
const mode = mg.variables.getModeById('colId', 'modeId');

// 增删改模式
const newMode = await mg.variables.addMode('colId', 'Dark Mode');
mg.variables.renameMode('colId', 'modeId', '新模式名');
mg.variables.deleteMode('colId', 'modeId');

// 切换模式（全局 vs 页面级）
mg.variables.setVariableMode('colId', 'modeId');
mg.variables.setPageVariableMode('colId', 'modeId', 'pageId');

// 获取图层上生效的变量模式
const layerModes = mg.variables.getLayerVariableModes(node.id);
// → [{ collectionId, modeId, modeName, isExplicit, parentModeId }]
```

```typescript
// === 变量 CRUD ===

// 创建变量
const boolVar = await mg.variables.createVariable({
  name: 'isDarkMode', type: 'BOOLEAN', value: true, collectionId: 'colId',
});
const numVar = await mg.variables.createVariable({
  name: 'spacing', type: 'NUMBER', value: 8, collectionId: 'colId',
});
const strVar = await mg.variables.createVariable({
  name: 'buttonText', type: 'STRING', value: 'Click me', collectionId: 'colId',
});
// 颜色变量（RGBA，值范围 0-1）
const colorVar = await mg.variables.createVariable({
  name: 'primaryColor', type: 'COLOR',
  value: { r: 0.2, g: 0.4, b: 0.8, a: 1 }, collectionId: 'colId',
});
// 复合样式变量（创建后默认为空样式）
const paintVar = await mg.variables.createVariable({
  name: '填充样式', type: 'PAINT', collectionId: 'colId',
});

// 查询变量
const vars = mg.variables.getVariables({ type: 'COLOR', collectionId: 'colId' });
const v = mg.variables.getVariableById('varId');

// 修改变量名 / 删除 / 排序
mg.variables.renameVariable('varId', '新变量名');
mg.variables.deleteVariable('varId');
await mg.variables.moveVariable('varId', { index: 0 });
```

**PluginVariableType 枚举**：`'BOOLEAN'` | `'NUMBER'` | `'STRING'` | `'COLOR'` | `'PAINT'` | `'TEXT'` | `'EFFECT'` | `'GRID'` | `'STROKE_WIDTH'` | `'CORNER_RADIUS'` | `'PADDING'`

```typescript
// === 变量值操作 ===

// 修改基础变量值
mg.variables.setVariableValue({ id: 'varId', modeId: 'modeId', value: true });
mg.variables.setVariableValue({ id: 'varId', modeId: 'modeId', value: 12 });
mg.variables.setVariableValue({ id: 'varId', modeId: 'modeId', value: { r: 1, g: 1, b: 1, a: 1 } });

// 填充变量（PAINT）部分更新——不传 index 自动匹配同 type 填充项
mg.variables.setVariableValue({
  id: 'paintVarId', modeId: 'modeId',
  value: { index: '612:1', type: 0, color: { r: 0, g: 0.5, b: 1, a: 0.8 } },
});

// 描边/圆角变量：4 值数组
mg.variables.setVariableValue({ id: 'varId', modeId: 'modeId', value: [1, 2, 1, 2] });
// 内边距变量：上右下左 4 值数组
mg.variables.setVariableValue({ id: 'varId', modeId: 'modeId', value: [10, 20, 10, 20] });

// 特效变量——投影（type=1）
mg.variables.setVariableValue({
  id: 'effectVarId', modeId: 'modeId',
  value: { type: 1, index: '685:0', x: 10, y: 10, radius: 5, spread: 2 },
});
// 图层模糊（type=2）/ 背景模糊（type=3，额外支持 saturate）
mg.variables.setVariableValue({ id: 'varId', modeId: 'modeId', value: { type: 2, radius: 20 } });

// 文本变量部分更新
mg.variables.setVariableValue({
  id: 'textVarId', modeId: 'modeId',
  value: { fontSize: 14, fontWeight: 400, fontFamily: 'Anek Latin' },
});

// 复合变量子项增删
await mg.variables.addVariableValue({ id: 'paintVarId', modeId: 'modeId' });           // 新增默认子项
await mg.variables.deleteVariableValue({ id: 'paintVarId', index: '741:0', modeId: 'modeId' });
const indexes = mg.variables.getVariableIndexes('paintVarId', 'modeId');  // 子项 index 列表
```

```typescript
// === 变量引用绑定（跨类型） ===

// 变量 A 引用变量 B
mg.variables.setVariableReference({ id: 'varId', reference: 'otherVarId', modeId: 'modeId' });

// 填充变量子项绑定到 COLOR 变量
mg.variables.setVariableReference({
  id: 'paintVarId', reference: 'colorVarId', modeId: 'modeId', index: '741:0',
});

// 文字属性绑定（textProperty: fontFamily/fontWeight/fontSize/lineHeight/letterSpacing/paragraphSpacing）
mg.variables.setVariableReference({
  id: 'textVarId', reference: 'numberVarId', modeId: 'modeId', textProperty: 'fontSize',
});

// 子属性绑定（strokeProperty/radiusProperty/paddingProperty/effectProperty/gridProperty）
mg.variables.setVariableReference({
  id: 'strokeVarId', reference: 'numberVarId', modeId: 'modeId', strokeProperty: 'all',
});
mg.variables.setVariableReference({
  id: 'effectVarId', reference: 'colorVarId', modeId: 'modeId',
  index: '685:0', effectProperty: 'color',
});

// 解绑
await mg.variables.unlinkVariable({ id: 'varId', modeId: 'modeId' });
```

```typescript
// === 图层属性变量绑定 ===

// 将变量绑定到图层属性（id 支持本地变量 id 或团队库变量 ukey）
await mg.variables.setVariableReferenceInLayer({
  id: 'numberVarId', layerId: 'layerId', strokeProperty: 'all',
});
// 绑定团队库变量（自动导入，无需先手动导入）
const libraries = await mg.getTeamLibraryAsync();
const colorVar = libraries[0]?.style.colors[0];
await mg.variables.setVariableReferenceInLayer({
  id: colorVar.ukey, layerId: 'layerId', baseProperty: 'fillColor',
});

// 解绑
await mg.variables.unlinkVariableReferenceInLayer({ layerId: 'layerId', strokeProperty: 'all' });

// 在图层上创建变量并一步绑定
await mg.variables.createVariableInLayer({
  name: '圆角', layerId: '2:1', radiusProperty: 'all', collectionId: 'colId',
});
// 支持的属性参数: baseProperty | strokeProperty | radiusProperty | paddingProperty
//   | dimensionProperty | effectProperty | gridProperty | textProperty
```

```typescript
// === 组件属性变量 ===

// 将已有变量绑定到组件属性
mg.variables.setVariableInComponent({ id: 'varId', propertyId: 'propId', type: 'BOOLEAN' });
mg.variables.unlinkVariableInComponent({ propertyId: 'propId', type: 'BOOLEAN' });

// 创建变量 + 组件属性 + 绑定（一步完成）
const propId = await mg.variables.createVariableInComponent({
  name: 'isVisible', layerId: 'componentLayerId',
  type: 'BOOLEAN', value: true, collectionId: 'colId',
});
```

```typescript
// === 变量作用域 ===
// 不同变量类型有不同的可用 scope 值，如 COLOR: 'all'|'fillAll'|'fill'|'stroke'|'effect'|'grid'
// NUMBER: 'all'|'widthHeight'|'cornerRadius'|'layoutSpacing'|'opacity'|'fontSize'|...
const scopes = mg.variables.getVariableScopes('varId');
await mg.variables.setVariableScopes('varId', ['fillAll', 'stroke']);

// === 描述 / 别名 / 代码语法 ===
mg.variables.setVariableDescription('varId', '主色调变量');
mg.variables.setVariableAlias('varId', 'primary-color');
await mg.variables.setCodeSyntax('varId', { web: '--primary-color', android: 'primaryColor', ios: 'primaryColor' });
await mg.variables.resetCodeSyntax('varId', 'web');  // 单独重置某平台

// === 分组管理 ===
const groups = mg.variables.getGroupList('colId');
mg.variables.createGroup('colId', ['var1', 'var2'], '布尔变量组');
mg.variables.addVariablesToGroup('colId', '分组路径', ['var3']);
mg.variables.disbandGroup('colId', '分组路径');    // 解散分组（变量保留）
mg.variables.deleteGroup('colId', '分组路径');     // 删除分组（变量也删除）
```

### 14. WebSocket 通信 (mg.WebSocket)

插件主线程可通过 `mg.WebSocket` 创建和管理 WebSocket 连接，API 设计尽量贴近浏览器原生 `WebSocket`。

```typescript
// 静态常量（比对接状态）
mg.WebSocket.CONNECTING  // 0
mg.WebSocket.OPEN        // 1
mg.WebSocket.CLOSING     // 2
mg.WebSocket.CLOSED      // 3

// 创建连接
const ws = mg.WebSocket.connect('ws://localhost:50678');
const ws2 = mg.WebSocket.connect('wss://example.com/ws', ['soap', 'wamp']);

// 回调（第一个参数为 WebSocketHandle 自身）
ws.onopen = function(self, event) {
  console.log('连接成功，url:', self.url);
  self.send({ type: 'handshake', version: 1 });
};

ws.onmessage = function(self, data) {
  // 字符串消息会自动 JSON.parse；解析失败则返回原始字符串
  console.log('收到:', data);
};

ws.onclose = function(self, event) {
  // event: { code, reason, wasClean }
  if (!event.wasClean) console.warn('异常关闭, code:', event.code);
};

ws.onerror = function(self, event) {
  console.error('WebSocket 错误:', event.type);
};

// 发送（对象自动 JSON.stringify）
ws.send('ping');
ws.send({ cmd: 'canvasOp', data: { layerId: '123' } });

// 关闭
ws.close(1000, '正常关闭');

// 安全检查
if (ws.readyState === mg.WebSocket.OPEN) {
  ws.send(data);
}
```

**与浏览器原生 WebSocket 差异**：
- 回调第一个参数为 `WebSocketHandle` 自身（非 `event`）
- `onmessage` 的 `data` 自动 `JSON.parse`（解析失败返回原始字符串）
- 暂不支持二进制消息（Blob/ArrayBuffer）

### 15. 原型交互类型（Reaction / Trigger / Action / Transition / Easing）

以下类型用于描述节点上的原型交互。读取节点可通过 `node.reactions?: Reaction[]`（实验性）。

```typescript
// === Reaction — 交互描述 ===
interface Reaction {
  readonly trigger: Trigger;
  readonly action?: Action;
}

// === Trigger — 触发行为 ===
interface Trigger {
  readonly type: TriggerType;  // 'ON_CLICK' | 'ON_DRAG' | 'ON_HOVER' | 'ON_PRESS'
                               // | 'MOUSE_ENTER' | 'MOUSE_LEAVE' | 'MOUSE_DOWN' | 'MOUSE_UP' | 'AFTER_DELAY'
  readonly delay: number;      // 毫秒，非 AFTER_DELAY 时恒为 0
}

// === Action — 交互动作 ===
interface Action {
  readonly type: ActionType;          // 'BACK' | 'NODE' | 'URL' | 'CLOSE' | 'NONE'
  readonly destinationId: string;     // 目标图层 ID（NODE 动作时）
  readonly navigation: Navigation;    // 'NAVIGATE' | 'OVERLAY' | 'SWAP_OVERLAY' | 'SCROLL_TO'
  readonly transition: Transition;    // 动画效果
  readonly url: string;               // URL 动作时
  readonly scrollToXOffset?: number;  // 容器内滚动
  readonly scrollToYOffset?: number;
}

// === Transition — 动画 ===
interface Transition {
  readonly type: TransitionType;      // 'INSTANT' | 'DISSOLVE' | 'SMART_ANIMATE'
                                      // | 'MOVE_IN' | 'MOVE_OUT' | 'PUSH'
                                      // | 'SLIDE_IN' | 'SLIDE_OUT' | 'DISPLACE'
  readonly duration: number;          // 毫秒
  readonly direction: TransitionDirection; // 'LEFT' | 'RIGHT' | 'TOP' | 'BOTTOM'
  readonly easing: Easing;
}

// === Easing — 缓动 ===
interface Easing {
  readonly type: EasingType;          // 'LINEAR' | 'EASE_IN' | 'EASE_OUT' | 'EASE_IN_AND_OUT'
                                      // | 'EASE_IN_BACK' | 'EASE_OUT_BACK' | 'EASE_IN_AND_OUT_BACK'
                                      // | 'CUSTOM_CUBIC_BEZIER'
  readonly easingFunctionCubicBezier?: { x1: number; x2: number; y1: number; y2: number };
}
```

### 16. 智能容器节点 (IntelligentContainerNode)

智能容器继承自 FrameNode，用于承载 GLSL shader 动画效果。创建方法：`mg.createIntelligentContainer()`。

```typescript
// 特有属性
const ic = mg.createIntelligentContainer();
ic.shaderCode = 'void main() { ... }';  // GLSL 着色器代码
ic.isPlaying = true;                     // 播放/暂停

// GLSL 代码格式要求：
// 1. 仅需片段着色器（Fragment Shader），不需顶点着色器
// 2. 必须声明两个 uniform：uniform float u_time;（时间戳，毫秒）
//    uniform sampler2D u_texture;（画布纹理）
// 3. UV 坐标必须通过 textureSize 获取，不可硬编码分辨率：
//    vec2 uv = gl_FragCoord.xy / vec2(textureSize(u_texture, 0));
// 4. 自定义参数声明为 const，上方注释说明功能和取值范围：
//    // 极光强度: [0.2, 3.0]
//    const float AURORA_INTENSITY = 1.4;
//    注释格式是设置面板自动解析参数的依据，会被映射为可拖拽滑块
```

### 17. 文本子图层节点 (TextSublayerNode)

文本子图层是文本的精简版本，出现在连接线文本（`connector.text`）和组件文本子层等场景。类型标识：`'TEXT_SUBLAYER'`。

```typescript
// TextSublayerNode 与 TextNode 的关键差异：
// - textAlignHorizontal / textAlignVertical: 固定为 'CENTER'（只读）
// - textAutoResize: 固定为 'WIDTH_AND_HEIGHT'（只读）
// - 不可调整大小或重新定位（无 x/y/width/height）

// 读取和设置文本内容（和普通文本节点一致）
connector.text.characters = '一些文本';
await mg.loadFontAsync({ family: 'PingFang SC', style: 'Regular' });

// 可用属性：
// characters, insertCharacters/deleteCharacters, fills, fillStyleId
// fontName, fontSize, letterSpacing, lineHeight, textDecoration
// hyperlinks, listStyles, paragraphSpacing, textStyles
// hasMissingFont (只读), setRange* 系列方法
```

### 18. 连接线 / 原型连线（ConnectorNode）

类型标识 `'CONNECTOR'`，`mg.createConnector()` 创建。

⚠️ **MasterGo 的「原型连线」在插件 API 侧是两套相互独立的能力**，没有 connectorId 之类的关联字段：
UI 里拉一条线会同时生成 CONNECTOR 节点 **+ 起点节点上的一条 reaction**，但插件必须自己分别创建和维护这两者。

```typescript
const connector = mg.createConnector();

// === 端点 connectorStart / connectorEnd ===
type ConnectorEndpoint =
  | { position: { x: number; y: number } }                                    // 自由端点（未吸附加）
  | { position: { x: number; y: number }; endpointNodeId: string;
      magnet: 'TOP' | 'LEFT' | 'BOTTOM' | 'RIGHT' };                          // 吸附到节点

connector.connectorStart = { position: { x: 100, y: 100 } };
connector.connectorEnd = { endpointNodeId: frameB.id, magnet: 'LEFT', position: { x: 0, y: 0 } };
// 注意：给了 endpointNodeId 时 position 被忽略；endpointNodeId 为空串时才按 position 走

// === 端点样式（箭头/圆点等）===
connector.connectorStartStrokeCap = 'NONE';
connector.connectorEndStrokeCap = 'TRIANGLE_ARROW';
// 'NONE' | 'ROUND' | 'SQUARE' | 'LINE_ARROW' | 'TRIANGLE_ARROW' | 'ROUND_ARROW' | 'RING' | 'DIAMOND' | 'LINE'

// === 连线上的文字（懒创建，返回 TextSublayerNode）===
const text = connector.createText();     // 重复调用返回同一个子层
connector.text.characters = '点击跳转';

// === 反向查询：任意 SceneNode 上挂了哪些连线（只读）===
const lines = frameA.attachedConnectors; // ConnectorNode[]
```

其余 `cornerRadius` / `strokes` / `opacity` / `isVisible` / `isLocked` / 导出属性与通用节点一致。

**交互动作（跳转、浮层、返回…）挂在起点节点的 `reactions` 上，不在连线上**（类型见第 15 节）：

```typescript
frameA.reactions = [{
  trigger: { type: 'ON_CLICK', delay: 0 },
  action: { type: 'NODE', destinationId: frameB.id, navigation: 'NAVIGATE' },
}];
```

限制与坑：

- CONNECTOR 节点不承载交互<!-- public:drop -->（`ensureConnectorPrototype` 未调 `definePropsPrototype`）<!-- /public:drop -->：`connector.reactions` 不存在，读不到、写了也无效。SECTION 节点的 `reactions` 同样未启用。
- `createFrame` / `createComponent` / `group` / 布尔运算等 API 显式禁止传入 CONNECTOR 子节点<!-- public:drop -->（schema pattern `^(?!CONNECTOR).*$`）<!-- /public:drop -->。
- `mg.createConnector()` 不校验参数，创建后落在当前页面，端点默认是空的；只给两端 `position` 是自由连线，要吸附必须给 `endpointNodeId` + `magnet`。
- `reactions` 的 setter 是**整体覆盖**：先删除该节点已有全部交互再重建，不是增量追加。
<!-- public:drop-start -->
**已知缺口**（要让插件做出与 UI 等价的原型连线，至少还缺这些；优先级从高到低）：

> 以下结论 2026-09-23 逐条回读源码复核过，括号内为源码位置（master-web）。**其中第 5、4 条是对早先判断的修正，别照旧记忆用。**

1. **连线与交互无绑定字段**（阻塞，且是唯一需要引擎改的一条）：`InteractionItem` 没有 connectorId（`packages/cBridge/src/pageReactions.ts:17-29`，mg-bridge `index.d.ts:2588`），全仓 grep `connectorId` 在 cBridge 零命中。插件建的线是「死线」——删线不删交互、删交互不删线，与 UI 拉出的线不等价。
2. **缺原子创建 API**：现在要 `createConnector()` → `connectorStart=` → `connectorEnd=` → `addPrototypeProps` + `modifyPrototypeProps`，四条命令、中间态会闪，顺序写错出半成品。建议 `mg.createConnector({ start, end, reaction })` 一次落库。
3. **reaction 无 id，只能整体覆盖**：引擎有 id——`removePrototypeProps` 本来就是按 ids 删（`bridge/index.ts:1349`），UI 自己也是 `deleteItems(values.map(d => d.id))` → `SetFrameInteraction{name:Reaction, type:Delete, value:{ids}}`（`manager/masterCommand/model/baseNode/reactions.ts:8-16`），**说明引擎已支持按 id 删，加 `removeReaction(id)` 不需要引擎配合**。但 `getReactions()` 出去的 `cppReationToPluginReation` 丢掉了 id（`runtime/utils.ts:202` 新建空对象后只填 trigger/action），回写时 `cppReation.index = index + ''` 用**数组下标**当代替（`utils.ts:293`），所以只能整体「先全删再重建」。→ 暴露 id + `addReaction()` / `updateReaction(id, patch)` / `removeReaction(id)`。
4. **overlay 不在 interaction 上，在设计上就该挂节点**（修正）：`InteractionItem` 里没有 overlay；`overlay` 是 `PageReactionData` 的字段（`pageReactions.ts:45-50`），而 `PageReactionData` 是**每个图层一份**（`LayerPrototypeById = PageReactionItem = {data: PageReactionData}`，`layerPrototypeById.ts:5`）。所以 `utils.ts:207-212` 那段被注释的 overlay 转换，即使放开读到的也是 `undefined`——它读的是 interaction 上的 overlay，属于写错位置的死代码。正确形态是**节点级**属性（Figma 同款）：`frame.overlayPositionType` / `overlayBackgroundType` / `overlayBackgroundInteraction`，枚举引擎都有（`OverlayPositionType` 含 P_OPT_NONE/CENTER/TOP_LEFT…/MANUAL、`OverlayBackgroundInteractionType` = NONE / CLOSE_ON_CLICK_OUTSIDE，mg-bridge `index.d.ts:630-644`）。旁证：`stores/prototypeStore/index.ts:29-33` 注释就写着「该字段仅 frame 存在」，且 `setPrototypeData` 根本没读 overlay —— 前端这一路本身也是断的。
5. **`reactions` 未登记 apiConfig，但只读门禁是有的**（修正）：`reactions` 确实不在 `apiConfig/` 里（`setterSchema` 缺失 = 类型不校验，脏值会一路进引擎）；但只读/DevMode 拦截**不会漏**——`setupSetterAndGetterDecorator` 对未登记 prop 默认给 `{ name, disabledWhenReadOnly: true }`（`runtime/utils.ts:541`），没 schema 只是 `validateSetterSchema` 直接放行。所以真实缺口只是「补 setterSchema」，不要再写成「只读下仍可写」。
6. **引擎已支持但插件未暴露的一批能力**（都不用改引擎，纯插件层加 API）：
   - 连线文字位置：`LayerProperties.connectorTextMidpoint: {offset, section}` + `ConnectorTextMidpoint { MIDDLE_TO_START = 0, MIDDLE_TO_END = 1 }`（mg-bridge `index.d.ts:1892`、`450`）。
   - 端点吸附只有 4 个 magnet（`ConnectorMagnet { TOP=0, RIGHT=1, BOTTOM=2, LEFT=3 }`，mg-bridge `441`），无「自动/中心」，吸附后也不能给相对偏移。
   - 缺 `connector.startNode` / `endNode` 直接引用（只有 `endpointNodeId`，要自己再 `getNodeById`）；`attachedConnectors` 只有 getter，缺 `connector.detach()`。
   - `Navigation` 插件侧缺 `'SWAP_OVERLAY'`（引擎 `NavigationType` = NAVIGATE 0 / SWAP 1 / SCROLL_TO 2 / CHANGE_TO 3 / OVERLAY 16 / SWAP_OVERLAY 32，mg-bridge `666-674`；插件 `typesForPlugin.ts:607` 只列了 5 个）。
   - flow（起点/流程图）一整套命令都有但没给插件：`addFlow` / `updateFlow` / `deleteFlow` / `sortFlow`（`manager/masterCommand/MasterGo.ts:494-561`）、`setCurrentReactions` / `clearReactions` / `resetInstanceReactions`（同文件 470/482/516），以及 cBridge 的 `getCurrentPageFlows` / `getLayerPrototype` / `getReactionById` / `getFrameReactions`（`packages/cBridge/src/prototype.ts`）。
   - **插件没有 `findAll` / `findOne`**（`manager/plugin/` 下零命中），只能 `getNodeById` 或从页面根逐层遍历子节点 → 拿不到「本页有哪些流程/起点」，只能猜。
7. **`reactions` 的 index 语义**：`pluginReactionsToCppReactions` 把 index 写死成数组下标（`utils.ts:293`），所以只适合「整体覆盖」；要做单条增删改必须让引擎接受真实 id 或维护稳定的 index/realindex（`InteractionItem` 里既有 `index` 也有 `realindex`）。

**命令契约（复核后确认，写实现时照这个来）**

- 底层是**一条命令** `MasterCommand.SetFrameInteraction`，`ExtPropsType` 全表在 `core/master-instance/enum.ts:256`：`Add=0 / Update=1 / Delete=2 / UpdateAttribute=3 / Sort=4 / Append=5 / … / DeleteAllInteractions=19`。插件 bridge 只用了 0/1/2，`Sort(4)` 和 `DeleteAllInteractions(19)` 没用上。
- **引擎按 `index` 或 `ids` 双通道定位 interaction**：UI 面板是 `addInteraction(eventType)` → `{name:'prototype', type:Add, value:{trigger}}`、`modifyInteraction(value, index)` → `{…, type:Update, value:{…value, index}}`、`deleteInteraction(index)` → `{…, type:Delete, value:{index}}`（`manager/masterCommand/model/layers.ts:179-211`）；而 `Reactions.deleteItems(ids)` → `{name:Reaction, type:Delete, value:{ids}}`（`baseNode/reactions.ts:8-16`）。所以**做单条增删改不需要新命令，也不需要新 id 体系，只要透传引擎真实 `index`**（`InteractionItem` 同时有 `index` 和 `realindex`）。
- **overlay 是另一条写路径**：`setOverlayPosition` / `toggleClickOverlayOuterCloseOverlay` / `toggleAddMaskBehindOverlay` / `setMaskColor` 同样发 `SetFrameInteraction`，但 payload 是**裸的** `{overlayPositionType}` / `{backgroundInteraction}` / `{backgroundType}` / `{color}` —— 不带 `name:'prototype'`、不带 `data.value` 包装（`manager/masterCommand/model/baseNode/index.ts:1133-1158`）。别照抄 reactions 那套包装。
- **web 侧没有创建连线的命令**：UI 里画线是引擎（C++）行为，web 只读 —— `cBridge.getSelectConnectorLayerIds` / `getSelectConnectorTextLayerIds`、`getLayerProperties(['connectorStart','connectorEnd'])`（`views/prototyping/components/hooks/`）；`connectorEndPoint` 这条命令**只在插件 bridge 出现**（`bridge/index.ts:1942`）。即插件是 web 侧唯一的连线创建者，原子创建 API 的必要性比一般属性 API 更高。

**实施清单（要做的事，按层拆；P0 未完成前插件做不出与 UI 等价的连线）**

1. **引擎**（唯一必须引擎配合的一条）：interaction ↔ connector 互存 id。其余全部落在 web 插件层 + 类型包 + 文档。
2. **reaction 的增删改**：`apiPropsPrototype.ts` 加 `addReaction / updateReaction(index, patch) / removeReaction(index)`；`utils.ts` 两个转换函数透传引擎真实 `id`/`index`（现在的数组下标即根因）。
3. **overlay 按节点级补 API**，复用上面那条裸 payload 写路径；读走 `LayerPrototypeById(id).data.overlay`。
4. **连线便利属性**：`connector.startNode / endNode`、`connector.detach()`、`connector.connectorTextMidpoint`、`Navigation` 加 `'SWAP_OVERLAY'`。
5. **原子创建**：`mg.createConnector({start, end, reaction})`，把现在的四条命令合并（`createConnector()` → `connectorStart=` → `connectorEnd=` → `addPrototypeProps` + `modifyPrototypeProps`）。
6. **flow 一整套**暴露给插件（`addFlow/updateFlow/deleteFlow/sortFlow`、`setCurrentReactions/clearReactions/resetInstanceReactions`，`MasterGo.ts:470-561`）+ 查询侧（`getCurrentPageFlows`/`getLayerPrototype`/`getReactionById`/`getFrameReactions`），并配套 `findAll`/`findOne`（现在零命中，只能从页面根逐层遍历）。
7. **apiConfig 注册**：`reactions` 要补 `setterSchema`；`connectorStart` / `connectorEnd` / `connectorStartStrokeCap` / `connectorEndStrokeCap` / `cornerRadius` **这五个目前也都没登记**（同样只靠默认兜底，无 schema 校验）；overlay 三个字段新增条目。`attachedConnectors` 已有。
8. **CONNECTOR 是否承载交互**要定夺：要么在 `ensureConnectorPrototype` 里补 `definePropsPrototype`，要么在 typings 明确写「连线不承载交互」。
9. **`~/code/mg/plugin-typings`（公共契约，独立仓库、要发版）**：`ReactionMixin.reactions` 现为 `ReadonlyArray<Reaction>`（只读）而运行时已有 setter；`Reaction` 缺 `id`/`overlay`（**整个 typings 没有 Overlay 类型**）；`createConnector(): ConnectorNode` 无参数；`ConnectorNode` 缺 `reactions/startNode/endNode/detach/connectorTextMidpoint`；`navigation` 枚举缺 `SWAP_OVERLAY`。
10. **typings 与运行时不一致（现存 bug）**：`SectionNode extends DefaultContainerMixin`（含 `ReactionMixin`）→ typings 声明 section 有 `reactions`，但运行时 `layerFactory.ts:2213` 把 `definePropsPrototype` 注释掉了。要么放开、要么从 typings 摘掉，别留着。
11. **文档 / E2E**：`mastergo-plugin-docs` 补 API 说明；`master-internal-plugins` 加连线 + 交互 + 浮层 + 级联删除的 E2E（按第 19 节四阶段同步）。

改这条链路时要同步的源码：

- `apps/web/src/manager/plugin/runtime/apiNodeConnector.ts` — 端点、strokeCap、连线文字
- `apps/web/src/manager/plugin/runtime/apiPropsPrototype.ts` — `reactions`（整体覆盖 + 按 ids 删）
- `apps/web/src/manager/plugin/runtime/utils.ts` — `cppReationToPluginReation` / `pluginReactionsToCppReactions`（id、overlay、index 都在这两个函数里丢）
- `apps/web/src/manager/plugin/runtime/layerFactory.ts` — `ensureConnectorPrototype`（`353`，未调 `definePropsPrototype`）/ `defineAttachedConnectors`（`2112`）
- `apps/web/src/manager/plugin/runtime/bridge/index.ts` — `addPrototypeProps` / `modifyPrototypeProps` / `removePrototypeProps`（`1335-1377`，同一个 `SetFrameInteraction`，type 0/1/2）
- `apps/web/src/manager/plugin/apiConfig/scene.ts` — `attachedConnectors`（`22`，只读）；`reactions` 需新增条目
- `apps/web/src/manager/plugin/typesForPlugin.ts` — `ConnectorEndpoint` / `Reaction` / `Navigation`（`607`）
- `apps/web/src/manager/plugin/typesForCpp.ts` — `CppConnectorEndPoint` / `ConnectorMagnet`
### 已知引擎缺陷（SetFrameInteraction / 2046，2026-12-19 补）

**这两类现象不是插件用法问题，是引擎行为**——别在前端「修」（根因归属纪律，2026-12-01）。

| | `Add`（type=0） | `Update`（type=1） |
|---|---|---|
| 现象 | **忽略 `trigger.type`**，按数组下标填充；**丢弃 `delay`**；`transition` 两路径恒 0 | 带 `index` 可正确写 `type=4`（UI 手工改事件类型生效）；**`index` 缺失/非法时引擎静默返回、不报错** |
| 归属 | **C++ 引擎** | C++（index 语义） |
| 规避 | 要设非 0 type 的事件，走 `Update`（带 `index`）而不是 `Add` | 必须传合法 `index`；**回读校验**（静默失败不会抛错） |

- 修复影响面小：dev/master 无「Add 非 0 type」调用方。复现脚本在 oncall wiki（14205/2046 排查单）。
- 觉得「改事件类型不生效」时先回读 `reactions`：是 `Add` 路径 → 引擎忽略；是 `Update` 缺 `index` → 静默失败。

<!-- public:drop-end -->
