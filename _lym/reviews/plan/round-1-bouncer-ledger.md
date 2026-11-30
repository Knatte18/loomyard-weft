---
round: 1
ledger:
  - key: farmkit-os-exec-spawn-bound
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: devtty-key-wait-hangs-exit3-test
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: redial-after-loss-no-one-second-floor
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: pair-command-order-departs-from-d2
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: frozen-handshake-version-is-protocol-version
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: gaterun-guard-rows-lose-helpers-and-stderr-line
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: farm-candidates-hostname-fill-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: guardkill-fields-not-stated-exported
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: errrunning-no-pid-file-message
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farm-pair-missing-lymfarm-row-and-token-order
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: listener-state-address-form-unfixed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-pair-outside-hub-outcome-missing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: updatechunk-size-bound-unnamed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: accept-loop-missing-from-wait-list
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: teststrayline-tier-raise-and-duplicate-rows
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

## Round 1

First round, so every key is new and open.

- The blockers are the test support's right to spawn processes, a test that can hang on the controlling terminal,
  and a redial loop with no floor.
- The farm kit question has moved since the review was written:
  the declared PATTERN changes widen lymbin's `os/exec` exemption to building and starting `lymfarm`,
  and they admit no other kit.
- The remaining open items cluster on the farm pair command (its order, refusals and state comparison),
  the farm wire shapes (version and chunk bound),
  and the test rewrites that follow the move into `gaterun`.
