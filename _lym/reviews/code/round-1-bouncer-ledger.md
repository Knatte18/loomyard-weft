---
round: 1
ledger:
  - key: uncommitted-edit-during-run-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: removed-assertions-without-measured-cause
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: dead-wantshortage-field
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: boundary-comment-on-wrong-field
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: hand-numbered-constants-beside-iota
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round; five findings are open and one is gating.

- uncommitted-edit-during-run-untested (F1): the removed `TestGreenRunRecordPass` row for an uncommitted edit leaves the dirty-worktree read in `stillOnTree` (`internal/gatecli/green.go`) undriven. The proposed fix is one flow step in `TestGateTest_ScopeFlows`, unverified by a run.
- removed-assertions-without-measured-cause (F2): commits 494f7201b, 31acab23f, 6331fab31 and 291751248 drop assertions with no `Loosened-Check:` trailer or one naming no measurement. The plan's cards ask for the removals, so the run's parent decides.
- dead-wantshortage-field (F3): `internal/gatecli/farmroute_integration_linux_test.go`.
- boundary-comment-on-wrong-field (F4): `internal/gatecli/counters_test.go`.
- hand-numbered-constants-beside-iota (F5): `internal/gatecore/tiershare.go`.
