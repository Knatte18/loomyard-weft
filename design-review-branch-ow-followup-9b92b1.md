# Tear down a halted review's pair once its branch is gone

`review-branch-ow-followup-9b92b1` · Task · enhancement, dobby, fabric · draft

Depends on: [`review-branch-own-session`](design-review-branch-own-session.md), [`account-ledger-lock-order`](design-account-ledger-lock-order.md)

A review task whose run halts or stops at any row keeps its pair after origin's branch and the pull request are gone, until the operator resumes or cancels the run. The run accepted this gap. The work: give the dobby's run view a fact that a review's subject is gone, read through reviewtask.TaskStands at the leftover teardown's backoff, and let leftoverKind in internal/dobbyengine/leftover.go return a kind for a halted review with that fact, torn down locally as a landed review is.

The arbiter of run review-branch-own-session left this work outside the run when it ruled finding F14 of round 1 at Code-Bouncer: Accept the gap. The entry's teardown once neither the branch nor the pull request holds applies to an ended review run. A halted review keeps its pair until the operator resumes it, which ends it through the subject-gone check, or cancels it.
