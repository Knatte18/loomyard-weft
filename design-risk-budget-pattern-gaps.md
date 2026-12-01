# Risk budget code meets the segment, key-name and refusal patterns

`risk-budget-pattern-gaps` · Note · bug, loom, gate

Depends on: [`risk-tier-by-paths`](design-risk-tier-by-paths.md)

## Seen (2026-12-01)

`risk-tier-by-paths`'s Code-Review round 2 reached the hard cap and was accepted with three BLOCKING findings open, all in the risk budget code it added:

- F16: `wireLanding` repeats the literal segment name `"Code-Review"` (`internal/loomcli/sharedbootstrap.go`, beside `loomSegmentPerches` in `internal/loomcli/wiring.go`), against PATTERN-code-conventions.
- F17: two messages in `internal/loomcli/riskbudget.go` spell `gate.risk` and `loom.code.hard_max_bounces` as Go literals, against PATTERN-config-key-names.
- F18: the invalid-budget refusal and the former-recipe-name refusal of `withRiskBudget` have no test asserting their message, against PATTERN-refusal-way-forward.

## Idea

- Name the segment once as `codeReviewSegment` in package `loomcli` and use it at both sites.
- Add `gateslot.RiskKey` and `RiskKeyName`, and render both keys through the key-name helpers.
- Add the two refusal checks to `TestWithRiskBudget_FollowsTheTaskChange`.

The round 2 review at `risk-tier-by-paths`'s `_lym/reviews/code/round-2-review.md` gave each fix in full; this note keeps its gist, since that file goes with the worktree.
