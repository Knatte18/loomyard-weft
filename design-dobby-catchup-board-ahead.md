# The dobby stops scheduling when a deferred board push leaves the board ahead of origin

`dobby-catchup-board-ahead` · Task · bug, dobby, board · draft

Depends on: [`trial-writer-task-profile`](design-trial-writer-task-profile.md), [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md), [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md), [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md), [`arras-hint-lacks-motif-reason`](design-arras-hint-lacks-motif-reason.md), [`intake-untrusted-flood`](design-intake-untrusted-flood.md), [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md), [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md), [`triage-line-undelivered`](design-triage-line-undelivered.md), [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md), [`dobby-runs-in-process`](design-dobby-runs-in-process.md), [`hubforge-batten-beam-board-fab`](design-hubforge-batten-beam-board-fab.md), [`run-watch-stale-escalation`](design-run-watch-stale-escalation.md), [`deps-by-touched-paths`](design-deps-by-touched-paths.md)

## Seen

On 2026-12-18 a burst of board writes, `lym board set-deps` over many tasks while the dobby and triage also wrote, held the board lock while a write's push was due.
The push was deferred, and the board stayed ahead of origin.
Twice that afternoon the next step then refused:
the dobby's start of a task (`batten run: the catch-up failed`) and later the dobby's whole catch-up from origin,
both with "a held board lock deferred the push of the commit, and the board is still ahead of origin: run `lym board sync`".
The dobby scheduled nothing until the orch ran `lym board sync` by hand.

## Idea

A deferred push is the board's own pending work, not a conflict.
The catch-up, and the write that held the lock once it releases it, push the pending board commit themselves,
the way `lym board sync` does, and refuse only when that push fails.
