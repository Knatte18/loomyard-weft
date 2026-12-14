---
round: 1
ledger:
  - key: start-script-version-mismatch-refuses-release
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: update-refusal-lift-test-unlisted
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: updater-swap-exits-unstated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: update-test-waits-for-kept-previous
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: joinhub-own-key-receivers-never-install
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: start-script-rig-refuse-mode-wrong-dir
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: build-down-exemption-undecidable
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: empty-farm-binary-nil-release-unstated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: refuse-mode-unrunnable-false-way-forward
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: farm-release-records-pin-repin-lock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: stale-update-doc-comments
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farmwire-doc-extends-rewrite
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cut-short-promotion-never-finished
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-pin-refusal-cause-has-no-source
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: fallback-runs-previous-without-record
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: widened-tier0-tests-no-estimate
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: acceptance-2-start-case-split
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 is the first round, with 17 findings, all open: 2 BLOCKING, 8 MEDIUM, 7 LOW.
The weight sits in three areas.
The first is card 6's start script: probe outcomes, the refuse step, the fallback, cut-short promotion and its test rig.
The second is the farm's install and records in cards 3 and 4: the swap's exits, pin and repin, the lock path, and existing update tests the new rules break.
The third is card 2's listener report and its test helper.
Three findings wait on a parent ruling: the version-mismatch outcome, the stop when no binary runs the refuse mode, and the split of acceptance criterion 2.
