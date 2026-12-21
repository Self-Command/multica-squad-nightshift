# Doop MCP Integration

## Upstream contract

- Endpoint: `<DOOP_PUBLIC_ORIGIN>/mcp` (production example `https://doop.example.com/mcp`).
- Transport: MCP Streamable HTTP, stateless, POST-only, plain JSON (not SSE). The server entry must include `"type": "http"`.
- Auth: a dedicated Doop service account Agent Key via `Authorization: Bearer <DOOP_AGENT_KEY>`; OAuth is for interactive clients.
- First run must call `get_guide({ topic: "doop-instructions" })`; reload after context compaction.
- Mutating calls use stable `agent_name="doop"`.
- Health: `GET /healthz`, `/healthz/renderer`, `/healthz/store`; process liveness does not prove renderer/DB write health.
- Tool set is authoritative from the deployed version's `tools/list`, `get_guide`, and pinned commit; README's "42 tools" is stale — the architecture doc currently lists 87 entries.

## Multica setup

1. Create a dedicated Doop service account and least-privilege canvas roles; create an environment Agent Key under **Settings → Agent keys** (for example `multica-doop-prod`).
2. Copy `doop.mcp.json.example` to a protected file outside Git and replace the origin/key. Never paste the key into command-line inline JSON, Issues, chat, or logs.
3. Register the Workspace MCP:

   ```bash
   multica workspace mcp add doop --server-config-file <protected-doop.mcp.json>
   # or, on POSIX shells:
   cat <protected-doop.mcp.json> | multica workspace mcp add doop --server-config-stdin
   # PowerShell stdin equivalent:
   # Get-Content <protected-doop.mcp.json> -Raw | multica workspace mcp add doop --server-config-stdin
   multica workspace mcp list --output json
   ```

4. Bind to the `doop` Agent:

   ```bash
   multica agent mcp add <doop-agent-id> <doop-mcp-server-id>
   multica agent mcp list <doop-agent-id> --output json
   ```

5. Also confirm or provision and bind Playwright/browser and Context7. They preserve Sigma's browser-QA and UI-doc duties.
6. Repository access uses Multica's native GitHub integration: attach the target repo as a project `github_repo` resource and ensure the workspace GitHub App covers it with Contents/Pull requests write access. Multica issues short-lived repository-scoped tokens for `multica repo checkout` and PRs; no GitHub MCP is needed for ordinary checkout/branch/PR work. A GitHub MCP is optional only for extra GitHub API operations.
7. Least privilege for helper MCPs:
   - Playwright/browser: isolated browser profile; no production admin cookies, cloud keys, or database credentials;
   - Context7: read-only public docs/library references; no repository writes or production secrets.

## Security and operations

- Never commit or print an Agent Key; do not reuse the same key across permission boundaries.
- `export_frame` PNG/JPG and `/i/` `/a/` are public URLs outside a private network.
- 401/403: stop and report; never retry with broader credentials. 409: re-read and reconcile. 429: honor Retry-After.
- Pin Doop commits and record image digests; rerun acceptance in staging before upgrades.
