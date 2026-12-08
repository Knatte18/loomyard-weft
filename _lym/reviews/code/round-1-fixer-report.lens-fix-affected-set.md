```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-based finding (fix-affected-set).

Findings left unchecked: none of the set-based ones (F1, F5, F6, F7, F9, F10). F2 is a decision-class finding and out of scope; F3, F4 and F8 are not set searches.

**1. MEDIUM: F9's "a read that succeeds anyway is returned" also covers object reads that swallow lookup errors.**

- **Changed text:** the `readGoGit` doc and body in `internal/gitrepo/gogit.go` ("so that a missing index never reads as a missing object"), the new PATTERN bullet "A failed index build is never kept…", and the matching bullet in `summary.md`.
- **What is wrong:** the tag-listing closure in `internal/gitrepo/historyreads.go` (about lines 36-70) does `if err != nil { return nil }` on a `repo.CommitObject` or `tag.Commit()` failure. When the pre-read `syncPacks` fails (a malformed or unreadable idx), `read` still succeeds with packed tags silently left out, and `readGoGit` returns that list with a nil error.
- **Why it matters:** before this fix commit the branch returned the sync error, or, for an index-build error, silently kept a partial index (F1). Now a failed index still reads as missing objects on this path, which the new comment says cannot happen.
- **Other closures:** the branch listing, `RefTree`, `PresentTrees`, `CommitContains` and the removed-lines read propagate the error. The tag listing is the only swallow I found in the closures I searched. I searched by not-found sentinels and read the listing and landing closures, not every `readGoGit` closure.
- **Possible change:** have the tag closure skip only a tip that is not a commit and return other lookup errors. Even then, a not-found from a partial index has to propagate, so that `readErr != nil && syncErr != nil` reports the sync error.

F5, F6, F7 and F10: no further stale sites that a reader would trip on. `gogitcaller_test.go:3` still names the retry, and that statement remains true.

Tool calls (4):
- grep for not-found sentinels in non-test `gitrepo` files: the context did not show which closures swallow them.
- grep for retry, reindex and lock wording in `gitrepo` and `pattern`: to rerun the F5, F6 and F10 searches on the changed tree.
- grep for object-store and index wording under `internal`: to find sibling descriptions outside the files already read.
- two `sed` reads of closure bodies in `blobread.go`, `refreads.go`, `historyreads.go` and `landingreads.go`, counted as one step each (calls 4 and 5, so 5 in total): the context held only their call lines.

No throwaway repository created.
