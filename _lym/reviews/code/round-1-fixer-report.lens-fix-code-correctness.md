```yaml
lens: fix-code-correctness
outcome: reported
```

no findings

I walked these through with the code in my context and found nothing wrong:
- **F1:** `ClearProjectRunStatus` has no remaining reference in any Go file, and `backdateBoardFile` and `boardFileWritten` are still used by other subtests in `raddlefile_test.go`.
- **F5:** `raddleFilingRefusal` now returns `""` when `!held`, so the remaining caller path is unchanged. No `raddleEntryTask` or `entryNotTask` reference is left. The `loomcli` gate passed after the edit, so the unused `isTask` variable and any `boardengine` import it touched compile.
- **F7:** the flattened subtest keeps `t.Parallel()` and the same two assertions on the `Raddle-Write` case.
- **F2 and F3:**
  - The `RetiredKeys` rows are exercised by the new local-layer rows. The `none` row passes `ValidateLocal`, and the guard row is refused naming `split.reviewer_fan`.
  - The configsync arras row fails when `ReinterpretArrasDropped` is bypassed, and both new loomengine rows fail without their `RetiredKeys` entries (the fixer's red-check runs).

Calls made:
1. `grep` for the two boardengine test helpers and for the removed symbols across the repository. My context held the diff but not the post-edit helper usage or a repository-wide search for leftover references.

No throwaway repositories created.
