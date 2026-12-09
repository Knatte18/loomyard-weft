---
round: 1
ledger:
  - key: host-wait-uncapped-for-agent-calls
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: pushnow-attempt-marks-no-milestone
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: host-wait-sleeps-inside-inflight-mark
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: corrupt-hostwait-record-never-heals
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-test-for-startmilestone-seam
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: blast-radius-names-only-pushes
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: gitexec-host-gate-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: wait-test-expectations-use-own-constants
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: started-taken-after-wait-read
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dash-u-read-as-value-option
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-milestone-mark-starts-no-pusher
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pushurl-and-insteadof-ignored
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: template-comments-describe-old-timing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: round-window-help-lost-antecedent
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: daemon-wakeups-max-age-basis
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first review, so no earlier ledger exists.
The keys map to the review's findings in order: F1 through F15.
The gating ones are F1 (BLOCKING) and F2, F3, F4 (MEDIUM, design).
F5 and F6 are MEDIUM but not gating-class.
Only F1 calls for a new design: a keep-warm cap seam for the host wait; the rest are local corrections.
