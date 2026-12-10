---
round: 1
ledger:
    - key: tenting-restart-stops-before-tenter-check
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tenting-restart-no-resume-capability-guard
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: bolt-git-common-dir-no-placeholder
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: relaunch-does-not-update-strand-warning
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: missing-layer-notice-only-four-runners
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: operator-launch-unconfined-on-policy-error
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: bolt-pull-tenter-change-not-detected
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: hub-wide-grants-move-to-tenter-unaddressed
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: tenter-check-runs-in-runner-environment
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: relaunch-doc-and-logs-speak-of-account-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: relaunch-error-double-prefix
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 (first round). Eleven findings, all newly opened.

The core of the round is the tenting restart in `internal/shuttleengine/tentingrestart.go`:
it stops the session before tenter's check runs (F1), and it has no guard for engines without `SessionResumer` or runs without a SessionID (F2), so both paths end runs as died.
F3 is a hole in the confinement contract: Bolt's git hooks and config sit in the weft repository's common dir, which no `_tenter/` placeholder can name.
F4 (strand Warning not carried through `RelaunchSpec`) and F6 (operator launch starts unconfined on an unreadable policy) are MEDIUM design.
F5 (missing-layer notice reaches the orch from four runners only) and F7 (Bolt pull changing `_tenter/` not detected) are MEDIUM scope gaps against the record.
F8 is a decision for the parent: whether the hub-wide grants move into `_tenter/` is the operator's hand edit or code in areaengine.
F9–F11 are LOW/NIT: the check's inherited environment, stale account-only wording in relaunch comments and logs, and a doubled error prefix.
