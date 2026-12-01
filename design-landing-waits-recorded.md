# Record each landing wait in the run record

`landing-waits-recorded` · Note · enhancement, landing, report

## Seen (2026-12-01)

The Finalize time study (`docs/research/speed/finalize-time-2026-12-01/report.md`) could not split a landed run's batch wait from its landing queue wait and parent lock wait.
Only the run's own log holds the split, and the log goes when the worktree is removed.
Those waits together were the largest part of Finalize, about 46 %.

## Idea

Write the length of each wait, batch, queue and parent lock, to the run's record when it ends, so `lym report timing` and later studies can show them.
