---
round: 1
focus:
  - "pattern/PATTERN-fabric-boundary.md, new ungated-primitives bullet, against internal/fabricengine/destroy.go: does every ungated function that moves or deletes a ref, resets an index or worktree, or writes or removes a git dir's file name a guard in its own doc comment, as the bullet claims? Enumerate from the code, not from the names in the decision record (for example unstageTree, deleteLocalRef, removeStageIndex, releaseIndexLock, WriteTentFile, checkoutNewBranchFrom, the reset and checkout runs further down the file)."
  - "Same bullet, the guard list: compare each listed guard with what the code and its callers actually enforce, and check that each primitive's real guard is among those listed."
  - "Same bullet, the category wording: does 'move a ref ... run outside the gate' and 'the prune and the stage-directory removal hold no work' agree with the code, including ref-moving executors that do run a gate check (such as updateRemoteBranch) and writers outside a git dir?"
  - "New gate-scope sentence (deletion of a path or a branch) against the rest of the Destruction chokepoint section and destroy.go: is every path or branch deletion either gated, one of the three named exceptions, or covered by the new bullet?"
---

The committed diff is one edit to one pattern file, so the review turns on whether its statements about the code are true and complete.
