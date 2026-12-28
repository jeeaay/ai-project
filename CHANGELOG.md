# Changelog

## Unreleased

### Added

- Generic AI project management template: `AGENTS.md` entry point, layered memory docs (`TREE`, `ARCHITECTURE`, `DECISIONS`, `STATUS`), onboarding checklist, changelog, and generic skills (`project-memory`, `find-skills`, `humanizer`).
- Configuration and secret conventions (`.env.example`, generic `.gitignore`) and shared project-level runtime environment guidance.

### Changed

- `project-memory` skill split into a concise core `SKILL.md` and on-demand references (file templates, entry-point migration, audit checklist); made agent-agnostic with `AGENTS.md` canonical and `CLAUDE.md` an optional Claude Code adapter.
- `project-memory` rules now cover instruction precedence, resume freshness checks against `STATUS` dates, remediation of sensitive data found in memory, and documentation language convention.
- `docs/DECISIONS.md` records now carry Status, Decided by, Date and Revisit when metadata; extracted decisions are marked `proposed` / `agent, unreviewed` pending review.
- `docs/STATUS.md` is a current snapshot without stale commit-history remarks; `docs/TREE.md` and `docs/ARCHITECTURE.md` document the new skill references.

### Removed

- Project-specific skills, credentials, environment variables, runtime artifacts and documentation from the source project were excluded from this template.
