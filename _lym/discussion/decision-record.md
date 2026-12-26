## Goal

```markdown
`internal/loomcli/finalize_queue_bisect_test.go` runs the culprit leader through its fixer step on `spentFixerSeats`, declared in `finalize_queue_integration_test.go`. The type stands in for `internal/seatengine`, a module of this repository, which `PATTERN-test-stand-ins` bars. It came with `cf0119f0a`, two days after the rule (`6cd2546f7`), and its comment claimed a stated exception that the rule does not hold. The comment is corrected; the fake stands.

## The change

Either drive the fixer step through the real seat engine over an outside stand-in and recordings that already exist, or end the phase before the fixer starts and drop the fake. The phase must still hold that a culprit leader lands nothing, that its merge record names the chain base and that its failure record names the first chain commit. `finalize_queue_integration_test.go` uses the same fake as the default seats of its other phases.
```

## Scope

## Decisions

### Added after Discussion (answerer, 2026-12-26): No bug fixed: the change is test-only and removes a fake of the seat engine

Decision: The entry is labelled bug but fixes no bug in production code. It changes only tests in internal/loomcli, so the changed tests pass on the merge base by design. Of the two routes the Goal offers, take the second: end the culprit phase before the fixer starts and drop spentFixerSeats, in both files that use it. The phase still holds that a culprit leader lands nothing, that its merge record names the chain base and that its failure record names the first chain commit.

Rationale: The record's Goal asks to remove a stand-in that PATTERN-test-stand-ins bars, and states no production fault. The bug label's red-first gate would refuse that test-only change. The Goal expressly allows ending the phase before the fixer starts. The cost is that this phase no longer shows a culprit leader going on to its fixer. It rests on: decision-record.md, ## Goal, line 4 ("The type stands in for `internal/seatengine` ... The comment is corrected; the fake stands.") and line 8 ("or end the phase before the fixer starts and drop the fake. The phase must still hold that a culprit leader lands nothing, that its merge record names the chain base and that its failure record names the first chain commit.").

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - dropped-fixer-assertion-no-measured-cause (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-9ec357 -->
- Ruled by arbiter on 2026-12-26, on finding F1, at round 1 at Code-Bouncer of run bisect-test-fixer-fake: Keep the removal and accept the trailer's worded reason in place of a measured cause: the record asks for the removal and accepts the lost fixer hand-off, and the count read was the deleted fake's own field.
<!-- /lym:ruling arbiter-r1-9ec357 -->
