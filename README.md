# OpenClaw Prompt Catalog

Generated: 2026-03-06T09:40:37.325Z
Source repo: /opt/openclaw
Total files copied: 108

## Scope

This folder is a prompt-focused mirror of the OpenClaw repo. It intentionally groups together:

- Runtime system prompt assembly code
- Workspace bootstrap templates and AGENTS-style instruction files
- All SKILL.md files that the runtime can expose for on-demand reads
- CLI / wizard / config prompts
- Message / export templates
- Docs that explain prompt assembly

Not every file here is a model-facing system prompt. The catalog separates direct runtime prompt builders from operator UI prompts and message templates.

## Layout

- `files/`: copied source files, preserving repo-relative paths
- `indexes/`: category indexes with short notes
- `manifest.json`: machine-readable inventory
- `manifest.tsv`: grep-friendly flat list

## Category Counts

- runtime_prompt_assembly: 13
- workspace_templates: 15
- skills_on_demand: 60
- cli_and_onboarding_prompts: 7
- message_templates: 6
- extension_prompt_assets: 1
- docs_explainer: 4
- misc_prompt_related: 2

## Most Important Entry Points

- files/src/agents/system-prompt.ts
- files/src/agents/pi-embedded-runner/system-prompt.ts
- files/src/agents/skills/workspace.ts
- files/docs/reference/templates/AGENTS.md
- files/docs/reference/templates/SOUL.md
- files/docs/reference/templates/TOOLS.md
- files/docs/concepts/system-prompt.md

## Recommended Reading Order

1. `files/src/agents/system-prompt.ts`
2. `files/src/agents/skills/workspace.ts`
3. `files/docs/reference/templates/AGENTS.md` + `SOUL.md` + `TOOLS.md`
4. `files/docs/concepts/system-prompt.md`
5. `files/src/gateway/agent-prompt.ts` + `openresponses-prompt.ts`

## Notes

- `SKILL.md` files are usually not injected wholesale. They are listed in the system prompt and read on demand.
- Workspace template files are direct prompt material once seeded into a workspace.
- CLI / wizard prompt files are useful if you want all human-facing prompt surfaces, not just model-facing ones.
