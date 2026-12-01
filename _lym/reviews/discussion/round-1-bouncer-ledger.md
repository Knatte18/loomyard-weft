---
round: 1
ledger:
  - key: per-hub-registration-not-folded
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d4-unset-fails-on-one-key-file
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d9-wait-bound-false
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d9-start-path-no-wait
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d10-strand-guard-overstated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: d2-absent-beam-fallback
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d5-row-never-dropped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d8-all-passed-over-creation-only
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: acceptance-criteria-missing-behaviors
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d11-text-misreports-changed-row
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d9-operator-driven-misnamed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: d5-older-build-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d4-env-config-dir-dropped
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d7-old-account-json-names
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: d10-hub-orch-no-route
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cutover-refusal-parent-call
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: d5-darwin-keychain-unpinned
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised seventeen findings, F1 to F17, in that order: two BLOCKING, seven MEDIUM, seven LOW, one NIT.
The BLOCKING pair is the unfolded per-hub registration entry and D4's `--unset` way forward failing on a one-key machine file.
The MEDIUM design findings cover D9's false wait bound and missing start path, D10's overstated guard, D2's silent fallback for an absent beam, D5's missing row drop, and D8's creation-only rule.
F16 is the one `decision` finding, for the parent.
No key was open before this round.
