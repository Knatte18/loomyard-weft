# Runs a beam stop ended stay halted under the next dobby

`beam-stop-strands-runs` · Task · bug, dobby · draft

Depends on: [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md), [`board-triage-start-verb`](design-board-triage-start-verb.md), [`run-relay-split`](design-run-relay-split.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md), [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md), [`dobby-death-unnoticed`](design-dobby-death-unnoticed.md), [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md), [`triage-line-undelivered`](design-triage-line-undelivered.md)

## Seen

On 2026-12-18 at 10:41:34Z the operator ran `lym beam stop` and `lym beam start` on the prime to move the dobby out of the orch's pane scope.
The stop ended every run loop the old dobby drove, each marked `loop-ended-by-lym` by process `lym beam stop`.
The new dobby left all of them halted, `failing 1× in a row`, from Worktree-Create through Land,
the landed runs' own cleanup rows included.
Each stop report's way forward is a hand-run `lym shed step <slug> --until-stop`.
A run the orch restarts that way runs inside the orch's pane scope, the trap the stop was for.

## Idea

A run whose loop `lym beam stop` ended is resumed by the next dobby of its beam, as if the stop had been a pause.
Only a cancel or a hand-over to another machine leaves a run halted for its parent.
