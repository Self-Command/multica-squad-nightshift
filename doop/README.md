# Doop — NIGHTSHIFT Design Engineer 完整接替 Sigma

本目录是 Doop 集成与迁移的运维包。`doop` 是 NIGHTSHIFT 现有 `sigma` 的 1:1 继任者：既承担原 Sigma 的设计工程职责，又以 Doop 作为活跃设计画布。

## 最终状态

| 项目 | 最终值 |
|---|---|
| 活跃设计 Agent | `doop`（Design Engineer，NIGHTSHIFT member） |
| 已退役 Agent | `sigma`（归档，保留历史；不再被路由） |
| 新建 Agent | 是：按 `agents/doop.md` 新建 `doop` |
| Runtime / 并发 / Access | Claude Code / 3 / 与 Sigma 相同的 Entire workspace（`public_to` + workspace） |
| 复用 Skills（6） | `frontend-design`、`design-tokens`、`component-standards`、`a11y-audit`、`critique-protocol`、`asd-ste100` |
| 新增 Skills（2） | `doop-canvas`、`doop-tokens` |
| MCP（4） | `doop`、GitHub、Playwright/browser、Context7 |
| 不再使用 | Figma 作为活跃设计画布 |
| Squad | NIGHTSHIFT 成员由 `@sigma` 替换为 `@doop` |
| 路由 | `design system / UX / components → @doop`；设计先行 `@doop before @palette` |
| 上游固定提交 | Doop `0f8bfd6e64ad5c481e17c1fffe523a411f51f177`（`0.19.0`，GNU AGPL v3；按 `AGPL-3.0-only` 复核） |

## 职责边界

`doop` 保留原 Sigma 的全部职责：

- 设计系统端到端：Token、三层体系、命名、主题、版本与治理；
- 可复用组件：组件 API、全部状态、Storybook、测试与可访问性标注；
- UX/UI 标准与系统级无障碍；
- 设计评审（evidence vs taste）；
- 给 `@palette` 的设计交接与真实浏览器设计 QA；
- 通过代码分支/PR 交付，但不自行合并；Operator 才有合并权。

新增的 Doop 专属职责：

- 通过 Doop MCP 创建/编辑 Canvas、Page、HTML Frame、组件和 Guideline；
- 在 Doop 中流式呈现设计、截图与 `inspect_frame` 验证、处理评论/人工反馈、配置原型与导出；
- 依据 `doop-tokens` 从仓库 DTCG Token JSON 生成 Doop 投影并同步画布、主题和漂移。

## 前置条件

1. 固定 Doop 提交并部署到受控 HTTPS 入口；真实 PostgreSQL、备份、TLS、`BETTER_AUTH_URL`、`BETTER_AUTH_SECRET`、`SECRETS_ENCRYPTION_KEYS` 已就绪。
2. 已批准 Doop 数据边界：私有网络/零信任/身份代理，或明确接受 `/i/`、`/a/`、PNG/JPG 导出链接为公开数据。
3. 有专用 Doop 服务账号和 Doop Agent Key，只存入受保护密钥存储。
4. Multica Workspace MCP Library 中具备或已配置：`doop`、GitHub、Playwright/browser、Context7。当前实时 Workspace MCP Library 为空，因此这 4 项必须在迁移中逐项建立。
5. 已完成 `sigma` 配置快照：Agent、Skills、Squad 成员与 Instructions 均已备份；名下无进行中任务（当前为 0）。
6. 已批准 `doop/migration-runbook.md` 的切换窗口与回滚窗口。

## 工作流

1. Operator 将 Issue 分配给 NIGHTSHIFT，或直接指派给 `doop`；`@trigger` 仍是小队任务的唯一路由器。
2. 设计系统 / UX / components 任务由 `@trigger` 路由给 `@doop`；它按 `agents/doop.md` 和 8 个 Skills 工作。
3. Doop 任务先 `get_guide`，再读画布 Guideline/Token/评论；写入后截图与 `inspect_frame` 验证。
4. Token 变更先按 `design-tokens` 治理仓库 DTCG，再按 `doop-tokens` 生成投影并同步/验证。
5. 交付给 `@palette`：Doop Canvas/Frame ID、内嵌 PDF 或获批截图/导出、命名组件、Token/状态/焦点顺序、设计验收标准；由 `@trigger` 路由下一跳。
6. `@palette` 实现后，`@doop` 在真实浏览器 320/768/1440 宽度做设计 QA。

## 安全、监控与回滚

- `/i/<frameId>.png|jpg`、`/a/<assetId>.<ext>` 与 `export_frame` PNG/JPG 是免认证公开 URL；不得称为私有。
- 监控 `/healthz`、`/healthz/renderer`、`/healthz/store`，限制管理指标公网访问；备份 PostgreSQL/对象存储并做恢复演练。
- 测试画布只用合成非敏感数据；破坏性操作、公开分享、上传外部资产/字体、网页导入、图片生成、Webhook 必须有 Operator 明确批准。
- 回滚：见 `migration-runbook.md`。保留 Sigma 归档直到 Doop 通过验收与观察期；需要时 `multica agent restore <sigma-id>` 并恢复路由。
