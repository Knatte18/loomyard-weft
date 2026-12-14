# Send an intake-filed note to triage after the quiet period

`triage-intake-note-quiet` · Note · bug, board, orch

## Seen

The bug note `fabric-pull-spins-after-rev-list` was filed by the intake agent at 08:57:53Z on 2026-12-14,
under `beam.triage_cadence: batch`, `triage_quiet_min` 5 and `triage_batch_min` 240.
No other covered note was filed after it, and the intake agent concluded at 08:58:24Z.
The dobby sent no triage line for it in the next 40 minutes, so the quiet period did not send it;
it would have waited for the 240-minute cap.

## Idea

A note the intake agent files counts as fresh from its creation, like a note the operator or the orch files:
the quiet period sends it, and it never waits as if a run in flight had filed it.
