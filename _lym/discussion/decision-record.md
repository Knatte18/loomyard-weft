## Goal

```markdown
## What is wrong

A `bug` entry whose fix changes only prose, such as a stencil or a doc, has no test a red-first check can judge.
Today the writer must ask its parent to record a `No test seam` decision with `lym loom decision add`,
and the run holds at the red-first gate until the orch answers.
The relay's answerer may not record decisions, so every such question reaches the orch, and the run waits as long as the orch is busy or away.
`review-fix-login-file-rule` (stencil bullet only) held this way on 2026-12-18.

## Fix

The red-first gate in `internal/loomshed/redfirstgate.go` passes, with no decision, a bug fix whose diff from the merge base changes no code:
every changed path is prose, such as a `.md` file.
Lym code judges the paths; no agent does.
A diff that changes any code still needs a red-first test or the parent's `No test seam` record, as now.
The darn bug-entry fragment and the Discussion spec state the new pass, so a writer of a prose-only fix asks its parent nothing.

## Not in scope

No new tests beyond the gate's own case: the pass is a test row in the existing red-first gate test,
and no fix gains a bespoke test from this change.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - bug-entry-fragment-contradicts-prose-only-pass (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
