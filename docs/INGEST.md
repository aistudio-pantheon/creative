# Getting your existing files into the studio

## Why this step exists
This studio runs in an isolated cloud container. It **cannot** reach:
- your **SharePoint/OneDrive** folder (it needs your Microsoft login), or
- `file:///Users/rasheed/...` paths (those are on your Mac, not in the container).

So your AI Studio files (the `PANTHEON_STUDIO*.html` prototypes, brand guide,
logos, and the static-creative templates) have to be brought into this repo
once. After that, everything is versioned and the agents can use it.

## What to bring in, and where it goes
| Your file(s) | Put it in |
|--------------|-----------|
| Brand guide PDF/deck | `PANTHEON/brand/brand-guide/` |
| Master logos (svg/png) | `PANTHEON/brand/logo/` |
| Brand fonts | `PANTHEON/brand/fonts/` |
| Colors/type values | fill into `PANTHEON/brand/brand.json` (replace `TODO`s) |
| `PANTHEON_STUDIO.html`, `PANTHEON_STUDIO_v2.html` | repo root as `legacy/` (so I can reconcile them — see SPEC.md) |
| A project's static creatives | `PANTHEON/projects/<id>/templates/<channel>/<dim>/` |
| A project's photos/renders | `PANTHEON/projects/<id>/raw/` |

## Easiest ways to get them here
1. **Drag-and-drop / commit from your machine** (recommended): clone this branch
   locally, copy the files into the matching folders, commit, push.
   ```bash
   git clone -b claude/gallant-faraday-vtvFS <repo-url>
   # copy files into PANTHEON/... then:
   git add . && git commit -m "Add brand assets + templates" && git push
   ```
2. **Paste the HTML**: paste the contents of the two prototype files into the
   chat and I'll create `legacy/` + fold their good parts into `SPEC.md`.
3. **Upload via a connected MCP**: the assets can also be pushed through the
   Adobe/Canva asset tools, but the repo is the canonical home.

## After ingest
- Replace every `TODO` in `PANTHEON/brand/brand.json`.
- For each uploaded template, add an entry to that project's
  `templates/manifest.json` (file path, dimensions, editable vs locked layers).
- Tell Pantheon "rescan" and it will pick up the new projects/templates.
