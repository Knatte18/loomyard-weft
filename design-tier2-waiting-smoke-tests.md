# Replace waits in the slow tier2 smoke tests

`tier2-waiting-smoke-tests` · Task · enhancement, testkit, reed · running · Code-Burler-Review

## Seen

`docs/research/gate-cpu-study.md` (2026-11-30): `internal/loomcli` is tier2's wall, 81 s at the median from 11-26.
In six recent tier2 runs `TestSmokeStatusStrandAcrossDriverSeeds` took 35 s and `TestSmokeTeardown` 31 s on average.
The records hold no CPU time per test, so how much of that is waiting is not measured.

## Idea

Find the sleeps and polling waits in those two tests and replace them with waits on the event they stand for, or split them into parallel rows.
