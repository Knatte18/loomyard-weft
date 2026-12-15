```yaml
lens: repo-invariants
outcome: reported
```

Task: the repo-invariants lens over the amendment's change, which is card 6 listing the moved test as a Delete plus a Create.

**Per card, each invariant checked (the amendment touches card 6 alone)**

Card 6 (06-retire-board-server), the Delete of `internal/boardserve/owneronly_windows_test.go` plus the Create of `internal/hubview/owneronly_windows_test.go`:
- **New test file's tier tag: held.** `internal/hubview/owneronly_windows_test.go:20` opens `TestHardenFileGrantsOnlyTheOwner` with `tiergate.Require(t, 0)`. That is the one tier, matching card 6 line 90.
- **Reflective seam test: held.** The change adds no struct field, so no seam test is affected.
- **Doc text the change falsifies: held.**
  - `internal/hubview/doc.go` names neither the owner-only files nor `hardenFile`. Its only "windows" match is at line 40, where it means account windows.
  - No `internal/hubview/*.go` file names `boardserve`.
  - The `internal/boardserve` package and its `doc.go` are gone from the tree, and the Delete covers them.
- **Card order and the card's own gate: held for the test gate, broken for the plan gate.**
  - **Test gate: held.** `planparser.CardTargetDirs` (`internal/planparser/targetdirs.go:59-70`) now finds only Delete refs in `internal/boardserve`. That makes it DeleteOnly, so `CardPackages` (line 103) drops it. The Create adds `internal/hubview`, which cards 3 to 5 leave holding Go files. The card gate therefore runs against a package that exists, which is what the amendment is for.
  - **Plan gate: broken.** The baseline `lym loom validate-plan --overlay` with `{}` reports `create-already-exists/6-retire-board-server[blocking]: Create target "internal/hubview/owneronly_windows_test.go#" already resolves found`. Card 6's batch is in flight, not done, so the done-card exemption doesn't cover it; `internal/loomshed/gates_test.go:600-633` exempts done cards only. Commits 68943b6b9 and af739aa1b already placed the file.

**Findings**

- **F1.** Severity: BLOCKING. Class: decision. Location: `_lym/plan/06-retire-board-server.md:55`.
  - **Summary:** The amendment's `**Create:**` of `internal/hubview/owneronly_windows_test.go` names a file the in-flight card's own commits already created. The plan gate refuses it as `create-already-exists` [blocking], so the amended plan can't pass its gate from the tree the earlier commits leave.
  - **Evidence:**
    - The baseline `validate-plan --overlay` output, quoted above.
    - The file is present in the tree, put there by commits 68943b6b9 and af739aa1b per `git log`.
    - `internal/loomshed/gates_test.go:600-633` exempts only done cards from `create-already-exists`.
  - **Caveat for the handler:** this is a check the gate already runs, so the rubric's do-not-flag rule may apply. I raise it because the arbiter's decision prescribes this exact form, so the conflict needs the parent's ruling. One way out is to list the hubview file under `**Edit:**` instead of `**Create:**`. An Edit isn't a Delete, so `CardTargetDirs` would still put `internal/hubview` in the card gate's packages. Not verified: whether the plan gate accepts an Edit of a `_test.go` file whose only targets are paths.

I created no throwaway repository.

Tool calls:
1. A grep of `internal/hubview/doc.go` for owner-only, `hardenFile` and windows, and of `internal/hubview/*.go` for `boardserve`, to check doc text the move might falsify. My context had not read hubview's `doc.go`.
