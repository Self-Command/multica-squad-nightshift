# Doop MCP Integration

## 上游契约

- 端点：`<DOOP_PUBLIC_ORIGIN>/mcp`（生产示例 `https://doop.example.com/mcp`）。
- 传输：MCP Streamable HTTP，无状态，POST-only，返回普通 JSON，不是 SSE。
- 认证：
  - Multica 采用专用 Doop 服务账号的 Agent Key：`Authorization: Bearer <DOOP_AGENT_KEY>`；
  - Key 代表所属 Doop 账号并继承其画布权限，可立即撤销；OAuth 用于交互式客户端。
- 首次运行必须先调用 `get_guide({ topic: "doop-instructions" })`；上下文压缩后重载。
- 变更调用使用稳定 `agent_name="doop"`。
- 健康：`GET /healthz`、`GET /healthz/renderer`、`GET /healthz/store`；进程存活不等于渲染与存储写入健康。
- 工具集合以部署版本 `tools/list`、`get_guide` 与固定提交为准；README “42 tools”已过期，架构文档当前列 87 个条目。

## Multica 配置步骤

1. 建立专用 Doop 服务账号与最小画布角色；在 **Settings → Agent keys** 创建环境专用 Key（如 `multica-doop-prod`）。
2. 在 Git 之外创建受保护 JSON 文件，内容同 `doop.mcp.json.example`；**必须包含 `"type": "http"`**（实测缺失时 Claude Runtime 可能不加载该 MCP），不在命令行内联、Issue、聊天或日志中暴露 Key。
3. 注册 Workspace MCP：

   ```powershell
   multica workspace mcp add doop --server-config-file <protected-doop.mcp.json>
   # 或：
   Get-Content <protected-doop.mcp.json> -Raw | multica workspace mcp add doop --server-config-stdin
   multica workspace mcp list --output json
   ```

4. 绑定到新 `doop` Agent：

   ```powershell
   multica agent mcp add <doop-agent-id> <doop-mcp-server-id>
   multica agent mcp list <doop-agent-id> --output json
   ```

5. 同时配置并绑定其余 3 个 MCP：GitHub、Playwright/browser、Context7。它们是原 Sigma 文档职责中的代码/Storybook/浏览器 QA/UI 库能力；当前实时 Workspace MCP Library 与 Sigma 都为空，必须在切换前补齐或记录经批准的缺口。
6. 辅助 MCP 的最小权限：
   - GitHub：仅目标仓库范围、仅所需 contents/pull-request 权限；可建分支/PR，不授予合并、管理员或组织级权限；
   - Playwright/browser：使用隔离浏览器 profile，不注入生产管理员 Cookie、云密钥或数据库凭据；
   - Context7：只读公共文档/库资料，不提供仓库写权限或生产密钥。

## 安全与运维

- 绝不提交或打印 Agent Key；不向任何 Agent 共享同一把 Key 给不同权限边界使用。
- `export_frame` PNG/JPG 与 `/i/` `/a/` 是公开 URL；私有网络之外不可视为私密。
- 401/403 不换高权限凭据重试；429 按 Retry-After 退避；409 重读协调。
- 固定 Doop 提交并记录镜像摘要；Doop 升级前在 staging 重跑验收。
