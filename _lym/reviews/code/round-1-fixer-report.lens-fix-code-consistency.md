```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checking that the fix set agrees with its surroundings, and that each set-based finding (F4, F5) covers every member of its set.

Findings whose set I left unchecked: none.

No findings.

- **F5:** `moduleDirsWithPrefix` has exactly two callers, `cmd/lym/norecoverydeny_test.go:177` and `cmd/lym/websterretiredsteps_test.go:96`. Both take the new `t.Fatalf` through the shared helper. Its doc comment states the new failure.
- **F4:** The module has exactly two `Exts: []string{""}` walks, `norecoverydeny_test.go:173` and `websterretiredsteps_test.go:92`. Each now has its own floor at lines 176 and 95, and each keeps its combined floor at lines 181 and 100.
- **F3:** The change stays inside `TestWalk_FileContents`. No sibling test asserts per-mode keying in a way the change contradicts.
- **F1:** `_lym/landing/summary.md` and `report.md:10` agree:
  - The summary's new text names the before runs at the merge base and the after runs at `a505a6549`, and its load sentence stays.
  - `report.md:10` still says "under a finalize call", which matches the `--gate finalize` command the summary now names.

Tool calls:
1. One grep over the module's Go files for `moduleDirsWithPrefix` and `Exts: []string{""}`, plus the finalize and tier lines of `report.md` and the `RequireFloor` lines of both guards. My context did not hold the module-wide sets for F4 and F5.

Throwaway repositories created: none.
