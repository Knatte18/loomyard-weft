```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F2, F4, F5, F6 and F7 changes agree with their surroundings and cover their whole sets.

Sets left unchecked: none.

no findings

- **F4 and F5:** no other doc I searched still describes a board write's deferred push as limited to one retry in a way these changes contradict. The `ownerset.go`, `doc.go`, `shedtransient` and `shedengine` wording agrees with the current loop.
- **F6:** the description's list matches the callers of the shared push path: the owner write (claim included), `SetStatus`, `SetAheadOf` and `RegisterMachine`. The catch-up is `RegisterMachine`'s only non-test caller under the `boardengine.` name.
- **F2 and F7:** the new row agrees with the comments on the `deferrals` table, and nothing else depends on the blast radius line.

Outside this change: the two files under `docs/research/loom/lym-state-map-2026-11-15.md` rows for `owner` still say "one retry". They are a dated research record, so I don't count them.

Throwaway repositories created: none.

Tool calls:
- grep for retry wording and `ownerPushRetryWait` uses: my context held only the files the fixer had read.
- grep for deferred-push and held-lock wording: needed sibling docs outside those files. The output was truncated.
- grep for `writePushed` and `pushOwnerCommit` callers: needed to rerun F6's set.
- read `registrysetter.go` lines 120-190 and grep the registry write's callers: the file was not in context.
- narrower grep for deferred-push sites outside tests: the earlier output was truncated.
