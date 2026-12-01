---
round: 1
ledger:
    - key: fetch-temp-prefix-repeated-literal
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: second-handoff-during-drain-stays-blocked
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: gatecli-doc-stale-start-script-and-running-server
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: gatecli-doc-listener-bound-ignores-bootstrap
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: handoff-loops-missing-from-declared-wakeups
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: handoff-socket-mode-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: kept-previous-server-start-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: next-candidate-after-failed-answer-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: draining-refusal-of-same-version-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: drain-sends-refusals-under-server-mutex
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: probe-prints-other-version-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: bootstrap-line-without-newline-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: probe-after-lock-order-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: dialer-replace-tested-only-with-identical-pairing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so every key is new and open.

The blocker is the fetch's temporary name prefix, written in the start script and again in its test.
The one finding that questions the design is the wait of a start that hands over while the server already drains:
its fix replaces a blocking lock wait with a retrying handoff, which a fresh review needs to read.
The rest are stale package-doc statements, a missing wakeup declaration, a mutex held across sends,
and behaviours no test pins.
