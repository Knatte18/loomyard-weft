---
round: 1
ledger:
    - key: git-calls-halving-bar-not-met
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: research-study-preamble-and-index-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: bolt-repo-advanced-mutation-unasserted
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: summary-measurement-and-cause-claims-wrong
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: reaching-status-push-empty-backoff-check-dropped
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened five findings, none seen before.

The main one is that `internal/boardengine`'s tier1 git calls went from 5,382 to 4,799 (about 11%), where the task asks for at least half.
The review leaves open whether the run's parent accepts that figure or the remaining git-running tests get rewritten.

The others: the `docs/research/test-git-call-sources.md` preamble and its index entry do not record the change; a reconcile's Bolt `repo_advanced` mutation is no longer asserted; `_lym/landing/summary.md` defers a figure that is already measured and overstates the study; and the empty-backoff check of a reaching status push was dropped without being named.

The review found no correctness defect in the changed tests.
