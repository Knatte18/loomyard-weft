# Code-Burler-Fix fails with "round 1 has no accepted review" after a resume from an exhausted bounce budget

`burler-fix-no-review-on-resume` · Task · bug, burler, shed · draft

Depends on: [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`burler-fix-rerun-no-review`](design-burler-fix-rerun-no-review.md), [`circling-continue-ignores-grant`](design-circling-continue-ignores-grant.md), [`round-check-unpadded-card-names`](design-round-check-unpadded-card-names.md), [`bouncer-gate-misses-guards`](design-bouncer-gate-misses-guards.md), [`burler-fix-no-accepted-review`](design-burler-fix-no-accepted-review.md), [`burler-fix-gate-no-comment-lint`](design-burler-fix-gate-no-comment-lint.md)

Imported from [issue #501](https://github.com/Knatte18/loomyard/issues/501).

What happened: a run halted `bounce-budget-exhausted` at Code-Burler-Fix, and the way forward the note names (`lym loom resume`, which grants the row one more budget) was followed. The next halt was `failed` / `producer-hard-failure` at the same row:
`shedadapters: Code-Burler-Fix (burler-fix): round 1 has no accepted review; way forward: run "lym loom goto --to Code-Burler-Review", then "lym loom resume", in the task worktree`
History before it: Code-Bouncer / stuck, Code-Burler-Review / stuck / routed to Code-Burler-Fix, Code-Burler-Fix / stuck / routed to Code-Bouncer, Code-Bouncer / stuck / routed to Code-Burler-Review, Code-Burler-Review / stuck / routed to Code-Burler-Fix, Code-Burler-Fix / stuck.

Why abnormal: the second Code-Burler-Review had routed to Code-Burler-Fix, so a review existed, yet the fixer found round 1 without an accepted review. The resume that the first halt prescribed left the review state in a form the fixer refuses, and the run turned from a budget halt into a hard failure.

What to do: check how the review acceptance of a round is recorded across a bounce and a resume (a second review pass of an already-fixed round), and make the fixer find the accepted review, or make the first halt's way forward name goto to Code-Burler-Review.

Provenance: raddle-approval-twice-to-orch/loom-halt-2.md, raddle-approval-twice-to-orch/loom-halt-3.md