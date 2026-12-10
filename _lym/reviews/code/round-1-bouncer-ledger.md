---
round: 1
ledger:
    - key: harden-sandbox-writes-prime-worktree-layer
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: bolt-beam-per-task-values-unchecked
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: prime-fold-unparsable-file-no-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: prime-fold-drops-held-account-rename
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: returned-prime-file-never-folded-after-stamp
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: test-fixtures-seed-prime-weft-config
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: prime-worktree-error-way-forward-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: dirs-built-outside-configdirs-lack-prime
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: design-wrong
    - key: reinterpret-doc-names-deleted-check
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: landed-fold-commit-logged-as-uncommitted
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: summary-names-run-decision
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
# Ledger narrative, round 1

This is the first round, so there is no prior ledger to carry forward. The review checked the move that makes the Bolt checkout P0 and removes the prime's worktree layer. It found two writers and checks that the change left behind. The harden sandbox's `commitSandboxConfig` still writes the prime's worktree layer, and `LoadConfig` still skips the per-task check for values that come from the Bolt default layer. Both are BLOCKING.

The other gating findings cluster around the prime fold in `internal/hubreconcile`:
- A file that does not parse leaves no way forward (primefold.go:168).
- A held account rename result is dropped (primefold.go:140).
- The stamp never goes stale for a prime file that comes back after this build stamped the hub (walk.go:99).

There is also a test-kit finding: `hubforge.SeedConfig` still seeds the prime's weft, and the diff added duplicate per-package helpers in webstercli and reedcli. It cites PATTERN-test-isolation, so I count it as gating.

The LOW findings are wording and edge-case items:
- A stale way-forward message.
- Dirs builders outside `ConfigDirs` that do not set Prime.
- A stale reinterpret doc sentence.
- A landed fold commit that is logged as uncommitted.
- The change description naming the run's decision.
