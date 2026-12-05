---
round: 1
ledger:
  - key: local-acquire-failure-prints-second-json
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: drain-refusal-names-only-handshake-version
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: gate-farm-doc-new-slot-count-waits-for-next-start
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: no-test-pins-unnamed-slot-count-joins
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-slot-count-decision-contradicts-code
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merge-door-two-way-over-wire-format-change
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: voided-rerun-after-farm-refusal-files-budget-finding
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: refused-local-build-reported-as-failed-build
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: lymfarm-package-doc-names-only-version-drain
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-farm-doc-omits-local-budget-rerun
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised its findings in two areas.

The local budget re-run that follows a farm refusal (`rerunOnLocalSlots` in `internal/gatecli/farmroute.go`) mishandles a failed slot acquire and a refused build.
Whether a re-run voided on that path may still file a budget finding is a question for the run's parent.

The drain on another named slot count left the drain refusal text, `docs/gate-farm.md`, the `cmd/lymfarm` package doc and the change description behind.
The join subtest does not pin that a start naming no count joins, and the change description's merge door is questioned over the new `Handoff` field.

The review rejected a drain livelock between two starts, an incompatibility of the new `Handoff` field and a loosened drain-test assertion.
