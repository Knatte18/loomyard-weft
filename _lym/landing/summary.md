# Run the tests the farm skips beside the farm run, a subtest alone

A `lym gate test` run placed on the farm ran the tests the farm cannot run only after the farm part had ended,
and reran a whole top-level test for one skipped subtest.

- The tests the farm is expected to skip now start on the local machine beside the farm run,
  once the worktree has been sent.
- A skipped subtest is selected alone.
- `TestTypingLag` no longer runs in the `finalize` gate. It takes about 40 seconds and measures for a study.

## Design decisions

- **Expected list.** It is what the same farm machine skipped, per package, in its newest passing run of the tier.
  A top-level test that run left out with the gate's own `-skip` is taken from an earlier run that did not.
  Run records gain `farm_skips`, `held_tests` and a `start` under `skipped_rerun`.
- **When nothing starts early.** Calls with a test filter after `--`, guard steps
  and tiers still waiting on the shared build run the skipped tests after the farm part, as before.
  So does the first run on a farm machine, which has no list yet.
  An upkeep call with no `--host` still runs none of them locally: its pass stands with the skips named.
- **Verdicts.** A test that ran on both machines fails the tier when it failed on either,
  and is counted from one machine's runs only.
- **Never run.** The tier now also fails when the local run passes
  but a test the farm skipped never ran in it under that name.
- **Farm priority.** A farm run that does not pass ends the local run,
  and a full local slot pool delays only the local tests.
  Their wait and holder records end in `(tests the farm skips)`.
- **Changing files.** The local tests may run while a budget re-run on the farm sends the worktree again,
  so a test that writes into the worktree could change what is sent.
- **Report.** `lym gate report` adds `skipped_rerun_start` to the `tier_runs` rows
  of runs that ran farm-skipped tests locally.

## Check by hand

- **Effect on a real farm call, not measured.** It needs this version installed.
  Let two landing runs pass on the same farm machine and read the second in `lym gate report`.
  `skipped_rerun_start` should lie before `start` plus `wall_seconds`, the end of the farm part.
  Compare `skipped_rerun_tests` and `skipped_rerun_binaries` with the 154 tests in 6 binaries
  that most landing runs of 2026-12-23 started before this change.
- **Held-back tests.** A newer farm run that left a test out with `-skip` must not drop it from the expected list
  (`expectedFarmSkips` in `internal/gatecli/farmbeside.go`). No test covers this.
- **Unrun tests.** No test covers the failure for a skipped test that never ran locally
  (`runSkippedHere` in `internal/gatecli/farmskips.go`).
- **`TestTypingLag`, not run.** Only its `//lym:only` line and doc comment changed.
  It runs by hand with
  `lym gate test --tier 2 --host local ./docs/research/reed/typing-lag -- -run '^TestTypingLag$' -v`.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
