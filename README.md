# PANTHEON AI Content Studio

A brand-governed, **MCP-based** creative studio. **PANTHEON** is the master AI
agent that knows the full brand system; each **project** has its own scoped
sub-agent that knows only itself. Uploaded static creatives act as **templates**;
the design step (Adobe / Canva MCP) re-targets them across dimensions, while
Claude writes the copy and recommends sizes.

> Built to your brief. Two things I could **not** access from this cloud
> container — your **SharePoint** folder (needs your login) and the
> `file:///Users/rasheed/...` HTML prototypes (on your Mac). See
> [`docs/INGEST.md`](docs/INGEST.md) to bring them in; I'll then reconcile the
> two `PANTHEON_STUDIO*.html` files into [`docs/SPEC.md`](docs/SPEC.md).

## The idea in one picture
```
PANTHEON (host agent · knows everything)
   └─ routes a scoped brief to →  project sub-agent (guest · knows only its folder)
          └─ emits an edit spec →  Adobe/Canva MCP renders the template across dimensions
```
Isolation model is borrowed from the **Adobe UIX SDK** host/guest pattern; the
multi-step workflow approach from **Vertex/GenMedia Creative Studio**; the
template-as-reusable-node + board organization from **InvokeAI**.

## Layout (the part you asked for)
```
PANTHEON/                 ← MAIN FOLDER
├─ brand/                 ← Pantheon's own brand: brand-guide · logo · templates · raw (+fonts,colors)
├─ registry.json          ← master list of all projects (host-only)
└─ projects/
   ├─ _TEMPLATE/          ← copy to start a project (same brand-guide·logo·templates·raw set)
   └─ elysee/             ← EXAMPLE filled project
.claude/agents/           ← pantheon-orchestrator (host) + project-<id> sub-agents (guests)
.mcp.json.example         ← design engines wired by ROLE (Adobe/Canva/Figma/Monday/Notion)
docs/                     ← ARCHITECTURE · MCP_PLAN · FOLDER_STRUCTURE · WORKFLOWS · SPEC · INGEST
```
Full detail: [`docs/FOLDER_STRUCTURE.md`](docs/FOLDER_STRUCTURE.md).

## How "Pantheon knows everything, sub-agents don't" is enforced
1. **Prompt scoping** — each sub-agent's prompt names its one `projects/<id>/` folder.
2. **Context isolation** — sub-agents run in their own context; the orchestrator
   passes only a *resolved brand subset*, never `registry.json` or master `brand.json`.
3. **Tool scoping** — sub-agents get read-only tools and emit an *edit spec*; they
   don't run the design tools themselves.

## Quickstart
1. **Bring in your assets** → [`docs/INGEST.md`](docs/INGEST.md) (brand guide, logos,
   templates) and fill the `TODO`s in `PANTHEON/brand/brand.json`.
2. **Add a project** → copy `PANTHEON/projects/_TEMPLATE`, fill `project.json`,
   copy the agent template, register it in `registry.json` (or ask Pantheon to).
3. **Upload templates** into `projects/<id>/templates/<channel>/<dimension>/` and
   list them in that project's `templates/manifest.json`.
4. **Make creatives** → follow [`docs/WORKFLOWS.md`](docs/WORKFLOWS.md) Workflow A.

## Docs
| Doc | What |
|-----|------|
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Agent hierarchy (host/guest) + MCP topology |
| [MCP_PLAN](docs/MCP_PLAN.md) | The concrete tool-by-tool pipeline |
| [MCP_CONNECTORS](docs/MCP_CONNECTORS.md) | **Verified live** connectors → real tool names (Adobe/Canva/Figma/Monday/Notion) |
| [FOLDER_STRUCTURE](docs/FOLDER_STRUCTURE.md) | Full taxonomy + naming conventions |
| [WORKFLOWS](docs/WORKFLOWS.md) | End-to-end walkthroughs |
| [SPEC](docs/SPEC.md) | Reconciled product spec (supersedes the two HTML prototypes) |
| [INGEST](docs/INGEST.md) | How to get your SharePoint/Mac files in |

## Status
Scaffold + plan, with the MCP layer now **grounded in live connectors**:
- ✅ Folder structure, host/guest agents, schemas (`docs/schemas/`).
- ✅ Adobe Express/Photoshop, Canva, Figma, Monday, Notion **confirmed connected**
  this session — real tool names captured in [`docs/MCP_CONNECTORS.md`](docs/MCP_CONNECTORS.md).
- ⏳ Still need *your* inputs: real brand values (replace `brand.json` `TODO`s),
  the actual project list (the `elysee` example is illustrative), uploaded
  templates, and the two `PANTHEON_STUDIO*.html` files (SharePoint/Mac — see
  [`docs/INGEST.md`](docs/INGEST.md)). Open decisions in [`docs/SPEC.md`](docs/SPEC.md) §7.
