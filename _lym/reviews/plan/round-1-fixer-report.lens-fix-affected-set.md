```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens, checking whether each set-premised fix covers every member.

**Unchecked (no search rerun; judged from context only):** F2, F3, F4, F6, F7. F1 and F11 were covered by the fixer's own searches.

**Findings**

1. **MEDIUM**, `23-gitrepo-cut.md` step 3 against step 1 (F9 fix).
   - Step 3 replaces `newRepo` and `publishedClone` with the rig's builders, but moves only the callers of the *left-in-place* builders "outside those two files". Step 1 says `TestPush_AFailedRecordAfterALandedTransferStillSucceeds` and `TestOwnBranchPlumbing` "stay as they are".
   - Those kept tests and `featureClone` call the builders being replaced. `TestOwnBranchPlumbing` calls `newRepo` (`ownbranch_integration_test.go:31`). The failed-record test calls `publishedClone` (`push_destination_integration_test.go:133`). The left-in-place `featureClone` calls it too (`:23`).
   - So step 3 cannot be carried out without editing tests and a builder the card says stay.
   - `publishedClone` is declared in `remoterefslock_integration_test.go:38`, and `branchSHA` at `:244` of the same file. Main's version of the failed-record test newly calls `branchSHA`, so folding or deleting that file must not take `branchSHA` with it. The card does not say so.

2. **LOW**, `20-landingshed-cut.md` step 6 (F5 fix).
   - The list of kept tests named for the always-alive store omits `finalize_integration_test.go`, which step 2 keeps.
   - It reaches the store through `newFinalizeAt`, which calls `landingshed.NewTestDeps(t)` (`finalize_integration_test.go:118-120`). Card 8 itself says `newFinalizeAt` and `NewTestDeps` carry that store.

**F8 and F14:** the search for the four packages' test names in code comments and `pattern/` found no further holder that the cut deletes and no card covers. That search dropped lines mentioning those packages' test files; the fixer's earlier `pattern/` grep covered those lines.

**Tool calls**
- A grep for those test names across `internal`, `cmd`, `pattern` and `docs`: context had only the `pattern/` search. The output was too large to use.
- A grep for `newTestDeps` and `newFinalizeAt` users: context had only per-file `newTestDeps(` counts.
- A grep for the helpers the push and own-branch tests call: context had only their declarations.
- The first search again, narrowed: the first output was truncated.

No throwaway repository was created.
