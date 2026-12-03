---
round: 1
ledger:
    - key: weaver-batch-wait-closes-at-attempt-end
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: merge-danger-blast-radius-omits-dobby
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: tip-without-state-file-drops-earlier-waits
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: webster-state-path-second-derivation
      rounds:
        - 1
      status: open
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: phase-review-comment-omits-hardener-rows
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, with no prior ledger.

The main defect is in how batch waits are bounded.
The close at the next state-file commit fits Webster but not Weaver, which does not commit on re-entry (F1).
The related skip of the history walk when the tip lacks a state file loses waits that earlier commits recorded (F3).

The rest is the change description's blast radius leaving out dobby's stall bound (F2),
a second derivation of Webster's state path in `weaverengine` (F4, relabelled from LOW consistency because it cites `PATTERN-code-conventions`),
and an incomplete `PhaseReview` comment (F5).
