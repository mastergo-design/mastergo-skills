# Changelog

## [2026-12-06] v0.10.2
- 场景路由新增 C：插件运行期错误日志（指向 mastergo-plugin-error-logs）


## [2026-12-03] v0.10.1
- api-update-workflow 废弃提示回链 §0′


## [2026-12-02] v0.10.0
- 常见陷阱表新增一行：**判顶层节点不能用 `getRootNodeById(id) === null`** —— 该函数只有 id 不存在时才返回 null，顶层节点的「顶级父图层」是它**自身**（`masterstructrue bind_extension.cpp` 实现如此；e2e 用例 `getRootNodeById对顶层节点返回自身` + `host-contracts.md` A1 均已实证）。按旧文档写 `if (root === null)` 判顶层**永远不成立**。正确写法 `getRootNodeById(id).id === id`。来源：mastergo-plugin-docs MR !231（2026-12-02 已合 master）。

## [2026-11-26] v0.9.1
- W008 收敛：触发词迁 router，描述只留独有术语


## [2026-11-19] v0.9.0
- **新增「跨仓协作硬约束」五条**（来源：2026-11-19 同日连处理 plugin-docs !226/!227、plugin-typings #167 三个真实事故）——全部是「本地全绿、CI/MR 才炸」类型，正文见 `references/api-update-workflow.md`，SKILL.md Part B 顶部给速查：
  - **① mastergo-plugin-docs 的 `buildTest` 强制「文档源改动必须随 MR 提交 llms 产物」**：CI 跑 `node build.js --check` 校验 `docs/public/llms*.txt`（尤其 `llms-full.txt`）与 `docs/` **逐字节同步**；只改 `docs/apis/*.md` 不重新生成 → CI 红，报错像"产物与源不一致"，实为漏生成步骤。`build.js` **零依赖**（只用 node 内置 `fs`/`path`），沙箱可直接跑，**提交前必跑**。
  - **② `docs/updates/index.md` 顶部「同版本号章节」是高频冲突点**：每个文档 MR 都在顶部新建 `# vX.Y.Z`（!226 与 !227 都建了 `# v2.7.0`），冲突形态隐蔽——**不是改同一行，而是两边各插一段**。解法=合并为**单个**章节（发布时间沿用先合入方），两组条目共存。解完**必须重跑 `node build.js`**（实测纯追加场景下自动合并产物与重新生成逐字节一致，但校验不能省）。
  - **③ 顺带更正阶段 2 的旧描述**：原文写「在 `docs/updates/` 下创建新的 `YYYY-MM-DD.md` 文件」**与实际仓库不符**，实际做法是往 `docs/updates/index.md` 顶部追加版本章节，没有按日期分文件。
  - **④ plugin-typings 同一 interface 里两分支各加「同名成员」→ 自动合并不报冲突、静默产出重复声明**：v0 版 #167 与 v1 版 #168 都在 `MGEventCallbackMap` 加了 `variablemodechange`，**插入位置不同**（非同一行）→ git 三方合并认为无冲突、两份都留 → 编译时 `TS2300 Duplicate identifier` 才暴露。**核心判据：冲突标记消失 ≠ 合并正确**，解完 typings 冲突必须 `tsc --noEmit`（借 `master-web/node_modules/.bin/tsc`，`csstype` 缺失是该仓既有告警）。同功能多分支并行时先确认哪版已合入 master，冲突区一律取**已合入侧**形态，另一侧只保留它独有的注释增强等非冲突增益。
  - **⑤ 沙箱里 `git credential fill` 会交互挂起（137）**：改从历史会话 grep `PRIVATE-TOKEN: ?[A-Za-z0-9_-]{20,26}` 取 token，**先 `curl /user` 验活再用**，别拿过期 token 解完冲突才发现推不上去。
  - 配套纪律：三个仓的主 checkout 常停在别的分支且有未提交改动（不能动）→ **worktree 是默认姿势**，`git -C <repo> worktree list` 先看有没有现成的；分支被占用时 `git checkout` 会 fatal 提示，别硬来。路径口径：`mastergo-plugin-docs` 在 `mg-docs/`（不是 `mg/`），worktree 统一 `~/code/mg/worktrees/<repo>/<branch>`。
- description 未改（场景 B 语义已被「更新插件类型/文档」覆盖，字符数已达软门槛）。

## [2026-11-11] v0.8.0
- 拆分正文至 references/（lint W003 整改）


## [2026-11-11] v0.7.5
- description 压缩至 300 字符内（lint W002 整改）

## [2026-10-23] v0.7.4
- 团队库小节补「零组件集陷阱」（第三轮实测）：账号关闭预置库、唯一组件集被隐藏剔除后全场无
  `component_set` 行，「先识别出组件集才启用孤儿判定」的开关（`presentSetUkeys.size > 0`）会整体跳过
  判定、变体全量漏出（发布端 1 项、订阅端 3 项）；有预置/其他库时其组件集掩盖该分支。正确开关是
  「存在变体行」；误过滤保护由识别环节承担。构造用例必须含「无预置库 + 唯一集被隐藏」形态。

## [2026-10-22] v0.7.3
- 团队库小节补充「孤儿变体在两个出口都要过滤」：发布端 `getPublishedTeamLibraryAsync` 与订阅端
  `getTeamLibraryAsync` / `mg.teamLibrary` 是**两套数据两条过滤链**，只修一边时另一边仍会枚举到孤儿变体、
  导入照样报 `Failed to import component by ukey`（症状像「修复没生效」）。
- 点出订阅端额外陷阱：老实现「收集 `.` 前缀隐藏集 ukey，库内没有就提前 `return` 原库」，
  父集被服务端剔除后库里只剩变体行、一个 `.` 名字都没有 → 直接原库返回。
- 记录 live 验证前提：订阅端需当前账号在该文件有 `get-team-library` 权限，否则
  `/api/v1/users/team-libraries*` 403、`libraryList` 恒空，`getTeamLibraryAsync()` 返回「空列表」≠ 修复生效。
## [2026-10-22] v0.7.2
- 团队库小节新增「发布快照 `mg.getPublishedTeamLibraryAsync()` 的数据形态」：返回结构是
  `{name,id,version,componentList,style,collections}`（**没有 `components`**，`style` 是按类型分的对象），
  单行含 `ukey` / `componentSetUkey`；并记录 `.` 前缀隐藏组件集重新发布后服务端会整条剔除
  `component_sets`、只留孤儿变体行的行为，以及据此判断「前端过滤 vs 服务端漏删」的排查顺序。
## [2026-10-18] v0.7.1
- 新增公开仓同步标记，配合 `scripts/sync-mastergo-public.sh`（白名单同步，只放行插件 API 内容）：
  内部实现细节整块用 `<!-- public:drop-start -->`…`<!-- public:drop-end -->` 包起来（第 18 节「已知缺口 / 命令契约 / 实施清单 / 待改源码」），
  行内内部措辞用 `<!-- public:drop -->…<!-- /public:drop -->`（连线限制两条 bullet 的宿主内部函数名与 schema 正则）
- 两条 bullet 改为公开可用的说法（「CONNECTOR 节点不承载交互」「显式禁止传入 CONNECTOR 子节点」），内部细节保留在标记内
- 公开版因此可从本 skill 直接生成：`bash scripts/sync-mastergo-public.sh --apply`（生成结果与公开仓现行 SKILL.md 逐字一致）
## [2026-09-18] v0.7.0
- chore: 合并 `mastergo-plugin-api` + `mastergo-plugin-audit` 进本 skill（插件开发/API 同步/社区审核本就同属插件域）
- 新增「附录 A · 插件 API 同步维护工作流」（原 plugin-api：三仓库 typings/docs/单测同步）
- 新增「附录 B · 插件社区审核工作流」（原 plugin-audit：拉列表→运行线上插件验证→输出结果不自行判通过；`scripts/` 迁入 6 个脚本 list/detail/scan/run-online/audit/mg-auth）
- 触发词补充审核类；`mastergo-web-automation` 内 `mastergo-plugin-api` 引用改为 `mastergo-plugin`
- 删除 `mastergo-plugin-api` / `mastergo-plugin-audit` 两个目录，下游软链已重指向 `mastergo-plugin`


## [2026-07-31] v0.6.0
- 新增开发指南补遗：插件发布流程、网络请求注意事项、Vue/React 模板、动画、Drop 事件、图片数据处理


## [2026-07-31] v0.5.0
- 新增智能容器节点 (IntelligentContainerNode/GLSL shader) 和文本子图层节点 (TextSublayerNode) API 章节


## [2026-07-30] v0.4.0
- 新增 mg.variables 变量系统、mg.WebSocket 通信、原型交互类型 (Reaction/Trigger/Action/Transition/Easing) 三个核心 API 章节


## [2026-06-17] v0.3.0
- Init: chore: consolidate mastergo plugin skills + update mcp oncall

<details>
<summary>History (3 commits)</summary>

3f5a2a8 sync: update mastergo-plugin, fund-valuation, loop-agent from local
e60e2f4 update mastergo-plugin skill
dc9298c chore: consolidate mastergo plugin skills + update mcp oncall

</details>
