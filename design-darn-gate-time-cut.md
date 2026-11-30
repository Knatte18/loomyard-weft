# Cut darn gate time: gate slot count and the Finalize full gate

`darn-gate-time-cut` · Task · enhancement, gate, darn · running · Code-Burler-Review

## Seen

`docs/research/darn-slowdown-study.md` (landed in `ff53b8e22`) found the median landed darn run went from 29 to 64 minutes from 2026-W44 to W48.
Most of the rise is gate time:

- the verify gates of `Darn-Write` and `Code-Burler-Fix` went from 5.8 to 20.0 minutes per run;
- `Finalize` went from 6.9 to 13.9 minutes, mostly its full test gate;
- from W47 to W48 waiting for a gate slot went from 0.7 to 8.3 minutes, starting 2026-11-28 when the hub's slot count dropped to 2;
- tests ran slower beside other gate runs (14.4 to 25.8 minutes), while the rest of a run stayed near 32 minutes.

## Idea

Two parts, both measured against the study's figures:

- Find the gate slot count that cuts slot waits without slowing each test run by contention, and set the hub's value to it.
- Let `Finalize` skip the full test gate, or narrow it, when the run's verify gates already passed on the same tree and the parent did not move.
