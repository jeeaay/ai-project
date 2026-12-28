## File content templates

Use these as content guides, not mandatory empty scaffolds. Adapt headings to existing documentation; fill only relevant, supported information and remove placeholder wording. Sizes are consolidation triggers, not limits. When STATUS passes about 150 lines or ARCHITECTURE about 300, consolidate before adding: merge items of the same kind, move content to its canonical home, and delete what is stale, finished, or historical. Never cut current, needed detail to reach a number; a file that is still long after consolidating is fine.

### README.md

- Project name and purpose: the problem, intended users, and scope boundaries.
- Current capabilities: one list of what the product does now, with plans labeled. No per-version "since vX" deltas and no prose naming the current version.
- Quick start: prerequisites and the 1–3 commands needed for a first run with the working directory; link to the full command list. Distinguish inspected commands from commands actually verified.
- Usage: one useful example when supported by the project.
- Documentation: links to the canonical architecture, repository map, decisions, and contributor instructions.

Keep README an overview. Keep detailed setup in an existing setup guide if one exists, and move detailed behavior contracts or acceptance checklists to a linked document edited in place. Do not duplicate long operational runbooks.

### AGENTS.md

- Project memory protocol above, with real paths.
- Existing working conventions and local exceptions that affect decisions.
- Essential build/test/lint commands, or links to their canonical definitions, including the working directory when non-obvious.
- Relevant project-specific rules supported by user instructions or existing policy; link technical invariants in ARCHITECTURE.

Aim for roughly 60-120 lines for a new root entry point, fewer when possible. This is a readability target, not permission to delete existing instructions to meet a quota.

### docs/TREE.md

Describe selected paths and responsibilities, for example as a two-column Markdown table. Include executable entry points, domain modules, tests, configuration, and important documentation. Use an annotated tree only when it makes hierarchy clearer. Exclude generated/dependency inventories. Do not maintain line numbers or a listing of every source symbol.

### docs/ARCHITECTURE.md

- System overview and boundaries.
- Components: responsibility, important source paths, and relationships.
- Main execution or data flow; include a compact Mermaid diagram if it adds clarity.
- Data model, persistence, and external interfaces at the level necessary to change the system safely.
- Operational inventory: services, endpoints, ports, scheduled jobs.
- Important invariants, platform constraints, and environment assumptions.
- Known technical limitations, pitfalls, and material unverified areas.
- Links to decision rationale and deeper component documentation.

Describe current implementation separately from target architecture. Organize by component, not by release or feature, and name at most the entry point of each mechanism. UI labels and per-release behavior belong in CHANGELOG; dated observations and verification state belong in STATUS. When the file grows large, split it into linked per-component files rather than trimming needed content. Avoid copied code, exhaustive API, function, field, or record-ID inventories, and "from vX" history; link to their maintained definitions and to CHANGELOG.

### docs/DECISIONS.md

For each consequential decision, use:

```markdown
## D-001: Descriptive title

- Status: accepted | proposed | superseded by D-NNN | amended by D-NNN
- Date: decision date, or "unknown"
- Decided by: user (source, date) | agent, unreviewed
- Context: the problem and constraints
- Decision: what holds now, in 1–3 sentences; link ARCHITECTURE for the mechanism
- Rationale: why, citing its source (file§section, user message, commit, comment), or "not recorded"
- Alternatives: rejected approaches and reasons, or "none recorded"
- Consequences: benefits, costs, constraints, or "unknown"
- Revisit when: concrete conditions, if known
- References: files, issues, related decisions
```

- A decision is consequential when it constrains future work or rejects a plausible alternative (architecture, data contract, integration, policy): a future agent without the record might undo or re-argue it. Building a requested feature is not a decision, and neither is a UI tweak or bug fix; those are CHANGELOG entries. A data-contract, integration, or design choice made while building a feature is a decision; do not leave it only in code comments or CHANGELOG.
- Append new records at the end with the next available ID in the existing scheme. Before numbering, search code comments, commit messages, and docs for decision IDs already cited (for example `rg 'D-[0-9]+'`). Treat every cited ID as taken and use the next free ID above the highest one. Never renumber an existing record. List IDs cited elsewhere but missing here as `D-NNN: referenced in <file>; rationale not recorded`. Keep each record about one decision and add no other fields: mechanism goes in ARCHITECTURE, verification and rollout in STATUS, releases in CHANGELOG. Status never tracks rollout.
- Write "unknown" or "not recorded" instead of omitting a field. Do not invent a decision date. A plausible explanation of what the code does is not a rationale. An agent choice the user has not reviewed is `proposed`; change it to `accepted` when the user accepts it or knowingly ships it.
- When a later decision, a user-granted exception, or new evidence changes any part of a record, edit the older record in the same change: either rewrite Decision, Rationale, and Consequences so the whole record is true, move the disproven assumption to Context, and add "Amended <date> by D-NNN/<source>: <one line>"; or set Status to "superseded by D-NNN". Never append a contradicting "Update" under stale fields. Preserve superseded records.
- Use an existing ADR directory when available; split into individual records if the file becomes difficult to navigate.

### docs/STATUS.md

Use this compact handoff structure:

```markdown
# Current status

Updated: date of substantive update
Checkout: branch/base commit and relevant working state, when it identifies unfinished work

## Current objective
The user-requested task and what completion means, or "No active task; next task awaits user direction."

## Deployed state
One line per environment: version, date, rollback artifact. Replace the line on each deploy; no history or exception dates.

## Current state
Completed and unfinished work relevant to the objective.

## Next actions
Ordered, concrete steps with the relevant paths or commands.

## Pending acceptance
One line per feature still awaiting a check: what to check, versions affected, who. Merge a new check into the
existing line for the same feature instead of adding one per release.

## Carried over
Unresolved items from earlier tasks; delete each once resolved.

## Blockers and questions
What prevents progress; distinguish a confirmed blocker from an open question.

## Validation
Latest result of each check supporting the current objective or deployed state: command, working directory
relative to the project root, result. Replace a line when a later run supersedes it; not a timed log.
Explicitly identify checks not run and why when that matters.

## Resumption notes
Important reproduction details, useful failed approaches, and transient constraints.
Link durable decisions and architecture instead of repeating them.
```

Omit sections with no useful content. STATUS is as long as the active work needs, and holds nothing finished, superseded, or restated from another file. Store substantial task plans in existing task documents and link them. Do not store conversation transcripts, hidden reasoning, long command logs, incident narratives, feature notes, or a chronological diary.

### CHANGELOG.md

- Preserve the project's format and release process. Otherwise use `## Unreleased` with Added, Changed, Fixed, or Removed.
- Unreleased holds only changes not yet in a built or deployed version. At initialization, do not log existing or already-shipped behavior there; README describes it.
- An entry is a change in software behavior (code or configuration) that users can see between released or deployed states. Data runs, imports, record IDs, deployments, documentation edits, memory refreshes, and fixes to behavior that was never released are not entries.
- When a version is evidenced as released or in production (manifest version plus a recorded deployment, or a tag), move its entries under `## <version> — <date>`. Do not assign a release number or date without evidence or backfill imaginary releases.
- For unversioned, continuously deployed services, record later changes as new entries; never rewrite earlier ones.
- Do not put environment or gate status in headings or write sentinel lines. Without VCS, derive entries from features present in the code; undatable entries stay under Unreleased.
