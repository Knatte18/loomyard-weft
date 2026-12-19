# Gate fixer reply

## Fixed

- `uses-later-target/2-tier-share-rules`: removed `internal/gatecli#TestGateTest_ScopeFlows` from card 2's Uses.
  Card 2 does not edit it, and its Intent still says the dotnet `diff_only` step stays whole.
- `create-already-exists/11-gatecli-deletions`: moved `.scratch/test-redundancy-test-cut-gate-report.md` from Create to Edit, since the plan-time run already wrote it.
- `doc-go-unlisted/1-gatecli-rig`: added `internal/gatecli/doc.go` to card 1's Uses.
- `doc-go-unlisted/12-reportengine-rig`: added `internal/reportengine/doc.go` to card 12's Uses.

## Left

- `create-already-exists/2-tier-share-rules` (blocking): `internal/gatecore/scope.go` already declares `type TierShare struct`, so card 2's `type TierShare int` cannot compile.
  The fix needs a new name for the outcome type, its constants and probably `TierShareFacts`, `DecideTierShare` and `TestDecideTierShare`,
  and neither the plan nor the card names one; I found none elsewhere under `_lym` outside `plan` and `kept`.
  A possible choice is `FilteredShare`: `FilteredShareFacts`, `FilteredShareKept`, `FilteredShareEmpty`, `FilteredShareNoTest`,
  `FilteredShareNoTestEmpty`, `DecideFilteredShare`, `TestDecideFilteredShare`.
  A rename of the test also reaches `00-overview.md`'s "test counts only fall" decision and card 2's baseline-raise reason.

## Other

- The informational `create-new-unit` findings on card 1 need no change.
- `lym loom validate-plan --lens-review` reports no lens review finding.
  Its caller-uncovered check got no gate slot and fell back to an import-path scan.
