# Architecture

## System overview

A portable project-management layer for AI collaboration with three parts:

1. **Entry point** — `AGENTS.md` carries only rules that change how an agent acts.
2. **Durable memory** — `README.md`, `ONBOARDING.md`, `CHANGELOG.md` and `docs/` hold project knowledge in canonical, non-overlapping files.
3. **Executable workflows** — `.agents/skills/<name>/` holds task procedures (`SKILL.md`), detailed references and scripts.

The template stays tool- and language-agnostic. Project-specific API clients, business skills, databases and credentials are added by the adopting project.

## Components

- `AGENTS.md` — scope, secret rules, session-start reading order, skill/command conventions, working rules and memory protocol.
- `.agents/skills/project-memory/SKILL.md` plus `references/` — full maintenance protocol for project memory; core workflow in `SKILL.md`, on-demand guides in `references/file-templates.md`, `references/migration.md` and `references/audit-checklist.md`; plain Markdown, no scripts, hooks or services.
- `.agents/skills/find-skills/SKILL.md` — discover and install additional skills from the ecosystem.
- `.agents/skills/humanizer/SKILL.md` — prose editing guidance and references for natural writing.
- `.env.example` / `.env` — template versus private runtime configuration; `AGENTS.md` and docs only name variables.
- `skills-lock.json` — provenance/version pin for skills installed from tracked sources.
- `ONBOARDING.md` — ordered steps to rebuild ignored local state and non-Git automation in a fresh clone.
- `docs/STATUS.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, `docs/TREE.md`, `CHANGELOG.md` — layered memory with one canonical home per fact.

## Session flow

1. The agent reads `docs/STATUS.md` and `README.md`, then checks `git status` / relevant diffs before trusting the handoff.
2. For the requested task it reads only the relevant parts of `TREE`, `ARCHITECTURE`, `DECISIONS` and nested instructions.
3. Work is executed through project skills/scripts from the project root using the shared environment.
4. At meaningful checkpoints — and before handing back unfinished work — the agent updates the affected memory files:
   - current state, next actions, validation: `docs/STATUS.md`;
   - mechanism, invariants, pitfalls: `docs/ARCHITECTURE.md`;
   - consequential rationale: `docs/DECISIONS.md`;
   - path/ownership changes: `docs/TREE.md`;
   - user-visible changes: `CHANGELOG.md`;
   - only new agent behavior rules: `AGENTS.md`.

## Skill lifecycle

1. **Discover** — search with `find-skills` or identify a repeated internal workflow.
2. **Vet** — confirm the source still exists and inspect every file (especially scripts/hooks) for what it executes, reads or modifies. Reject skills that silently rewrite agent configs or read unrelated local data.
3. **Install at project level** — copy into `.agents/skills/<name>/`, not a global install or symlink, so the project folder is self-contained; record tracked sources in `skills-lock.json`.
4. **Document** — `SKILL.md` frontmatter `name`/`description`, concise workflow, `references/` for bulk details, `scripts/` for deterministic code.
5. **Share dependencies** — add runtime dependencies at the project root (e.g. `uv add` with root `pyproject.toml`), not in a skill subfolder.
6. **Maintain** — keep credentials in ignored local files; when a workflow changes, update its `SKILL.md` and linked memory docs.

## Memory layout rules

- Each fact has exactly one canonical home; other files link to it instead of restating it.
- `STATUS` is a snapshot, not history; replace stale details and remove completed items after moving lasting facts elsewhere.
- `DECISIONS` records why; `ARCHITECTURE` records how and invariants; `CHANGELOG` records what changed for users; `TREE` records where things live.
- Claims are grounded: observed behavior may be written in the present tense; plans, assumptions and unverified items must be labeled as such.
- Never record secret values, personal data or production record contents; record variable names and validation outcomes instead.

## Invariants

- Configuration and secrets stay out of code and documentation: only variable names and setup steps are recorded.
- Third-party skills and scripts are vetted before installation or execution.
- Write operations against external systems are sequential and confirmed by their success signal before the next write.
- Valid identifiers/codes/options are discovered from the system, never guessed or copied from another project.
- External read-only data sources are never modified; derived artifacts and indexes live inside the project and stay gitignored.
- Large external datasets, when indexed, use project-local incremental indexes keyed by stable content identity, with explicit freshness handling.
- Shared runtime dependencies live at the project root; skills contain scripts only.
- Skills use progressive disclosure: `SKILL.md` carries the core workflow and bulky templates/checklists live in `references/` loaded only when needed.
- Automations and schedules are not in Git; their exact reproduction steps live in project docs/skill docs and ONBOARDING.

## Operational notes and pitfalls

- **Stale skill registries**: search results can list skills already removed from their repositories. Verify the source exists before installing.
- **Supply-chain risk in skills**: some third-party memory/config skills silently rewrite agent configuration files or read local session transcripts. Inspect before trusting; a vetted local pure-Markdown workflow is safer than an opaque registry skill.
- **Duplicated instructions drift**: keeping the same rule in several files guarantees one copy goes stale. Fix every copy or, better, keep one canonical home and link.
- **Config path assumptions**: a loader that does not resolve the project root fails after moving files or running from subdirectories. Resolve the root explicitly and fail fast on missing configuration.
- **Per-skill environments**: separate virtualenvs/node_modules per skill duplicate installs and diverge. Use one shared project environment.
- **Expensive rescans**: repeatedly scanning a large read-only source is slow and forgets annotations. Cache metadata and findings in a project-local index, rehash/rescan only changed items when possible, and record freshness.
- **Path identity is fragile**: renames/moves lose annotations and duplicates multiply. Use a stable content identity when annotations must survive moves or deduplicate.
- **Unproven handoffs**: a `STATUS` written from memory or aspiration misleads the next session. Write only observed validation; state what remains unverified.
- **Partial external writes**: retry only after checking the outcome of a timed-out or failed mutation; do not blindly replay writes.

## Extending this template for a real project

1. Replace template-specific facts in `docs/STATUS.md` and `README.md` with the real project's purpose, state and commands.
2. Add project skills under `.agents/skills/` and list them in `docs/TREE.md`; document mechanisms/invariants in `docs/ARCHITECTURE.md`.
3. Record consequential choices in `docs/DECISIONS.md`.
4. Add required environment variable names to `.env.example` and update `ONBOARDING.md` with validation commands.
5. Update `AGENTS.md` only with rules that change agent behavior; link to the details.
