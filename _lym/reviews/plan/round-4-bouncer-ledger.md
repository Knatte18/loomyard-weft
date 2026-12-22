---
round: 4
ledger:
    - key: card2-ending-helpers-resigned-without-callers
      rounds:
        - 1
      status: resolved
    - key: flow-tests-have-no-flow-file
      rounds:
        - 1
      status: resolved
    - key: gitrepo-retry-flow-cannot-reach-sleep-seam
      rounds:
        - 1
      status: resolved
    - key: anchorfake-benign-seams-break-kept-rows
      rounds:
        - 1
      status: resolved
    - key: alive-lock-store-deleted-under-kept-tests
      rounds:
        - 1
      status: resolved
    - key: removerequest-misses-remover-run-choices
      rounds:
        - 1
      status: resolved
    - key: landing-queue-mark-shapes-folded-into-one-step
      rounds:
        - 1
      status: resolved
    - key: pattern-backgrounds-name-deleted-tests
      rounds:
        - 1
      status: resolved
    - key: gitrepo-cards-overlap-7fb00112a
      rounds:
        - 1
        - 2
      status: resolved
    - key: deletion-accounting-left-to-run-time
      rounds:
        - 1
      status: resolved
    - key: redundancy-report-run-twice
      rounds:
        - 1
      status: resolved
    - key: card11-early-return-placement
      rounds:
        - 1
      status: resolved
    - key: card8-taskhead-cites-unreached-calls
      rounds:
        - 1
      status: resolved
    - key: followup-comment-names-deleted-testreadrun
      rounds:
        - 1
      status: resolved
    - key: core-cannot-reach-names-in-moved-texts
      rounds:
        - 2
      status: resolved
    - key: second-deletion-round-has-no-cards
      rounds:
        - 3
      status: resolved
    - key: second-cut-cards-remain-after-withdrawal
      rounds:
        - 4
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised 14 findings.
Round 2 resolved 13 of them, kept the gitrepo overlap with commit 7fb00112a open, and added one finding on names the stdlib-only core could not reach.
Round 3 resolved both, and raised that a second deletion round required by the decision record had no cards.

Before round 4 a newer decision record entry withdrew that requirement and moved the second cut to a task of its own.
The round 3 finding is therefore outdated, recorded here as resolved.

Open after round 4: one key, covering five BLOCKING findings.
The cards added for the second cut, 25 to 29, and their Card Index lines are still in the plan.
The fix is to remove them with `lym loom remove-card` in descending order, leaving cards 1 to 24 as they were.
