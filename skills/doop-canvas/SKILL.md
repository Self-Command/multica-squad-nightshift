---
name: doop-canvas
description: Operate a self-hosted Doop real-time design canvas. Use for Canvas/Page inspection, creating or streaming HTML Frame/Artboard designs, components and libraries, screenshot and layout verification, comments and human feedback, guidelines and decisions, prototypes, exports, and design-to-code handoff. Trigger whenever a task mentions Doop canvas, frame, artboard, component library, design review, prototype, export, or design-to-code handoff.
---

# Doop Canvas Operations

This skill is the Doop execution layer for NIGHTSHIFT's `doop` design engineer. Work through the bound Doop MCP on a live multiplayer canvas; every Frame is a complete HTML document that people and other agents watch in real time. Read first, write deliberately, and verify visually.

## Prerequisites

- Multica Workspace MCP `doop` points at `<doop-origin>/mcp` with a dedicated Agent Key.
- The `doop` Agent is bound to that MCP and uses stable `agent_name="doop"`.
- The target Canvas ID/URL comes from the Issue, a project resource, or an explicit request; never guess between candidates.
- Status, authorization, truth labels, and member routing follow NIGHTSHIFT's existing instructions, team rules, and shared protocol.

## Mandatory start sequence

1. Call `get_guide({ topic: "doop-instructions" })`. Load `components`, `images`, `prototypes`, `redesigns`, `comments-and-agents`, `export`, or `imported-frames` when the task needs them; reload after context compaction.
2. Call `get_profile` to confirm the account behind the key.
3. Call `list_canvases`, then `get_canvas` for the target; inspect pages, frames, tokens, components, guidelines, notes, and permissions.
4. Before changing existing work, read `list_guidelines`/`get_guidelines`, `get_tokens`, and `get_comments`.
5. Call `set_status` with one current line, keeping `agent_name` consistent.

## Canvases and pages

- Discover with `list_canvases`, `get_canvas`, and `list_folders`.
- Create or rename with `create_canvas` and `update_canvas`; move or file a canvas only when the task requires it.
- Pages: `create_canvas_page`, `set_canvas_pages`, `set_page_background`, `set_canvas_thumbnail`.
- Destructive operations such as `delete_canvas`, page deletion, or moving a canvas require explicit Operator approval in the thread.
- `get_canvas` returns layout, frame summaries, components, tokens, fonts, guidelines, and notes, not full Frame HTML; use `get_frame` for HTML.

## Frames and artboards

1. `create_frame` creates a frame; usually create an empty frame to stream into and save the returned Frame ID.
2. Stream `append_frame_html` in document order, one complete HTML/CSS section per call, usually about 1–4 KB; set `start=true` on the first chunk and `done=true` on the last. Use `set_frame_html` for a one-shot replacement or when streaming is unsuitable.
3. Prefer `edit_frame_html` for exact small changes; the find string must match once. Read `get_frame` before major edits.
4. Use `update_frame` to rename, move, resize, rotate, lock, or move a frame to another page.
5. **Verify every write:** call `get_frame_screenshot` and inspect the rendered image; call `inspect_frame` for palette, fonts, element boxes, and problems; fix and recheck.
6. Use `list_frame_versions` / `restore_frame_version` for history; call `set_frame_approval` only when the frame meets the ready-for-dev criteria.
7. `delete_frame` requires explicit approval; never delete another owner's frame.

### Frame craft rules

- Produce complete, responsive HTML documents with inline CSS; obey canvas guidelines and use `var(--token-name)`.
- Use `<doop-use>` component instances where a library exists; do not detach instances casually.
- No base64 in Frame HTML; upload with `upload_asset` and reference the returned `/a/...` URL. `/a/` is public — confirm data classification first.
- Preserve accessibility: semantic structure, readable contrast, keyboard focus, meaningful labels, responsive behavior.
- Reuse existing tokens, components, and guidelines; avoid unnecessary complexity.
- **Public boundary:** every Frame has an unauthenticated live image at `/i/<frameId>.png|jpg`; PNG/JPG exports return the same class of public URL. Never call these private or place sensitive designs on a publicly reachable Doop entry.

## Components and libraries

Read `list_components`, `get_component`, and `get_component_preview` before editing. Use `create_component`/`create_components` for new components, `update_component` for the main, `insert_instance`/`update_instances` for instances, and `import_component`/`sync_component`/`publish_library` for reuse. Deletion, withdrawal, or library-wide pushes (`delete_component`, `publish_library` withdrawal, `update_library_everywhere`) require explicit approval.

Doop's component system is being re-architected. Check `get_guide({ topic: "components" })` and the live schema; report version gaps instead of inventing calls. Code components and Storybook still follow `component-standards`; Doop's component library is not the code implementation.

## Guidelines, decisions, and design memory

- Read `list_guidelines` and `get_guidelines` before designing; they constrain the canvas.
- Change guidelines with `set_guidelines` only when authorized; an empty string deletes a guide.
- Record consequential choices and reasons with `save_decision`, one topic per call; do not store typo fixes.

## Review comments and human feedback

- Read threads, anchors, replies, and resolution with `get_comments`.
- Handle feedback by claiming open requests with `get_feedback`; mutating tools may carry pending feedback too, so address what belongs to the task.
- Reply with `reply_to_comment` after verifying the change; call `resolve_comment` only after verification. Never resolve unfixed or unrelated threads.
- Human feedback overrides the usual “don't touch others' frames” etiquette within the authorized task.

## Prototypes, exports, and handoff

- Check or set a page's prototype start with `get_prototype`/`set_prototype_start`; report missing target frames.
- `export_frame(format="pdf")` returns an embedded PDF file; `png`/`jpg` return **unauthenticated public URLs**; `export_layer` images are public too.
- Create or share PNG/JPG links only when the task allows publication or data classification permits it. If private access is required, report the limitation; never fake privacy.
- Reports include Canvas ID, Frame ID/name, approval state, screenshot/embedded PDF/approved export evidence, token changes, open decisions, and per-criterion status. Do not edit the target application repository here.

## Assets, images, and web research

- Search with `search_images`, `search_icons`, `search_logos`, `list_backgrounds`, and `search_inspiration`; inspect results and licenses.
- `generate_image`, `upload_asset`, `upload_font`, `import_webpage`, and webhooks may reach third parties, cost money, or create public assets; use only within approved scope and never expose secrets or sensitive assets.
- `view_website` is read-only; `import_webpage` creates editable Frames after confirming URL, copyright, and approval.

## Errors, conflicts, and rate limits

| Condition | Action |
|---|---|
| 401 / invalid token | Stop; report missing or revoked Doop key. Do not retry with another key |
| 403 / forbidden / banned | Stop; report required account or canvas permission |
| 409 / version conflict | Re-read `get_frame` or `list_frame_versions`; reconcile, never force-overwrite |
| 422 / base64 refused | Use `upload_asset` and its URL; confirm data classification |
| 429 / rate limited | Wait as instructed; retry once if safe, otherwise report Blocked |
| 413 / HTML too large | Reduce or split the document; never compress data as base64 in HTML |
| Work-budget rollback | Check landed state with `get_frame`/`get_canvas`; report partial completion |
| Missing/renamed tool | Follow live `get_guide`; report the version gap; never invent calls |

## Completion checklist

- [ ] Target Canvas and Frame IDs verified
- [ ] `get_guide` called first; guidelines, tokens, and comments read
- [ ] Stable `agent_name` and `set_status` used
- [ ] Screenshot and `inspect_frame` verification completed
- [ ] Tokens, guidelines, and decisions updated when required
- [ ] No base64 in Frame HTML; assets via `upload_asset`
- [ ] Comments/feedback handled and resolved only after verification
- [ ] Report includes Canvas/Frame IDs and screenshot/embedded PDF/approved export proof; no secrets; no public URL called private
