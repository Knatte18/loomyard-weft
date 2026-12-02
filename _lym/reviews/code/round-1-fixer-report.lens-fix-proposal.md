```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1, F2, F3) through the fix-proposal lens.

**1. MEDIUM — the change-description bullet names a row that does not exist.**
- Changed text: `_lym/landing/summary.md`, the bullet "the merge conflict resolver of Parent-Align, Parent-Merge and Finalize takes the row it resolves for".
- The reviewer's fix proposed "Parent-Merge" and said it was unverified. It is wrong.
- `landingshed.MergeParent` is called only from `internal/shedrecipe/entries_dependencyawait.go:83`, with `row.Name`.
- That row is the Dependency-Await row (`loomshed.NameDependencyAwait = "Dependency-Await"`, `internal/loomshed/loomshed.go:36`).
- A grep of non-test Go code finds no "Parent-Merge" row.
- The change therefore records the conflict session's kind as `Dependency-Await`. The summary tells a reader to expect a `Parent-Merge` kind in the ledger.
- Fix the bullet to name Dependency-Await.

**2. LOW — the fix hard-codes the row-name constants instead of the row's own name.**
- Changed text: `internal/landingshed/finalize.go` and `internal/landingshed/parentalign.go`, which pass `finalizeName` and `parentAlignName` to `newResolver`.
- The `Parent-Merge` call site takes the row's real name (`row.Name`, through `producer`). The other two take a constant.
- The entry builders receive `row RowIdentity` (`entries_simple.go:61`), and its `gate_key` doc says the key defaults to "the row name in lower case". That suggests the row name is not guaranteed to equal the constant.
- I did not read `NewFinalize` or `NewParentAlign` to see whether `Deps` carries the row name. If a recipe names the row differently, the kind would still be the constant.
- This holds only if the constants always equal the registered row names, which I did not verify.

**3. F2 and F3: no findings.**
- The Root-Cause trailer is on the commit that carries F1.
- The new test row would fail if `sessionKind` stopped preferring the row name; the fixer's red-check broke that branch and the row failed.

Further tool calls:
1. Read `internal/shedrecipe/entries_dependencyawait.go:70-90` and grepped for `NewFinalize(`, `NewParentAlign(` and "Parent-Merge". My context lacked the `MergeParent` caller and any row named Parent-Merge.
2. Read `internal/shedrecipe/entries_simple.go:55-70` and grepped for `NameDependencyAwait`. My context lacked the row identity and the Dependency-Await name.

I created no throwaway repositories.
