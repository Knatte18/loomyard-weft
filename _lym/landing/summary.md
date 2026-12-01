# Risk rank lays every loom.code key of its run profile

A hub's `gate.risk` ranks a change by the paths it touches and names a run profile for that rank.
The run took only `loom.code.max_bounces` and `loom.code.hard_max_bounces` from that profile's block for its recipe.
The block's other Code-Review keys, such as `reviewer_model` and `reviewer_fan`, were dropped,
so a low-risk change still ran the full reviewer model and fan.

## What changes

- `loomengine.ApplyCodeProfile` replaces `ApplyCodeBudget` and lives in the new `internal/loomengine/codeprofile.go`.
  It lays every key the block holds under `loom.code` over the run's config.
  The bounce budget keeps its old rules: a null soft cap replaces the run's, and a null hard cap keeps it.
  Every other key is decoded into `CodeConfig` with unknown fields refused,
  so a typo in a profile fails instead of being silently ignored.
- The laid values are checked as the loom config load checks them:
  value shape, model-spec grammar of the model, judge and seed keys, and fan names against `lenses.yaml`.
  Each error starts with the key's path in the block, so the caller's `config key profiles.<name>.<recipe>.<path>` message stays as it was.
- `withRiskBudget` in `internal/loomcli/riskbudget.go` passes the config dirs to the new function.
  Its doc comment, log messages, the `loomcli` package doc's Risk budget section,
  the `gate.risk` comment in `internal/gateslot/template.yaml` and the `gateslot` profile key comments now say the run takes the profile's Code-Review settings, not only its budget.
- `TestApplyCodeProfile` (the renamed `TestApplyCodeBudget`) gains a row in which the block's `reviewer_model` and `reviewer_fan` replace the layered ones.

## Design decisions

- The literal `"Code-Review"` segment name in `wireLanding` and the Go-literal key names in the risk budget messages were already fixed on the base:
  `codeReviewSegment` names the segment in both places, and `gateslot.RiskKeyName` renders `gate.risk`.
  This change adds nothing for them.
- Only the `loom.code` area is laid.
  Other modules' keys in the block still apply only when the profile is the task's own run profile.
- No message test per refusal is added: tests no longer cover every refusal corner one by one.

## Merge danger

**Door:** two-way
**Blast radius:** loom
