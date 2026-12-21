---
name: doop-tokens
description: Govern Doop design tokens and themes and keep them synchronized with a repository DTCG token JSON source of truth. Use for deterministic DTCG-to-Doop mapping, Doop JSON projection, MCP or official CLI sync, default/light/dark/custom themes and aliases, drift checks, and Frame propagation verification. Trigger for Doop tokens, themes, color/spacing/typography/radius, token drift, or design-to-code handoff.
---

# Doop Design Tokens and Themes

This skill is used by NIGHTSHIFT's `doop` Agent. It splits responsibility with the existing `design-tokens` skill:

- `design-tokens`: define and govern the code-side token system, three tiers, naming, DTCG file, general sync rules, and system governance;
- `doop-tokens`: deterministically project the repository source of truth to Doop, manage Doop-specific themes, aliases, MCP/CLI, and drift.

Doop tokens are never the code-side source of truth. Define or change the token system under `design-tokens`, then sync the approved result to Doop. The Figma section of `design-tokens` is general reference only; the `doop` seat never calls Figma, and other roles' legacy Figma configuration is outside this workflow.

## Verified Doop token model

- Tokens are typed CSS custom properties scoped to a canvas.
- Names match `^--[a-zA-Z0-9_-]+$` and are at most 128 characters; the UI hides the leading `--`; writes normalize spaces to hyphens and add `--` when missing.
- Types are exactly: `color`, `opacity`, `radius`, `spacing`, `container`, `breakpoint`, `fontFamily`, `fontWeight`, `fontSize`, `lineHeight`, `letterSpacing`.
- A value is one CSS value of at most 512 characters with no `;`, `{`, `}`, `<`, `>`, `\`, line breaks, or `device-cmyk(` (case-insensitive); aliases use `var(--other-token)`.
- `default` is the reserved base theme; a canvas may add up to eight named themes (for example `dark`, `compact`); `set_token_themes` manages themes and renames.
- Token changes propagate to mounted Frames; Frames switch with `data-doop-theme="<name>"` on a root or subtree. Rename propagates to Frame references and aliases.
- A token cannot be deleted while another token's value or theme aliases it.
- Workspace-scoped token libraries are not implemented upstream; each repository projection is synced explicitly to each canvas.

## Canonical mapping

1. Read the repository DTCG JSON specified by the task (for example `tokens.json` or the project's defined path).
2. Normalize paths deterministically:
   - replace `.` and `/` with `-`;
   - keep letters, digits, `_`, and `-`;
   - ensure one leading `--`;
   - example: `color.action.primary` → `--color-action-primary`.
3. Preserve primitive → semantic → component tiers; never collapse three tiers into a flat, provenance-free set.
4. Record any non-default mapping rule in the repository before syncing; one DTCG key must not generate two different Doop tokens.
5. Read DTCG `$type`, `$value`, and groups; if a project extends DTCG with themes, follow the documented project rule rather than inventing fields.

## Build the Doop token projection

The official CLI `tokens push` does not accept raw nested W3C DTCG JSON; it accepts an array or `{ "tokens": [...] }`, with entries such as:

```json
{
  "tokens": [
    {
      "name": "--color-action-primary",
      "type": "color",
      "value": "#0177d3",
      "themes": {
        "dark": "#5fb0ff"
      },
      "description": "Primary action color"
    }
  ]
}
```

Generate the projection deterministically; never maintain a second hand-edited source of truth. The projection is for CLI or diff only and does not replace the repository DTCG source.

## Read and reconcile through MCP

1. Call `get_guide({ topic: "doop-instructions" })`.
2. Confirm the target canvas and token summary with `get_canvas`.
3. Read current tokens with `get_tokens` (`format: "json"`); use `css`, `tailwind`, or `markdown` only for export/reporting.
4. Compare repository projection against the canvas: report missing, extra, renamed, value-drifted, and theme-drifted tokens; plan non-trivial changes first.
5. Apply with the appropriate tool:
   - `create_tokens` for new tokens;
   - `set_tokens` for updates, renames, or deletes; prefer rename, and delete only after checking aliases/references;
   - `set_token_themes` for theme lists and renames.
6. Re-read `get_tokens` and verify affected Frames with `get_frame`, `get_frame_screenshot`, and `inspect_frame`.

## Official CLI (local/CI fallback)

Official `@doop-design/cli` requires Node 20+; MCP remains the main Agent interface.

- Variables: `DOOP_SERVER`, `DOOP_API_KEY`, optional `DOOP_AGENT_NAME=doop`.
- Pull: `doop tokens pull --format json -o tokens.doop.json`.
- Push: `doop tokens push tokens.doop.json`; the file must be a Doop projection generated from DTCG.
- `--prune` deletes tokens absent from the projection; use only after a reviewed diff and alias/reference audit.
- Every command accepts `--json`; exit code 3 is a canvas conflict and 4 is unauthenticated/rejected key.
- Store `DOOP_API_KEY` as a CI secret and never print it; fail with offending token names.

Drift check: generate Doop projection from DTCG → pull canvas JSON → normalize and compare names, types, values, and themes → fail and list tokens on mismatch. Never hand-edit generated CSS, Tailwind, or Markdown.

## Safety and verification

- Never delete or rename a token without explicit Operator intent; check aliases and Frame references first.
- Never hardcode raw hex/px in a Frame when a token can express the value.
- Check every affected theme, especially dark/high-contrast readability.
- If `get_tokens`/`create_tokens` is unavailable or the schema differs, report the deployed version gap; never fabricate results.
- Re-read on 409; back off on 429; never loop retries.
- Token values and descriptions can appear in UI and Frames; never put secrets or sensitive data in them.

## Completion checklist

- [ ] Repository DTCG JSON identified and read under `design-tokens` rules
- [ ] Doop Canvas ID verified; `get_tokens` read before writes
- [ ] Path and theme mapping deterministic and documented
- [ ] For CLI use, a Doop projection was generated; DTCG was not pushed directly
- [ ] Changes applied through supported tools
- [ ] No token with aliases or references was deleted
- [ ] `get_tokens` re-read; affected Frames screenshot/inspection verified
- [ ] Drift report, evidence, and open items included; no key printed
