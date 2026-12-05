---
round: 1
ledger:
    - key: orch-settle-time-runs-to-next-step-end
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: every-settle-and-triage-event-important
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: triage-wording-stale-at-full
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: no-orch-wording-for-skip-flag-and-digest
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: pattern-hub-events-background-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: digest-write-failure-fails-replay
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: repeated-hand-backs-count-twice
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 is the first review.
Two BLOCKING design findings are open: the orch settle time is stamped at the end of the next step instead of its start,
and `importantKinds` marks every settle and triage event important whatever its actor.
Two consistency findings (stale triage wording, stale PATTERN background), one scope finding (no orch wording for the skip flag and digest)
and two LOW design findings (digest write failure failing the replay, hand-backs at one stop counted twice) are open too.
