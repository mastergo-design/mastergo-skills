# Changelog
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
