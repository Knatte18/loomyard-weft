# Four tests fail only on a farm landing tier

`farm-only-test-failures` · Task · bug, farm, gate, testkit

## Seen (2026-12-04, landing-lock-rerun-waste Finalize, verify-6 and verify-7 on farm:septim)

Four tests fail only when a whole landing tier runs on the farm; all pass on Neve on the same head:

- `internal/proc` `TestRunMemoryCapped`: the child exits with status 2 inside the cap.
- `internal/gitkit` `TestRunDirectory_HoldsEveryTempFileAndIsGoneAfterTheRun`
  and `internal/tmuxkit` `TestSetEnv/temp_directory_lands_under_TMPDIR`:
  `t.TempDir` lands in the farm's run directory, not under the test's own TMPDIR.
- `internal/gaterun` `TestRunAttempt/CallerCancelEndsTheAttempt`: a leftover process.

Until they pass on the farm, `beam.gate_host` stays `auto`, so the landing gate keeps running on Neve.

## Idea

Find in each case what the farm's run environment sets differently from a local tier run (TMPDIR, the memory cap's cgroup, process reaping),
and fix the farm's environment where it differs from a local run, or the test where it assumes the local one.
Prove it with each package's tier run on the farm.
