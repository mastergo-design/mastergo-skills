# MasterGo 插件审核

## Overview

参考 SOP：`插件审核流程`（飞书 wiki `ROtJwtQyNiPwipkTijccLHdgnaf`）。

- 待审核列表页面：`https://mastergo.com/admin/home/resource_center/plugin_audit`（无权限找袁博开通）
- 审核原则：**优先处理合规审核通过的插件**（status=1）；插件通过的前提是**在 dev 环境运行插件，运行结果与插件描述一致**。
- **本 skill 不自行为插件判通过/不通过**：只负责把插件的**运行验证结果**跑出来（能否运行、运行 UI、控制台错误、与描述是否一致），把结果交给审核人；审核人明确要求"通过/不通过"时才执行审核操作。
- 特殊情况：插件有问题需要下架的，找杨鹏帮忙；程序自动合规审核用的是网易易盾。

## 前置条件

1. 本地 Chrome 已登录 `mastergo.com`（admin 账号有插件审核权限），且已打开 `dev.mastergo.com/file/:id`（dev 环境，插件审核页的文件）并保持登录。
2. 脚本通过解密本地 Chrome Cookies 获取会话凭证访问 admin API。
   - macOS 下 Chrome Safe Storage 口令在钥匙串，可通过 `security find-generic-password -w -a Chrome -s "Chrome Safe Storage"` 获取。
   - 口令**必须**通过环境变量 `MG_CHROME_SAFE_STORAGE_PASSWORD` 注入，脚本不内置任何默认值。
   - cookie 数据库路径**必须**通过 `MG_CHROME_COOKIES_DB` 注入（如 `$HOME/Library/Application Support/Google/Chrome/Default/Cookies`）。
3. 需要 Node.js ≥ 18（使用内置 `fetch` 与 `node:sqlite`）。
4. 自动运行（`--run`）需要：
   - 本地 Chrome 开了 CDP（默认 `http://127.0.0.1:9222`，`MG_CDP_ENDPOINT` 可覆盖）且已打开 dev 画布页。复用 `mastergo-web-automation` skill「无浏览器 MCP 时自起 Chrome + CDP + cookie 注入」章节启动并注入登录态。
   - `mastergo-cli` 已构建，并用 `MG_CLI_PATH` 或 `--cli <path>` 指定其 `dist/cli.js` 入口（脚本不内置本机路径）。该 CLI 封装了「运行线上插件」的 CDP 驱动（`plugin run-online` 子命令）。

## 工作流程

### 1. 拉取待审核列表

```bash
node scripts/list.js            # 默认拉取 status=1,2（人工审核中）
node scripts/list.js 0          # 合规审核中
node scripts/list.js 3          # 已发布
node scripts/list.js 4          # 审核未通过
```

status 含义：
| status | 含义 | 优先级 |
|--------|------|--------|
| 0 | 合规审核中（网易易盾自动审核） | 等自动审核出结果 |
| 1 | 人工审核中，**合规已通过** | **优先处理** |
| 2 | 人工审核中，合规未通过（`audit_reason` 有理由） | 需复审，一般按合规理由拒绝 |
| 3 | 已发布 | — |
| 4 | 审核未通过 | — |

**优先处理 status=1 的插件**。status=2 的插件合规未通过，需结合 `audit_reason`（如"违禁"、"广告"）人工复审，通常直接拒绝并写明原因。

### 2. 查看插件基本信息

```bash
node scripts/detail.js <plugin_id>
node scripts/detail.js <plugin_id> --raw   # 原始 JSON
```

重点核对：
- **插件名称 / 描述 / 分类 / 封面**：描述是后续"运行结果与描述一致"的比对基准。
- **manifest**：`permissions` 申请的权限是否与功能匹配（如 `currentuser` 需当前用户信息，`activeusers` 需协同用户列表）；`editorType` 是否合理。
- **联系方式 / 作者**：是否真实可联系。
- **审核次数 / 合规理由**：多次被拒或合规未通过的要谨慎。

### 3. 静态代码审查（辅助，供运行验证参考）

```bash
node scripts/scan.js <plugin_url> [输出目录]
```

扫描输出项与判读：
- **外部域名引用**：出现非 mastergo 官方域、非开源许可文档域的链接要逐一确认用途。
  - 常见合规外链：开源协议/文档站（opensource.org、apache.org、github.com、w3.org、vuejs.org、schema.org 等）——通常只是注释或文档，安全。
  - **风险外链**：
    - 打赏/捐赠/支付（ifdian.net 爱发电、paypal、自定义支付页）——平台视为"广告/引流"，是合规未通过（reason="广告"）的典型原因。
    - 激活码/授权服务器（如 `ohjio.com` 之类提供激活码校验的站点）——插件内私设付费授权机制，属违规。
    - 私有 websocket 中继 + 强制注册登录（如 Design Mirror 的 `psmirror.cn`）——功能型外部依赖，需评估数据是否会上传。
- **危险模式**：
  - `document.cookie` 读写 / `localStorage` 存取用户数据后外发——**数据窃取**，必须拒绝。
  - `fetch`/`XMLHttpRequest` 向外部域名 POST 用户画布数据——**数据外泄**，必须拒绝。
  - `sendBeacon`、`indexedDB`、`new WebSocket` 等——需看数据流向。
  - `eval`/`new Function`——大多来自框架（vue-i18n、three.js 等），需确认不是动态执行外部代码。
- **mg.\* 插件 API 调用**：确认只用官方 API（`mg.showUI`、`mg.document`、`mg.ui`、`mg.notify`、`mg.exportAsync` 等）。
- **中文 UI 文本**：扫描界面文案，排查涉政、色情、赌博、诈骗、诱导分享等违规内容。

> 静态审查结论只作为**运行验证的参考线索**（哪里要重点看），不作为通过/不通过的唯一依据。

### 4. 【核心】在 dev 环境运行插件验证

SOP 要求：先在审核平台复制插件内容，然后到 dev 画布通过「运行线上插件」流程实际运行，**运行结果须与插件描述一致**。只有 dev 环境有"运行线上插件"入口。

**流程原理**（已核对 master-web 源码，`apps/web/src/views/plugin/run-online-plugin/RunOnlinePlugin.vue` + `views/main/file/util/tool.ts` + `views/components/plugin/pluginDock.vue`）：
顶栏插件入口 `.mas-tool-plugin` → 菜单「运行线上插件」（仅 dev 环境显示）→ 弹窗文本域 `.run-online-plugin__input` 粘贴插件 JSON → **输入框失焦**（`handleBlur` 触发 `JSON.parse` → `addInstalledPlugin`）→ 左下角/面板生成插件图标 `.plugin-item` → 点击图标 → `pluginManager.openPlugin` 开始运行。插件 JSON 即审核列表接口的行对象（含 `plugin_id/plugin_name/plugin_manifest/plugin_logo/plugin_url/editor_type` 等，**`JSON.stringify(行对象)` 与审核平台「复制插件」按钮复制的内容一致**）。

**4a. 自动运行（推荐）**

```bash
# 1) 生成待粘贴 JSON（即「复制插件」内容），先确认能正常产出
node scripts/run-online.js <plugin_id> --prepare

# 2) 自动驱动 dev 画布运行（内部调用 mastergo-cli plugin run-online，需 9222 CDP 已开 dev 画布页）
node scripts/run-online.js <plugin_id> --run --out plugin-<plugin_id>.png --wait 8000
```

`--run` 输出结构化运行验证结果：
```json
{
  "plugin_id": 184056858911118,
  "plugin_name": "Simple 3D 矢量转2.5D~3D图形",
  "run_step": "run",
  "run_ok": true,
  "run_msg": "已点击插件图标，触发运行",
  "plugin_frame": "blob:https://dev.mastergo.com/...",
  "screenshot": "plugin-184056858911118.png",
  "console_errors": []
}
```
- `run_ok:false` + `run_step` 表明卡在哪个环节（`entry`=无顶栏插件入口 / `menu`=无运行线上插件菜单 / `textarea`=无输入框 / `icon`=失焦后未生成图标，JSON 可能不合法）。
- `plugin_frame` 非空表示插件 UI iframe 已加载。
- `console_errors` 列出运行期间控制台 error/warning（超出 200 条截断，最多保留 20 条）。
- `screenshot` 为插件运行后的整页截图（含插件 UI 浮层），用于肉眼/视觉确认插件实际运行效果。

**4b. 手动运行（自动失败/兜底）**

打开 dev 画布 → 顶栏插件入口 → 运行线上插件 → 把 `--prepare` 输出的 JSON 粘贴到"插件内容"输入框 → 点击输入框外任意处（触发失焦）→ 等左下角/面板出现插件图标 → 点击图标运行。

**观察要点**：
- 插件能否正常启动、UI 是否渲染（截图确认）。
- 功能与插件描述是否一致（描述说导出 SVG，实际能否导出）。
- 运行中是否弹出违规内容、广告、外部跳转、诱导登录/付费。
- 是否在异常收集数据（控制台网络请求、`console_errors`）。

### 5. 输出运行验证结果（不自行审核）

把第 4 步产出的运行验证结果**如实汇总输出**，包括：
- 插件是否能运行、运行卡点（`run_ok` / `run_step` / `run_msg`）。
- 插件 UI iframe 是否加载（`plugin_frame`）。
- 运行截图（`screenshot`）。
- 控制台 error/warning（`console_errors`）。
- **运行结果与插件描述的一致性观察**（哪些点一致、哪些点不符合）。
- 静态审查（第 3 步）发现的值得注意点（外部域名/危险模式），供审核人综合判断。

**本 skill 到此为止，不调用 audit.js 判通过/不通过**。把以上验证结果交给审核人（用户）。

### 6. 执行审核操作（仅在用户明确要求时）

用户基于运行验证结果明确要求"通过/不通过"后，才执行：

```bash
node scripts/audit.js <plugin_id> pass                    # 审核通过（发布至插件社区）
node scripts/audit.js <plugin_id> reject "不通过原因"      # 审核不通过（开发者会看到原因）
```

- 通过：确认弹窗提示"审核通过后，{插件名}插件将发布至插件社区，请谨慎操作"。**通过即发布，务必谨慎**。
- 不通过：必须写明原因（≤500 字），开发者将收到审核结果。

API 参考（供脚本维护用）：
| 操作 | 方法 | 路径 | 参数/body |
|------|------|------|-----------|
| 列表 | GET | `/admin/community/api/plugin/audit/list` | `status, page_num, page_size, start_time, end_time, author_id, plugin_id` |
| 详情 | GET | `/admin/community/api/plugin/audit/detail` | `plugin_id` |
| 审核 | POST | `/admin/community/api/plugin/audit` | 通过 `{plugin_id, status:3}`；拒绝 `{plugin_id, status:4, audit_msg}` |

响应 `{"code":"OK"}` 即成功。

## 审查红线（遇到即提醒，不自行拒绝）

1. 窃取用户数据：读取画布/用户信息后发送到外部服务器。
2. 植入恶意代码：eval 执行外部下发的代码、动态注入脚本。
3. 私设付费墙：激活码、私服授权、强制跳转支付（合规易盾会标"广告"）。
4. 违规内容：涉政、色情、赌博、诈骗、诱导分享。
5. 与描述不符：manifest 权限申请远超功能需要，或功能名不副实。

以上红线项在运行验证结果中**如实标注**（如"检测到外部域名 X，疑似打赏页"），由审核人决定是否拒绝。

## 脚本清单

| 脚本 | 作用 |
|------|------|
| `scripts/mg-auth.js` | 解密 Chrome cookie，构造 admin API 认证头 |
| `scripts/list.js` | 拉取待审核列表（按 status 过滤） |
| `scripts/detail.js` | 获取插件审核详情 |
| `scripts/scan.js` | 下载插件包 + 静态代码审查扫描 |
| `scripts/run-online.js` | 生成「运行线上插件」JSON（`--prepare`），或调用 mastergo-cli 自动驱动 dev 画布运行（`--run`） |
| `scripts/audit.js` | 执行审核通过/不通过（**仅用户明确要求时**） |

> **前置环境变量**（`mg-auth.js` 只会读环境变量，不含任何内置凭据）：
>
> ```bash
> export MG_CHROME_SAFE_STORAGE_PASSWORD="$(security find-generic-password -w -a Chrome -s 'Chrome Safe Storage')"
> export MG_CHROME_COOKIES_DB="$HOME/Library/Application Support/Google/Chrome/Default/Cookies"
> ```
>
> 两者都必填，缺失时脚本会直接报错并给出上面的命令，不会回退到任何硬编码值。

## 常见问题

- **403/401**：cookie 过期或未登录 admin 账号，重新在 Chrome 登录 mastergo.com。
- **`Value is too large...`**：读 cookies 库时 `expires_utc` 溢出，SQL 里用 `CAST(expires_utc AS TEXT)` 避免（脚本已处理）。
- **解密出乱码**：Chrome 加密方案是 `v10 + 16字节IV + AES-128-CBC`，解密后要再**去掉 16 字节常量前缀**才是 cookie 值（脚本已处理）。
- **插件包不是 zip 而是 HTML/JS**：MasterGo 插件包构建后可能以单文件 HTML/JS 形式存储，直接按文本扫描即可。
- **找不到审核页面权限**：找袁博开通 admin 插件审核权限。
- **需要下架已发布的问题插件**：找杨鹏协助。
- **`--run` 报"未找到顶栏插件入口"**：当前 CDP 打开的页面不是 dev 画布 `/file/:id` 页，或页面还没加载完；确认浏览器已打开 dev.mastergo.com 的 /file 页。
- **`--run` 报"未找到运行线上插件菜单项"**：当前不是 dev 环境（生产环境无此入口）；确认是 dev.mastergo.com。
- **`--run` 报"失焦后未生成插件运行图标"**：粘贴的 JSON 不是审核行对象（`JSON.parse` 失败或字段缺失）；用 `--prepare` 重新生成。
- **找不到 mastergo-cli**：到 `~/ZCodeProject/mastergo-cli` 执行 `pnpm build`，或用 `MG_CLI` 指定 dist/cli.js 路径。
