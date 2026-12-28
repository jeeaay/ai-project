# Agent instructions

## Scope

This folder is a generic AI project management template: `AGENTS.md` is the single agent entry point, durable project facts live in `docs/`, and reusable workflows live in `.agents/skills/`. For a real project, add project-specific facts and skills without duplicating the general rules here.

## Secrets

- Real credentials, tokens and private endpoints live only in gitignored files such as `.env` (or an ignored credential file inside a skill when the tool requires it).
- Never read out, print, copy into documents, or commit secret values. Refer to them only by variable name.
- Keep `.env.example` free of real values and update it whenever a required variable is added.
- `.env` is excluded by `.gitignore`. Keep it that way.

## Session start

- Read `docs/STATUS.md` and the overview in `README.md`.
- Check the current checkout and relevant working changes (`git status`, `git diff`) before relying on the handoff. Do not attribute pre-existing work to the current session.
- Read `docs/TREE.md`, `docs/ARCHITECTURE.md` and `docs/DECISIONS.md` selectively for the requested task. Follow nested instructions when present.

## Skills and commands

- Project skills live under `.agents/skills/<name>/` with a `SKILL.md` (frontmatter `name` + `description`), optional `references/` and `scripts/`. Install them at project level by copy, not symlink, so the folder stays self-contained.
- `project-memory` — initialize, resume, update and audit project memory.
- `find-skills` — discover and install additional skills. Verify a candidate still exists and inspect its files before installing.
- `humanizer` — rewrite prose to read naturally without changing facts.
- Run project scripts from the project root with the shared project environment (for Python: root `pyproject.toml` + `.venv`, run with `uv run ...`; add dependencies with `uv add` at the root, never inside a skill folder).
- Project-specific commands belong in the relevant skill's `SKILL.md` or `README.md`; keep this file short and link instead of duplicating.
- For a fresh clone, follow `ONBOARDING.md`. Automations and scheduled jobs are not stored in Git; recreate them per project from their documented steps.

## Working rules

- Base claims on observed code/configuration and actual check results. Record planned or unverified work as pending in `docs/STATUS.md`.
- Verify connectivity and read access before writes. Execute write operations one at a time and confirm the expected success signal before the next step.
- Discover valid identifiers, codes and options from the system with read commands or docs; never guess them or reuse values from another project.
- Treat external read-only data sources as strictly read-only; write derived files, indexes and caches inside this project only.
- When adding project-specific constraints, put mechanism and invariants in `docs/ARCHITECTURE.md`, rationale in `docs/DECISIONS.md`, and only agent-affecting rules in this file.
- Do not install or run third-party skills/scripts before inspecting what they execute or modify; reject ones that silently rewrite agent configuration or read unrelated local data.

## Project memory

- Keep this entry point concise. Store project facts in their canonical documents and link to them rather than duplicating them here. It is not an operations log: current state, recent results and pending checks belong in `docs/STATUS.md`.
- After meaningful implementation progress, a consequential decision, or a significant discovery, update affected memory files when documentation writes are permitted. When a change invalidates an earlier statement, search all memory files for it and fix every copy. Before handing back unfinished work, refresh `docs/STATUS.md` with the current goal, remaining steps, blockers, and actual validation results, and set its `Updated:` date.
- Preserve current user instructions and user-written documentation. Separate implemented behavior from plans and assumptions. Do not invent test results or historical rationale. Never store secrets, personal data, or production record contents.
- Treat `docs/STATUS.md` as a current snapshot: replace stale details and remove completed tasks once their lasting facts are moved. Preserve lasting rationale in `docs/DECISIONS.md` and notable product changes in `CHANGELOG.md` (create it if absent) using the established release convention.
- Do not edit memory for a read-only task or when no information changed. Do not rely on an end-of-session callback: checkpoint during substantial work. If work is interrupted, the last written checkpoint is the available handoff.
- If the project-memory skill is available, use its initialize, resume, update, or audit procedure as appropriate. These maintenance instructions still apply without it.
