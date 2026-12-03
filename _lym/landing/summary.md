# Rerun leaked-process gate failures; make the spent-fixer halt accurate

## Leaked-process failures get the same-head rerun

A test package can fail with every test passing because its test main found a process the tests left running
(`tmuxkit: process <pid> left running by the package in ...`).
The landing gate treated that like a compile error:
no same-head rerun, so a flaky leak cost a fixer attempt, or halted the run when none was left.

The gate now reruns such a package whole, once, on the same head, along with any named failed tests of the same report.
A passing rerun lands in the flaky test failures as `tierN <package>, failed outside any test`.

- `gateslot.RerunTargets` is the reader the rerun uses.
  `FailedTests` still rejects every package that failed outside any test.
  `TierRunFailures` now lists a leaked-process package instead of refusing the report.
- In `FailedTestsCall`, a `FailedTest` with an empty `Test` means the whole package.
  A tier's whole packages get their own call with no `-run`.
- A package qualifies only when its output holds a leak line and every other line is one that fails nothing:
  go's `exit status N`, the hidden-lines count, or tmuxkit's machine-finding and remove-run-directory notes.
  A race report, compile error or any other line beside the leak keeps the old handling,
  as does a leak line that the report cut or hid.
- Build, vet and lint failures are handled as before.
- `TestAfterRun_LeftoverProcesses` asserts that `gateslot.IsLeakedProcessLine` recognises the line tmuxkit prints.

## The spent-attempts halt says what happened

- The `fixer commits:` clause is left out when the range from the entry's baseline to HEAD is empty,
  as it is right after a parent merge onto a fixer change that was let through.
  It previously printed `X..X`, or `fixer commits: none` with no baseline.
- When the attempts were all spent before the fixer's change was last let through,
  the halt says they went to an earlier failure that has since passed, and that the gate fails again.
  If any fixer turn was charged after that point, it says the gate still fails.
  The new `judged_spent` field of the fixer attempt record carries the distinction.
  A fix review rejection that resets `spent` resets it too.
- A parent merge after an approved fixer range does **not** refill the attempts.
  A fix review rejection still grants a fresh cap, as before.

Closes #370
Closes #371

## To check by hand

- Leak recognition beside other package-level causes, in `leakedOutsideAnyTest` (`internal/gateslot/runlog.go`):
  a leak line next to another cause, such as a race report, must not earn a rerun that records the package as flaky.
  The code requires every other line to be on the non-failing list above; confirm that list is neither too wide nor too narrow.
  The hidden-lines count is accepted on this argument: the report keeps a package's first lines and only counts the later ones,
  and tmuxkit prints its socket and git-entry findings before any leak line.
  With a leak line visible, those findings and any earlier output, such as a race report, are therefore visible too.
  After the first leak line, `afterRun` prints only further leftover-process lines and the remove-run-directory note.
- The spent halt claiming an earlier failure after fixer turns on the current one,
  in `gateAndFix` (`internal/landingshed/finalize.go`) and `failAsCulprit` (`internal/landingshed/finalize_batch.go`):
  confirm that `Spent == JudgedSpent` rules this out, including on a resume after a spent halt.
  The reset of `JudgedSpent` on a fix review rejection has no test of its own.

## Merge danger

**Door:** two-way
**Blast radius:** landing
