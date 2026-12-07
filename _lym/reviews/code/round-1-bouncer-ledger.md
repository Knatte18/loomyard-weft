---
round: 1
ledger:
    - key: held-notice-batched-without-autonomy-level
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: every-relayed-answer-starts-wait
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: draft-offer-line-and-fingerprint-from-stale-read
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: quiet-notice-not-nudged-case-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: notice-at-wait-bound-posts-twice
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: held-back-quiet-notice-spent-when-level-drops
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: blanket-run-notice-to-piecer-sentences
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised seven findings, all open.
The gating ones concern the held-turn batch ignoring the autonomy level, the draft offer rendering from a stale board read, and a missing test for the quiet notice the nudge does not take.
The question of which relayed answers start a wait is a `decision` for the run's parent.
