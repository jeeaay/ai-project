# Current status

Updated: 2026-12-28

## Current objective

No active implementation task; the generic template is complete and awaits adoption in a new project or user direction.

## Current state

- Generic template files are in place: `AGENTS.md`, `README.md`, `ONBOARDING.md`, `CHANGELOG.md` and `docs/`.
- `project-memory` is split into a core `SKILL.md` plus on-demand references: `references/file-templates.md`, `references/migration.md` and `references/audit-checklist.md`.
- `project-memory` is agent-agnostic: `AGENTS.md` is the canonical shared entry point and `CLAUDE.md` is optional for Claude Code; workflow rules cover instruction precedence, resume freshness checks, secret-leak remediation and documentation language.
- `docs/DECISIONS.md` records D-001 through D-009 with Status, Decided by, Date and Revisit when metadata; all are marked `proposed` / `agent, unreviewed` pending review.
- Kept generic skills: `project-memory`, `find-skills`, `humanizer`. Generic configuration files `.env.example` and `.gitignore` carry no project-specific values.

## Next actions

- Review and accept, amend or reject proposed decisions in `docs/DECISIONS.md`.
- Adapt template facts for the adopting project (replace template wording in `README.md` and `STATUS.md`).
- Add project-specific skills under `.agents/skills/` and list them in `docs/TREE.md` and `docs/ARCHITECTURE.md`.
- Add required variable names to `.env.example` and validation commands to `ONBOARDING.md` when a real project is attached.

## Validation

- Inspected source project memory documentation, skills and onboarding on 2026-12-28; extracted generalized rules only.
- Verified `project-memory` sections were moved intact into three reference files and all referenced paths exist.
- Keyword scan confirmed no source-project names, business skill names, site variables or credential files remain in the template.
- No executable project scripts remain (Markdown skills only, plus an empty `.gitkeep`), so runtime/connectivity checks are not applicable.
