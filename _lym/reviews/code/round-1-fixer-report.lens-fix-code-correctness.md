```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens over the fixer's changes.

No findings.

- `dotnetTargetFramework` now calls `t.Fatalf` where it called `t.Skipf`.
  - It runs on the test's own goroutine, after `t.Parallel()` and the `exec.LookPath` skip.
  - `output` and `err` are both still used in the `Fatalf` call.
  - Its only caller is `TestCSharpFixtures_CompileWithDotnet`, which keeps the missing-`dotnet` skip. A `dotnet --version` that exits non-zero now fails the test, as the Goal asks.
- The `checkCleanedUp` and `summary.md` edits touch only comments and prose, so no behaviour changed.
- The F4 row: with `home/.dotnet` no longer removed first, `EmptiedRun` still depends on `empty()` calling `makeWorkDirs`. If it didn't, `home` would be gone and `os.Stat(shm)` would fail.
  - The fixer's red-check breaks the `languageHomeDirs()` loop in `makeWorkDirs`, and both `NewRun` and `EmptiedRun` fail.

No tool calls were made, and I created no throwaway repositories.
