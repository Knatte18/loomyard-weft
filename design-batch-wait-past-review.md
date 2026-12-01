# Batch wait only for runs past their last review row

`batch-wait-past-review` · Note · enhancement, landing

## Seen (2026-12-01)

Finalize's batch wait (`internal/landingshed/finalize_gather.go`, `timeToFinalize`) estimates when another run reaches Finalize
from one median per row, taken over every run in the hub, less the time the run has spent in its current row.
A review row such as Code-Review can end in seconds or after several fix rounds,
so its median says nothing about how far one run in it has come (operator, 2026-12-01).
The hub's `landing.batch_wait_min` is set to 2 since 2026-12-01, so a wrong guess costs at most two minutes;
the Finalize time study (`docs/research/speed/finalize-time-2026-12-01/report.md`) found the wait at 10 minutes was about 46 % of Finalize.

## Idea

The batch wait waits only for a run past its recipe's last review row, at a short mechanical row such as Describe, PR-Review or Finalize.
A run at a review row or earlier is never waited for, whatever its estimate.
