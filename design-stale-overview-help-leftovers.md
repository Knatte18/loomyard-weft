# Stale text left in the overview, lym help and Publish comments

`stale-overview-help-leftovers` · Task · enhancement, docs · running · Code-Burler-Review

Seen while updating the opening of `docs/overview.md` and the `lym loom --help` text, and left as they are:

- The execution-stack section of `docs/overview.md` says shuttle runs Claude and that another engine is no priority, while Codex is a registered engine.
- `lym loom run --help` lists the rows that spawn an agent and leaves out `Webster`.
- `lym --help` calls `lym` the CLI for a task tracker.
- Comments in `internal/loomcli` and `internal/shedrecipe` still name a `Publish` row.
