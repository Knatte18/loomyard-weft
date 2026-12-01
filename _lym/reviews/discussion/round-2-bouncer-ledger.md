---
round: 2
ledger:
    - key: per-hub-registration-not-folded
      rounds:
        - 1
      status: resolved
    - key: d4-unset-fails-on-one-key-file
      rounds:
        - 1
      status: resolved
    - key: d9-wait-bound-false
      rounds:
        - 1
      status: resolved
    - key: d9-start-path-no-wait
      rounds:
        - 1
      status: resolved
    - key: d10-strand-guard-overstated
      rounds:
        - 1
      status: resolved
    - key: d2-absent-beam-fallback
      rounds:
        - 1
      status: resolved
    - key: d5-row-never-dropped
      rounds:
        - 1
      status: resolved
    - key: d8-all-passed-over-creation-only
      rounds:
        - 1
      status: resolved
    - key: acceptance-criteria-missing-behaviors
      rounds:
        - 1
      status: resolved
    - key: d11-text-misreports-changed-row
      rounds:
        - 1
      status: resolved
    - key: d9-operator-driven-misnamed
      rounds:
        - 1
      status: resolved
    - key: d5-older-build-claim
      rounds:
        - 1
      status: resolved
    - key: d4-env-config-dir-dropped
      rounds:
        - 1
      status: resolved
    - key: d7-old-account-json-names
      rounds:
        - 1
      status: resolved
    - key: d10-hub-orch-no-route
      rounds:
        - 1
      status: resolved
    - key: cutover-refusal-parent-call
      rounds:
        - 1
      status: resolved
    - key: d5-darwin-keychain-unpinned
      rounds:
        - 1
      status: resolved
    - key: old-keys-ruling-not-folded
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: existing-row-not-checked-against-hub-list
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d9-tackler-deadline-ends-wait
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised seventeen findings; round 2's review marks every one resolved.
`cutover-refusal-parent-call` was settled by the parent's added entry, and its folding into the record came back as round 2's F1 under `old-keys-ruling-not-folded`.
Round 2 raised three new BLOCKING design findings.
F1 asks the record to fold the old-keys ruling through `RetiredKeys` and a new key name for the registration map.
F2 asks D5 and D6 to check an existing row's account against the hub's list at every launch.
F3 asks D9 to extend a caller's own deadline by the usage-limit wait, with a tackler criterion.
All three change a decision or contract, so their fixes need a fresh review.
