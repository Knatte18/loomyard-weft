```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F1 and F3 fixes.

I found no wrong result, broken caller or vacuous test in the main paths. There are two narrow LOW edges.

- **LOW:** `resetUnderParentLock` in `internal/runpusher/parentseams.go`, the `Owner{Slug: parent.WorktreeName, Pair: parent.WorktreePath()}` identity.
  - For a beam parent, this is the same slug and pair as the beam's own run.
  - `battencli.runLockRecord` (`internal/battencli/parentlock.go`) matches on `Slug` and `Pair` alone, ignoring `RunID` and process, and returns the first match.
  - So while a reset is in progress, batten's lock backstop for the beam run can read the pusher's record as that run's lock, in place of the run's real record on its own parent. Its `Release` is a compare-and-swap on whatever record it read.
  - The window is only the length of the reset. I did not read `battenshed`'s release conditions, so whether it would actually release the record mid-reset is unverified.

- **LOW:** `inspectPair` in `internal/fabricengine/remove.go`, the `own == "" && slugOfBranch(...) == slug` test.
  - Input: the current prefix is `me/`, the pair stands on `old/<slug>` (made under an earlier prefix), and a local bare `<slug>` branch or `<slug>-weft` records branch also exists.
  - `names` does not contain `old/<slug>` and `own` is the bare slug, so the pair's real branch is now treated as someone else's. It is never deleted on origin, and the bare branch is deleted as the pair's own.
  - The old code treated `old/<slug>` as the pair's own. This needs a leftover same-slug branch, so it is unlikely.

Other paths I traced:
- **Lock not free:** if the lock is held or another ticket is ahead, `Acquire` removes the ticket and returns `ErrPaused`. The reset is then recorded as held back.
- **Lock key:** the branch name and `BoltDir` used for the lock match what landings use.
- **F1 test:** the added step failed with the seam bypassed, according to the red-check run.
- **F3 test:** the prefixed table row failed with the old condition. The empty-prefix row keeps the earlier coverage.

Tool calls:
1. One Bash read of `runLockRecord` in `battencli/parentlock.go`, `ownedLockBranches` in `loomcli/looplock.go` and the `HeldBy` use in `pairteardown/skip.go`. My context had only grep lines for these consumers of lock records.

I created no throwaway repositories.
