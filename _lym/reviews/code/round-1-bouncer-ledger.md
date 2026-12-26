---
round: 1
ledger:
  - key: dismissal-gap-text-omits-caret-move-exception
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gap-test-row-scripts-enter-then-down
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: accept-startup-gate-test-still-says-sent
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (review verdict APPROVED) raised three consistency findings and nothing gating.
F1 is the first key: the `dismissalGap` docstring and the `template.yaml` comment still state the old spacing rule.
F2 is the second: a gap test row scripts a key sequence the Engine contract no longer allows.
F3 is the third: the `AcceptStartupGate` test names the result "sent" where it now means confirmed.
Each finding's text fixes its own result.
