# A cold triage agent turns a batch of covered notes into darn tasks under full autonomy

`full-triage-agent` · Task · feature, dobby, board, orch · running · Discussion-Write

Depends on: [`full-knock-off`](design-full-knock-off.md)

## What was seen

The Discussion of `full-autonomy-real-rules` drafted D9: a cold agent the dobby starts at `full` to turn a batch of notes into darn tasks, with a board guard, a `triage-agent` row in the settlement table and glossary lines.
That task was ruled to keep only D9's seating table, since its entry is about stops at `full`.

## Idea

The operator asked (creel #5825) that cold one-shot agents with a fitted model may replace waking the orch for events such as bug triage.
Build that agent: the dobby starts it on a `[dobby triage]` batch at `full`, it bundles and releases darn tasks by the board policy's rules, and a board guard keeps it to its batch's notes.
It seats in the table `full-autonomy-real-rules` lands.

## Operator decisions (2026-12-05)

- Triage covers enhancement and feature notes as well as bugs.
- Many enhancement and feature notes end as "not now".
  So that one-shot agents do not each assess the same note again and reach the same answer, the board gets a flag on a note that full autonomy skips.
- An agent that assesses a note may set that flag with its reason, such as "needs much manual input from the operator".
- The orch keeps the overview: work across runs, overlap and `depends_on`, account pacing and scope.
  The one-shot agents act within their row of the settlement table, write their why to the event record, and the orch reads a digest and may override.
