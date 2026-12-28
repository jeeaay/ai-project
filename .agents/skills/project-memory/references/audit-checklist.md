## Audit and validation

For a requested audit, report findings by practical impact with file paths and evidence. For an audit with repairs requested, fix supported discrepancies and report unresolved ones. After initialize or update, check the edited material, every restatement of the facts you changed, and any existing document the entry point newly designates as canonical:

1. Verify local links and referenced project paths exist, resolving relative to the document. Label intentional future paths explicitly. Avoid claiming external links were verified unless actually checked.
2. Check that documented commands exist in their claimed configuration or source and that their working directories are correct. Reading a command definition does not establish that it passes.
3. Check the entry-point/import chain for missing files, duplicate loading, and cycles. Confirm intended uppercase entry-point filenames without creating case-colliding duplicates.
4. Check README capabilities and architecture claims against inspected implementation. Flag uncertainty that requires deeper investigation instead of pretending a full audit of uninspected code.
5. Check status against the current task, checkout, and available validation results. Remove or qualify stale next steps, completed task sections, superseded validation, and test claims.
6. Check decisions for unsupported rationale, contradictory active records, stale fields under amendments, and missing supersession links. Preserve unresolved user-level choices.
7. Review the diff, or compare only edited files without Git. Remove duplication, placeholder residue, unnecessary timestamp churn, personal or production data, and edits outside scope. Delete backups your edits created (`*.orig`, `*.rej`, `*~`, `*.bak`) and report other stray copies of memory files. Ensure existing user instructions remain intact.

Do not broaden a small memory update into a full codebase audit. If docs conflict with code, correct descriptions of current behavior when supported; retain desired requirements and identify the implementation gap. Preserving user-written documentation means keeping its structure and intent, not its factual errors about current behavior. If competing requirements remain ambiguous, ask a targeted question after completing unambiguous work.
