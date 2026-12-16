---
round: 1
ledger:
    - key: farm-script-state-path-and-hub-path-literals
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: farm-watch-window-no-backoff
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: farm-user-server-misses-release-follow
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: summary-door-two-way-should-be-one-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: readfarm-drops-peers-on-error
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: docs-farm-user-server-restart-claim
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blank-peer-name-pairing-runs
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: compact-farm-tile-description-omits-peers
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: sole-parsers-list-missing-peer-runs
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so there is no earlier ledger. It raised nine findings. Two are BLOCKING: the hardcoded state path and `hub_path` key in the farm setup script (F1), and the watch window's retry loop with no back-off (F2). F3 is a MEDIUM decision for the parent about farm-user servers and release following. F4 is a MEDIUM consistency finding about the door label in the change description. F5 to F9 are LOW or NIT clean-ups in code, docs and the pattern list.
