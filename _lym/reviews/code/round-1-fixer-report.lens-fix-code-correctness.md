```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fixer's change set (fix-code-correctness lens).

No BLOCKING or MEDIUM findings. I stepped through the changed branches and callers: nothing run while the goto holds the two locks probes them (`finalizeGuard` only reads parent dirt), and `lockHeldAt` keeps its contract over `tryHoldLockAt`.

1. **LOW**, `internal/pairteardown/parkmark.go`, `ClearParkMark`, `if !found { current = committed }`: writing back a missing working record drops the committed record's undeclared keys, and the clear then commits that loss.
   - `committed` is the typed struct from `loomshed.ParsePlanAhead`.
   - `state.writeJSONUnlocked` keeps unknown keys only from the file it replaces, and here there is none.
   - `UpdatePlanAhead`'s doc says "every key the type does not declare survives the rewrite".
   - Case: a committed record carries a key this binary does not declare, the working file is removed, and a goto runs. The new commit lacks the key.

2. **LOW**, `internal/shedengine/goto.go`, the `AdmitRunning` doc and the `release` handling: an admission that returns a non-nil `release` together with an error never has it called.
   - The error return comes before `if release != nil { defer release() }`.
   - The field doc says a non-nil release is called "after a refusal" and that an error "refuses too".
   - The loom admission always returns a nil release with an error, so nothing leaks today.

3. **LOW**, `internal/loomcli/aheadawait_integration_test.go`, row "a parked run whose batten run lock is held is refused as running": the row still passes if `parkedGotoAdmission` loses the `releaseDriver()` call on its batten-held branch.
   - The "locks held after the goto" check runs only when `len(tt.wantErr) == 0`.
   - No refused row checks that the driver lock is free afterwards, so a leaked driver lock in that new branch goes unseen.

Extra tool call:
- One grep for `finalizeGuard` and for lock probes in the guard, halt and arbiter files. My context did not show `finalizeGuard`'s body, which runs while the goto holds both locks.
