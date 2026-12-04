# Every test passes on the farm as it does locally

`farm-only-test-failures` · Task · bug, farm, gate, testkit · running · Code-Burler-Review

## Seen (2026-12-04, landing-lock-rerun-waste Finalize, verify-6 and verify-7 on farm:septim)

Four tests fail only when a whole landing tier runs on the farm; all pass on Neve on the same head:

- `internal/proc` `TestRunMemoryCapped`: the child exits with status 2 inside the cap.
- `internal/gitkit` `TestRunDirectory_HoldsEveryTempFileAndIsGoneAfterTheRun`
  and `internal/tmuxkit` `TestSetEnv/temp_directory_lands_under_TMPDIR`:
  `t.TempDir` lands in the farm's run directory, not under the test's own TMPDIR.
- `internal/gaterun` `TestRunAttempt/CallerCancelEndsTheAttempt`: a leftover process.
- `internal/testcover` `TestRunAlone/MemoryCapped` fails the same way as `TestRunMemoryCapped`.

They fail on every farm run since 06:44Z, for every branch.

## Cause found for the temp-directory failures

farmserve's `goLanguage.runSettings` sets `GOTMPDIR` to the run's temp directory,
and Go 1.26's `t.TempDir` prefers `GOTMPDIR` over `TMPDIR`, so a test that sets `TMPDIR` to steer `t.TempDir` is ignored on the farm.
The memory-cap failure, a child exiting with status 2 inside its cap, is not diagnosed.

Until they pass on the farm, the hub's gate config holds tier2 at `farm: false`, so the landing gate's tier2 runs on Neve;
the orch sets it back once this task lands.

## Aim (operator, 2026-12-04)

Everything runs on the farm and passes there, as it does locally.

## Idea

- Run tier0, tier1 and tier2 whole, over every package, with `--host farm`, and list every test that fails or skips there but passes locally.
- Find in each case what the farm's run environment sets differently from a local tier run (TMPDIR, the memory cap's cgroup, process reaping, users),
  and fix the farm's environment where it differs from a local run, or the test where it assumes the local one.
- A difference the farm cannot remove becomes a skip naming it, never a silent pass.
- Prove it with the same whole runs on the farm, every failure gone, and put both lists in the change description.
