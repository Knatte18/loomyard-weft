## Goal

```markdown
## Seen

On 2026-12-11 the loomyard hub ran at `beam.autonomy` full.
The orch still asked the operator to move a task first in its queue, to change gate and beam capacity, and to add a heddle rule.
Later the same day, still at full, the orch:

- left notes unbundled when the autonomy module's triage forward told it to bundle them into draft tasks,
  citing the board-policy rule that the operator decides which notes become tasks;
- proposed a triage of root notes in chat and waited for the operator's go-ahead before making the tasks;
- asked the operator before releasing raddle's filed drafts, where the module's draft offer let it release them.

The operator's verdict: the orch does not run full auto (operator, 2026-12-11).
The orch rules and the board-policy skill say that tasks are made, released and moved only on the operator's go-ahead.
docs/overview.md (Autonomy) says the orch at `full` builds every buildable note itself and never stops to ask.
The autonomy module's forwards follow the overview, so the orch meets two rule sets that disagree and takes the stricter one.
Neither says which decisions each level hands the orch.

Three times on 2026-12-11 a review escalation forwarded to the orch had already been accepted by the time the orch's `circling accept` ran,
which refused with "not awaiting".
The forward asked the orch to settle a round that something else settled first.

## Operator decisions (2026-12-11)

- Only the operator sets the autonomy level, by hand; lym never changes it on its own, such as from the operator's presence.
- `full` is full: at `full` the orch decides every cell of the table itself and never stops to ask the operator,
  reporting afterwards where the table says so.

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
The rules that say "only on the operator's go-ahead" name the level they apply to, so at `full` they give way to the table.
The orch prompt states the hub's current level, so the orch reads its powers from the table, not from memory.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F13 (class design, severity BLOCKING, open in rounds 2)
  - F14 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-952e81 -->
- Ruled by arbiter on 2026-12-11, on finding F12, at round 1 at Code-Bouncer of run autonomy-levels-matrix: Keep ActionAcceptHeld's full cell held; a held round is a knock-off, which the overview's Autonomy section already says is the only thing reaching the operator at full, and changing the accept verb's enforcement is outside this task.
  Follow-up work outside the run, filed as the board note autonomy-levels-followup-952e81 (Decide whether accepting over a BLOCKING finding stays held at full).
<!-- /lym:ruling arbiter-r1-952e81 -->

<!-- lym:ruling arbiter-r2-6bd748 -->
- Ruled by arbiter on 2026-12-11, on finding F14, at round 2 at Code-Bouncer of run autonomy-levels-matrix: Keep ActionAcceptHeld's full cell held, as ruling arbiter-r1-952e81 already rules; the follow-up note autonomy-levels-followup-952e81 already tracks the operator question, so no target change and no new note.
<!-- /lym:ruling arbiter-r2-6bd748 -->
