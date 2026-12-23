# Measure the local run of the tests a farm skips on two landing gates after installing the change

`farm-skips-run-b-followup-0332a0` · Task · research, gate, farm · draft

Depends on: [`farm-skips-run-beside-farm`](design-farm-skips-run-beside-farm.md)

The task `farm-skips-run-beside-farm` starts the tests a farm is expected to skip beside the farm run.
Its goal asks for gate records that show the overlap, and the tests and test binaries started before and after.
The run could not give the figures after the change, because the installed lym lacked it.

## When to release

Release this task once the installed lym holds the commit of `farm-skips-run-beside-farm`
and two landing gates have passed on the same farm machine with it.
A wait on the board cannot express that, since the landing comes before the install.

## What to measure

The first of the two gates records the list of skipped tests, so read the second in `lym gate report`:

- In its `tier_runs` rows, `skipped_rerun_start` should lie before `start` plus `wall_seconds`, which is when the farm part ended.
- In its `calls` row, compare `skipped_rerun_tests` and `skipped_rerun_binaries` with the 154 tests in 6 binaries
  that most landing gates of 2026-12-23 started before the change.

If the local part still starts after the farm part, or the test count has not dropped,
the expected list or the subtest selection does not work on a real farm call: file that as a bug.

## Origin

The arbiter of run `farm-skips-run-beside-farm` left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer:
the change lands without the figures of a real farm call after it, since they need this version installed.
