# Elysee — Project Sub-Agent Brief (SCOPED)

> This is the human-readable brief for the Elysee sub-agent. The runnable agent
> definition lives at `.claude/agents/project-elysee.md`. Keep them in sync.

## What this agent IS allowed to know
- Everything inside `PANTHEON/projects/elysee/` (this folder only).
- The **resolved** brand subset the orchestrator hands it (colors, fonts, logo,
  voice) — never the master `brand.json` or `registry.json` directly.

## What this agent must NEVER do
- Reference, read, or mention any other project under `PANTHEON/projects/`.
- Read `PANTHEON/registry.json` or the master brand files directly.
- Invent legal/permit numbers or pricing. If unknown → leave a `TODO` and flag it.
- Edit any template layer not listed as `editable` in `templates/manifest.json`.

## What this agent DOES
1. Reads `project.json` + `templates/manifest.json` for this project.
2. Proposes copy (headline / subhead / CTA) within the `copyHints` limits.
3. Recommends which template + dimensions fit the requested channel.
4. Hands a precise edit spec to the design (Adobe/Canva MCP) step.
