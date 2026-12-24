---
round: 1
focus:
  - "internal/burlerengine/forkcommands.go (gitRefWriters, gitRefReadingArguments, mayWriteTargetRefs, writesRef) with judgeTarget in cluster.go: by which git calls and shell forms can a fork change a shared branch, tag or stash, and is each such change attributed to the fork? Settle also whether a fork that only reads, or writes in its throwaway repository, can be charged with a ref another session moved."
  - "internal/gitmark/gitmark.go (Take, Compare, originMoved) with compareForkTarget in shuttleengine/forktarget.go: what can lym, the run itself or another session change during a round (HEAD, index, working-tree files, shared refs, origin's head of the task branch), and which of those are counted against the forks? Also settle what a fork can change that no mark holds or that an exclusion hides (ignored paths, .scratch, output files, branches checked out in another worktree, other worktrees' files)."
  - "The mark's lifecycle: the hook-fork-target hook, MarkForkStart, markForkEnd and its callers in await.go, wait.go and awaitforks.go, and resume. Is every fork wave of the review seat and the fixer seat marked before its first fork acts and after its last one ends? For each failure path (hook not wired or failing, mark failed, origin unreadable, end unmarked, record stale across rounds or sessions), does the verdict match what the decision record's Idea asks for?"
  - "The push check in forkcommands.go: after the cut to the shell reading, which pushes to a remote from outside a throwaway repository pass with no violation and no warning, and can a command the audit cannot place still halt a round? Compare the answer with what doc.go and the two burler stencils tell a fork."
  - "The two halts under the record's `## Seen` section: trace each command shape (a commit in a throwaway repository named through a variable, a push between two throwaway repositories) through the new audit and settle what each yields now."
  - "The warnings' path from auditClusterRound and auditFixRound to the round's usage record (review.go, fix.go, shedadapters/roundusage.go, burlerreview.go, burlerfix.go): do they reach the record on every outcome, a halted round included?"
  - "The removed tests in internal/burlerengine/cluster_test.go and the changed ones beside it: which behaviour that the new code still promises lost its coverage, and do the remaining and new tests check what their names and comments say?"
  - "doc.go files, docs/overview.md, the comments in the changed code and contracts/stencils/burler: does any sentence still describe the removed shell reading, or claim more than the comparison and the push check do?"
---

Seed pass: no round has been judged, so these entries only direct round 1.
The decision record carries its Goal section alone; Scope, Decisions, Constraints and Acceptance criteria are empty and it has no `## Rulings` section, so the Goal's Seen and Idea text is the whole answer key.
