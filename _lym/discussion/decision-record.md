## Goal

```markdown
On 2026-12-26 the Describe agents of `pattern-shorten` and `flaky-tests-weekly-2026w52` each stopped to ask whether they may read the earlier description, archived as `_lym/landing/summary-<time>.md`.
Both tasks wanted facts in the change description that the diff cannot show: which places disagreed, and each flaky test's count and cause.
Both questions passed the relay's answerer and ended with the orch, which said yes.

`contracts/stencils/landing/landing-template-describe.md` says "Read only these sources" and does not list that file, though a later passage speaks of what "an earlier description" names.

## The idea

- List the latest archived description as a source, when the run has one, and the board notes the run filed.
- It is a source for facts the diff cannot show, such as findings, causes and counts.
  Each fact is checked against the current diff before it is used, and the text itself is not copied.
- Sizes, test results and other figures come from the current tree and the run records.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - earlier-facts-count-allowed-and-forbidden (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
