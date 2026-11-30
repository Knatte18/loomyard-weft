---
round: 2
ledger:
    - key: farmkit-os-exec-spawn-bound
      rounds:
        - 1
      status: resolved
    - key: devtty-key-wait-hangs-exit3-test
      rounds:
        - 1
      status: resolved
    - key: redial-after-loss-no-one-second-floor
      rounds:
        - 1
      status: resolved
    - key: pair-command-order-departs-from-d2
      rounds:
        - 1
      status: resolved
    - key: frozen-handshake-version-is-protocol-version
      rounds:
        - 1
      status: resolved
    - key: gaterun-guard-rows-lose-helpers-and-stderr-line
      rounds:
        - 1
      status: resolved
    - key: farm-candidates-hostname-fill-unnamed
      rounds:
        - 1
      status: resolved
    - key: guardkill-fields-not-stated-exported
      rounds:
        - 1
      status: resolved
    - key: errrunning-no-pid-file-message
      rounds:
        - 1
      status: resolved
    - key: farm-pair-missing-lymfarm-row-and-token-order
      rounds:
        - 1
      status: resolved
    - key: listener-state-address-form-unfixed
      rounds:
        - 1
      status: resolved
    - key: farm-pair-outside-hub-outcome-missing
      rounds:
        - 1
      status: resolved
    - key: updatechunk-size-bound-unnamed
      rounds:
        - 1
      status: resolved
    - key: accept-loop-missing-from-wait-list
      rounds:
        - 1
      status: resolved
    - key: teststrayline-tier-raise-and-duplicate-rows
      rounds:
        - 1
      status: resolved
    - key: failed-handshake-shuts-out-later-candidates
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: runtier-left-with-test-callers-only
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: mux-register-no-production-caller
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
---
## Round 1

The blockers were the test support's right to spawn processes, a test that could hang on the controlling terminal,
and a redial loop with no floor.
The rest clustered on the farm pair command, the farm wire shapes and the test rewrites for the move into `gaterun`.

## Round 2

Every round-1 key is resolved; the spawn-bound question was settled by a parent entry in the decision record.
Three new BLOCKING keys are open:

- the farm's dial pass has no rule for a candidate that connects and fails the handshake;
- the executor reroute leaves `runTier` reached from tests only;
- `Mux.Register` gets its first production caller only in a later task.

The last one may need the parent: its proposed fix adds a temporary dead-code allowlist entry,
and the alternative changes a recorded part of this task's design.
