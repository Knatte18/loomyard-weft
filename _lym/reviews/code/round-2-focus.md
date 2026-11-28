---
round: 2
focus:
  - "Batch eligibility against fixer changes: in internal/landingshed (finalize.go landUnderLock and leadBatch, finalize_batch.go takeBatch and judgeMember), can a run lead or join a batch while its current row entry holds a fixer change that is over the caps, rejected or awaiting the operator's acceptance? Trace what a halted and resumed run does."
  - "Queue outcome while the lock is freed: in internal/landingshed/finalize.go, around runFixer and judgeFixerChange, what outcome does the run's queue entry carry while its fixer or fix review works, can another leader take it then, and does a rejoin keep that outcome?"
  - "Backstop against a rejoined entry: in internal/landingqueue/queue.go Store.Backstop and the move mark's members, if a leader dies after moving the parent and a member rejoins with a new task head, which outcome does the entry get and does the new work still land?"
  - "Test seams: in internal/loomcli/finalize_queue_integration_test.go, does any row put a function in a seam field that answers for another repository module (such as PullRequest.Mode, LandBlockers or ParentOwner) outside a stated session-fake exception, and does each test's description name every such exception it uses?"
  - "Coverage of batch routing and stops: for each membership rule, outcome write and safety stop in internal/landingshed's batch path, would an existing row fail if it were removed? Include conflict and held members, a merge-in task, owner and lock re-checks before the parent moves, a failed restore after the batch gate, and retaking the lock at the front of the queue."
  - "Detached and interrupted states: does internal/fabricengine/originreconcile.go still judge a pair whose worktree is detached for a batch gate without moving its code branch, and do the ParentHolds fills in internal/loomcli/landingdeps.go and internal/fabriccli cope with a move mark naming a commit the repository no longer holds?"
---

The entries cover the areas whose fixes add or change behaviour that no fresh review has read.
