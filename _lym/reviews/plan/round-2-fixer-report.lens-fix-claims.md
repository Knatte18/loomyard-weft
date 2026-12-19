```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims check of the sentences the fix added to overview, card 2 and card 23.

**Findings**

1. **MEDIUM**: card 23 step 3, "so the builder call lines of `TestPush` and `TestOwnBranchPlumbing` stay byte for byte".
   - The claim is wrong for `TestOwnBranchPlumbing`. It also calls `newRepo` (`internal/gitrepo/ownbranch_integration_test.go:31`, `dir, repo = newRepo(t)`).
   - `newRepo` is on step 3's replace list and gets no binding. The rig's `NewRigRepo` returns only a `string`, so that line has to change, or `newRepo` has to be bound or kept.
   - The change merges cleanly, since the commit's hunks in that file start at line 281. The sentence should cover only the calls of the three bound builders.
   - The overview's "those whose call lines the commit meets keep their old names as bindings" is consistent with that narrower wording.

The other added claims hold:
- `7fb00112a` rewrites the `cloneFromBare` call line.
- `TestPush_AFailedRecordAfterALandedTransferStillSucceeds` calls `publishedClone` at line 133, outside the commit's hunk.
- No existing `NewBareRemote`, `NewRepoWithRemote` or `CloneFromBare` clashes with the new names.
- The card 2 and overview statements about facts and names match the code read.

No throwaway repositories created.

Tool calls:
- One `awk`/`grep` over the three kept tests' files and the package: my context did not show which other builders the kept tests call, or whether the new exported names already exist.
