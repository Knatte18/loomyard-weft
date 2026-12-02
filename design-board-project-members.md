# No board verb lists a project's members, so sessions guess from JSON greps

`board-project-members` · Task · enhancement, board · starting · Worktree-Create

Depends on: [`implement-row-name`](design-implement-row-name.md)

## Seen (2026-12-01)

The orch told the operator that project P6 `intake-motifs` was empty and offered to remove it, while draft task T17 `keep-landed-run-records` sat in it.
It had looked for members by grepping `lym board list`'s JSON for `"project":"intake-motifs"` with a pattern that assumed a field order; the grep found nothing.
The operator notes the same mistake has happened before.

`lym board list` has no project filter, its `--text` listing shows no project column, and `lym board get <project>` does not list the project's members,
so a session has no verb that answers "what is in this project" and falls back to text searches over JSON.
The project's `order` field is no full answer either, since membership is set by each entry's `project` field.

## Idea

Give the board a direct answer:
- `lym board get <project>` prints the project's members, each with handle, slug, kind and status, open entries and done ones apart.
- `lym board list --project <slug>` keeps only the entries in that project, in `--text` as in JSON.
- `lym board list --text` shows each entry's project.
- A verb that removes a project refuses while it has open members, naming them.
