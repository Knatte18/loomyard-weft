```yaml
lens: fix-affected-set
outcome: reported
```

Task: checked, as the fix-affected-set lens, that the F1, F2 and F6 fixes cover every member of each finding's set.

Findings left unchecked: none of the findings the fixer fixed. F5 is a single summary line, not a set. F3 and F4 are decision-class and were not fixed.

**no findings**

- **F1:** `originOwnBranch` has one caller, `internal/fabricengine/remove.go:255`. The other `originPairBranch` callers (`remove.go:246`, `pendingteardown.go:98`, `snapshotrecords.go:93`) look for a pair that may sit under another prefix, so they fall outside the finding.
- **F2:** the search showed one production caller of `RemoveRefusal` (`pairteardown/teardown.go:238`), one call of the `refusal` field (`:345`), the fake (`teardown_test.go:190`) and the enforcement snippet (`teardown_enforcement_test.go:96`). All have the new signature. The prose at `pairteardown/doc.go:28` names no parameters. The `pairteardown.Request` sites already in context that remove locally leave `Remote` unset, so passing `req.Remote` adds no origin read to them.
- **F6:** the search found no remaining reference to `TestCommand_CloneWithoutIntoUsesTheResolvedCwd` outside `_lym`. The `TestCommand_CloneDestination` hits are dated research records.

Throwaway repositories created: none.

Tool calls (6 of 6):
1. `git grep` for the removal probe, its stand-ins and drift claims: failed on bad pathspec syntax. The parent's search did not cover the whole repository.
2. `git grep` for the origin pair reads: failed the same way. The parent's search covered only `internal`, `contracts` and `docs`.
3. `git grep` for references to the clone test: failed the same way. The parent had not searched the whole repository after the move.
4. Rerun of call 1 with corrected syntax, to cover probe sites across the repository after the edit.
5. Rerun of call 2, to list every caller of the origin reads.
6. Rerun of call 3, to find leftover references to the removed test name.
