# Study where finalize and webster gate time goes, and how to cut it

Adds the measurement report `docs/research/finalize-webster-gate-time.md` and lists it in the research index's gate section.
No code changes.

The report reads the gate's run records and logs, the hub's gate config, the import graph at `bb0b3edff`,
and the files changed by the 698 landings since 2026-12-01.
No test or tier was run for it.

## Findings

- The finalize key's per-tier averages mix a long whole-tree `tier2` with a `tier4` of about 5 s.
  Per call, `tier2` took a median of 272 s on Neve and 101 s on Septim.
- Neve runs at `-p=4` and `GOMAXPROCS=4`, and Septim's farm runs at 16.
  Both spend about 800 to 880 package-seconds over the same 269 to 274 packages.
  Neve also runs 32 tests that Septim skips, mostly ones needing Landlock, which make `internal/creelcli` its slowest package.
- Every Neve finalize and webster run since 2026-12-15 was a fallback from an unreachable farm or a machine that approved no peer.
- Webster is slower on Neve for the same reason: 172 s against 66 s at median.
  Its diff scope reached 262 to 271 packages in 24 of its 25 runs since 2026-12-14.
  273 of 274 tested packages import `internal/testkit/tmuxkit`, so a change to any of 13 low-level packages reaches the whole tree.
- Running only the reached packages took a median of 82 s on Septim against 101 s whole, by the records of 2026-12-03 to 2026-12-11.
  It was reverted on 2026-12-11 so that a break the import graph cannot see still stops the landing.
- Splitting one call across Neve and Septim is estimated, not measured, at 15 to 25 s saved a call.
  It works only while both machines are reachable.

## Design decisions

- The report recommends the two-machine split over reach-only runs.
  It keeps whole-tree coverage and brings back the tests Septim skips, at about the same saving.
- It ranks placement ahead of both: keeping the runs on Septim is worth about 170 s for each call that now falls back to Neve.
- The study's preamble and index entry start at `open`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
