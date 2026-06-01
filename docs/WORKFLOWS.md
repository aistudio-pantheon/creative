# PANTHEON Content Studio — Workflows

End-to-end walkthroughs. These are how you actually *use* the studio once
templates are uploaded.

## Workflow A — Make a campaign creative (the everyday one)
**Goal:** "Give me an Instagram launch set for Elysee."

1. **You → Pantheon orchestrator:** "Instagram launch creatives for Elysee,
   register-interest CTA, 3 sizes."
2. **Pantheon** looks up `elysee` in `registry.json`, resolves brand
   (`brand.json` + Elysee overrides), and dispatches `project-elysee` with the
   brief + resolved brand + folder path. *(Pantheon does NOT reveal other projects.)*
3. **project-elysee** reads its `project.json` + `templates/manifest.json`, then
   returns: 3 headline/subhead/CTA options + recommended template
   (`instagram/1080x1920-story/launch.psd`) + an **edit spec** with `resizeTo:
   [1080x1080, 1080x1350, 1080x1920]`.
4. **Design execution (Adobe/Canva MCP):** `adobe_mandatory_init` →
   `fill_text` (copy) → place/adjust hero → `image_generative_expand` to retarget
   1080×1920 → 1080×1080 and 1080×1350 → re-apply logo + disclaimer → `export`.
5. **Pantheon governs:** disclaimer present? logo clearspace ok? locked layers
   untouched? copy within limits?
6. **Deliver:** files → `projects/elysee/exports/launch/`; optional Monday card +
   Notion log; commit to Git.

## Workflow B — Onboard a new project
**Goal:** "Add a project called Marina Residences."

1. **You → Pantheon:** "Create project `marina-residences`."
2. **Pantheon** copies `_TEMPLATE` → `projects/marina-residences`, scaffolds
   `project.json`, creates `.claude/agents/project-marina-residences.md` from the
   template, and registers it in `registry.json`.
3. **You** drop the brand guide/logo into the new folder and upload static
   templates into `templates/<channel>/<dimension>/`, then add manifest entries.
4. Ready — Workflow A now works for `marina-residences`, fully isolated from Elysee.

## Workflow C — New dimension from an existing template
**Goal:** "I have the 1080×1080 — give me a 728×90 web banner."

1. **project-<id>** recommends reflowing the 1:1 into the 728×90 leaderboard and
   notes the copy must shorten (headline only, no subhead).
2. **Design execution:** `image_generative_expand`/recompose to 728×90, shrink
   copy, keep logo legible at min-size, export.
3. Governance + deliver as in Workflow A.

## Workflow D — AI-generated hero (no photography yet)
1. **project-<id>** flags "no suitable `raw/` asset" and proposes an image prompt
   on-brand (e.g. "twilight facade, warm interior lights, calm sky").
2. **Generate** (Firefly board / Vertex Imagen) → save into `raw/`.
3. Continue Workflow A from the image-swap step. The generation never ships raw —
   it must pass through the branded template + governance.

## Roles recap
- **Pantheon (host):** intake, brand resolution, routing, governance, logging.
- **project-<id> (guest):** copy + template/dimension recommendation + edit spec.
- **Adobe/Canva MCP (design engine):** executes the edit spec into pixels.
