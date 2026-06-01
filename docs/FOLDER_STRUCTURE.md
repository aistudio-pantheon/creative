# PANTHEON Content Studio — Folder Structure

```
creative/                              ← this repo (single source of truth)
│
├─ PANTHEON/                           ← THE MAIN FOLDER
│  ├─ registry.json                    ← master index of ALL projects (host-only)
│  │
│  ├─ brand/                           ← Pantheon's OWN brand (master / inherited)
│  │  ├─ BRAND_GUIDE.md                ← human-readable master brand guide
│  │  ├─ brand.json                    ← machine-readable tokens (colors/type/logo/voice)
│  │  ├─ brand-guide/                  ← source brand-guide PDFs / decks
│  │  ├─ logo/                         ← master logo lockups (svg/png, light/dark/mark)
│  │  ├─ fonts/                        ← licensed brand fonts
│  │  ├─ colors/                       ← swatches / palettes (ASE etc.)
│  │  ├─ templates/                    ← master/shared templates
│  │  └─ raw/                          ← master raw assets (photography, renders)
│  │
│  └─ projects/                        ← EVERY project lives here
│     ├─ _TEMPLATE/                    ← copy this to start a new project
│     │  ├─ project.json               ← project config + brand overrides
│     │  ├─ brand-guide/               ← project-specific brand additions
│     │  ├─ logo/                      ← project logo/wordmark
│     │  ├─ fonts/                     ← project-specific fonts (if any)
│     │  ├─ raw/                       ← project raw assets (photos/renders/copy docs)
│     │  ├─ exports/                   ← FINISHED creatives output here
│     │  ├─ agent/AGENT.md             ← human brief for the project sub-agent
│     │  └─ templates/                 ← UPLOAD your static creatives here ↓
│     │     ├─ manifest.json           ← lists each template + editable/locked layers
│     │     ├─ instagram/1080x1080-post/ , 1080x1350-portrait/ , 1080x1920-story/
│     │     ├─ facebook/  , linkedin/  , web/  , print/  , outdoor/
│     │     └─ <channel>/<WxH-or-name>/   ← one folder per dimension
│     │
│     └─ elysee/                       ← EXAMPLE filled project (rename/replace)
│
├─ .claude/agents/                     ← runnable Claude Code subagents
│  ├─ pantheon-orchestrator.md         ← HOST agent (knows everything)
│  ├─ project-agent-TEMPLATE.md        ← copy → project-<id>.md (scoped guest)
│  └─ project-elysee.md                ← EXAMPLE scoped guest
│
├─ .mcp.json.example                   ← MCP server wiring (roles → providers)
└─ docs/                               ← this documentation set
```

## Conventions
- **Project id**: lowercase-kebab-case, stable, never reused. Folder name = id.
- **Dimension folders**: `<width>x<height>` in px (e.g. `1080x1080`) or a named
  size (`a4-portrait`, `6000x3000-billboard`). One template family per folder.
- **Template files**: layered source (`.psd`/`.ai`/`.pdf`) + a flat `…-preview.png`
  so agents can reason about layout without opening binaries.
- **Exports**: `exports/<campaign>/<dimension>.<ext>` — never overwrite a template.
- **Brand inheritance**: a project inherits `PANTHEON/brand/` unless its
  `project.json#brand` overrides a token. The orchestrator resolves the merge.

## The repeating unit
Both **PANTHEON itself** and **every project** carry the same core set —
`brand-guide/ · logo/ · templates/ · raw/` (projects add `fonts/`, `exports/`,
`agent/`). That symmetry is deliberate: Pantheon is just the top-level "project"
that all others inherit from.

## Adding a new project (the contract)
1. `cp -r PANTHEON/projects/_TEMPLATE PANTHEON/projects/<id>` and fill `project.json`.
2. `cp .claude/agents/project-agent-TEMPLATE.md .claude/agents/project-<id>.md`
   (creative agent), replace `<PROJECT_ID>`/`<PROJECT_NAME>`.
3. `cp .claude/agents/project-design-agent-TEMPLATE.md .claude/agents/project-<id>-design.md`
   (Adobe renderer), replace the placeholders.
4. Add the project (both agents) to `PANTHEON/registry.json`.

(The Pantheon orchestrator can do all of this for you on request.)
