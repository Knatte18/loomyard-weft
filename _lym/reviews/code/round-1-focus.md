---
round: 1
focus:
  - "Dropped coverage in internal/creelcli/smoke_broker_hostruns_test.go: for each removed tented call (clean merge-in concluding in the same run, continue refused over an unresolved conflict), does another named test assert the same behaviour, including its crossing of the broker to the host, as the commit message claims? Do the function's comments and the subtests left behind still agree with what is called?"
  - "Folded subtests in internal/fabricengine/broadhostmerge_linux_test.go: map every assertion and precondition of the removed subtests to its new home, and settle whether each still exercises the path its name says (origin-only parent commit as a fast-forward, planted FETCH_HEAD link lifted at the right time, source-off-parent refusal before the real continue, HEAD on another pair's branch across the whole conflict and continue)."
  - "Same file: the merge-gone refusal now writes back the aborted merge's record. Settle whether that state reaches the same refusal a reset used to reach, and what the new dependency between subtests (abortedRecord, shared checkout state, deferred HEAD restore) does under a subtest filter or an earlier subtest's failure, and to the subtests that follow."
  - "internal/fabricengine/broadhostgitrequest_linux_test.go: with both nested repositories named in one stage op, can one of them satisfy or hide the check for the other, so that a form no longer proves what it proved when each was staged alone? Do the surrounding assertions and the subtest's comments still hold?"
  - "Commit messages against the diff: check the counts and the claims of repetition (ten merges, four repeating, two forms taking no pathspec, coverage pinned by the host merge test and the merge core's tests)."
---

The diff is two test-only commits that drop or fold confined runs.
The record's 2026-12-17 ruling narrows the run to merge, drop and move-to-later-tier, and retires the 30 s bar for internal/fabricengine.
