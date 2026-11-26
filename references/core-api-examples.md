# 核心 API 使用示例

### 1. 节点创建与操作

```typescript
// 创建并配置矩形
const rect = mg.createRectangle();
rect.x = 100;
rect.y = 100;
rect.width = 200;
rect.height = 150;
rect.fills = [{
  type: 'SOLID',
  color: { r: 0.2, g: 0.5, b: 0.8, a: 1 }
}];
rect.cornerRadius = 8;
mg.document.currentPage.appendChild(rect);
mg.commitUndo();

// 创建文本节点
const text = mg.createText();
await mg.loadFontAsync({ family: 'PingFang SC', style: 'Regular' });
text.characters = 'Hello MasterGo!';
text.fills = [{ type: 'SOLID', color: { r: 0, g: 0, b: 0, a: 1 } }];
text.textAlignHorizontal = 'CENTER';
text.textAlignVertical = 'CENTER';
mg.document.currentPage.appendChild(text);

// 创建组件
const component = mg.createComponent([rect, text]);
component.name = 'Button';

// 创建实例
const instance = component.createInstance();
instance.x = 300;
mg.document.currentPage.appendChild(instance);
```

### 2. 自动布局

```typescript
const frame = mg.createFrame();
frame.flexMode = 'VERTICAL';         // 不是 layoutMode！
frame.itemSpacing = 10;
frame.crossAxisSpacing = 8;          // 换行行间距
frame.paddingTop = 16;
frame.paddingRight = 16;
frame.paddingBottom = 16;
frame.paddingLeft = 16;
frame.mainAxisAlignItems = 'FLEX_START';    // 不是 primaryAxisAlignItems！
frame.crossAxisAlignItems = 'FLEX_START';   // 不是 counterAxisAlignItems！
frame.mainAxisSizingMode = 'AUTO';          // 不是 primaryAxisSizingMode！
frame.crossAxisSizingMode = 'FIXED';        // 不是 counterAxisSizingMode！
frame.itemReverseZIndex = false;
frame.strokesIncludedInLayout = true;

// 子元素控制
child.flexGrow = 1;                  // 0 或 1
child.alignSelf = 'STRETCH';         // STRETCH 或 INHERIT
child.layoutPositioning = 'AUTO';    // AUTO 或 ABSOLUTE

// 缩放/翻转
node.rescale(2.0, { scaleCenter: 'TOPLEFT' });
// 锚点: TOPLEFT | TOP | TOPRIGHT | LEFT | CENTER | RIGHT | BOTTOMLEFT | BOTTOM | BOTTOMRIGHT
node.flip('HORIZONTAL');  // 或 'VERTICAL'
```

### 3. 文本节点操作

```typescript
const text = mg.createText();
await mg.loadFontAsync({ family: 'Inter', style: 'Regular' });
text.characters = 'Hello MasterGo!';

// 段落属性
text.textAlignHorizontal = 'CENTER';  // LEFT | CENTER | RIGHT | JUSTIFIED
text.textAlignVertical = 'CENTER';    // TOP | CENTER | BOTTOM
text.textAutoResize = 'WIDTH_AND_HEIGHT';  // NONE | WIDTH_AND_HEIGHT | HEIGHT | TRUNCATE
text.paragraphSpacing = 10;

// 范围样式（0-5 为 "Hello"）
text.setRangeFontSize(0, 5, 32);
text.setRangeFontName(0, 5, { family: 'Inter', style: 'Bold' });
text.setRangeLineHeight(0, 5, { unit: 'PIXELS', value: 40 });
text.setRangeLetterSpacing(0, 5, { value: 0.1, unit: 'PERCENT' });
text.setRangeFills(0, 5, [{ type: 'SOLID', color: { r: 1, g: 0.2, b: 0.2, a: 1 } }]);
text.setRangeTextDecoration(0, 5, 'UNDERLINE');  // NONE | UNDERLINE | STRIKETHROUGH
text.setRangeTextCase(0, 5, 'UPPER');            // ORIGINAL | UPPER | LOWER | TITLE
text.setRangeHyperlink(0, 5, { type: 'URL', value: 'https://mastergo.com' });
text.setRangeFillStyleId(0, 5, 'style-id');      // 绑定填充样式
text.setRangeTextStyleId(0, 5, 'style-id');      // 绑定文本样式（空字符串解绑）
text.setRangeListStyle(0, 5, 'ORDERED');         // NONE | ORDERED | BULLETED

// 超链接读取
text.hyperlinks;  // HyperlinkWithRange[]（注意：superlinks 已废弃）

// 插入/删除
text.insertCharacters(5, ' World');
text.deleteCharacters(0, 6);
```

### 4. 样式管理

```typescript
// 创建样式（注意：参数是 {id, name, description?}，不是内联样式值）
const fillStyle = mg.createFillStyle({ id: node.id, name: 'Primary Blue' });
fillStyle.paints = [{ type: 'SOLID', color: { r: 0.2, g: 0.5, b: 0.8, a: 1 } }];

const textStyle = mg.createTextStyle({ id: node.id, name: 'Heading 1' });
// TextStyle 属性在创建后设置

// 获取样式列表
const paintStyles = mg.getLocalPaintStyles();   // PaintStyle[]
const textStyles = mg.getLocalTextStyles();     // TextStyle[]
const effectStyles = mg.getLocalEffectStyles(); // EffectStyle[]
const gridStyles = mg.getLocalGridStyles();     // GridStyle[]

// 应用样式到节点
node.fillStyleId = fillStyle.id;
node.strokeStyleId = strokeStyle.id;
node.effectStyleId = effectStyle.id;

// 样式代码导出
mg.getWebStyleCodeById(fillStyle.id);
mg.getIOSStyleCodeById(fillStyle.id);
mg.getAndroidStyleCodeById(fillStyle.id);
```

### 5. 组件系统

```typescript
// 创建组件集
const componentSet = mg.combineAsVariants([button1, button2]);
button1.setVariantPropertyValues({ size: 'small', color: 'primary' });
button2.setVariantPropertyValues({ size: 'large', color: 'secondary' });

// 组件属性 CRUD
component.addComponentProperty('variant', 'STRING', 'primary');
component.editComponentProperty('property-id', { name: 'newName', defaultValue: 'secondary' });
component.deleteComponentProperty('property-id');

// 实例操作
const instance = component.createInstance();
instance.setVariantPropertyValues({ size: 'large' });
instance.swapComponent(otherComponent);
instance.resetOverrides();
instance.detachInstance();  // → FrameNode
instance.setProperties({ 'prop-id': 'value' });  // 批量设置属性

// 绑定组件属性（在组件内的子图层上）
textNode.componentPropertyReferences = {
  characters: 'property-id-123',  // 文本内容绑定
  isVisible: 'property-id-456'    // 可见性绑定
};
```

### 6. 团队库

```typescript
const libraries = await mg.getTeamLibraryAsync();
const component = await mg.importComponentByKeyAsync('component-ukey');
const componentSet = await mg.importComponentSetByKeyAsync('set-ukey');
const style = await mg.importStyleByKeyAsync('style-ukey');

// 注意：mg.teamLibrary 已废弃，使用 getTeamLibraryAsync()
```

#### 发布快照 `mg.getPublishedTeamLibraryAsync()` 的数据形态<!-- public:drop -->（2026-10-22 实测，MR !16350）<!-- /public:drop -->

`mg.getPublishedTeamLibraryAsync()` 返回**当前文件的发布快照**（`GET /api/v1/documents/{fileId}/library` 经
`convertPublishedTeamLibraryToPlugin` 映射后的插件结构），与 `getTeamLibraryAsync()`（当前文档**已订阅**的库）语义完全不同：

| 返回字段 | 内容 |
|---|---|
| `name` / `id` / `version` | 库名、库 id、发布版本号（每次重新发布 +1） |
| **`componentList`** | 组件 + 组件集平铺成**一个数组**（组件集也是一行，`id` 是集 id）。**没有 `components` 字段**——断言时写 `lib.components` 会恒为 `undefined`，误判成「全部被过滤」 |
| `style` | `{ paints, effects, texts, grids, cornerRadiuses, paddings }` 分类型对象，不是数组 |
| `collections` | 变量集合（`{id,name,modes,key}`） |

单行的关键字段：`id`（= layer_id）、`ukey`（`<fileId>+<layerId>`）、`name`、`type`、`signature`、
**`componentSetUkey`**（所属组件集 ukey；独立组件为空串）、`properties`、`cover`。

**隐藏（`.` 前缀）在服务端的行为**：把组件集改名成 `.` 开头再重新发布，服务端 Hidden 处理会把**组件集本体
从 `component_sets` 里整条剔除**，但其变体行仍留在 `components` 且 `component_set_id` 指向已消失的父集 →
插件侧表现为「父集消失、两个子变体仍能被枚举」（导入时走 ukey 失败链路）。因此筛选逻辑不能只看「隐藏集条目」，
必须同时判断「`componentSetUkey` 非空但父集不在快照」的孤儿变体。<!-- public:drop -->前端实现在
`apps/web/src/manager/plugin/runtime/teamLibraryHiddenFilter.ts`（`collectPublishedSetKeys` +
`isHiddenPublishedItem` 第三参，向后兼容；MR !16350，单测含该快照形态的端到端复现）。<!-- /public:drop -->

排查同类问题先看原始快照，看 `component_sets` 与 `components[].component_set_id` 是否对得上，再判断是前端过滤还是服务端漏删。

**孤儿变体在两个出口都要过滤，改一个会漏另一个**（2026-10-22 实测）：发布端 `getPublishedTeamLibraryAsync` 与订阅端
`getTeamLibraryAsync` / `mg.teamLibrary` 走的是**两套数据、两条过滤链**——前者是 `/documents/{id}/library` 的原始行，
后者是 `componentStore.libraryList`（订阅组件列表，按 `parentId` 挂父集 ukey）。只修发布端时，订阅端仍会枚举到孤儿变体、
导入照样报 `Failed to import component by ukey`，症状极像「修复没生效」。

订阅端有个额外陷阱：老实现是「先收集 `.` 前缀的隐藏集 ukey，**库内没有就提前 return 原库**」。父集被服务端剔除后库里只剩变体行、
一个 `.` 名字都没有 → 直接原库返回，比发布端更容易漏。正确判据同样是「实际存在的组件集 ukey 集合」
（条目 `type === 'component_set'` 或 `isComponentSet === true`），`parentId` 不在其中即为孤儿；数据缺 `type` 时保守不过滤。
<!-- public:drop -->实现在 `filterHiddenTeamLibComponents`，跨 library 收集 ukey（ukey 形如 `<fileId>+<layerId>` 全局唯一），
MR !16350 的第二个 commit。<!-- /public:drop -->

验证注意：订阅端要跑 live 得当前账号在该文件有 `get-team-library` 权限，否则 `/api/v1/users/team-libraries*` 一律 403、
`libraryList` 恒空，`getTeamLibraryAsync()` 返回的是「空组件列表」而不是修复效果，别把这个当成验证通过。

**零组件集陷阱（2026-10-23 用户实测，第三轮）**：账号**关闭预置库**、仅订阅一个含唯一组件集的库时，把该集隐藏重发布后
全场没有任何 `component_set` 行——若孤儿判定设有「先识别出组件集才生效」的开关（`presentSetUkeys.size > 0`），该开关
会**整体跳过孤儿判定**，变体全量漏出（发布端正确 1 项、订阅端 3 项）。有预置/其他订阅库时，别的库的组件集会让
`presentSetUkeys` 非空，**掩盖这个分支**——用例文件里恰好还有另一个可见集时同样测不出来。正确开关是「**存在变体行**
（`hasParentIdRow`）」：零组件集时所有带 `parentId` 的行父集都无处可寻、恰恰全是孤儿；误过滤保护由识别环节承担
（父集条目还在时要么被 `type`/`isComponentSet` 识别、要么被「parentId 可解析到条目」兜底）。构造用例时必须包含
「无预置库 + 唯一组件集被隐藏」这个形态，否则前两处修复都会假通过。

### 7. UI 通信

```typescript
// 主线程 → UI
mg.ui.postMessage({ type: 'selection-updated', data: { count: selection.length } });

// 主线程接收 UI 消息
mg.ui.onmessage = (msg) => {
  switch (msg.type) {
    case 'create-rectangle': createRectangle(msg.options); break;
  }
};

// UI → 主线程（在 ui.html 中）
parent.postMessage({ type: 'create-rectangle', options: { width: 200 } }, '*');

// UI 接收主线程消息（在 ui.html 中）
window.onmessage = (event) => {
  if (event.data.type === 'selection-updated') updateUI(event.data.data);
};

// 拖放到画布（在 ui.html 中）
parent.postMessage({
  pluginDrop: {
    clientX: event.clientX,
    clientY: event.clientY,
    dropMetadata: { svg: '<svg>...</svg>' }
  }
}, '*');

// 主线程监听拖放
mg.on('drop', (dropEvent) => {
  // dropEvent: { x, y, absoluteX, absoluteY, dropMetadata }
});
```

### 8. 客户端存储

```typescript
await mg.clientStorage.setAsync('key', { theme: 'dark' });
const data = await mg.clientStorage.getAsync('key');
const keys = await mg.clientStorage.keysAsync();
await mg.clientStorage.deleteAsync('key');
// 注意：没有 clearAsync() 方法
```

### 9. 通知

```typescript
mg.notify('操作成功', {
  type: 'success',       // normal | highlight | error | warning | success
  position: 'top',       // top | bottom（小写！）
  timeout: 3000,
  isLoading: true        // 不是 loading！
});
```

### 10. 特效类型

```typescript
// 阴影
node.effects = [{
  type: 'DROP_SHADOW',   // DROP_SHADOW | INNER_SHADOW
  color: { r: 0, g: 0, b: 0, a: 0.5 },
  offset: { x: 0, y: 4 },
  radius: 8,
  spread: 0,
  isVisible: true,
  blendMode: 'NORMAL'
}];

// 模糊
node.effects = [{
  type: 'LAYER_BLUR',    // LAYER_BLUR | BACKGROUND_BLUR
  radius: 10,
  isVisible: true,
  blendMode: 'NORMAL'
}];

// 液态玻璃（MasterGo 特有）
node.effects = [{
  type: 'LIQUID_GLASS',
  depth: 1,
  dispersion: 1,
  refraction: 1,
  lightIntensity: 1,
  lightAngle: 0,
  radius: 10,
  isVisible: true,
  blendMode: 'NORMAL'
}];

// 运动模糊（MasterGo 特有）
node.effects = [{
  type: 'MOTION_BLUR',   // 注意：无 type 字段区分
  radius: 5,
  angle: 45,
  isVisible: true,
  blendMode: 'NORMAL'
}];
```

### 11. 视口控制

```typescript
mg.viewport.center = { x: 100, y: 200 };  // 支持部分设置
mg.viewport.zoom = 2.0;
mg.viewport.bound;               // Rect（只读，注意是单数 bound）
mg.viewport.rulerVisible = true;
mg.viewport.layoutGridVisible = true;
mg.viewport.scrollAndZoomIntoView([node1, node2]);
```

### 12. 字体与图片

```typescript
// 字体
const fonts = await mg.listAvailableFontsAsync();
await mg.loadFontAsync({ family: 'Inter', style: 'Regular' });
const alias = mg.getTitleByFontFamilyAndStyle('Inter', 'Bold');

// 图片
const imageData = new Uint8Array([...]);  // PNG/JPEG/GIF/WebP
const image = await mg.createImage(imageData);
const href = image.href;
const bytes = await image.getBytesAsync();

// 应用图片填充
node.fills = [{ type: 'IMAGE', imageRef: href, scaleMode: 'FILL' }];
// scaleMode: FILL | TILE | STRETCH | FIT | CROP

// 获取已有图片
const existingImage = mg.getImageByHref(href);
```
