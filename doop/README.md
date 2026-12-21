# Doop — Full Successor to Sigma

This directory is the operations pack for the Doop integration. `doop` is NIGHTSHIFT's 1:1 successor to `sigma`: it owns the former Sigma design-engineering lane and uses Doop as the live design canvas.

## Final state

| Item | Value |
|---|---|
| Active design Agent | `doop` (Design Engineer, NIGHTSHIFT member) |
| Retired Agent | `sigma` (archived, history preserved, no longer routed) |
| New Agent | Yes: create `doop` from `agents/doop.md` |
| Runtime / concurrency / access | Claude Code / 3 / same workspace access as Sigma (`public_to` + workspace) |
| Reused Skills (6) | `frontend-design`, `design-tokens`, `component-standards`, `a11y-audit`, `critique-protocol`, `asd-ste100` |
| New Skills (2) | `doop-canvas`, `doop-tokens` |
| MCP (3) | `doop`, Playwright/browser, Context7 |
| Repository access | Multica GitHub App + project `github_repo` resource; no GitHub MCP required for checkout/branch/PR |
| No longer used by the `doop` seat | Figma as the active design canvas |
| Squad | NIGHTSHIFT member `@sigma` replaced by `@doop` |
| Routing | `design system / UX / components → @doop`; design-first `@doop before @palette` |
| Upstream pin | Doop `0f8bfd6e64ad5c481e17c1fffe523a411f51f177` (`0.19.0`; root `package.json` has no license field; `cli/package.json` and `vscode-extension/package.json` declare `AGPL-3.0-only`, and the repository LICENSE is GNU AGPL v3 — confirm final SPDX scope with counsel) |

## Role boundaries

`doop` retains all former Sigma responsibilities:

- end-to-end design system: tokens, three-tier architecture, naming, themes, releases, governance;
- reusable components: component API, all states, Storybook, tests, accessibility annotations;
- UX/UI standards and system-level accessibility;
- design critique (evidence vs taste);
- design handoff to `@palette` and real-browser design QA;
- code delivery on a branch/PR; never self-merge — only the Operator merges.

Doop-specific responsibilities:

- create/edit Canvas, Page, HTML Frame, components, and guidelines through Doop MCP;
- stream designs, verify with screenshots and `inspect_frame`, handle comments/feedback, configure prototypes and exports;
- project repository DTCG token JSON to Doop, sync themes, and report drift via `doop-tokens`.

## Prerequisites

1. Pin and build Doop from a fixed commit behind a controlled HTTPS origin; PostgreSQL, backups, TLS, `BETTER_AUTH_URL`, `BETTER_AUTH_SECRET`, and `SECRETS_ENCRYPTION_KEYS` are ready.
2. Approve Doop's data boundary: private network/zero-trust/identity proxy, or explicit acceptance that `/i/`, `/a/`, and PNG/JPG export links are public.
3. Have a dedicated Doop service account and Agent Key in a protected secret store.
4. Confirm Workspace MCP Library entries `doop`, Playwright/browser, and Context7; create or update missing entries. Attach the target GitHub repository as a project `github_repo` resource covered by the Multica GitHub App; GitHub MCP is optional, not required.
5. Snapshot Sigma: Agent, Skills, Squad membership, and instructions; confirm Sigma owns no active Issue/Autopilot, or complete/reassign them before cutover.
6. Approve the cutover window and rollback window in `migration-runbook.md`.

## Workflow

1. Assign the Issue to NIGHTSHIFT or directly to `doop`; `@trigger` remains the squad's only router.
2. `@trigger` routes design-system / UX / components work to `@doop`, which works from `agents/doop.md` and eight Skills.
3. For Doop tasks, call `get_guide` first, read canvas guidelines/tokens/comments, then verify every write with screenshots and `inspect_frame`.
4. Govern token changes in the repository with `design-tokens`, then project/sync/verify Doop with `doop-tokens`.
5. Hand off to `@palette`: Doop Canvas/Frame IDs, embedded PDF or approved screenshot/export, named components, tokens/states/focus order, and acceptance criteria. `@trigger` routes the next hop.
6. After `@palette` builds, `@doop` performs design QA at 320/768/1440 in a real browser.

## Security, monitoring, and rollback

- `/i/<frameId>.png|jpg`, `/a/<assetId>.<ext>`, and PNG/JPG `export_frame` are unauthenticated public URLs; never call them private.
- Monitor `/healthz`, `/healthz/renderer`, and `/healthz/store`; restrict operations metrics to the ops network; back up PostgreSQL/object storage and test restore.
- Use synthetic non-sensitive data in staging. Destructive actions, public sharing, asset/font uploads, web-page imports, image generation, and webhooks require explicit Operator approval.
- Rollback: see `migration-runbook.md`. Keep archived Sigma recoverable until Doop passes acceptance and observation; restore with `multica agent restore <sigma-id>` and restore routing.
