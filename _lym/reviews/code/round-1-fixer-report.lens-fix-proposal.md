```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F3, F4, F5–F15) and build the concrete case where one is wrong. I made no tool calls, and there are no throwaway repositories to remove.

**MEDIUM — F15, `RecordPair` before `Add` (`internal/prreview/review.go`, `internal/prreview/record.go`).**
- **Change:** the record is now written before the pair stands.
- **Case:** two `lym pr review` runs overlap, pr-7 and then pr-10.
  1. pr-7 has written its entry but its `Add` has not yet created the worktree.
  2. pr-10's `RecordPair` prunes "every other entry whose pair no longer stands". The prune tests `os.Stat(WorktreePath(...))`, so it drops pr-7's entry.
  3. pr-7's `Add` then finishes, and the pair stands with no record.
  4. The dobby sees an unrecorded pair and tears down an open pull request's pair. This is the failure F5 guards against, now reachable through the new ordering.
- **Evidence:** the prune loop in `RecordPair` and the new call order in `Review`. Before the change the entry was written after the pair stood, so the prune could not hit a pair that was mid-add.
- **Fix:** have the prune skip the slug being added, or write the record after the add and cover the probe window another way.

**MEDIUM — F3, wording of the branch-exists refusal (`addFailure` in `internal/prreview/review.go`, the `Long` text in `internal/prcli/cli.go`).**
- **Change:** the message tells the user to delete the local branch with `git branch -D <branch>` "in the prime when nothing holds it checked out".
- **Case:** an operator reviews a pull request whose head branch shares a name with their own local branch that has unpushed commits. The message says to force-delete it and only says "stale copy". It never mentions unpushed work.
- **Evidence:** `ErrBranchExists` carries the qualifier "if it is a leftover from a removed pair" for exactly this reason (`internal/fabricengine/add.go:126`), and the new text drops it. `git branch -D` can lose unmerged commits.
- **Fix:** say to delete only a branch known to be a leftover with nothing unpushed, or suggest `git branch -m` to rename it.

**LOW — F4, hand-written reader in `TestDobbyOrphans_KeepsAReviewPairWhosePullRequestIsOpen`.**
- **Change:** `stateHeads` in `leftoverpairs_integration_test.go` is a hand-written answer above `githubHeads`.
- **Evidence:** this is the stand-in F2 says `PATTERN-test-stand-ins` forbids. The F4 proposal said to fill the seam "from F2's recordings", and F2 is not fixed. The new test therefore adds a second copy of the violation, and a replay-based fix of F2 would have to rework this test too.

**LOW — F8, no test pins the new filter in `dobbyOrphans`.**
- **Change:** it deletes from `reviews.Pairs` any slug that no listed pair resolves to.
- **Evidence:** the F4 test has both pairs standing, so it only catches a filter that drops too much. A filter that never drops anything passes every test, and the dobby would keep reading GitHub for removed pairs, which is the F8 premise.

I looked at F6, F7, F9, F10, F11, F12, F13 and F14 and found no concrete case where the proposed change is wrong.

Tool calls: none.
