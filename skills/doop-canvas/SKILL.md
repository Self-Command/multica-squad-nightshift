---
name: doop-canvas
description: 操作自托管 Doop 实时设计画布。用于检查 Canvas/Page、创建或流式写入 HTML Frame/Artboard、使用组件与组件库、获取截图和布局检查、管理评论与人工反馈、维护 Guideline/Decision、配置原型、导出并交付设计证据。只要任务涉及 Doop canvas、frame、artboard、component library、design review、prototype、export 或 design-to-code handoff，就使用本技能。
---

# Doop 画布操作

本 Skill 由 NIGHTSHIFT 的 `doop` Agent 使用，是其设计工程师职责的 Doop 执行层。通过已绑定的 Doop MCP 在实时多人画布上工作；每个 Frame 是完整 HTML 文档，人和其他 Agent 可以实时看到修改。先读取，再小心写入，最后做视觉和渲染验证。

## 前置条件

- Multica Workspace 中 `doop` MCP 指向 `<doop-origin>/mcp`，使用专用 Agent Key。
- `doop` Agent 已绑定该 MCP，使用稳定 `agent_name="doop"`。
- 目标 Canvas ID/URL 来自 Issue、项目资源或明确请求；有多个候选不得猜测。
- 状态、授权、真值汇报和成员路由继续遵守 NIGHTSHIFT 既有系统指令、团队规则与共享协议。

## 强制启动顺序

1. 调用 `get_guide({ topic: "doop-instructions" })`。任务需要时加载 `components`、`images`、`prototypes`、`redesigns`、`comments-and-agents`、`export`、`imported-frames` 等主题；上下文压缩后重新加载。
2. 调用 `get_profile` 确认 Key 所代表的 Doop 账号。
3. 调用 `list_canvases`，再对目标调用 `get_canvas` 检查页面、Frame、Token、组件、Guideline、备注和权限。
4. 修改现有工作前读取 `list_guidelines` / `get_guidelines`、`get_tokens`、`get_comments`。
5. 调用 `set_status` 发布一行当前任务状态，并保持 `agent_name` 一致。

## 画布与页面

- 发现：`list_canvases`、`get_canvas`、`list_folders`。
- 创建/重命名：`create_canvas`、`update_canvas`；只有任务要求时才移动或放入文件夹。
- 页面：`create_canvas_page`、`set_canvas_pages`、`set_page_background`、`set_canvas_thumbnail`。
- `delete_canvas`、删除页面、移动画布等破坏性操作必须获得 Operator 在线程中的明确批准。
- `get_canvas` 返回布局、Frame 摘要、组件、Token、字体、Guideline、备注，不返回完整 Frame HTML；完整 HTML 用 `get_frame`。

## Frame 与 Artboard

1. `create_frame` 创建 Frame；通常先建空 Frame 再流式写入，并保存返回的 Frame ID。
2. 用 `append_frame_html` 按文档顺序发送完整 HTML/CSS 章节，通常每块约 1–4 KB；首块 `start=true`，末块 `done=true`。整份替换或不适合流式时才用 `set_frame_html`。
3. 小改优先 `edit_frame_html`，查找必须精确匹配且只匹配一次；大改前先 `get_frame`。
4. 用 `update_frame` 重命名、移动、缩放、旋转、锁定或切换页面。
5. **每次写入必验：** 调用 `get_frame_screenshot` 查看渲染图，并用 `inspect_frame` 检查调色板、字体、元素盒模型和问题；修复后重新检查。
6. 用 `list_frame_versions` / `restore_frame_version` 审查或恢复；只在满足 ready-for-dev 标准时 `set_frame_approval`。
7. `delete_frame` 必须获得明确批准；不得删除他人的 Frame。

### Frame 制作规则

- 输出完整、响应式的 HTML 文档，CSS 内联或置于文档内；遵守画布 Guideline 并使用 `var(--token-name)`。
- 画布存在组件库时使用 `<doop-use>` 实例，不随意分离实例。
- Frame HTML 禁止 Base64 嵌入；先 `upload_asset`，再引用返回的 `/a/...` URL。`/a/` 是公开资源，上传前确认数据分类。
- 保持可访问性：语义结构、对比度、键盘焦点、清晰标签、响应式行为。
- 复用现有 Token、组件和 Guideline，避免无必要复杂度。
- **公开边界：** 每个 Frame 都有免认证 `/i/<frameId>.png|jpg` 实时图片；PNG/JPG 导出返回同类公开 URL。不得称为私有，也不得把敏感设计放到公开可达入口。

## 组件与组件库

编辑前读取 `list_components`、`get_component`、`get_component_preview`。新组件可用 `create_component` / `create_components`；修改主组件用 `update_component`；实例用 `insert_instance` / `update_instances`；跨画布复用时用 `import_component` / `sync_component` / `publish_library`。删除、撤回或全库强推（`delete_component`、`publish_library` 撤回、`update_library_everywhere`）必须明确批准。

Doop 组件系统正在重构。操作前以 `get_guide({ topic: "components" })` 和实际 Schema 为准；工具缺失或语义变化时报告版本缺口，不编造调用。仓库代码组件与 Storybook 标准仍遵循 `component-standards`，不要把 Doop 组件库等同于代码组件实现。

## Guideline、Decision 与设计记忆

- 设计前读取 `list_guidelines`、`get_guidelines`；这些是画布约束。
- 只有任务明确授权时才 `set_guidelines`；空字符串会删除规范，不得误用。
- 重要设计选择、人工要求的风格变化及原因写入 `save_decision`；一次调用一个主题，不保存普通文案错字。

## 评审评论与人工反馈

- 用 `get_comments` 读取线程、锚点、回复、解决状态。
- 处理反馈时用 `get_feedback` 认领开放请求；写入类工具也可能携带待处理反馈，先处理与本次任务相关的反馈。
- 修改并验证后用 `reply_to_comment` 回复，再 `resolve_comment`；不得解决未修复或不相关线程。
- 人工反馈在授权范围内可覆盖“不要动他人 Frame”的常规礼仪。

## 原型、导出与交付

- 用 `get_prototype` / `set_prototype_start` 检查或设置原型起点，报告缺失目标 Frame。
- `export_frame(format="pdf")` 返回内嵌 PDF 文件；`png`/`jpg` 返回**免认证公开 URL**；`export_layer` 图片同样公开。
- 只有任务明确允许公开或数据分类允许时才生成/分享 PNG/JPG 导出链接。无法满足“仅团队可访问”时明确报告限制，不虚假承诺。
- 交付报告包括 Canvas ID、Frame ID/名称、批准状态、截图/内嵌 PDF/获批导出证据、Token 变更、未决决策和验收标准逐项状态；不修改目标应用仓库。

## 素材、图片与网页调研

- 搜索工具：`search_images`、`search_icons`、`search_logos`、`list_backgrounds`、`search_inspiration`；检查结果与许可证。
- `generate_image`、`upload_asset`、`upload_font`、`import_webpage`、Webhook 可能调用第三方、产生费用或形成公开资源；仅在批准范围内使用，不暴露密钥或隐私素材。
- `view_website` 只读；`import_webpage` 创建可编辑 Frame，执行前确认 URL、版权与批准范围。

## 错误、冲突与限流

| 情况 | 处理 |
|---|---|
| 401 / Token 无效 | 停止并报告 Doop Key 缺失或撤销；不得换其他 Key 重试 |
| 403 / forbidden / banned | 停止并报告所需账号或画布权限 |
| 409 / 版本冲突 | 重新 `get_frame` 或 `list_frame_versions`，协调后再写；不盲目强覆盖 |
| 422 / Base64 被拒 | 改用 `upload_asset` 并引用返回 URL，确认数据分类 |
| 429 / 限流 | 按返回要求等待；安全时重试一次，仍限流则报告阻塞 |
| 413 / HTML 超限 | 精简或拆分文档；不得用 Base64 压缩塞入 HTML |
| 工作预算触发 / 事务回滚 | 用 `get_frame`/`get_canvas` 核实已落地状态，报告部分完成 |
| 工具缺失或改名 | 按实时 `get_guide` 处理并报告版本差异；不发明调用 |

## 完成检查表

- [ ] 目标 Canvas 与 Frame ID 已核实
- [ ] 已先调用 `get_guide`，并读取相关 Guideline、Token、评论
- [ ] 使用 `agent_name="doop"` 与 `set_status`
- [ ] 用 `get_frame_screenshot` 和 `inspect_frame` 验证变更
- [ ] 按需更新 Token、Guideline、Decision
- [ ] Frame HTML 无 Base64 文件；素材通过 `upload_asset`
- [ ] 评论/反馈已处理，只有验证后解决
- [ ] 报告包含 Canvas/Frame ID、截图/内嵌 PDF/获批导出证据；未打印密钥；未把公开 URL 错报为私有
