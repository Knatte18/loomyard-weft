---
round: 1
ledger:
    - key: stored-pairing-missing-from-sole-parsers
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: wsl-command-line-declared-twice
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: pair-test-spells-lymdirs-names
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: live-listener-kept-after-token-change
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: pair-ok-while-listener-start-fails
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: listener-liveness-trusts-recorded-pid
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: listen-accepts-short-token
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: shortcut-target-and-arguments-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: printed-pair-command-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: frame-type-numbers-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: candidate-list-persistence-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: token-file-creation-not-atomic
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: kept-server-digest-from-separate-read
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: one-bad-pairing-stops-server
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: failed-install-runs-stale-start-script
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-disabled-refusals-lack-role-clause
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-tree-missing-farm-packages
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-omits-farm-pair-verb
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: test-isolation-background-sentence-false
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: lymfarm-exit-paths-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: immediate-redial-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: heartbeat-and-handshake-cancel-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: listener-greeting-and-state-mode-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: corrupt-file-refusals-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: carried-cap-session-key-unasserted
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: server-pid-file-outlives-server
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: serve-stdin-read-ignores-signals
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: sandbox-howto-names-only-lym
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, and every finding is open.
The gating set is three rule violations, four caller-side faults around the farm listener and its token,
and missing tests for the pair command, the shortcut, the frame type numbers and candidate persistence.
The lower-severity findings cover file-write robustness, documentation and further test gaps.
