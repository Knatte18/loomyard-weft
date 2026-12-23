# Run the tests a farm skips beside the farm run, not after it

A tier run on the farm skips the tests that need a program or host capability the farm lacks, and this machine runs them.
Until now they started only once the farm run had passed and released its slots,
and a skipped subtest reran its whole top-level test.

- The tests this farm machine is expected to skip now start on this machine, in slots of their own,
  as soon as the worktree has been sent to the farm.
- A skipped subtest runs without its siblings.
  A tier whose counter cannot select tests still runs again whole.
- `TestTypingLag` no longer runs in the landing gate.
  Its doc comment and the study's report say how to run it by hand.

## What stays

- Every test the farm skips runs here before the call passes.
  One the expected list missed runs after the farm run, as before.
- A test that ran on both machines fails the tier when it failed on either, and counts once.
- A farm attempt that fails, falls back or is cancelled ends the local run and frees its slots before the tier goes on.
- When this machine's slot pool is full, only the local run waits. The farm run and the release of its slots do not.
- The rules for a skip of a program the farm had, and for a rerun on another peer, are unchanged.

## Design decisions

- The expected list comes from the run records.
  A passing farm run's record now holds `farm_skips`,
  and the next run takes, per package, the list of the newest such record of the same machine and tier.
  A record of a call with its own test filter lists nothing, so it never hides a package's skips.
- The first farm run after an install finds no list, so its skipped tests still run after the farm run.
- No test starts early for a call with a test filter, a guard step, an upkeep call,
  or a tier that needs the shared build when it has not run here.
- An expected test starts only when the run still targets its package and the package still holds a test of the tier.
- The local run starts after the worktree is sent, so its tests cannot change files while they are being read.
- A budget re-run that falls back to this machine waits for the local run to end, since its time is measured.
- The test counts are now merged test by test.
  A subtest the farm never reached, beneath a parent it skipped, is therefore counted too.
- `skipped_rerun` also records when the local runs started and ended,
  and `lym gate report` shows the start as `skipped_rerun_start` in `tier_runs`.

The code for skipped tests moved from `farmroute.go` to `farmskips.go`, and the run beside the farm is in `farmbeside.go`.

## Check by hand

The effect on a real farm call is not measured, since that needs this version installed.
Before the change, a landing gate typically started 154 tests in 6 test binaries for the farm's skips.

After installing, let two landing gates pass on the same farm machine and look at the second in `lym gate report`:

- In its `tier_runs` rows, `skipped_rerun_start` should lie before `start` plus `wall_seconds`, which is when the farm part ended.
- In its `calls` row, `skipped_rerun_tests` should be well below 154.

The new rows of `TestFallbacksOverAScriptedFarm` cover the local run with a scripted farm.
They pass, also under the race detector.
The subtest `AModuleTheCallerCannotGetRunsTheTierHere`, which sits inside a longer flow, passes when selected alone.
The rest of the test suite was not run.

## Merge danger

A subtest that relies on what an earlier sibling did would now fail here when the farm skips it, since it runs alone.

**Door:** two-way
**Blast radius:** gate
