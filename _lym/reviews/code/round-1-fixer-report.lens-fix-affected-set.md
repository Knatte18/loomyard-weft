```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches behind the review findings and check the fix covers every member.

**Findings left unchecked:** none. F1, F3 and F5 were checked by repo-wide `git grep` for the exception statements and the skip. For F2 and F4 I checked the two test gaps against the changed test and code in context, with no new search. NIT F5 shares F3's search.

**Fork findings:**

1. **LOW**, `tools/sandbox/SANDBOX-FABRIC-SUITE.md:435-438` (not changed by the fix, but reached by F3).
   - **Summary:** the suite step still exempts "the lock files earlier layouts left" in every store, though the fix now counts them as work in the code store.
   - **Evidence:** the text reads "clean code store, records store and `_bolt` checkout, with no stash, no unpushed commit and no ignored file but links, the files and directories lym writes itself, and the lock files earlier layouts left."
   - `internal/fabricengine/clone.go` now sets `mayHoldEarlierLocks` only for the records store and the Bolt checkout, and the new row `EarlierLockFileNameInTheCodeStore` asserts that the code store refuses.
   - `internal/fabricengine/doc.go:636` was narrowed to those two stores, but this twin was not.

The other sites the searches found agree with the change or never mentioned the lock-file skip. The code covers all three entries of the `stores` table, and `ignoredWork` is the only caller of `mayHoldWork`.

Tool calls:
- `git grep` for skip statements with `:!_lym`: failed on the pathspec syntax. My context held no repo-wide list of these sites.
- `git grep` for exception statements with `:!_lym`: failed the same way, for the same reason.
- Both greps rerun with `:(exclude)_lym`: my context held no repo-wide list of statements about the skip or its exceptions.
- Read `SANDBOX-FABRIC-SUITE.md:424-450`, `internal/fabriccli/fabric.go:60-80` and `internal/fabriccli/doc.go:18-28`: the grep showed only single lines of these.

No files changed and nothing committed.
