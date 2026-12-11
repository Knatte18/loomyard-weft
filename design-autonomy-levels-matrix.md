# One table of what each autonomy level lets the orch decide

`autonomy-levels-matrix` · Note · enhancement, orch, heddle, docs

## Seen

On 2026-12-11 the loomyard hub ran at `beam.autonomy` full.
The orch still asked the operator to move a task first in its queue, to change gate and beam capacity, and to add a heddle rule.
The orch rules and the board-policy skill say that tasks are released and moved only on the operator's go-ahead.
docs/overview.md (Autonomy) says the orch at `full` builds every buildable note itself and never stops to ask.
The two texts disagree, and neither says which decisions each level hands the orch.
## Idea

Write one overview of the autonomy levels as a table: one row per kind of decision, and one column each for `off`, `halts` and `full`.
Each cell says who decides, the orch or the operator, and whether the orch reports afterwards.
Rows to cover, at least:

- halts and run-level calls, Discussion approvals and review escalations
- making a task from a note, releasing it, and its place in the queue
- deleting or merging notes, and triage
- intake of GitHub issues
- capacity settings, such as `beam.max_runs`, `beam.gate_host` and a tier's `farm`
- heddle rules and other hub config
- deploy, adopt, and mail to other hubs

The table lives in one place, and both the orch prompt and the board-policy skill point at it instead of restating it.
The rules that say "only on the operator's go-ahead" name the level they apply to.
The orch prompt states the hub's current level, so the orch reads its powers from the table, not from memory.
