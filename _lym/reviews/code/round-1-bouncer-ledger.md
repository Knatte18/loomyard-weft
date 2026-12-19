---
round: 1
ledger:
  - key: goos-runtime-skips-replace-build-constraints
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: reedcli-tier0-tests-of-no-admitted-kind
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: reedcli-cli-test-stale-name-and-header
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: standin-inventory-names-deleted-test-files
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened four findings.

The gating one: the test fold moved OS-bound tests into unconstrained files that skip at run time on `runtime.GOOS`, in both `internal/reedengine` and `internal/reedcli`.
The plan's "Platforms" shared decision asks for those skips, but `PATTERN-test-speed` forbids them and wins.
Its fix changes how OS-bound tests are declared and overrides a plan decision, so it needs a fresh review.

The other three are local: leftover single-case tier0 tests in `internal/reedcli`, a stale test name and file header in `cli_test.go`, and deleted test file names still in `docs/research/no-fake-other-modules/shuttle-reed.md`.

The review reported no defect in the production extractions.
