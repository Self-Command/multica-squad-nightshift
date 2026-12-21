# Doop Replaces Sigma — Migration and Rollback Runbook

## Goal and principles

- Create `doop` as the full successor to `sigma`'s NIGHTSHIFT Design Engineer role.
- End with one active design owner; `sigma` is archived, not hard-deleted.
- Verify before routing, cut over cleanly, then archive Sigma; keep rollback available.
- Commands use `multica` from `PATH` and work on Windows, macOS, and Linux. Examples marked bash/POSIX apply to macOS, Linux, WSL, or Git Bash; PowerShell equivalents are shown where shell syntax differs.
- An Operator may approve a **staged cutover** (role cutover before all MCP capabilities exist). In staged mode, full parity is not claimed until D1–D7 pass; archived Sigma stays recoverable and Doop-canvas tasks block until the Doop MCP is connected.

## Prepare the migration branch

Create a working branch containing `agents/doop.md`, `skills/doop-canvas`, `skills/doop-tokens`, and `doop/`. Keep active references unchanged until the cutover step.

## 0. Read-only snapshot

Choose a protected directory outside Git and save outputs there. `SNAP` is an environment variable pointing to that directory.

**bash / zsh (macOS, Linux, WSL, Git Bash):**

```bash
SNAP="${SNAP:-$HOME/doop-migration-snapshot}"
mkdir -p "$SNAP"
multica workspace list --output json > "$SNAP/workspace.json"
multica agent list --output json > "$SNAP/agents.json"
multica agent get <sigma-agent-id> --output json > "$SNAP/sigma-agent.json"
multica agent skills list <sigma-agent-id> --output json > "$SNAP/sigma-skills.json"
multica agent mcp list <sigma-agent-id> --output json > "$SNAP/sigma-mcp.json"
multica workspace mcp list --output json > "$SNAP/workspace-mcp.json"
multica squad get <NIGHTSHIFT-squad-id> --output json > "$SNAP/squad.json"
multica squad member list <NIGHTSHIFT-squad-id> --output json > "$SNAP/squad-members.json"
multica autopilot list --output json > "$SNAP/autopilots.json"
multica issue list --assignee-id <sigma-agent-id> --limit 100 --output json > "$SNAP/sigma-issues.json"
```

**PowerShell:**

```powershell
$env:SNAP = "$HOME\doop-migration-snapshot"
New-Item -ItemType Directory -Force -Path $env:SNAP | Out-Null
multica workspace list --output json | Out-File -Encoding utf8 "$env:SNAP\workspace.json"
multica agent list --output json | Out-File -Encoding utf8 "$env:SNAP\agents.json"
multica agent get <sigma-agent-id> --output json | Out-File -Encoding utf8 "$env:SNAP\sigma-agent.json"
multica agent skills list <sigma-agent-id> --output json | Out-File -Encoding utf8 "$env:SNAP\sigma-skills.json"
multica agent mcp list <sigma-agent-id> --output json | Out-File -Encoding utf8 "$env:SNAP\sigma-mcp.json"
multica workspace mcp list --output json | Out-File -Encoding utf8 "$env:SNAP\workspace-mcp.json"
multica squad get <NIGHTSHIFT-squad-id> --output json | Out-File -Encoding utf8 "$env:SNAP\squad.json"
multica squad member list <NIGHTSHIFT-squad-id> --output json | Out-File -Encoding utf8 "$env:SNAP\squad-members.json"
multica autopilot list --output json | Out-File -Encoding utf8 "$env:SNAP\autopilots.json"
multica issue list --assignee-id <sigma-agent-id> --limit 100 --output json | Out-File -Encoding utf8 "$env:SNAP\sigma-issues.json"
```

Gate: confirm Workspace/Agent/Squad IDs; confirm Sigma owns no active Issue or Autopilot, or complete/reassign them; back up the current repository state; approve the data boundary and Doop origin.

## 1. Prepare Doop and Workspace MCP

1. Deploy a pinned Doop commit behind HTTPS with real PostgreSQL; verify `/healthz`, `/healthz/renderer`, and `/healthz/store`.
2. Create a dedicated Doop service account and Agent Key; store the key in a protected secret store.
3. Create a protected single-server config from `doop/mcp/doop.mcp.json.example` containing `"type": "http"`, `"url"`, and `"headers"`. Register it:

   ```bash
   multica workspace mcp add doop --server-config-file <protected-doop.mcp.json>
   multica workspace mcp list --output json
   ```

   For stdin, use `cat <file> | multica workspace mcp add doop --server-config-stdin` on POSIX or `Get-Content <file> -Raw | multica workspace mcp add doop --server-config-stdin` in PowerShell.

4. Confirm or provision Playwright/browser and Context7 in Workspace MCP Library. Attach the target GitHub repository as a project resource and confirm the workspace GitHub App covers it:

   ```bash
   multica project resource add <project-id> --type github_repo --url https://github.com/<owner>/<repo>
   ```

   No GitHub MCP is required for checkout/branch/PR; a GitHub MCP is optional only for extra GitHub API operations.
5. Create a staging Doop canvas with synthetic non-sensitive data only.

## 2. Import the two new Skills

Archive each skill directory as `.skill`/`.zip` with `SKILL.md` at the archive root, then:

```bash
multica skill import --file <doop-canvas.zip> --output json
multica skill import --file <doop-tokens.zip> --output json
multica skill list --output json
```

Keep the six existing reusable Skills unchanged.

## 3. Create `doop`

`multica agent copy` copies Runtime, instructions (overridable), workspace Skills, concurrency, and invocation permission. It never copies secrets or machine-local config. It also copies conversation starters and avatar; inspect and update any Sigma-branded starters in Multica UI.

Assemble `agents/doop.md`'s `## System instructions` plus `agents/_shared-protocol.md`:

**bash / zsh:**

```bash
INSTRUCTIONS="$(sed -n '/^## System instructions/,$p' agents/doop.md)

---

$(cat agents/_shared-protocol.md)"

multica agent copy <sigma-agent-id> \
  --name doop \
  --description "Design engineer of NIGHTSHIFT. Owns the design system end to end — tokens, reusable components, Storybook, and the live Doop canvas — with accessibility built into the system and opinions backed by evidence or priced as taste." \
  --instructions "$INSTRUCTIONS" \
  --output json
```

**PowerShell:**

```powershell
$body = (Get-Content agents/doop.md -Raw) -replace '(?s)^.*?(?=## System instructions)', ''
$shared = Get-Content agents/_shared-protocol.md -Raw
$instructions = $body.Trim() + "`n`n---`n`n" + $shared.Trim()

multica agent copy <sigma-agent-id> `
  --name doop `
  --description "Design engineer of NIGHTSHIFT. Owns the design system end to end — tokens, reusable components, Storybook, and the live Doop canvas — with accessibility built into the system and opinions backed by evidence or priced as taste." `
  --instructions $instructions `
  --output json
```

If command-line length is limited, paste the same sections in Multica UI. Get the new ID with `multica agent list --output json`.

### 3.1 Eight Skills

```bash
multica agent skills add <doop-agent-id> --skill-ids <doop-canvas-id>,<doop-tokens-id> --output json
multica agent skills list <doop-agent-id> --output json
```

Required set: `frontend-design`, `design-tokens`, `component-standards`, `a11y-audit`, `critique-protocol`, `asd-ste100`, `doop-canvas`, `doop-tokens`.

### 3.2 Three MCPs

```bash
multica agent mcp add <doop-agent-id> <doop-mcp-server-id>
multica agent mcp add <doop-agent-id> <playwright-mcp-server-id>
multica agent mcp add <doop-agent-id> <context7-mcp-server-id>
multica agent mcp list <doop-agent-id> --output json
```

Do not bind Figma to `doop`; GitHub MCP is optional. Repository checkout/PR uses the native Multica GitHub App + project `github_repo` resource. If a required MCP is unavailable, record the gap and do not claim full parity.

### 3.3 Verify

Check Agent details, eight Skills, three MCPs, and the project GitHub repository resource. Run D1–D7 directly against `doop` when all capabilities are present.

## 4. Cut over NIGHTSHIFT routing

### Standard mode

Run only after D1–D7 pass.

### Operator-approved staged mode

When the Operator explicitly chooses role cutover before all MCP capabilities are ready, D8 may pass before D1–D7. Archived Sigma remains recoverable; tasks that need a missing MCP must report Blocked; full parity stays pending until D1–D7 pass.

### Membership and instructions

```bash
multica squad member add <NIGHTSHIFT-squad-id> --member-id <doop-agent-id> --type agent --role "Design engineering (Doop canvas), design system, tokens, reusable components, Storybook, UX/UI standards, system-level accessibility" --output json
```

Read Squad Instructions with `multica squad get <NIGHTSHIFT-squad-id> --output json`, replace `@sigma` with `@doop`, keep all other routing/split/gates unchanged, then update through Multica UI or:

```bash
multica squad update <NIGHTSHIFT-squad-id> --instructions "<updated-instructions>" --output json
multica squad get <NIGHTSHIFT-squad-id> --output json
```

Run D8: assign a design-system Issue to NIGHTSHIFT, confirm `@trigger` names `@doop` (not `@sigma`), and `doop` reports back. Then:

```bash
multica squad member remove <NIGHTSHIFT-squad-id> --member-id <sigma-agent-id> --type agent --output json
multica agent archive <sigma-agent-id> --output json
multica agent list --output json
```

## 5. Update active repository files

Apply `doop/existing-file-changes.md` in the same change window. If live cutover or rollback fails, revert or do not merge the PR so routing and source of truth do not diverge.

```bash
rg -n -i '\bsigma\b|@sigma' agents README.md acceptance-tests.md skills
```

Remaining matches must be clearly historical/migration references, never active routing or role instructions.

## 6. Production canary and closeout

1. Run one controlled real design task through NIGHTSHIFT → `@trigger` → `@doop` → handoff to `@palette` → Doop design QA → report.
2. Confirm `palette` consumes Doop links/PDF without receiving Doop's write key.
3. Check monitoring, limits, auth errors, renderer health, backups, and public-URL handling.
4. Keep archived Sigma recoverable during observation; `agents/sigma.md` is removed from the active tree in the migration commit and retained in Git history.

## 7. Rollback

### Before routing switch

Leave NIGHTSHIFT unchanged; disable/remove any Doop MCP binding and revoke its key if created; archive unused `doop`.

### After switch, before archive

Remove `doop` from NIGHTSHIFT; change Squad Instructions back to `@sigma`; confirm Sigma's six Skills; disable Doop MCP/key; do not merge the migration branch.

### After archive

```bash
multica agent restore <sigma-agent-id> --output json
multica squad member add <NIGHTSHIFT-squad-id> --member-id <sigma-agent-id> --type agent --role "Design system, tokens, reusable components, Storybook, UX/UI standards, system-level accessibility" --output json
```

Change Squad Instructions `@doop` → `@sigma`, remove `doop` from NIGHTSHIFT, revert/close the migration branch, disable Doop MCP and revoke its key. Keep `doop` archived/unassigned; Multica history remains.
