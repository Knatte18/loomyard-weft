---
round: 1
ledger:
    - key: card2-ending-helpers-resigned-without-callers
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: flow-tests-have-no-flow-file
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: gitrepo-retry-flow-cannot-reach-sleep-seam
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: anchorfake-benign-seams-break-kept-rows
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: alive-lock-store-deleted-under-kept-tests
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: removerequest-misses-remover-run-choices
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: landing-queue-mark-shapes-folded-into-one-step
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: pattern-backgrounds-name-deleted-tests
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: gitrepo-cards-overlap-7fb00112a
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: deletion-accounting-left-to-run-time
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: redundancy-report-run-twice
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: card11-early-return-placement
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: card8-taskhead-cites-unreached-calls
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: followup-comment-names-deleted-testreadrun
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, with 14 findings, all open.

The weightiest is card 2's change to the landingshed ending helpers, which cannot build as planned.
The other findings group into three themes: the new flow tests (their files and what they can reach), the cut cards (stand-ins, seams and rules lost or left named when tests are deleted), and the gitrepo overlap with commit 7fb00112a.
Two findings need a parent ruling: where per-file deletion accounting is produced, and whether the redundancy report runs a second time.
