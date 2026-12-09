```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: I found two twins that the change set left as they were, both LOW.

**LOW — the Bolt write path still hardcodes its lock wait.**
- Changed text: `internal/heddlecli/verbs.go`, `saveLocked`, and the new `heddleCLI.lockWait` field with `writeLockWait()` in `internal/heddlecli/cli.go`.
- Summary: `saveOutsideBolt` now takes `c.writeLockWait()`, but `saveLocked` still passes `heddleengine.DefaultBoltLockWait` to `lock.AcquireWriteLockWithin` and prints it in the "Bolt checkout stayed locked for %s" message.
- Evidence: the `lockWait` field is documented as "how long a write waits for its lock", yet it governs only the operator path. Setting `c.lockWait` in a test leaves a repository write waiting 30 seconds. The twin lines are in `saveLocked` (`verbs.go` around lines 669 and 674).

**LOW — `operatorErr`'s field comment and the `wire` doc comment are stale.**
- Changed text: `internal/heddlecli/cli.go`, the `operatorErr` field comment ("which refuses a write to that layer") and the `wire` doc comment ("refuses only a write to that layer, and leaves the layer unread").
- Summary: `layerWarnings` now also reports an unresolved operator directory in `list` and `get`, so the comments omit the warning that the F4 fix added.
- Evidence: the new `layerWarnings` branch on `c.operatorErr != nil`. The `list` and `get` `Long` text says only that "an operator or override file that does not load is reported in warnings", with no mention of a directory that does not resolve. This last point is optional.

Checked and consistent:
- The renamed replayer subtest `FieldsOnlyTheCommitChangedAreApplied` has no remaining references to its old name.
- The new `operator-instructions` grant sits beside `machine-record`, and no doc lists the default grant names.
- The glossary row and `docs/overview.md` both name three layers.

One throwaway repository: none created.

Tool calls (1 of 6):
1. `grep -rn` for the old subtest name, `machine-record` and `operator-instructions` across the worktree, excluding `.lym`, `_lym` and `.git`. My context held the changed files but not references elsewhere in the repository.
