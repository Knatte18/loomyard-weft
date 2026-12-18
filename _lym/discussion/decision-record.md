## Goal

```markdown
Imported from [issue #501](https://github.com/Knatte18/loomyard/issues/501).

What happened: a run halted `bounce-budget-exhausted` at Code-Burler-Fix, and the way forward the note names (`lym loom resume`, which grants the row one more budget) was followed. The next halt was `failed` / `producer-hard-failure` at the same row:
`shedadapters: Code-Burler-Fix (burler-fix): round 1 has no accepted review; way forward: run "lym loom goto --to Code-Burler-Review", then "lym loom resume", in the task worktree`
History before it: Code-Bouncer / stuck, Code-Burler-Review / stuck / routed to Code-Burler-Fix, Code-Burler-Fix / stuck / routed to Code-Bouncer, Code-Bouncer / stuck / routed to Code-Burler-Review, Code-Burler-Review / stuck / routed to Code-Burler-Fix, Code-Burler-Fix / stuck.

Why abnormal: the second Code-Burler-Review had routed to Code-Burler-Fix, so a review existed, yet the fixer found round 1 without an accepted review. The resume that the first halt prescribed left the review state in a form the fixer refuses, and the run turned from a budget halt into a hard failure.

What to do: check how the review acceptance of a round is recorded across a bounce and a resume (a second review pass of an already-fixed round), and make the fixer find the accepted review, or make the first halt's way forward name goto to Code-Burler-Review.

Provenance: raddle-approval-twice-to-orch/loom-halt-2.md, raddle-approval-twice-to-orch/loom-halt-3.md
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): Close as overtaken by d2661462a

Decision: The task lands no code change; the run closes it as overtaken by d2661462a, which marks the gate-failed round gate_retired so a resume hands on a BudgetExempt Stuck instead of refusing with 'round 1 has no accepted review'. The writer records the finding in its change description, naming TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound as the covering test.

Rationale: The writer traced the only counted-Stuck path from the fix row that archives the review to the gate-failed exit, which d2661462a fixes with a test; no other path is known, so the narrower reading is to close rather than widen scope.

### Added after Discussion (parent, 2026-12-18): No test seam: the merge base d2661462a already fixes the bug, so no test can fail there

Decision: The change adds no code and no test. TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound, landed with d2661462a, covers the path.

Rationale: A test that fails before the fix cannot exist on a base that already holds the fix; the landed test is the proof.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
