---
round: 1
ledger:
  - key: package-costs-measurement-missing
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: test-isolation-background-still-says-force-push
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: stageandcommit-doc-names-repo-precommit-hook
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: one-run-fetch-ignores-fetch-all
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gc-off-pairs-repeated-literal-in-initquietbare
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: pusher-cleanup-in-binary-test-untraced
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: blast-radius-omits-fabric
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings, all open.

- The goal's package_costs measurement was not made (`_lym/landing/summary.md`).
- `pattern/PATTERN-test-isolation.md` still says a template copy force-pushes.
- The `StageAndCommit` doc comment in `internal/gitrepo/gitrepo.go` names a repository pre-commit hook that lym's git never runs.
- `fetchesInOneRun` in `internal/gitrepo/pull.go` ignores `fetch.all`.
- `initQuietBare` repeats the gc-off pairs that `autoGCOffSettings` names. It is held at BLOCKING because it cites PATTERN-code-conventions.
- The pusher cleanup in `cmd/lym/main_integration_test.go` is not tied to any change in the diff.
- The change description's blast radius leaves out fabric.
