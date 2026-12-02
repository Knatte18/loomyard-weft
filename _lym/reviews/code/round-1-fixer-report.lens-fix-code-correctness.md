```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's code correctness through the fix-code-correctness lens.

No findings.

Traced inputs:
- **`recordConfigWriter`:**
  - A normal commit marshals `buildvcs.Running()`. It carries the same JSON tags `RefusalOfNewerBuild` unmarshals, because the stamp embeds `Identity`.
  - `fsx.AtomicWriteBytes` creates the scratch dir, so a missing `.lym/config` does not fail the write.
  - A marshal or write failure only logs a warning, so it never fails the walk.
- **Placement in `reconcileHubWide`:** The write sits after the `err` return and the `res.Skipped != ""` return, so a skipped or failed hub-wide commit never writes it. A mid-merge pair skip happens after the hub-wide commit, so the file is still written there. That is the review's intent.
- **`classRefusal`, load arm (`needsWayForward` true):**
  - A newer build returns the `NewerBuildError` with no config fix.
  - Otherwise the refusal gets `withConfigWayForward`, as before.
- **`classRefusal`, decode arm:**
  - A `guidedError` gets `needsWayForward` false, so it returns `refused`, which is the unchanged error or the skew error. That matches the old behaviour.
  - An unguided error takes the same path as the load arm.
- **`readLimits`:**
  - The first failed read swaps `warnedKept` to true and warns.
  - Later failed reads stay silent.
  - A successful read stores `kept` and resets the flag, so a later failure warns again.
  - The atomics are safe under concurrent acquires.
  - The `Slots < 1` error path does not reset the flag. That is harmless.
- **Callers:** The signatures of `LoadConfig`, `RefusalOfNewerBuild` and `BuildStampPath` are unchanged. `hubreconcile` still stamps through `BuildStampPath`. The new file is in the same untracked scratch dir as the stamp, so no snapshot or restore path touches it.
- **Tests fail with the defect in place:** The fixer's own red-check runs showed this for three tests, and I did not rerun them.
  - `TestRefusalOfNewerBuild/NewerBuildReconciled` fails when the reader goes back to `BuildStampPath`.
  - `TestEnsure_MidMergePairIsLeftAloneAndRetried` fails in both rows when `recordConfigWriter` is removed.
  - The two gatecli config-refusal rows fail when the line print is removed.
- **Absence assertion:** The `Unreachable` test's absence assertion needs the `removeConfigWriter` step the fixer added. Without it, the forged hub's leftover file made the check fail.

Tool calls: none; my context already held every file and the red-check outputs.

Throwaway repositories created: none.
