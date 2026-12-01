---
round: 2
focus:
  - "Check whether every path list that reaches `RiskOf` is a worktree-relative slash path: `internal/loomcli/riskbudget.go` `withRiskBudget` (paths from `fabricengine.ChangedPaths` or `ChangedPathsBothSides`) and `internal/gatecli/scope.go` `highRiskChange`. Settle the case of a hub whose anchor or gate `root` is a subdirectory of the repository, where repository-root-relative git output may fail to match `gate.risk.high_paths` patterns."
  - "Settle whether `wire` in `internal/loomcli/wiring.go` runs again between Code-Review rounds of one run, by reading `internal/sheddriver/drive.go` and `internal/loomcli/arm.go` `armAt`. Then check that the claim in `internal/loomcli/doc.go`, `internal/runprofile/doc.go`, the `withRiskBudget` doc comment and `_lym/landing/summary.md` that a commit made during the run sets the budget of the following rounds is true or reworded."
  - "Check that every reader of the Code-Review budget and hard cap lays the same risk overlay as `wire`: `codeBudgetZero` in `internal/loomcli/landingdeps.go` and `perchHardCap` in `internal/loomcli/circling.go` each load `loom.yaml` themselves. Settle whether they and the shed segment settings give one value for the same run."
---

Round 1 left the subdirectory-anchor case and the driver re-wire question unsettled; the first two entries carry them.
