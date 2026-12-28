# Decisions

Generic project-management decisions extracted from practice. Dates mark when they were recorded for this template.

## D-001: Single `AGENTS.md` entry point with layered memory docs

- Status: proposed
- Decided by: agent, unreviewed
- Date: 2026-12-28
- Revisit when: the project adopts another entry-point convention or multiple tools need separate instruction files.

**Context:** Multiple AI sessions and tools need consistent instructions and reliable handoff. Duplicated instructions across config files drift, and a single giant instruction file mixes transient status with durable rationale.

**Decision:** Keep `AGENTS.md` as the single agent entry point containing only action-changing rules. Store durable facts in separate canonical documents: `docs/STATUS.md` (current snapshot), `docs/ARCHITECTURE.md` (mechanism and invariants), `docs/DECISIONS.md` (why), `docs/TREE.md` (where), `CHANGELOG.md` (user-visible changes), plus `README.md` and `ONBOARDING.md`.

**Alternatives considered:** per-tool instruction files with duplicated content (rejected: drift); one large `AGENTS.md` as memory dump (rejected: stale and noisy); no written memory (rejected: every session re-discovers context).

**Consequences:** one canonical home per fact; memory updates are scoped and must fix all stale restatements; agent entry stays concise.

## D-002: Project-level skills installed by copy under `.agents/skills/`

- Status: proposed
- Decided by: agent, unreviewed
- Date: 2026-12-28
- Revisit when: skills must be shared across projects or updated centrally.

**Context:** Reusable workflows and their scripts should travel with the project folder and not affect other projects. Links break when folders move, and global installs are not portable.

**Decision:** Install skills project-locally under `.agents/skills/<name>/` using copy mode. Each skill has `SKILL.md` with frontmatter `name`/`description`, optional `references/` and `scripts/`. Track sources of externally installed skills in `skills-lock.json`.

**Alternatives considered:** global install (rejected: not copied with project); symlink install (rejected: fragile when moved); ad-hoc scripts at root without skill docs (rejected: hard to discover and reuse).

**Consequences:** the folder is self-contained; each copy updates its own skills; source provenance stays recorded for tracked installations.

## D-003: Generic skills, configuration and secrets only in ignored local files

- Status: proposed
- Decided by: agent, unreviewed
- Date: 2026-12-28
- Revisit when: configuration is supplied by a managed secret store or deployment platform instead of local files.

**Context:** Adopting a project in another environment should not require editing skill code or documentation, and credentials must never leak into docs or Git.

**Decision:** Put project URL/credentials/API keys in gitignored `.env` (or an ignored credential file inside a skill when required by the tool). Keep skills free of project-specific values. Document only variable names; keep placeholders in `.env.example`.

**Alternatives considered:** hardcoded defaults in scripts (rejected: leakage and code edits on change); values copied into documentation (rejected: leak risk); separate config per skill (rejected: inconsistent and easy to miss).

**Consequences:** copying the folder and replacing local config switches environments; missing config fails fast; adding a variable requires updating `.env.example`.

## D-004: One shared project-level runtime environment; skills ship scripts only

- Status: proposed
- Decided by: agent, unreviewed
- Date: 2026-12-28
- Revisit when: the project uses multiple languages or cannot share one root environment.

**Context:** Giving each skill its own environment duplicates dependency installs and lets versions diverge, and a copied project becomes hard to reproduce.

**Decision:** Manage dependencies and virtual environments at the project root (for Python: root `pyproject.toml`, `uv.lock`, `.venv`; use the equivalent root convention for other stacks). Skills contain scripts only; new dependencies are added at the root.

**Alternatives considered:** environment per skill (rejected: duplication and divergence); system-global installs (rejected: not reproducible).

**Consequences:** one sync per fresh clone; all scripts in the project share an interpreter and package set; environments stay gitignored.

## D-005: Vetted, plain-Markdown memory skill with no executable hooks

- Status: proposed
- Decided by: agent, unreviewed
- Date: 2026-12-28
- Revisit when: project memory needs executable maintenance or existing instructions conflict with its workflow.

**Context:** Memory-related skills from public registries were found stale or risky, including behavior that silently rewrites agent configuration files and reads local session transcripts.

**Decision:** Use a vetted pure-Markdown `project-memory` skill (no scripts, hooks, plugins or background services) and maintain memory as ordinary project documentation. Preserve existing user/agent instructions and inspect existing docs before editing.

**Alternatives considered:** unvetted registry memory skill (rejected: supply-chain and config-rewrite risk); opaque tool-specific memory feature (rejected: lock-in and poor auditability).

**Consequences:** memory is portable and auditable; agent config is updated deliberately rather than silently; skill installs require inspection first.

## D-006: Read-only external sources with project-local derived data

- Status: proposed
- Decided by: agent, unreviewed
- Date: 2026-12-28
- Revisit when: external data can be safely written or must be mirrored into the project.

**Context:** Projects often consume large shared sources (galleries, datasets, network drives) that must never be modified and are expensive to rescan; annotations and search history are valuable but paths change and duplicates exist.

**Decision:** Treat external sources as strictly read-only in policy and, when scripts are involved, enforce it in code. Write derived files, previews, caches and indexes only inside the project (gitignored runtime outputs). When indexing large read-only datasets, use an incremental project-local index keyed by stable content identity, preserve annotations across moves, and track freshness explicitly.

**Alternatives considered:** writing derived output back to the source (rejected: mutates shared data); copying the whole source into the project (rejected: duplicates data and goes stale); rescanning on every use (rejected: slow and forgets findings).

**Consequences:** source data stays untouched; derived artifacts are disposable and regenerable; index behavior and freshness rules must be documented in `ARCHITECTURE`.

## D-007: Separate state from decisions and write only evidence-backed memory

- Status: proposed
- Decided by: agent, unreviewed
- Date: 2026-12-28
- Revisit when: the STATUS/DECISIONS split becomes too heavy or documentation drift repeats.

**Context:** Handoffs become misleading when `STATUS` accumulates history, mixes plans with facts, or records guessed rationale. History and current state need different lifetimes.

**Decision:** Keep `STATUS` as a current snapshot (objective, state, next actions, validation); preserve lasting rationale in `DECISIONS`, mechanism in `ARCHITECTURE`, and user-visible changes in `CHANGELOG`. Write present-tense claims only for observed behavior/results; label planned or unverified content; refresh `STATUS` before handing back unfinished work and checkpoint during substantial work.

**Alternatives considered:** append-only log (rejected: stale noise dominates); one monolithic doc (rejected: mixed audiences and lifetimes); end-of-session-only updates (rejected: interruption loses the handoff).

**Consequences:** handoff stays trustworthy; memory edits touch only changed facts; a changed fact requires checking all restatements.

## D-008: Automations are documented, not committed

- Status: proposed
- Decided by: agent, unreviewed
- Date: 2026-12-28
- Revisit when: the automation system adds versioned configuration in Git.

**Context:** Scheduled jobs and tool-side automations live outside Git, are often bound to an account or session/project location, and are missing after a fresh clone.

**Decision:** Record exact trigger/frequency/timezone/prompt instructions in the relevant skill's `AUTOMATION.md` (or project docs) and list recreation in `ONBOARDING.md` and `ARCHITECTURE.md`. Treat Git as the source for steps, not runtime schedules.

**Alternatives considered:** assuming Git carries schedules (rejected: fresh environments silently miss them); embedding schedule settings in `AGENTS.md` (rejected: environment-specific clutter).

**Consequences:** fresh environments require a documented manual/automated recreation step and an active-state check; schedule definitions remain auditable in version control.

## D-009: Verify before writing, discover identifiers, confirm each write

- Status: proposed
- Decided by: agent, unreviewed
- Date: 2026-12-28
- Revisit when: APIs provide idempotency keys or batch transactions, or write volume makes stepwise confirmation impractical.

**Context:** External API operations failed or misfired when identifiers were guessed, writes were batched without checking each result, or returned paths/URLs were assumed rather than verified. Partial writes also complicate retries.

**Decision:** Run read-only connectivity/health checks before mutations; discover valid categories/IDs/options from the system via read commands; execute one write operation at a time and confirm its expected success signal before the next; after a timeout or ambiguous failure, check actual state before retrying.

**Alternatives considered:** optimistic batching without per-step confirmation (rejected: partial-state risk); guessing identifiers from other projects or past memory (rejected: wrong targets); blind retry after timeout (rejected: duplicate writes).

**Consequences:** slower but recoverable operations; scripts must expose clear success signals and state-readback commands; project-specific invariants (valid IDs, URL rewrites, caching) belong in `ARCHITECTURE` and the skill's `SKILL.md`.
