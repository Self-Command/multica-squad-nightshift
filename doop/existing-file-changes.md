# NIGHTSHIFT 既有文件改动清单

本文件列出把 Sigma 完整替换为 Doop 时，现有 NIGHTSHIFT 仓库的精确改动。不要在迁移前提前修改；与 `agents/doop.md`、两个新 Skill 和 `doop/` 目录在同一迁移提交/分支完成。

## 1. 新增文件

- `agents/doop.md`：完整 Design Engineer 定义，继承 Sigma 职责并加入 Doop 画布/Token/公开 URL 边界。
- `skills/doop-canvas/SKILL.md`
- `skills/doop-tokens/SKILL.md`
- `doop/README.md`
- `doop/migration-runbook.md`
- `doop/operator-guide.md`
- `doop/acceptance-tests.md`
- `doop/existing-file-changes.md`
- `doop/mcp/doop.mcp.json.example`
- `doop/mcp/README.md`
- `doop/config/doop.env.example`

## 2. 活跃文件替换规则

对下列活跃文件做**角色引用替换**，不改变其他成员职责、门禁或文件结构：

- `@sigma` → `@doop`
- 作为 Agent 名称的 `Sigma` → `Doop`
- Skills/MCP 矩阵中的 `sigma` 行改为 `doop` 行
- 历史 CHANGELOG 的既有版本记录不回改

### `README.md`

1. 顶部 roster 表：删除 `@sigma` 行，加入 `@doop` 行（Design engineer；设计系统、Token、Storybook、Doop 画布、系统级可访问性）。
2. Squad 架构成员行：`@sigma` → `@doop`。
3. Squad Instructions 路由块：`design system/UX/components → @sigma` → `→ @doop`；`@sigma before @palette` → `@doop before @palette`。
4. Skills 矩阵：原 `sigma` 行的 6 个 Skills 全部保留，并追加 `doop-canvas`、`doop-tokens`，行名改 `doop`。
5. MCP 矩阵：原 `sigma` 行改为 `doop`；MCP 改为 `Doop · GitHub · Playwright/browser · Context7`（不列 Figma）。
6. 自定义 Skill 归属表：
   - `component-standards`: `doop, palette`
   - `a11y-audit`: `doop, palette`
   - `design-tokens`: `doop`
   - `critique-protocol`: `doop`
   - 新增 `doop-canvas`: `doop`
   - 新增 `doop-tokens`: `doop`
   - `asd-ste100`: all agents（不变）
7. 标准 Feature 工作流：`@sigma` → `@doop`；`@doop` 的设计交付包含 Doop Canvas/Frame ID、截图/内嵌 PDF、Token/组件交接。
8. “Growing the squad”类说明保持通用；不把它改成让 Sigma 与 Doop 并存。
9. 顶部 “Version 2” 历史回顾若保留 `Canvas → Sigma`，必须明确是历史记录，不得出现在当前 roster/route/matrix 中；若要彻底清除活跃 README 的 Sigma 字样，可改写为“历史版本记录见 CHANGELOG”。
10. 自定义 Skill 总数从 26 更新为 28（顶层概览与 “All 26 are written” 两处）；`frontend-design` 是 Anthropic 公共 Skill，不计入仓库自定义 Skill 数。

### `agents/_team-instructions.md`

1. §3 roster 表：`@sigma` 行替换为 `@doop`，Owns 加入 Doop 画布并与原设计系统/Token/组件/Storybook/UX/UI/系统无障碍一致；Handoff 仍为产品范围→@wire、功能组装→@palette。
2. `@wire` Handoff 的 `Pixels → @sigma` 改为 `Pixels → @doop`。
3. `@palette` Handoff 的 `design language → @sigma` 改为 `design language → @doop`。
4. §6 排序门禁：`@sigma shapes the design` → `@doop shapes the design`；`@sigma before @palette` → `@doop before @palette`。
5. §7 Feature workflow：`@sigma` → `@doop`；保留 design options、system components、contract-first build 顺序。
6. §8/§11 中若出现 Sigma 名称，只替换角色引用，不改变报告、语言或制品标准。

### `agents/palette.md`

1. 配置表 Skills 中 `shared with @sigma` → `shared with @doop`（`component-standards`、`a11y-audit`）。
2. Role/Principles/How you work/Boundaries 中所有作为设计系统所有者的 `@sigma`/`Sigma` → `@doop`/`Doop`，包括：
   - 组合 `@sigma` 的组件 → `@doop` 的组件；
   - `Needs @sigma` → `Needs @doop`；
   - design language 属于 `@sigma` → `@doop`。
3. 不改变 `palette` 的前端职责、技能集或 MCP；Doop 写 Key 不授予 `palette`。

### `agents/wire.md`

1. Sequencing/Handoff 中设计先行下一责任人 `@sigma` → `@doop`。
2. Boundaries 中“不设计 pixels（@sigma）” → `@doop`。
3. 其余产品职责不变。

### `agents/jinx.md`

1. 产品内语言归属 `@sigma` and `@quill` → `@doop` and `@quill`。
2. 营销/品牌职责与 Operator 发布批准规则不变。

### `skills/README.md`

1. 归属表中 Sigma 全部改为 Doop：`component-standards`（doop, palette）、`a11y-audit`（doop, palette）、`design-tokens`（doop）、`critique-protocol`（doop）。
2. 新增 `doop-canvas`（doop）与 `doop-tokens`（doop）条目。
3. `asd-ste100` 的 all agents 不变。
4. 首段 “Twenty-six `SKILL.md` knowledge packs” 更新为 “Twenty-eight”，与实际 28 个自定义 Skill 一致。

### `acceptance-tests.md`

1. 保留现有 T1–T11。
2. 增加一节“Doop/Sigma 替换验收（D1–D8）”，引用本包 `doop/acceptance-tests.md`，并说明 D8 必须在 NIGHTSHIFT 路由切换后验证。
3. 把任何引用 `@sigma` 的现有验收说明改为 `@doop`；历史/示例若明确是记录则保留并在迁移说明中注明。

### `CHANGELOG.md`

在顶部新增 `## [Unreleased]`（不修改历史版本记录），记录：

### Added
- `doop` Design Engineer 完整接替 Sigma；新增 `doop-canvas`、`doop-tokens` 与 `doop/` 运维包。
- 复用既有 6 个通用设计/表达 Skills；补充 GitHub、Playwright/browser、Context7、Doop MCP 绑定要求。

### Changed
- NIGHTSHIFT roster、Squad 路由、Skills/MCP 矩阵和活跃工作流从 Sigma 切换到 Doop；所有小队设计任务由 @trigger 路由给 @doop。
- 设计画布从 Figma 切换为 Doop；代码侧 Token/DTCG、Storybook、组件与可访问性职责保持。

### Removed
- `@sigma` 从活跃 Squad、路由和活跃仓库文件移除；Multica 中归档而非硬删除，历史保留。

### Security
- 明确 Doop `/i/`、`/a/` 与 PNG/JPG 导出的公开 URL 风险；私有网络/零信任或显式风险接受为上线门槛。

## 3. 在切换提交中删除活跃旧 Agent 文件

与 Squad 路由切换和活跃引用替换在同一个迁移 PR/提交中完成：

- 从活跃树删除 `agents/sigma.md`；git 历史保留完整旧文件，回滚使用 revert；
- 不在 `agents/` 中保留会让人误以为 Sigma 仍活跃的第二份文件；
- 在 `README.md`/`CHANGELOG.md` 只保留一条迁移说明，不保留 Sigma 在活跃路由表中的行。

## 4. 验证

```powershell
rg -n -i "\bsigma\b|@sigma" agents README.md skills acceptance-tests.md
```

预期：无活跃角色/路由/技能归属引用；只允许在明确的迁移历史说明或历史 CHANGELOG 中出现。
