# PANTHEON Content Studio — Product Spec (reconciled)

You have two prototypes:
- `PANTHEON_STUDIO_v2.html` — **functionality is good**, spec is off.
- `PANTHEON_STUDIO.html` — **spec is closer**, functionality is off.

This document is the single reconciled spec that supersedes both. Keep the
working UI patterns from v2; adopt the (corrected) information model below.

> ⚠️ I could not open either HTML file — they live on your Mac / SharePoint and
> this container has no access (see `INGEST.md`). Add them to the repo or paste
> their contents and I'll fold their specifics in. The spec below is built from
> your written requirements + the three reference projects.

## 1. Purpose
A brand-governed studio where **Pantheon** (master agent) intakes a brief, routes
to a **project sub-agent**, and produces on-brand static creatives across many
dimensions from uploaded templates — with AI for copy and imagery.

## 2. Core objects (the information model)
| Object | Source of truth | Notes |
|--------|-----------------|-------|
| Brand (master) | `PANTHEON/brand/brand.json` | colors, type, logo, voice, legal |
| Project | `PANTHEON/projects/<id>/project.json` | inherits brand; overrides allowed |
| Template | `…/templates/<channel>/<dim>/` + `manifest.json` | editable vs locked layers |
| Creative (output) | `…/exports/<campaign>/<dim>.<ext>` | rendered deliverable |
| Registry | `PANTHEON/registry.json` | host-only list of all projects |

## 3. Agents (see ARCHITECTURE.md)
- **Pantheon orchestrator** — host; knows everything; routes + governs.
- **Project sub-agent** — guest; knows only its folder + resolved brand; writes
  copy + edit specs.
- **Design execution** — MCP engine (Adobe/Canva) that renders the edit spec.

## 4. Functional requirements
1. Brief intake (channel, occasion, message, sizes, deadline).
2. Project selection from registry; ambiguous → ask.
3. Brand resolution (master + overrides) → compact resolved block.
4. Copy generation: 2–3 options within `copyHints` limits, in brand voice.
5. Template + dimension recommendation.
6. Render from template: text swap, image swap/generate, **resize per dimension**.
7. Governance gate: disclaimer, logo rules, locked layers, no invented facts.
8. Output to `exports/`; optional Monday/Notion logging; Git provenance.

## 5. Non-functional requirements
- **Isolation:** a sub-agent must be unable to read other projects, the registry,
  or the master brand wholesale (host/guest model).
- **Provider-agnostic:** design engine swappable via `.mcp.json` (roles, not vendors).
- **Provenance:** every export traceable to a template + edit spec + brief.
- **Brand safety:** no shipped raw AI generation; everything passes the template.

## 6. Out of scope (v1)
Video/motion (Veo-style), paid-media buying, multi-language localization — noted
as future workflows; the folder model already leaves room for them.

## 7. Decisions
**Locked in (from the brief):**
- Primary design engine: **Adobe Express / Photoshop MCP** — *confirmed connected
  this session* (see `MCP_CONNECTORS.md`).
- AI image generation: **Adobe Firefly** via `create_firefly_board` (in-suite, brand-safe).
- Ops hub default: **Monday.com** (configurable in `.mcp.json` `_activeDefaults`).
- Per project there are **two** sub-agents: `project-<id>` (Claude — copy,
  dimensions, edit spec) and `project-<id>-design` (Adobe MCP — renders the spec).
- Connectors **verified live** this session: Adobe, Canva, Figma, Monday, Notion
  (+ Apollo, optional). Real tool names are catalogued in `MCP_CONNECTORS.md`.

**Still needed from you:**
- Your real project list (to replace the `elysee` example).
- The two `PANTHEON_STUDIO*.html` files (paste or commit) so their good parts can
  be folded in.
