---
round: 1
ledger:
    - key: connected-farm-not-chosen-peer-takes-runs
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: barred-hub-takes-unlisted-paired-farm
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: own-user-mode-freezes-farm-policy-file
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: old-layout-tree-store-stops-trim
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: tests-stand-in-for-peerengine-record-and-policy
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: policy-recheck-loop-never-backs-off
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
    - key: queued-grant-ignores-lowered-cap
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: zero-slot-report-weighed-as-free-farm
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: pair-ssh-flag-replaced-by-chosen-peer
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: peer-unreachable-way-forward-broken
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: server-enforcement-of-link-untested
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: farm-start-log-path-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: ssh-transport-doc-names-gate-farm-ssh
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: hub-view-slot-wording-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: peer-keys-and-dir-missing-from-lists
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: offer-accepts-unusable-destination
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: refused-peer-sees-whole-farm-slot-count
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unlisted-cause-empty-name-list
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: reapproved-peer-listed-as-revoked-too
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: second-destination-parser-in-peercli
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: sandbox-exclusion-reason-false
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: grant-deny-bypassed-by-flag-before-on
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: origin-url-credentials-travel-with-pairing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: redundant-parse-destination-test
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: record-error-cause-wrong-subject
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 is the first round: 25 findings, all open.

The gating ones fall in four areas.
The sender's peer choice does not bind where runs and `gate.farm.ssh` go.
The server side leaves revoke, cap and trim gaps.
The policy recheck does not back off.
Tests hand-write peerengine's record and policy.

The keys follow the review's order, F1 to F25.
