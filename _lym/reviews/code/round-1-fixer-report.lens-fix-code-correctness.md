```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: check the inlined `planHoldWrite` body in `WriteHold`'s write closure, and the callers and tests the removal touches.

No findings.

- **Inlined closure.** Three inputs, run step by step:
  - With no hold standing, the closure appends the hold and saves, and `Wrote` becomes true.
  - A held hold of another machine sets `result.Standing` to that hold and returns `nil, nil`, so nothing is written.
  - A same-machine hold with the same kind and subjects sets `repeated`, and the closure returns `nil, nil` with `Standing` left nil.
  - A failed `Load` or `saveAndRenderOwnerWrite` returns its error unchanged.
  - This matches the removed function's logic.
- **`&held`.** Each iteration has its own copy of `held`, so `&held` points at that iteration's hold. The removed function did the same.
- **Replay.** `commitBoardWriteAndPush` may call `write` again after a rejected push (`registrysetter.go:176`).
  - The old closure overwrote `result.Standing` on every call. The new one assigns it only when another machine's hold stands.
  - A stale `Standing` would need a first call that set it and a later call that finds none.
  - A first call that sets `Standing` writes nothing, so there is no commit to replay.
  - A first call that appends and a replay that finds another machine's hold behaves as before, including `Wrote` staying true.
- **Callers.** `WriteHold`'s signature and `HoldWrite` are unchanged. `planHoldWrite` has no other caller, and no other test references it.
- **`slices` import.** `holdwrite.go` now uses `slices.Equal`. `ownerplan.go` still uses `slices.Sorted` and `slices.Equal` in `sameSubjectSet`, so its import stays valid.
- **Test file.** The deleted `WriteHold` subtest was the only user of `theirs` and `theirFix`, and the same edit removed their declarations, so there are no unused variables.
- **Test coverage.** The fix adds no test and drops the table that covered only `planHoldWrite`. The parent's runs showed `go vet` clean, the `internal/boardengine` gate passing, and the `TestTestOnlyCode` guard passing.

Further tool calls:
1. `grep` for `func commitBoardWriteAndPush` and `write()` in `internal/boardengine`, to locate the commit path. The parent's context did not hold it.
2. `Read` of `internal/boardengine/registrysetter.go` lines 150-240, to check whether `write` is replayed. The parent's context did not hold that file.

No throwaway repositories were created.
