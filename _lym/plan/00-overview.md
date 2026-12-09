---
format: 5
approved: false
language: go
---

# Plan: `lym report timing` reads the implementer phase right

`implementer-time-breakdown` (`docs/research/implementer-time-breakdown.md`) found two misreadings in `lym report timing`.
Its `webster` phase also counts code review, the Drift rows after it and the change description.
And a batch recorded `waiting` on the run's parent counts as active implementer time.
This plan makes the report count code review and the description apart from the implementer row.
It also makes the implementers record when a batch waits on its parent, and the report count that time as a wait.

## Card Index

1 — review-and-describe-phases — tapestry and jacquard count the Code rows and Drift-Verify and Drift-Recheck under review, and Describe under write
2 — batch-parent-waits — a batch record keeps its waits on the run's parent, carried across records and closed at the end
3 — webster-records-parent-waits — Webster opens a wait when it records a batch waiting and closes it on resume
4 — weaver-records-parent-waits — Weaver opens a wait on a needs-parent attempt and closes it when the next attempt begins
5 — timing-batch-waits — the timing report reads the batch waits from the implementers' state files as the `batch_waiting` wait kind

## Shared Decisions

- **The moved rows take the phases darn and hardener already use.**
  Code review rows, Drift-Verify and Drift-Recheck count under `review`, and Describe under `write`, as they do in a darn run.
  No new phase is added, and `webster` keeps its name as the implementer row's phase.
- **A batch's waits are recorded forward, in the batch record.**
  No record today holds when a batch began or stopped waiting.
  Reading it back from the history of each records commit would tie the report to commit timing and walk every run's history.
  The batch record carries the waits instead, so the report reads one file at the run's tip.
  A run recorded before card 2 counts no `batch_waiting`, so the research's own sample reads as before.
- **The wait kind is `batch_waiting`, credited after `halt`.**
  A stretch that is also an escalation or a halt counts once under the earlier kind, as every overlap already does.
- **The state file's run-plan part is decoded by `runplan.ParseState`.**
  No entry of `PATTERN-sole-parsers` names an implementer's state file.
  The report decodes only the run-plan keys both implementers embed, tolerating the implementer's own keys, per `PATTERN-tolerant-records`.
- **Webster's state path is named once**, by `websterengine.StateRel`, which Weaver's `Active` now calls too (`PATTERN-code-conventions`).
- **Tier0 budget.** Cards 2 and 5 add one test and one row; cards 3 and 4 widen existing tests.
  Together they add under 0.5 s to one `tier0` run.
