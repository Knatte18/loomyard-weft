# A cold triage agent turns a batch of covered notes into darn tasks under full autonomy

`full-triage-agent` · Task · feature, dobby, board, orch · draft

Depends on: [`full-autonomy-real-rules`](design-full-autonomy-real-rules.md)

## What was seen

The Discussion of `full-autonomy-real-rules` drafted D9: a cold agent the dobby starts at `full` to turn a batch of notes into darn tasks, with a board guard, a `triage-agent` row in the settlement table and glossary lines.
That task was ruled to keep only D9's seating table, since its entry is about stops at `full`.

## Idea

The operator asked (creel #5825) that cold one-shot agents with a fitted model may replace waking the orch for events such as bug triage.
Build that agent: the dobby starts it on a `[dobby triage]` batch at `full`, it bundles and releases darn tasks by the board policy's rules, and a board guard keeps it to its batch's notes.
It seats in the table `full-autonomy-real-rules` lands.