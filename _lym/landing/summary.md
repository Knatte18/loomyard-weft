# Rerun leaked-process gate failures; clearer spent Finalize fixer halt

Two fixes to how the landing gate and its Finalize fixer handle a failure.

## A leaked process gets the same-head rerun

A landing gate can fail with every test passed when a package's test main finds a process its tests left running.
`tmuxkit` prints `tmuxkit: process <pid> left running by the package in <dir>: <argv>` and exits 1,
and the gate's failure report names the package as `failed outside any test`.
The same-head rerun skipped every such package, on the ground that a rerun repeats the failure.
That holds for a compile error, but a leak can be flaky, so one cost a fixer attempt or halted the run.

- `gateslot.IsLeakedProcessLine` recognises the leak line.
  `TierRunFailures` now lists a package failed outside any test when its own output lines hold one,
  as `tier0 <pkg>, failed outside any test`, and still refuses any other failure outside a test.
- `gateslot.RerunTargets` reads a report like `FailedTests`, and also returns each such package as a `FailedTest` with no `Test`.
  `FailedTests` is unchanged, so the darn verify gate's run of failed tests alone works as before.
- `FailedTestsCall` runs a `FailedTest` with no `Test` as its whole package, in a call of its own after its tier's call of named tests.
  `uniqueSorted` is now generic so it sorts the tiers as well.
- `landingshed`'s `rerunTestFailure` reads its targets through `RerunTargets`.
  A rerun that passes records the leaked package among the flaky failures, as it already does for a flaky test.

Build, vet and lint failures, and a package failed outside any test for any other cause, keep their present handling.
A `tmuxkit` integration test now asserts that `IsLeakedProcessLine` recognises the line `afterRun` prints,
so the two copies of the format cannot drift apart.

## The spent-attempts halt names what happened

A fixer fixed a Finalize failure in its last attempt, and the fix review approved it.
The parent then moved, and after the next merge the gate failed on a new failure.
`rebaseAfterParentMerge` had moved the attempt record's baseline to the merged head,
so the halt read `the fixer spent every attempt of Finalize and the landing gate still fails; ... fixer commits: <X>..<X>`.

- `endSpent` leaves out the `fixer commits` clause when the range from the baseline to the head is empty.
- `spentGate` carries `repairedEarlier`.
  It is set when the attempt record's `Judged` head shows that the fixer's change was let through,
  on the two paths that end a spent entry without running the fixer: `gateAndFix` and `failAsCulprit`.
  The halt then reads `the fixer spent every attempt of Finalize on an earlier failure, since repaired by its change the landing let through, and the landing gate fails again`.

### Design decisions

- A parent merge onto a let-through fixer change does not refill the attempts.
  `gateAndFix` already documents that a pass after the lock is taken again spends from the same attempts,
  and a test pins it (`a second failed verify spawns the fixer on the attempts left`).
  The cap is what bounds a row's fixer spend while the parent keeps moving.
  So the halt now says why it fired instead.
- An empty range leaves the clause out rather than naming earlier fixer commits.
  The rebase overwrote the baseline that bounded them, so no range in the record names those commits any more.
  The `Judged` clause says that they exist.

## Tests

- `gateslot`: new rows in `TestTierRunFailures` and `TestFailedTestsCall`, and a new `TestRerunTargets`.
- `landingshed`: a `TestVerifyGate_RerunsATestFailureOnce` row covers a leaked package rerun whole and recorded as flaky.
  A `TestFinalize_GateAndFixer` subtest covers a spent entry failing after a parent merge onto its let-through change.
- `tmuxkit`: `TestAfterRun_LeftoverProcesses` checks that the leak line it prints satisfies `gateslot.IsLeakedProcessLine`.

## Merge danger

**Door:** two-way
**Blast radius:** landing
