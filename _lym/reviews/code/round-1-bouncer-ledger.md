---
round: 1
ledger:
    - key: down-cause-dated-from-connection-since
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: farm-wait-lost-behind-draining-listener
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: farm-first-wait-bounded-per-call-not-per-run
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: summary-omits-unrun-tier1-tests
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: gate-host-settings-text-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: farm-first-waits-on-ssh-start-of-down-peer
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: no-verdict-rerun-local-during-redeploy
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: farmcore-expected-comments-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: asks-for-farm-term-two-meanings
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: merge-danger-door-and-blast-radius
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened ten keys; none is resolved yet.

The review's overall reading is that the diff builds most of the goal. The redeploy and build-mismatch half does not hold, because the down cause is dated from the connection's start. Two paths in the listener-restart half still end local or overrun the wait bound.

Two keys are author choices: whether farm-first should wait for an SSH start of a peer that is down, and whether a no-verdict rerun during a redeploy should wait for the peer. The second may need a ruling from the parent.
