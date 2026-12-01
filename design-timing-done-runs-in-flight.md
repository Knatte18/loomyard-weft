# Timing report counts finished runs as in flight

`timing-done-runs-in-flight` · Note · bug, report

## Seen (2026-12-01)

The Finalize time study (`docs/research/speed/finalize-time-2026-12-01/report.md`) found `lym report timing` reading three runs as in flight
whose shed records already say `Friction-Reflect → done`: `darn-asks-parent-deferred-428132`, `plan-ahead-plan-inputs` and `farm-runner-namespaces`.
Their worktrees still stood.
The report ran their `publish-finalize` phase to the snapshot, to 14 h, 12 h 45 min and 3 h,
so the day's publish-finalize sum read as about 45 minutes a run while the real median was 10.

## Idea

End a run's phase at its own `Friction-Reflect` record, and count a run whose shed state is done as finished whether or not its worktree stands.
