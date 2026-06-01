# PANTHEON Content Studio — Architecture

This document describes the **agent hierarchy** and the **MCP topology**. The
core idea, borrowed from the **Adobe UIX SDK host/guest model**, is information
isolation: one *host* that knows everything, many *guests* that know only their
own slice.

## 1. Agent hierarchy (host / guests)

```
                        ┌─────────────────────────────────────┐
                        │        PANTHEON ORCHESTRATOR         │   ← HOST
                        │  (.claude/agents/pantheon-orchestrator)│
                        │                                       │
                        │  KNOWS EVERYTHING:                    │
                        │   • PANTHEON/brand/ (master tokens)   │
                        │   • registry.json (all projects)      │
                        │   • every projects/*/project.json     │
                        │  ROLE: intake → resolve brand →       │
                        │        route → govern → log           │
                        └───────────────┬───────────────────────┘
                                        │ dispatches a SCOPED brief
                                        │ (resolved brand subset + project path)
              ┌─────────────────────────┼─────────────────────────┐
              ▼                         ▼                         ▼
      ┌───────────────┐         ┌───────────────┐         ┌───────────────┐
      │ project-elysee│         │ project-<B>   │   ...   │ project-<N>   │   ← GUESTS
      │   SUB-AGENT   │         │   SUB-AGENT   │         │   SUB-AGENT   │
      │ KNOWS ONLY:   │         │ KNOWS ONLY:   │         │ KNOWS ONLY:   │
      │ projects/     │         │ projects/<B>/ │         │ projects/<N>/ │
      │   elysee/     │         │               │         │               │
      └───────┬───────┘         └───────────────┘         └───────────────┘
              │ emits an EDIT SPEC (template + copy + image + export)
              ▼
   ┌───────────────────────────────────────────────────────────┐
   │  DESIGN EXECUTION via MCP (the "Adobe MCP sub-agent")       │
   │  Adobe Express / Canva / Figma + AI image generation        │
   └───────────────────────────────────────────────────────────┘
```

### Why two layers
- **Pantheon (host)** is the only place full brand + cross-project knowledge
  lives. It resolves `master brand.json` + per-project overrides into a compact
  *resolved-brand block* and hands the guest only that.
- **Project sub-agents (guests)** run in their own context window, are pointed at
  exactly one `projects/<id>/` folder, and are instructed never to read
  `registry.json`, the master brand, or sibling projects. Isolation is enforced
  three ways:
  1. **Prompt scoping** — the sub-agent's system prompt names its one folder.
  2. **Context isolation** — Claude Code subagents get a fresh context window;
     the orchestrator only injects the resolved subset.
  3. **Tool scoping** — sub-agents are limited to read tools (`Read/Glob/Grep`);
     they emit an *edit spec*, they don't run the design tools themselves.

### Two distinct "sub-agent" jobs per project
Your brief mentions both. They are different roles and we keep them separate:
| Role | Who | Output |
|------|-----|--------|
| **Creative/Claude sub-agent** | `project-<id>` (this repo) | Copy, dimension & template recommendations, an **edit spec** |
| **Design/Adobe MCP sub-agent** | `project-<id>-design` (Adobe Express MCP + Firefly) | The actual rendered creative from the template, across dimensions |

## 2. MCP topology (roles, not vendors)

The studio is provider-agnostic. Each MCP server fills a **role**; swap vendors
by editing `.mcp.json` only.

| Role | Provisioned connector (this env) | Used for |
|------|----------------------------------|----------|
| Design engine + image edit | **Adobe Express / Photoshop MCP** | `search_design`, `fill_text`, `image_crop_and_resize`, `image_generative_expand`, background removal, `export` |
| Brand templates | **Canva MCP** | `create-design-from-brand-template`, `get-brand-template-dataset`, `export-design` |
| Design system / hand-off | **Figma MCP** | design tokens, screenshots, design-to-code |
| AI image generation | Adobe Firefly board / **Vertex Imagen** (optional) | hero imagery when no photography exists |
| Production ops + native agents | **Monday.com MCP** | content calendar, approvals, `manage_agent` |
| Knowledge base | **Notion MCP** | brand guide, briefs, sign-off records |
| Versioning | **GitHub MCP** | this repo = single source of truth for templates & specs |

## 3. How the references shaped this

- **Adobe UIX SDK** → the host/guest isolation model above (Pantheon = host that
  exposes a narrow interface; sub-agents = sandboxed guests).
- **Vertex AI / GenMedia Creative Studio** → creatives are produced by
  *orchestrated multi-step workflows* (template → copy → image → resize → export),
  not single calls; AI image generation is a first-class step.
- **InvokeAI** → templates behave like reusable *nodes*; `templates/manifest.json`
  + `exports/` give metadata-driven, repeatable, board-like organization.

See `MCP_PLAN.md` for the concrete pipeline and `WORKFLOWS.md` for walkthroughs.
