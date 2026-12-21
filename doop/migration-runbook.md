# Doop 接替 Sigma 迁移与回滚手册

## 目标与原则

- 新建 `doop`，完整承接 `sigma` 的 NIGHTSHIFT Design Engineer 职责。
- 最终只保留 `doop` 一个活跃设计负责人；`sigma` 归档，不硬删除。
- 迁移期间先验证 Doop，再切路由，再归档 Sigma；任何阶段都可回滚。
- 不修改其他 Agent（palette/wire/valve/...）的职责；只更新活跃文档中的设计负责人引用和 Doop 所需能力。
- 当前阶段只评审，未执行任何命令。

## 准备迁移分支

从当前 NIGHTSHIFT 提交创建迁移分支，并在分支中加入 `agents/doop.md`、两个 Doop Skill、`doop/` 运维文件；**先不修改活跃引用、不删除 `agents/sigma.md`、不合并**。后续创建 Agent 时从该分支读取 `agents/doop.md`。切换通过后，同一分支再完成 `doop/existing-file-changes.md` 的活跃文件替换并移除 `sigma.md`。

## 0. 变更前快照（只读）

保存以下只读输出到 Git 之外的受保护目录，记录操作者、时间、目标 Workspace：

```powershell
$m = "C:\Users\BY9700\.multica\bin\multica.exe"
$snap = "<protected-snapshot-dir-outside-git>"
New-Item -ItemType Directory -Force -Path $snap | Out-Null
& $m workspace list --output json | Out-File -Encoding utf8 "$snap\workspace.json"
& $m agent list --output json | Out-File -Encoding utf8 "$snap\agents.json"
& $m agent get <sigma-agent-id> --output json | Out-File -Encoding utf8 "$snap\sigma-agent.json"
& $m agent skills list <sigma-agent-id> --output json | Out-File -Encoding utf8 "$snap\sigma-skills.json"
& $m agent mcp list <sigma-agent-id> --output json | Out-File -Encoding utf8 "$snap\sigma-mcp.json"
& $m workspace mcp list --output json | Out-File -Encoding utf8 "$snap\workspace-mcp.json"
& $m squad get <NIGHTSHIFT-squad-id> --output json | Out-File -Encoding utf8 "$snap\squad.json"
& $m squad member list <NIGHTSHIFT-squad-id> --output json | Out-File -Encoding utf8 "$snap\squad-members.json"
& $m autopilot list --output json | Out-File -Encoding utf8 "$snap\autopilots.json"
& $m issue list --assignee-id <sigma-agent-id> --limit 100 --output json | Out-File -Encoding utf8 "$snap\sigma-issues.json"
```

门槛：

- 已确认 Workspace、`sigma-agent-id`、`NIGHTSHIFT-squad-id`；
- 重新确认 `sigma` 名下没有进行中 Issue/Autopilot；若有，先完成/重新分配并记录；
- 已备份仓库当前提交、分支和活跃 `sigma` 引用清单；
- 已批准数据边界方案与 Doop 部署入口。

## 1. 准备 Doop 与 Workspace MCP

1. 按固定提交部署 Doop，使用真实 PostgreSQL 与 HTTPS；验证：

   ```powershell
   Invoke-WebRequest https://<doop-origin>/healthz
   Invoke-WebRequest https://<doop-origin>/healthz/renderer
   Invoke-WebRequest https://<doop-origin>/healthz/store
   ```

2. 创建专用 Doop 服务账号与 Agent Key；把 Key 存入受保护密钥存储。
3. 从 `doop/mcp/doop.mcp.json.example` 创建受保护配置文件（单 server 条目，必须含 `"type": "http"`、`"url"`、`"headers"`），并注册：

   ```powershell
   & $m workspace mcp add doop --server-config-file <protected-doop.mcp.json>
   & $m workspace mcp list --output json
   ```

4. 配置/确认 Workspace MCP Library 中另外三项：GitHub、Playwright/browser、Context7。当前实时库为空，不能假定这些已经存在。
5. 在 staging Doop 创建**只含合成、非敏感数据**的测试画布与测试项目。

## 2. 导入 2 个新 Skill

把 `skills/doop-canvas` 与 `skills/doop-tokens` 分别打成 `.skill`/`.zip`，归档根部直接包含 `SKILL.md`：

```powershell
& $m skill import --file <doop-canvas.zip> --output json
& $m skill import --file <doop-tokens.zip> --output json
& $m skill list --output json
```

记录两个新 Skill ID。既有 6 个通用 Skill 已存在于 Workspace，不复制、不改写、不覆盖。

## 3. 创建 `doop` Agent（先不改变 NIGHTSHIFT 路由）

`multica agent copy` 会复制源 Agent 的 Runtime、描述/指令（可覆盖）、Skills、并发与调用权限；不会复制 secret/machine-local 字段。当前 Sigma MCP 为空，因此绑定需要显式完成。

`agent copy` 也会复制 `conversation_starters` 与头像；复制后在 Multica UI/Agent 信息中检查 conversation starters，清除或改写任何带 Sigma 名称/身份的文案（若使用头像，也按新 Doop 身份确认或更换）。

```powershell
$source = Get-Content agents/doop.md -Raw
$body = ($source -replace '(?s)^.*?(?=## System instructions)', '').Trim()
$shared = (Get-Content agents/_shared-protocol.md -Raw).Trim()
$instructions = $body + "`n`n---`n`n" + $shared

& $m agent copy <sigma-agent-id> `
  --name doop `
  --description "Design engineer of NIGHTSHIFT. Owns the design system end to end — tokens, reusable components, Storybook, and the live Doop canvas — with accessibility built into the system and opinions backed by evidence or priced as taste." `
  --instructions $instructions `
  --output json
```

如命令行长度受限，可在 Multica UI 新建/编辑 Agent 并粘贴 `agents/doop.md` 的 `## System instructions` 与 `agents/_shared-protocol.md`。获取新 `doop-agent-id`：

```powershell
& $m agent list --output json
```

### 3.1 补齐 Skills（应为 8 个）

复制 Sigma 后应已有 6 个既有 Skills；仅增绑两个新 Skill：

```powershell
& $m agent skills add <doop-agent-id> --skill-ids <doop-canvas-id>,<doop-tokens-id> --output json
& $m agent skills list <doop-agent-id> --output json
```

核对：`frontend-design`、`design-tokens`、`component-standards`、`a11y-audit`、`critique-protocol`、`asd-ste100`、`doop-canvas`、`doop-tokens` 共 8 个。

### 3.2 绑定 4 个 MCP

```powershell
& $m agent mcp add <doop-agent-id> <doop-mcp-server-id>
& $m agent mcp add <doop-agent-id> <github-mcp-server-id>
& $m agent mcp add <doop-agent-id> <playwright-mcp-server-id>
& $m agent mcp add <doop-agent-id> <context7-mcp-server-id>
& $m agent mcp list <doop-agent-id> --output json
```

核对：4 个 MCP 均存在且启用；不绑定 Figma。若任一 MCP 不可用，记录缺口并停止称其为“完整平替”，直到补齐或 Operator 明确接受范围缩小。

### 3.3 创建后验证（切换前）

```powershell
& $m agent get <doop-agent-id> --output json
& $m agent skills list <doop-agent-id> --output json
& $m agent mcp list <doop-agent-id> --output json
```

核对：

- `doop` 指令来自 `agents/doop.md` 且追加 `_shared-protocol.md`，不再自称 Sigma；
- Runtime、并发 3、工作区权限与 Sigma 一致；
- 8 个 Skills、4 个 MCP；
- 将 `doop/acceptance-tests.md` 的 D1–D7 直接指派给 `doop` 在 staging 执行并全部通过（D8 在路由切换后执行）。

## 4. 切换 NIGHTSHIFT Squad 与路由

只有在 D1–D7 全部通过后才执行。

1. 把 `doop` 加入 NIGHTSHIFT，角色说明保留 Sigma 原有职责并补 Doop：

   ```powershell
   & $m squad member add <NIGHTSHIFT-squad-id> `
     --member-id <doop-agent-id> --type agent `
     --role "Design engineering (Doop canvas), design system, tokens, reusable components, Storybook, UX/UI standards, system-level accessibility" `
     --output json
   ```

2. 更新 Squad Instructions：
   - 将 `design system/UX/components → @sigma` 改为 `design system/UX/components → @doop`；
   - 将 `design-first: @sigma before @palette` 改为 `design-first: @doop before @palette`；
   - 其余路由/拆分/门禁不变。

   可读取现有 Instructions 做精确替换后更新：

   ```powershell
   $s = & $m squad get <NIGHTSHIFT-squad-id> --output json | ConvertFrom-Json
   $new = $s.instructions.Replace('@sigma', '@doop')
   & $m squad update <NIGHTSHIFT-squad-id> --instructions $new --output json
   & $m squad get <NIGHTSHIFT-squad-id> --output json
   ```

3. 在移除 Sigma 成员之前，先运行 D8 路由验收（见 `acceptance-tests.md`）：创建/指派一个分配给 NIGHTSHIFT 的设计系统 Issue，确认 `@trigger` 的路由评论点名 `@doop` 而不是 `@sigma`，且 `doop` 实际执行并报告回线程。
4. D8 通过后，从 Squad 移除 Sigma：

   ```powershell
   & $m squad member remove <NIGHTSHIFT-squad-id> --member-id <sigma-agent-id> --type agent --output json
   ```

5. 归档 Sigma（不可用 CLI 硬删除；归档保留历史并支持恢复）：

   ```powershell
   & $m agent archive <sigma-agent-id> --output json
   & $m agent list --output json
   ```

## 5. 更新仓库活跃文件

按 `doop/existing-file-changes.md` 修改 NIGHTSHIFT：

在同一变更窗口内完成仓库迁移 PR 合并与 Squad 切换；若线上切换或回滚发生，先回退/不合并该 PR，避免线上路由与仓库事实源长期不一致。

- 新增 `agents/doop.md` 与两个 Doop Skills；
- 更新 `README.md`、`_team-instructions.md`、`palette.md`、`wire.md`、`jinx.md`、`skills/README.md`、`acceptance-tests.md`、`CHANGELOG.md`；
- 从活跃树移除 `agents/sigma.md`（git 历史保留）；
- 保留历史 CHANGELOG 记述，不回写历史。

提交前验证：

```powershell
rg -n -i "\bsigma\b" agents README.md acceptance-tests.md skills
```

剩余结果只应存在于明确保留的历史/迁移说明中，不得残留活跃路由或活跃 Agent 指令引用。

## 6. 生产金丝雀与收尾

1. 在一个真实项目用一个受控设计任务验证：NIGHTSHIFT → @trigger → @doop，完成 Doop 设计、Token/组件校验、交接 @palette、设计 QA、报告回线程。
2. 验证 `palette` 能消费 Doop Canvas/Frame ID 和截图/PDF，仍无需 Doop 写 Key；不得把 `doop` Key 给 `palette`。
3. 检查监控、429、401/403、渲染健康、备份与公开 URL 边界。
4. 观察期内保持 Sigma 归档可恢复；观察期通过后才确认 Sigma 不再恢复。Doop 的旧 `sigma.md` 已由迁移提交从活跃树移除。

## 7. 回滚

### 7.1 路由切换前

- 不改变 NIGHTSHIFT；从 Workspace 移除/禁用 `doop` MCP 绑定并在 Doop 撤销该 Key（如已创建）；新 `doop` Agent 可保持未使用或归档。

### 7.2 切换后、归档前

- 从 NIGHTSHIFT 移除 `doop` 成员；
- 将 Squad Instructions 的 `@doop` 改回 `@sigma`；
- 确认 `sigma` 仍可调用且原有 6 Skills 完好；
- 停用 `doop` 的 MCP/Key；未合并的仓库迁移分支不合并。

### 7.3 归档后

1. 恢复 Sigma：

   ```powershell
   & $m agent restore <sigma-agent-id> --output json
   ```

2. 重新把 Sigma 加入 NIGHTSHIFT：

   ```powershell
   & $m squad member add <NIGHTSHIFT-squad-id> --member-id <sigma-agent-id> --type agent --role "Design system, tokens, reusable components, Storybook, UX/UI standards, system-level accessibility" --output json
   ```

3. 把 Squad Instructions 中 `@doop` 改回 `@sigma`；从 Squad 移除 `doop`。
4. 回退或关闭仓库迁移分支；停用 Doop MCP 绑定并在 Doop 撤销 Agent Key。
5. `doop` 保持归档/未分配；业务历史与任务留在 Multica。
