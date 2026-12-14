---
round: 1
ledger:
  - key: a1-missing-circling-and-goto-actions
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: second-action-while-child-runs
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: kept-outcomes-not-loaded-after-reexec
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: dev-mode-port-rule
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: tests-write-other-module-config
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: test-hand-writes-farm-machine-record
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: farm-panel-breaks-validate-layouts-test
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: stop-path-hangs-testrun-cleanup
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: session-env-names-incomplete
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: a3-form-single-finding-no-severity
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: dev-mode-serve-drops-dev-paths
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: farm-switch-flight-keys-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: test-config-children-leave-pushers
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: answer-check-admits-older-asks
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: owned-elsewhere-refusal-claim-too-wide
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: owned-elsewhere-reads-local-facts
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: closing-server-no-exit-on-reverted-binary
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: replaced-logs-info-every-wake
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: why-text-duplicated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: dobbyengine-doc-reader-list
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: fabriccli-doc-omits-move-wait
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-host-overrides-unreachable-guards
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dev-mode-403-not-swapped
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

# Cross-round narrative

Round 1 opened 23 keys, all still open: 8 BLOCKING, 5 MEDIUM, 10 LOW.

- **Action runner (card 7):** missing circling and goto actions, no server-side guard against a second child, kept outcomes never loaded after a re-exec, a stop path that hangs `TestRun`, plus smaller gaps in the env drop list, the A3 form, the answer check, the closing-server exit, log level and the why constant.
- **Dev mode (card 11):** port rule, dropped dev paths and an unshown 403.
- **Tests (overview, cards 8 and 9):** writes to another module's config and record files (PATTERN-test-stand-ins), a listed-panel assertion card 9 breaks, and detached pushers.
- **Smaller:** farm switch flight keys, runs owned elsewhere (card 10), package docs (cards 4 and 6) and unreachable guards (card 4).
