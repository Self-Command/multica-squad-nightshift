# Doop Operator Guide

## Daily use

- **Squad work:** assign the Issue to **NIGHTSHIFT**. `@trigger` remains the only router; design-system / UX / components work routes to `@doop`.
- **Single design task:** assign directly to `doop` when one specialist can finish it; it owns status end to end.
- **One-off look:** `@doop` in a comment; assignee and status do not change.
- `sigma` is archived and removed from NIGHTSHIFT; do not mention it as active or send duplicate work to both.

## A good design Issue

- Goal, users, success criteria, project/repository, and Doop Canvas ID/URL;
- Screens/states/components/tokens/themes to add or change, plus acceptance criteria;
- Data classification: may it enter Doop, and are any public PNG/JPG exports allowed?
- What must land in code/Storybook versus Doop-only design;
- Expected Doop handoff: Canvas/Frame IDs, embedded PDF, approved screenshot/export, token diff, design QA.

## Reviewing Doop delivery

- Check Canvas/Frame IDs, screenshot/embedded PDF/approved export evidence, token/theme diffs, component/state/focus annotations, and unresolved comments.
- Doop owns Sigma's former duties: design system, component standards, Storybook, system accessibility, critique. Changing the canvas never lowers the bar.
- `/i/<frameId>.png|jpg`, `/a/<assetId>.<ext>`, and PNG/JPG `export_frame` are unauthenticated public URLs; use embedded PDF or a controlled network/identity proxy when privacy is required.
- Only the Operator closes `done`; merge remains Operator-only.

## Approval and security

- Deleting Canvas/Frame/components/tokens/guidelines, public sharing, asset/font uploads, image generation, web import, webhooks, or any external side effect requires explicit in-thread approval.
- Never paste Doop Agent Keys, database passwords, SMTP passwords, or other secrets into Issues, comments, or prompts.
- Keys live only in Multica's write-only MCP config or a protected secret store; revoke and reissue immediately on exposure.
- Keep Doop PostgreSQL private; restrict `/healthz/renderer` and `/healthz/store` to the operations network.

## Monitoring and backup

- Probe `GET /healthz`.
- Renderer: `GET /healthz/renderer` — watch render failures and queue backlog.
- Storage: `GET /healthz/store` — watch `writeFailures`, memory, and persistence anomalies.
- Monitor 5xx, 401/403 spikes, 429 trends, disk, PostgreSQL, backups, and certificates; back up PostgreSQL and object storage and test restore.

## Troubleshooting

| Symptom | Check |
|---|---|
| NIGHTSHIFT design work still names sigma | Squad membership/Instructions; active README/Agent files for leftover `@sigma` |
| `@trigger` does not route to doop | `doop` is a NIGHTSHIFT member; instructions contain `design system/UX/components → @doop` |
| Doop MCP 401/403 | Key revoked, header format, account/canvas role |
| MCP unreachable | Doop `/healthz`, TLS/proxy, Runtime network, URL ends in `/mcp` |
| 409/429/422 | Re-read Frame / honor Retry-After / use `upload_asset` instead of base64 |
| Missing tool | Check pinned Doop version, `get_guide`, and `tools/list`; follow upgrade process |
| Render/export issues | `/healthz/renderer`, Chromium, fonts, disk, Frame size/external resources |
| Persistence issues | `/healthz/store` `writeFailures`, PostgreSQL/disk, backup log |

## Rollback

Follow `migration-runbook.md`: `multica agent restore <sigma-id>` → re-add to NIGHTSHIFT → change Squad Instructions back to `@sigma` → remove `doop` → disable Doop MCP/key. Other NIGHTSHIFT Agents and business repositories are unaffected.
