# File map

Selected paths and their responsibilities. This is an annotated map, not an exhaustive listing.

| Path | Role |
|---|---|
| `README.md` | Overview, what is included/excluded, quick start, core methods, documentation links. |
| `AGENTS.md` | Single agent entry point: scope, secrets, session start, skills/commands, working rules, memory protocol. |
| `ONBOARDING.md` | Fresh-clone and new-environment setup checklist, automation recreation note, common issues. |
| `CHANGELOG.md` | Notable user-visible changes under Unreleased/releases. |
| `.env` | Private local configuration/secrets. Never committed or printed. |
| `.env.example` | Blank template listing required variable names for `.env`. |
| `.gitignore` | Excludes `.env`, environments, dependencies, local runtime artifacts, logs and credential files. |
| `skills-lock.json` | Version/commit pin for skills installed from tracked sources. |
| `docs/TREE.md` | This file map. |
| `docs/ARCHITECTURE.md` | Components, session flow, skill lifecycle, invariants, operational notes and pitfalls. |
| `docs/DECISIONS.md` | Consequential general decisions with status, rationale (`D-001` onward) and review metadata. |
| `docs/STATUS.md` | Current objective, state, next actions and actual validation results for this template. |
| `.agents/skills/project-memory/SKILL.md` | Core memory workflow: choose operation, scope and evidence, initialize/resume/update, startup protocol, completion response. |
| `.agents/skills/project-memory/references/file-templates.md` | On-demand content guides for README, AGENTS, TREE, ARCHITECTURE, DECISIONS, STATUS and CHANGELOG. |
| `.agents/skills/project-memory/references/migration.md` | On-demand guide for rebuilding an overgrown entry point or operations diary. |
| `.agents/skills/project-memory/references/audit-checklist.md` | On-demand audit, validation and post-edit repair checklist. |
| `.agents/skills/find-skills/SKILL.md` | Skill discovery/installation helper for the agent skills ecosystem. |
| `.agents/skills/humanizer/SKILL.md` | Prose editing skill that removes AI-sounding patterns without changing meaning. |
| `.agents/skills/<name>/` | Project-specific skills added later: `SKILL.md` plus optional `references/` and `scripts/`. |
