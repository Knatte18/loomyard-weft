---
round: 1
ledger:
  - key: label-tests-expected-hub-from-code-formula
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-two-way-over-stored-resume-line
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pane-label-not-bounded-by-tenter-byte-limit
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: label-hub-and-dobby-hubname-formed-differently
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: unlabelled-starts-alerted-by-every-hub
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: overview-says-every-budget-event-sent
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: allowlist-trailer-names-no-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings, all open.

- The one gating item is the missing test pin on the hub suffix strip in the start label.
- The merge-danger line calls the door two-way, although the stored resume line now carries `--label`, which an older lym cannot unwrap.
- Two low design items concern the label itself: the shell-expanded pane form has no length bound, and the label's hub and the dobby's hub name are sanitised differently.
- Unlabelled budget events still reach every hub; that choice waits on the parent's ruling.
- The overview sentence and the allowlist trailer are small text corrections.
