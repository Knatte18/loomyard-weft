# Drift judge guard halts on the parent-review answer to the judge's own ask

`drift-judge-guard-ask-records` · Task · bug, drift · running · Code-Burler-Review

Imported from [issue #373](https://github.com/Knatte18/loomyard/issues/373).

## Seen

With `drift.judge_ask_parent` on, the parent answered a `[drift-judge request]` with `lym loom parent-review answer <slug> --ask 1 --satisfied` while the judge session waited for it.
The answer wrote `_lym/kept/asks/ask-1.report.yaml` and `_lym/kept/asks/asks.json` in the records worktree, and loom committed them.
Drift-Verify then halted with `decision halt: the judge session changed what it may not`, naming both files as added inside the judge session's window.
`lym loom resume` halted again: the guard compared against the snapshot and still found the files.

## Workaround

`git rm` both files in the records worktree, commit, then `lym loom resume`.

## Expected

The judge guard counts the parent-review ask records that lym itself writes for the judge's own ask as allowed, so answering the ask the judge waits for never halts the run.
Related: Knatte18/loomyard#145, the same guard tripping on `lym loom decision add`.
