---
round: 1
ledger:
    - key: capped-run-agent-call-bypasses-tmux-refusal
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: verify-tail-keeps-end-and-hidden-lines-marker
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: trx-reader-kept-dropped-lines-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-door-should-be-one-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
---
Round 1 raised four findings, all still open.
F1 is the BLOCKING one: the detached runner strips the strand name, so `tmuxTierRefusal` never fires for a capped run-agent call.
F2 is the verify tail that keeps the end of a long failure and the hidden-lines marker.
F3 is the missing TRX reader test of the kept and dropped counts.
F4 is the summary's door, which should read `one-way` and name the `filter` meaning change.
