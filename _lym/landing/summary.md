# Study where Finalize time went on 2026-11-30 and 2026-12-01

Adds one measurement report, `docs/research/speed/finalize-time-2026-12-01/report.md`, and its line in `docs/research/README.md`.
No code changes.

## What the study found

- The 70 runs that landed on 11-30 and 12-01 spent a median of 10 minutes in Finalize on each day, against 8 on 11-29.
  The slowest took 43 minutes.
  No part of Finalize grew against the window's median.
- The `publish-finalize` total of 15 h 42 min over 21 runs comes from three runs that `lym report timing` reads as in flight.
  Their Finalize took 5 min 34 s, 15 min 7 s and 18 min 25 s in the run records.
  The report extends each to its snapshot, to 14 h 5 min, 12 h 45 min and 3 h 13 min.
- Of the 849 minutes of Finalize over the 70 runs, the gate run is 43 % and the wait for a landing batch about 46 %.
  The gate slot wait is 3 %, a merge and push 2 %, and no run was killed by the memory guard.
- From 11-30 20:43 Finalize makes one gate call for tiers 0 to 2: 320 s of gate run on average over 19 runs, against 498 s over 32 before.

## Ranked ways to cut it

The report ranks four.
They are a shorter batch wait, a shorter Finalize gate run, fewer failed Finalize gate calls, and neither the slot count nor the memory limit.

## Follow-ups named in the report

- `lym report timing` should end `publish-finalize` at a run's own `Friction-Reflect` record for the three runs.
  Why they still read as in flight is not found.
- A landed run's batch, queue and parent lock waits are not kept after its worktree goes.
- Counting `memory guard killed` lines in gate logs counts the guard's own tests.

## Design decisions

- Machine sleep is taken from the journal's hibernate entries, and a run's Finalize runs from its `Finalize -> running` record to its `Friction-Reflect -> running` record.
- The 11-29 row has no gate split, as gate records were read from 11-30.
- The study ran no test and no `lym gate test`, and made two `lym report timing` calls, as the bounds allow.
  The first call's output was cut short by the shell, so the second call gave the runs from 11-30.

## Merge danger

**Door:** two-way
**Blast radius:** docs
