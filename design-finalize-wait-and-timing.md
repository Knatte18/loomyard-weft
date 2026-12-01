# Finalize batch wait and its timing

`finalize-wait-and-timing` · Task · enhancement, bug, landing, report · running · Code-Burler-Review

## Aim

Finalize's batch wait waits only for a run that is about to arrive, and the time a run spends waiting at Finalize shows in its records and in `lym report timing`.
Source: the Finalize time study, `docs/research/speed/finalize-time-2026-12-01/report.md`,
which found the batch wait about 46 % of Finalize at the shipped 10 minutes.
The hub's `landing.batch_wait_min` is set to 2 since 2026-12-01 (operator).

## 1. Batch wait only for runs past their last review row

Finalize's batch wait (`internal/landingshed/finalize_gather.go`, `timeToFinalize`) estimates when another run reaches Finalize
from one median per row, taken over every run in the hub, less the time the run has spent in its current row.
A review row such as Code-Review can end in seconds or after several fix rounds,
so its median says nothing about how far one run in it has come (operator, 2026-12-01).

The batch wait waits only for a run past its recipe's last review row, at a short mechanical row such as Describe, PR-Review or Finalize.
A run at a review row or earlier is never waited for, whatever its estimate.

## 2. Record each landing wait in the run record

The study could not split a landed run's batch wait from its landing queue wait and parent lock wait.
Only the run's own log holds the split, and the log goes when the worktree is removed.

Write the length of each wait, batch, queue and parent lock, to the run's record when it ends,
so `lym report timing` and later studies can show them.

## 3. Timing report counts finished runs as in flight

The study found `lym report timing` reading three runs as in flight
whose shed records already said `Friction-Reflect → done`: `darn-asks-parent-deferred-428132`, `plan-ahead-plan-inputs` and `farm-runner-namespaces`.
Their worktrees still stood.
The report ran their `publish-finalize` phase to the snapshot, to 14 h, 12 h 45 min and 3 h,
so the day's publish-finalize sum read as about 45 minutes a run while the real median was 10.

End a run's phase at its own `Friction-Reflect` record,
and count a run whose shed state is done as finished whether or not its worktree stands.
