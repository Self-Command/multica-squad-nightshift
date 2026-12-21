# Existing NIGHTSHIFT File Changes

This file specifies the exact edits needed to replace Sigma with Doop in NIGHTSHIFT. Apply them in the same migration commit as `agents/doop.md`, the two new Skills, and `doop/`; do not modify early.

## 1. New files

- `agents/doop.md`: full Design Engineer definition with Doop canvas/token/public-URL boundaries.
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

## 2. Active-file replacement rules

In active files only:

- `@sigma` → `@doop`
- Agent name `Sigma` → `Doop`
- skill/MCP matrix `sigma` row → `doop` row
- keep historical CHANGELOG entries unchanged

### `README.md`

1. Top roster: replace `@sigma` with `@doop` (Design engineer; design system, tokens, Storybook, Doop canvas, system accessibility).
2. Squad member line: `@sigma` → `@doop`.
3. Squad Instructions routing: `design system/UX/components → @doop`; `@doop before @palette`.
4. Skills matrix: rename `sigma` row to `doop`; retain all six existing Skills and append `doop-canvas`, `doop-tokens`.
5. MCP matrix: `doop` row becomes `Doop · Playwright/browser · Context7`; repository access is through Multica's native GitHub App + project `github_repo` resource (no GitHub MCP, no Figma).
6. Custom skill owners:
   - `component-standards`: `doop, palette`
   - `a11y-audit`: `doop, palette`
   - `design-tokens`: `doop`
   - `critique-protocol`: `doop`
   - add `doop-canvas`: `doop`
   - add `doop-tokens`: `doop`
   - `asd-ste100`: all agents unchanged.
7. Feature workflow: replace `@sigma` with `@doop`; Doop handoff includes Canvas/Frame IDs, screenshots/embedded PDFs, tokens/components.
8. Keep "Growing the squad" generic; do not suggest Sigma and Doop coexist.
9. Mark the Version 2 `Canvas → Sigma` paragraph as history; it must not appear in current roster/route/matrix.
10. Update custom skill count from 26 to 28 in both the intro and "All 26 are written"; `frontend-design` is an Anthropic public Skill and not counted as a repository custom skill.

### `agents/_team-instructions.md`

1. §3 roster: replace `@sigma` row with `@doop`; Owns includes design system, tokens, reusable components, Storybook, Doop canvas, UX/UI standards, system accessibility; handoff stays product→@wire, feature assembly→@palette.
2. `@wire` handoff: `Pixels → @doop`.
3. `@palette` handoff: `design language → @doop`.
4. §6 gate: `@doop shapes the design`; `@doop before @palette`.
5. §7 Feature workflow: `@doop`; preserve design options → system components → contract-first build.
6. Replace any remaining role references to Sigma with Doop without changing reporting/language/artifact rules.

### `agents/palette.md`

1. Config table `shared with @sigma` → `shared with @doop` for `component-standards` and `a11y-audit`.
2. Replace all design-owner references in Role/Principles/How you work/Boundaries: compose `@doop`'s components; `Needs @doop`; design language belongs to `@doop`.
3. Do not change Palette's responsibilities, Skills, or MCP; never grant Palette Doop's write key.

### `agents/wire.md`

1. Design-first next owner `@sigma` → `@doop`.
2. "Don't design pixels (@sigma)" → `@doop`.
3. Other product responsibilities unchanged.

### `agents/jinx.md`

1. In-product language owner `@sigma` and `@quill` → `@doop` and `@quill`.
2. Marketing/brand duties and Operator publication approval unchanged.

### `skills/README.md`

1. Replace Sigma owners with Doop: `component-standards` (`doop, palette`), `a11y-audit` (`doop, palette`), `design-tokens` (`doop`), `critique-protocol` (`doop`).
2. Add `doop-canvas` (`doop`) and `doop-tokens` (`doop`).
3. `asd-ste100` all agents unchanged.
4. Change "Twenty-six `SKILL.md` knowledge packs" to "Twenty-eight".

### `acceptance-tests.md`

1. Keep T1–T11.
2. Add a "Doop/Sigma replacement acceptance (D1–D8)" section pointing to `doop/acceptance-tests.md`; note D8 runs after routing cutover.
3. Replace any active `@sigma` test reference with `@doop`; preserve explicitly historical records.

### `CHANGELOG.md`

Add a new top `## [Unreleased]` entry; do not alter history:

- Added: `doop` Design Engineer full successor; `doop-canvas`, `doop-tokens`, `doop/` operations pack; reuse six existing Skills; require Doop/Playwright/Context7 MCP plus native Multica GitHub repo integration (GitHub MCP optional).
- Changed: roster/Squad routing/Skills/MCP matrices/workflows move from Sigma to Doop; the design seat's active canvas moves from Figma to Doop while code tokens/DTCG/Storybook/components/accessibility stay; other roles' legacy Figma entries remain out of scope.
- Removed: `@sigma` from active Squad/routing/files; Multica archives rather than hard-deletes, preserving history.
- Security: `/i/`, `/a/`, PNG/JPG exports are public URLs; private network/zero-trust or explicit risk acceptance is a go-live gate.

## 3. Remove the old active Agent file in the cutover commit

- Delete `agents/sigma.md` from the active tree in the same migration PR; git history preserves it and revert is the rollback.
- Do not keep a second active `agents/sigma.md` that implies Sigma is still routed.
- Keep only the migration note in README/CHANGELOG, not a Sigma row in the active roster.

## 4. Verify

```bash
rg -n -i "\bsigma\b|@sigma" agents README.md skills acceptance-tests.md
```

Expected: no active role/route/skill-owner references; only explicit migration/history notes or historical CHANGELOG remain.
