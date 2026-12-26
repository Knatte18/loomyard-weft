# Let Describe read the earlier description it replaces

`describe-reads-earlier-text` · Task · enhancement, landing, stencil · draft

Depends on: [`goal-interview`](design-goal-interview.md), [`goal-evaluation`](design-goal-evaluation.md), [`wake-notice-flood`](design-wake-notice-flood.md)

On 2026-12-26 the Describe agents of `pattern-shorten` and `flaky-tests-weekly-2026w52` each stopped to ask whether they may read the earlier description, archived as `_lym/landing/summary-<time>.md`.
Both tasks wanted facts in the change description that the diff cannot show: which places disagreed, and each flaky test's count and cause.
Both questions passed the relay's answerer and ended with the orch, which said yes.

`contracts/stencils/landing/landing-template-describe.md` says "Read only these sources" and does not list that file, though a later passage speaks of what "an earlier description" names.

## The idea

- List the latest archived description as a source, when the run has one, and the board notes the run filed.
- It is a source for facts the diff cannot show, such as findings, causes and counts.
  Each fact is checked against the current diff before it is used, and the text itself is not copied.
- Sizes, test results and other figures come from the current tree and the run records.
