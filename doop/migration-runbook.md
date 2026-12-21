# Doop Replaces Sigma — Migration and Rollback Runbook

## Goal and principles

- Create `doop` as the complete successor to `sigma`'s NIGHTSHIFT Design Engineer role.
- End with exactly one active design owner; `sigma` is archived, not hard-deleted.
- Verify Doop first, then switch routing, then archive Sigma; every stage is reversible.
- Do not change other Agents' lanes; update only design-owner references and Doop capabilities.

## Prepare the migration branch

Start a migration branch containing `agents/doop.md`, the two Doop Skills, and `doop/`. Do not switch active references or delete `agents/sigma.md` until the cutover step. Create the Agent from the branch's `agents/doop.md`.

## 0. Read-only snapshot

Save these outputs outside Git; record operator, time, and Workspace:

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

Gate: confirm the Workspace, Sigma Agent ID, and NIGHTSHIFT squad ID; recheck Sigma has no active Issue/Autopilot; back up the current repo and active Sigma references; approve the data boundary and Doop origin.

## 1. Prepare Doop and Workspace MCP

1. Deploy a pinned Doop commit behind HTTPS with real PostgreSQL; verify `/healthz`, `/healthz/renderer`, and `/healthz/store`.
2. Create a dedicated Doop service account and Agent Key; store the key in a protected secret store.
3. Create a protected single-server config from `doop/mcp/doop.mcp.json.example` containing `"type": "http"`, `"url"`, and `"headers"`, then register:

   ```powershell
   & $m workspace mcp add doop --server-config-file <protected-doop.mcp.json>
   & $m workspace mcp list --output json
   ```

4. Provision/confirm GitHub, Playwright/browser, and Context7 in Workspace MCP Library. The live library was empty at design time.
5. Create a staging Doop canvas with synthetic non-sensitive data only.

## 2. Import the two new Skills

Archive `skills/doop-canvas` and `skills/doop-tokens` as `.skill`/`.zip` with `SKILL.md` at the archive root, then:

```powershell
& $m skill import --file <doop-canvas.zip> --output json
& $m skill import --file <doop-tokens.zip> --output json
& $m skill list --output json
```

Keep the six existing reusable Skills unchanged.

## 3. Create `doop` (do not change NIGHTSHIFT routing yet)

`multica agent copy` copies Runtime/instructions (overridable)/workspace Skills/concurrency/invocation permission, but never secrets or machine-local config. Sigma had no MCP bindings, so bindings are explicit below. `agent copy` also copies conversation starters and avatar; inspect/update any Sigma-branded starters in the UI.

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

If the command line is too long, paste the same sections in Multica UI. Find `doop-agent-id` with `multica agent list --output json`.

### 3.1 Eight Skills

```powershell
& $m agent skills add <doop-agent-id> --skill-ids <doop-canvas-id>,<doop-tokens-id> --output json
& $m agent skills list <doop-agent-id> --output json
```

Required set: `frontend-design`, `design-tokens`, `component-standards`, `a11y-audit`, `critique-protocol`, `asd-ste100`, `doop-canvas`, `doop-tokens`.

### 3.2 Four MCPs

```powershell
& $m agent mcp add <doop-agent-id> <doop-mcp-server-id>
& $m agent mcp add <doop-agent-id> <github-mcp-server-id>
& $m agent mcp add <doop-agent-id> <playwright-mcp-server-id>
& $m agent mcp add <doop-agent-id> <context7-mcp-server-id>
& $m agent mcp list <doop-agent-id> --output json
```

All four must exist and be enabled; do not bind Figma. If any is unavailable, record the gap and do not claim full parity.

### 3.3 Verify before cutover

Check Agent details, eight Skills, four MCPs, then run D1–D7 in `doop/acceptance-tests.md` with staging data. D8 runs after routing cutover.

## 4. Switch NIGHTSHIFT membership and routing

Run only after D1–D7 pass.

```powershell
& $m squad member add <NIGHTSHIFT-squad-id> `
  --member-id <doop-agent-id> --type agent `
  --role "Design engineering (Doop canvas), design system, tokens, reusable components, Storybook, UX/UI standards, system-level accessibility" `
  --output json
```

Read Squad Instructions, replace `@sigma` with `@doop`, keep all other routing/split/gates unchanged, then update:

```powershell
$s = & $m squad get <NIGHTSHIFT-squad-id> --output json | ConvertFrom-Json
$new = $s.instructions.Replace('@sigma', '@doop')
& $m squad update <NIGHTSHIFT-squad-id> --instructions $new --output json
& $m squad get <NIGHTSHIFT-squad-id> --output json
```

Run D8: assign a design-system Issue to NIGHTSHIFT, confirm `@trigger` names `@doop` (not `@sigma`) and `doop` reports back. Then remove and archive Sigma:

```powershell
& $m squad member remove <NIGHTSHIFT-squad-id> --member-id <sigma-agent-id> --type agent --output json
& $m agent archive <sigma-agent-id> --output json
& $m agent list --output json
```

## 5. Update active repository files

Apply `doop/existing-file-changes.md` in the same change window. If live cutover or rollback fails, revert or do not merge the PR so routing and source of truth do not diverge.

```powershell
rg -n -i "\bsigma\b" agents README.md acceptance-tests.md skills
```

Remaining matches must be clearly historical/ migration references, never active routing or role instructions.

## 6. Production canary and closeout

1. Run one controlled real design task through NIGHTSHIFT → @trigger → @doop → handoff to @palette → Doop design QA → report.
2. Confirm `palette` consumes Doop links/PDF without receiving Doop's write key.
3. Check monitoring, limits, auth errors, renderer health, backups, and public-URL handling.
4. Keep archived Sigma recoverable during observation; remove `agents/sigma.md` from the active tree in the migration commit (git history retains it).

## 7. Rollback

### Before routing switch

Leave NIGHTSHIFT unchanged; remove/disable any Doop MCP binding and revoke its key if created; archive unused `doop`.

### After switch, before archive

Remove `doop` from NIGHTSHIFT; change Squad Instructions back to `@sigma`; confirm Sigma's six Skills; disable Doop MCP/key; do not merge the migration branch.

### After archive

```powershell
& $m agent restore <sigma-agent-id> --output json
& $m squad member add <NIGHTSHIFT-squad-id> --member-id <sigma-agent-id> --type agent --role "Design system, tokens, reusable components, Storybook, UX/UI standards, system-level accessibility" --output json
```

Change Squad Instructions `@doop` → `@sigma`, remove `doop` from the squad, revert/close the migration branch, disable Doop MCP and revoke its key. Keep `doop` archived/unassigned; Multica history remains.
