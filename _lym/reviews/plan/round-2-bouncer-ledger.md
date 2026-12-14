---
round: 2
ledger:
    - key: a1-missing-circling-and-goto-actions
      rounds:
        - 1
      status: resolved
    - key: second-action-while-child-runs
      rounds:
        - 1
      status: resolved
    - key: kept-outcomes-not-loaded-after-reexec
      rounds:
        - 1
      status: resolved
    - key: dev-mode-port-rule
      rounds:
        - 1
      status: resolved
    - key: tests-write-other-module-config
      rounds:
        - 1
      status: resolved
    - key: test-hand-writes-farm-machine-record
      rounds:
        - 1
      status: resolved
    - key: farm-panel-breaks-validate-layouts-test
      rounds:
        - 1
      status: resolved
    - key: stop-path-hangs-testrun-cleanup
      rounds:
        - 1
      status: resolved
    - key: session-env-names-incomplete
      rounds:
        - 1
      status: resolved
    - key: a3-form-single-finding-no-severity
      rounds:
        - 1
      status: resolved
    - key: dev-mode-serve-drops-dev-paths
      rounds:
        - 1
      status: resolved
    - key: farm-switch-flight-keys-unnamed
      rounds:
        - 1
      status: resolved
    - key: test-config-children-leave-pushers
      rounds:
        - 1
      status: resolved
    - key: answer-check-admits-older-asks
      rounds:
        - 1
      status: resolved
    - key: owned-elsewhere-refusal-claim-too-wide
      rounds:
        - 1
      status: resolved
    - key: owned-elsewhere-reads-local-facts
      rounds:
        - 1
      status: resolved
    - key: closing-server-no-exit-on-reverted-binary
      rounds:
        - 1
      status: resolved
    - key: replaced-logs-info-every-wake
      rounds:
        - 1
      status: resolved
    - key: why-text-duplicated
      rounds:
        - 1
      status: resolved
    - key: dobbyengine-doc-reader-list
      rounds:
        - 1
      status: resolved
    - key: fabriccli-doc-omits-move-wait
      rounds:
        - 1
      status: resolved
    - key: gate-host-overrides-unreachable-guards
      rounds:
        - 1
      status: resolved
    - key: dev-mode-403-not-swapped
      rounds:
        - 1
      status: resolved
    - key: hubview-imports-farmwire
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
---
# Cross-round narrative

Round 1 opened 23 keys (8 BLOCKING, 5 MEDIUM, 10 LOW) across the action runner (card 7), dev mode (card 11), tests (overview, cards 8 and 9), runs owned elsewhere (card 10), package docs and unreachable guards.
Round 2 reports all 23 resolved.

Round 2 opened one key.
The fix for the incomplete session environment names added three `farmwire` constants to `internal/hubview` in card 7, which `PATTERN-gate-farm` and the guard test `TestFarmRunRoute` forbid.
The proposed fix hands the names over through a new export in `internal/gateslot`, so it changes an interface and needs a fresh review.
