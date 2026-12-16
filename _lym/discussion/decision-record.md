## Goal

```markdown
A review task whose run halts or stops at any row keeps its pair after origin's branch and the pull request are gone, until the operator resumes or cancels the run. The run accepted this gap. The work: give the dobby's run view a fact that a review's subject is gone, read through reviewtask.TaskStands at the leftover teardown's backoff, and let leftoverKind in internal/dobbyengine/leftover.go return a kind for a halted review with that fact, torn down locally as a landed review is.

The arbiter of run review-branch-own-session left this work outside the run when it ruled finding F14 of round 1 at Code-Bouncer: Accept the gap. The entry's teardown once neither the branch nor the pull request holds applies to an ended review run. A halted review keeps its pair until the operator resumes it, which ends it through the subject-gone check, or cancels it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F5 (class decision, severity LOW, open in rounds 2)
  - halted-review-batten-record-outlives-teardown (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-99f69f -->
- Ruled by arbiter on 2026-12-16, on finding F5, at round 1 at Code-Bouncer of run review-branch-ow-followup-9b92b1: Keep the diff's form. Gating leftoverKind on a halted review and reading reviewtask.TaskStands in the teardown, at the leftover backoff, meets the Goal's subject-gone behaviour; no run-view fact is built.
<!-- /lym:ruling arbiter-r1-99f69f -->

<!-- lym:ruling arbiter-r2-0edc23 -->
- Ruled by arbiter on 2026-12-16, on finding F5, at round 2 at Code-Bouncer of run review-branch-ow-followup-9b92b1: Keep the diff's form. Gating leftoverKind on a halted review and reading reviewtask.TaskStands in the teardown, at the leftover backoff, meets the Goal's subject-gone behaviour; no run-view fact is built.
<!-- /lym:ruling arbiter-r2-0edc23 -->
