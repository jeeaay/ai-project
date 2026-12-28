# Current status

Updated: 2026-12-28

## Current objective

Maintain a reusable, project-agnostic AI project management template: `AGENTS.md` entry point, layered memory docs, generic skills and onboarding conventions, with no source-project business features or secrets.

## Current state

- The base folder has been cleaned to the generic template: kept `project-memory`, `find-skills` and `humanizer`; removed source-project skills (business API client, image assets, weekly news automation, video uploader) with their scripts, node_modules, credentials and environment variables.
- Generic documentation is in place: `AGENTS.md`, `README.md`, `ONBOARDING.md`, `CHANGELOG.md`, `docs/TREE.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, `docs/STATUS.md`.
- `.env.example` is a generic placeholder template; the empty local `.env` was removed. `.gitignore` was generalized (secrets, envs, dependencies, runtime artifacts, credentials) with no project-specific paths.
- `skills-lock.json` retains the tracked pin for `find-skills`.
- The folder is a Git repository on branch `main`; the template was committed as `bdd9af3` and pushed to `origin` (`git@github.com:jeeaay/ai-project.git`) with tracking set on `main`.

## Next actions

- Review the template wording and adapt it for the next adopting project (replace template facts in `STATUS`/`README` with real project facts).
- Add project-specific skills under `.agents/skills/` and document them in `docs/TREE.md`, `docs/ARCHITECTURE.md` and `docs/DECISIONS.md` as needed.
- Add required variable names to `.env.example` and validation commands to onboarding when a real project is attached.
- Use this repository as a template for new projects by copying it or cloning it and replacing template facts with project-specific ones.

## Validation

- Inspected the source project memory docs, skills, ignore rules and onboarding on 2026-12-28; extracted generalized rules only.
- After cleanup, verified the template tree contains only the three generic skills and documentation files; checked no source-project skill names, credentials/token files or project-specific environment variables remain.
- No executable project scripts remain in the template (only Markdown skills and an empty `humanizer/scripts/.gitkeep`), so no runtime/connectivity checks were applicable.
- Verified `git push -u origin main` succeeded for commit `bdd9af3` on 2026-12-28; working tree clean and `main` tracks `origin/main`.
