---
dispositions:
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

F20 is a `decision`-class finding held by the parent; it is neither fixed nor reported here.

## Changes

- F16, commit 5dd2c148f: `internal/loomcli/wiring.go` declares `codeReviewSegment`, and `loomSegmentPerches` and `wireLanding` use it.
  The test keeps its literal, as the review allows.
- F17 and F19, commit 9e6d04b51 (the two share `internal/gateslot/keynames.go`):
  - F17: `gateslot.RiskKey` and `RiskKeyName` render the Warn text in `riskbudget.go`.
    The hard-cap way forward renders its key through `loomengine.FullKeyName(reviewbudget.HardKey(...))`.
    The rendered text is unchanged.
  - F19: `lowRiskChange` in `internal/gatecli/scope.go` narrows a `--gate` key of scope `diff` to the changed packages when the change is low risk, and prints a stderr line.
    The reading of the change moved to `taskChangePaths`, shared with `highRiskChange`.
    `gateslot.RiskLowPathsKeyName` is new.
    The docs follow: `doc.go`, `template.yaml` and `docs/overview.md`.
    `TestGateTest_Scopes` has a row for it.
- F18, commit 452a672ca: `TestWithRiskBudget_FollowsTheTaskChange` reaches the invalid-budget and the former-recipe-name refusals and asserts their messages.
- F19 follow-up, commit 8a6d3fa2a: the `computeScope` comment names the high-risk widening and the low-risk narrowing (self-check finding, LOW).

## Gate repair

The gate refused three comments for a wrapped break or a line of 120 characters:
`internal/gatecli/doc.go` (the low-risk paragraph) and two comments in `internal/gatecli/scope.go` (`computeScope` and `lowRiskChange`).
Each now holds one sentence per line, none over 119 characters.
`lym gate test ./internal/gatecli` is green, and the repair is its own commit.

## Red-checks

- `TestGateTest_Scopes`, the new low-risk row: with `lowRiskChange` forced to false it failed.
- `TestWithRiskBudget_FollowsTheTaskChange`: with the two wrapping messages in `withRiskBudget` replaced by a bare `%w`, both new assertions failed.
- Each break was restored, and `git diff` was empty afterwards.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, the `computeScope` comment omitted the new narrowing: fixed as proposed (8a6d3fa2a).
- fix-consistency, LOW, `template.yaml:18` defines scope `diff` without the exception that line 58 now states: not changed; line 58 states the exception beside the risk keys.
- fix-consistency, LOW, `withGateScope` doc: the lens itself found it correct, so no change.
- fix-proposal: no findings.
- fix-affected-set, LOW, the same `computeScope` comment: merged with the fix-consistency finding above.
- fix-affected-set, LOW, `gateslot/doc.go` risk paragraph: the lens found it consistent, so no change.

## Disputed

None.

## Deferred

None.

## Rulings

None.
