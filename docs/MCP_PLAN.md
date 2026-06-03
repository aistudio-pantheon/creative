# PANTHEON Content Studio — MCP-Based Plan

This is the concrete, end-to-end pipeline that turns *one uploaded static
template* into *new on-brand creatives across dimensions*, using MCP tools at
each step. Tools are named by **role** (see `ARCHITECTURE.md` §2) so providers
are swappable. For the **verified live tool names** behind each role (confirmed
connected this session), see [`MCP_CONNECTORS.md`](MCP_CONNECTORS.md).

## The pipeline

```
 BRIEF ─▶ [1] Pantheon intake ─▶ [2] Resolve brand ─▶ [3] Route to project sub-agent
        ─▶ [4] Copy + size + template recommendation (edit spec)
        ─▶ [5] DESIGN EXECUTION (Adobe/Canva MCP)
                 5a fetch template   5b swap copy   5c swap/generate image
                 5d resize to each dimension        5e export
        ─▶ [6] Govern (brand/legal/locked-layer check)
        ─▶ [7] Deliver to exports/ + log to Monday/Notion + commit to Git
```

## Step-by-step tool mapping

### [1]–[3] Orchestration  (Pantheon host)
- `Read` `registry.json`, `brand/brand.json`, `projects/<id>/project.json`.
- Merge master brand + project overrides → **resolved-brand block**.
- `Agent` → dispatch `project-<id>` with: brief + resolved-brand + folder path.

### [4] Copy + dimensions  (project sub-agent — the "Claude design assistant")
- `Read` `project.json` + `templates/manifest.json`.
- Output: 2–3 copy options + recommended template id(s) + the **edit spec**:
  ```json
  {
    "template": "instagram/1080x1080-post/launch.psd",
    "set": { "headline": "...", "subhead": "...", "cta": "Register Interest" },
    "image": { "hero": "raw/tower-dusk.jpg" },
    "resizeTo": ["1080x1080", "1080x1350", "1080x1920"],
    "export": ["png", "jpg"]
  }
  ```

### [5] Design execution  (the "Adobe MCP sub-agent")
Pick ONE engine per template based on its source format:

**A. Layered source (.psd/.ai) → Adobe Express / Photoshop MCP**
1. `adobe_mandatory_init` (required before any Adobe tool).
2. Load the template, then `fill_text` for each `editable.text` layer.
3. Image swap:
   - have a raw asset → place it; refine with `image_remove_background`,
     `image_adjust_*`, `image_apply_preset`.
   - need new imagery → **generate with Firefly** (`create_firefly_board`), then place.
4. **Resize to each dimension**:
   - same aspect → `image_crop_and_resize`.
   - different aspect (e.g. 1:1 → 9:16 story) → `image_generative_expand` to
     extend the background into the new canvas without distorting the subject.
5. Re-apply `locked` layers (logo, disclaimer) at correct clearspace.
6. **Export** → render flat with `document_render_layout` / `document_render_vector`
   (or `document_convert_pdf` for print), save via the `asset_*` upload tools into
   `projects/<id>/exports/`. (Or hand the design to Canva `export-design`.)

**A′. Many dimensions from ONE template + a data table → batch (Adobe)**
When you want the *same* campaign across every size (or many copy variants),
don't render one-by-one: feed the template + a data set to
`document_merge_data_layout` (`document_merge_data_vector` for vector/print). One
call fans out all rows; then per-size retarget with `image_generative_expand`.
This is the direct implementation of "different dimensions of static creatives
from a template."

**B. Canva brand template → Canva MCP**
1. `list-brand-kits` / `get-brand-template-dataset` to read fields.
2. `create-design-from-brand-template` with the autofill dataset (copy).
3. `resize-design` for each dimension; `export-design` to `exports/`.

### [6] Governance  (Pantheon host)
Reject/return if: a `locked` layer changed, disclaimer missing, copy over
`copyHints` limits, logo clearspace/min-size violated, or invented pricing/permit
numbers appear.

### [7] Deliver + record
- Files land in `projects/<id>/exports/<campaign>/<dimension>.<ext>`.
- Optional: `monday` create item on the content calendar; `notion` log the brief
  + approval; `git` commit exports + the edit spec for full provenance.

## AI image generation — when and how
Use generation only when no suitable asset exists in `raw/`:
- **Adobe Firefly** via `create_firefly_board` (in-suite, brand-safe) — the
  confirmed-live default for `imageGen`.
- **Vertex Imagen / Gemini image** (per the GenMedia reference) for standalone gen
  — optional, not connected this session (see `.mcp.json.example`).
Always: generate → drop into `raw/` → place into the template (never ship a raw
generation as the final creative; it must pass through the branded template +
governance).

## Dimensions strategy
- Each template is authored once at a base size and **re-targeted** to the sizes
  listed in `project.json#channels`.
- Prefer `image_generative_expand` over cropping when changing aspect ratio so the
  subject and logo safe-zones survive.
- Keep a `previewFile` per template so sub-agents can reason about layout without
  opening the binary.
