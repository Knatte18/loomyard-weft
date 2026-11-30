# Orch and arbiter both decide the same review escalation

`inscope-refusal-still-records` · Note · bug, loom

## Seen

On 2026-11-30, the orch ran `lym loom circling continue plan-ahead-plan-inputs --in-scope F1` at a Code-Bouncer `decision` escalation, round 1.
The verb exited 1: F1 was a BLOCKING finding, not decision-class, and the round's only decision-class finding was F4.
A plain `continue` right after was refused with "a decision is already recorded for the escalated round".
`_lym/reviews/code/round-1-circling-decision.md` held `decision: continue` with `in_scope: [F4]`, committed at 13:31:08.
The orch had ruled F4 out of scope and filed it as a note, yet the round-2 reviewer and fixer took F4 as "ruled in scope by the parent".
The orch then had to message the fixer to drop F4.
What recorded F4 is not established: the refused verb itself, or the arbiter, which at the same kind of stop on `p0-is-the-hub-beam-value` the same day tried its own `circling continue` while the orch settled the round.

A third case the same day: `full-autonomy-dobby-check` at a Discussion-Bouncer `budget` escalation, round 2. The run watch line told the orch to decide; by the time the orch ran `circling continue`, a `continue` was already recorded and the run resumed (13:57:11), with no arbiter line to the orch first.

## Idea

A refused `--in-scope` writes no circling decision.
No step puts a finding in scope that the caller did not name.
