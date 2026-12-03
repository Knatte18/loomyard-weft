## Goal

```markdown
## Seen (2026-12-03, landing gate of reed-button-and-broad-tests)

`internal/shuttleengine` `TestRun_Send_ConcurrentSendsTypeInSequence/a_send_beside_a_gated_re-prompt` failed, then passed on a second run of the same head.

## Idea

Find the timing the subtest depends on and make it deterministic.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): No bug fixed: the flake is the test's own race

Decision: The fix changes only internal/shuttleengine/run_test.go: the notice Send starts from inside the re-prompt's typing and the writer's second turn end is appended after it returns. No production code changes, and the red-first check does not apply.

Rationale: The refusal the test hit is gateHoldRefusal, correct product behaviour since 8a6906214; the only in-process concurrent caller, seatengine noticeSender.deliver, already retries ErrSessionBusy. The changed test passes on the merge base by design.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
