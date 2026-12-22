---
round: 3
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
      class: scope
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 14 findings.
Round 2 resolved 13 of them, kept the gitrepo overlap with commit 7fb00112a open, and added one finding on names the stdlib-only core could not reach.
Round 3 marks both of round 2's findings resolved.

Open after round 3: one new BLOCKING finding.
The parent's entry of 2026-12-22 requires a second deletion round (landingshed, pairteardown, fabriccli, gitrepo) and a second measure card, and no card after 24 carries it.
The proposed fix adds five cards with a new keep rule and line floors, so its text needs a fresh review.
