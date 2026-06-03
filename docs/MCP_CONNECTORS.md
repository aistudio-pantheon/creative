# PANTHEON Content Studio — Live MCP Connector Reference

This document maps each **role** in the studio (see `ARCHITECTURE.md` §2) to the
**actual MCP server** that fills it and the **real tool names** that server
exposes. Unlike `MCP_PLAN.md` (which is written by role so it stays
vendor-neutral), this file is the concrete, current wiring.

> **Provenance.** The connectors below were confirmed **connected on this
> session's startup** in Claude Code on the web, and the tool names are taken
> from the live tool inventory the environment exposed. Tool *names* are
> verified; this doc does not claim each one was executed. For a one-call
> liveness smoke-test, see the bottom of this file.

## How tools are addressed

Every MCP tool is called as:

```
mcp__<server-id>__<tool-name>
```

In Claude Code on the web the `<server-id>` is an **environment-assigned UUID**
(it differs per environment), so this doc lists tools by their **canonical
name** and the **role/vendor** they belong to. To find the live id in a session,
look for the `mcp__…__<tool>` entries the environment surfaces, or run the
liveness check below. For a **local/desktop** setup, you assign stable names
yourself in `.mcp.json` (see `.mcp.json.example`).

## Role → connector → tools (verified live this session)

### 1. Design engine + image edit + AI image gen — **Adobe Express / Photoshop MCP**
The primary engine for the "Adobe MCP design sub-agent." Render a template, swap
copy, swap/generate imagery, retarget dimensions, export.

| Job | Tools (live) |
|-----|--------------|
| **Init (required first)** | `adobe_mandatory_init` |
| Find/inspect templates & assets | `search_design`, `asset_search`, `asset_preview_file`, `asset_inline_preview` |
| **Text** | `fill_text`, `font_recommend` |
| **Image — retarget / dimensions** | `image_crop_and_resize` (same aspect), `image_generative_expand` (new aspect, protects subject), `image_crop_to_bounds` |
| **Image — composite/cleanup** | `image_remove_background`, `image_select_subject`, `image_select_by_prompt`, `image_fill_area`, `change_background_color`, `image_invert_selection` |
| **Image — grade/finish** | `image_apply_preset` / `image_list_presets`, `image_adjust_brightness_and_contrast`, `image_adjust_exposure`, `image_adjust_hsl`, `image_adjust_vibrance_and_saturation`, `image_adjust_color_temperature`, `image_apply_color_overlay`, `image_apply_gaussian_blur`, `image_add_grain`, `image_vectorize` |
| **AI image generation (Firefly)** | `create_firefly_board` |
| **Batch / variable-data render** | `document_merge_data_layout`, `document_merge_data_vector`, `document_render_layout`, `document_render_vector` |
| **Export / convert** | `document_convert_pdf`, `document_render_layout` / `document_render_vector` (render to flat output), `media_summarize` |
| **Assets (save into raw/exports)** | `asset_create_folders`, `asset_initialize_file_upload` → `asset_add_file` → `asset_finalize_file_upload`, `asset_copy_assets`, `asset_license_and_download_stock` |
| **Motion (future / Workflow E)** | `animate_design`, `video_resize`, `video_create_quick_cut` |

> **Why this matters for your brief.** `document_merge_data_layout` is literally
> "one template + a row of data → one rendered creative." Loop it over your size
> list and you get *the same campaign across every dimension* from a single
> uploaded template — the exact workflow you described. `create_firefly_board`
> covers the "AI image generate" requirement in-suite.

### 2. Brand templates + autofill + resize/export — **Canva MCP**
Best when the uploaded template is a **Canva Brand Template** with named data
fields (autofill), and for clean multi-size export.

| Job | Tools (live) |
|-----|--------------|
| Discover brand assets | `list-brand-kits`, `search-brand-templates`, `get-brand-template-dataset` |
| **Autofill a template with copy** | `create-design-from-brand-template` (pass the dataset), `generate-design-structured` |
| Edit in place | `start-editing-transaction` → `perform-editing-operations` → `commit-editing-transaction` (or `cancel-…`) |
| **Resize to each dimension** | `resize-design` |
| **Export** | `export-design`, `get-export-formats` |
| Assets / housekeeping | `upload-asset-from-url`, `get-assets`, `get-design-thumbnail`, `move-item-to-folder` |

### 3. Design system / tokens / design-to-code — **Figma MCP**
For maintaining design tokens, pulling references, and design↔code hand-off.

| Job | Tools (live) |
|-----|--------------|
| Read a design / tokens | `get_design_context`, `get_variable_defs`, `get_metadata`, `get_screenshot` |
| Create / push designs | `use_figma` (load `/figma-use` skill first), `create_new_file`, `upload_assets` |
| Diagrams | `generate_diagram` (load `/figma-generate-diagram` first) |
| Identity | `whoami` |

### 4. Production ops + native agents + calendar — **Monday.com MCP**
The content calendar, approvals, and (optionally) hosting native agents.

| Job | Tools (live) |
|-----|--------------|
| Calendar board / items | `create_board`, `create_group`, `create_column`, `create_item`, `change_item_column_values`, `get_board_items_page` |
| Briefs / sign-off docs | `create_doc`, `read_docs`, `update_doc` |
| **Native agents** | `manage_agent`, `manage_agent_knowledge`, `manage_agent_skills`, `manage_agent_triggers`, `agent_catalog` |
| Automations / workflows | `plan_workflow`, `create_workflow`, `publish_workflow`, `create_automation` |
| Context | `get_user_context`, `list_workspaces`, `workspace_info` |

### 5. Knowledge base — **Notion MCP**
Brand guide, briefs, and approval records as living pages/databases.

| Job | Tools (live) |
|-----|--------------|
| Create | `notion-create-pages`, `notion-create-database`, `notion-create-comment` |
| Read / search | `notion-fetch`, `notion-search`, `notion-query-database-view` |
| Update | `notion-update-page`, `notion-update-data-source` |

### 6. Versioning / provenance — **GitHub MCP**
This repo is the single source of truth for templates, specs, and exports.
Tools: `create_or_update_file`, `push_files`, `create_pull_request`,
`get_file_contents`, `create_branch`, … (already in use to ship this work).

### 7. Audience / CRM (optional, out of core creative scope) — **Apollo.io MCP**
Available this session but **not** part of the creative pipeline. Could feed a
*recipient/audience* list to a campaign (e.g. who a creative is targeted at):
`apollo_contacts_search`, `apollo_mixed_people_api_search`,
`apollo_organizations_enrich`, `apollo_sequences_create`. Leave disabled unless a
brief explicitly needs audience building.

## Engine selection rule (which renderer for a given template)

```
Is the uploaded template a Canva Brand Template with named fields?
  └─ yes → Canva MCP  (create-design-from-brand-template → resize-design → export-design)
  └─ no, it's a layered .psd/.ai/.pdf
        └─ Adobe MCP  (adobe_mandatory_init → fill_text → image_* → document_render_* )
Need many sizes from ONE template + a data table?
  └─ Adobe document_merge_data_layout  (batch), then per-size resize/expand.
No suitable photo in raw/?
  └─ create_firefly_board (Adobe Firefly) → save into raw/ → place into template.
```

The active default is set in `.mcp.json.example#_activeDefaults`
(`designEngine: adobe-express`, `imageGen: adobe-firefly`, `opsHub: monday`).

## Liveness smoke-test (read-only, run on request)

To prove the spine end-to-end without producing artifacts, the safest single
calls per connector are:

| Connector | Read-only check | Touches account? |
|-----------|-----------------|------------------|
| Adobe | `adobe_mandatory_init` then `image_list_presets` | init may prompt auth |
| Canva | `list-brand-kits` | yes (read) |
| Figma | `whoami` | yes (read) |
| Monday | `get_user_context` / `list_workspaces` | yes (read) |
| Notion | `notion-search` (empty query) | yes (read) |

These are **not run automatically** — each reaches into your connected account.
Ask "run the connector smoke-test" and I'll execute them and report which
respond. (Adobe `adobe_mandatory_init` may trigger an auth/consent step.)
