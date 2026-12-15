---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: The proposed wording "retries a post that failed on the next tick" would have run the `doc.go` line past the line-length limit, so the line reads "retries a failed post next tick" instead.
---

## Changes

F3 and F6 are `decision`-class findings held by the parent, so this report leaves them out.

- F1, F2, F8 (commit `85d86d264`, then a gofmt follow-up):
  - `internal/stopclass/actions.go` gains `ActionVetIssue` (`vet-issue`), listed after `ActionIntakeByOrch`.
    Its row is operator at every level and closed to overrides, enforced by the intake role text.
  - `internal/stopclass/stopclass_test.go` gains its row.
  - `docs/overview.md` gains the rendered row and says the `[dobby intake]` line also goes out when a listing finds only issues that wait for vetting.
  - `role-intake.md` drops "at every autonomy level" and names the `vet-issue` row.
  - `orch-role.md` sends the orch to `role-intake.md` on a `[dobby intake]` line and when the operator says an issue is vetted.
  - `autonomy-kind-intake.md` and the board `SKILL.md` name the row, and the stencil names `role-intake.md` as the role text.
- F4, F5, F7:
  - `IntakeDeps` gains `RecordedIssues`, filled in `hubIntakeDeps` from a loaded board store.
  - `concludeIntake` leaves recorded issues out of the waiting list, for both the line and `State.Intake.Waiting`.
    A failed read ends the tick, as a failed `EntriesCreated` read does.
  - `listIntake` calls `reportWaiting` when the agent fails to start, and joins both errors.
  - `reportWaiting` records a `KindIntakeConclusion` event, and that kind's doc comment covers it.
  - `TestIntakeStep_UnderFull` gains an untrusted issue #7 that the board records by the conclusion tick.
    The line must not name it, and `State.Intake.Waiting` must not hold it.
  - Wrapped comments that the comment lint refused went into a follow-up commit.
- F9: `internal/dobbyengine/doc.go` now says "retries a failed post next tick".

Red-check: `TestIntakeStep_UnderFull` with the `slices.DeleteFunc` filter removed from `concludeIntake`, run through `lym gate test --tier 0`.
It ran and failed, since the line ended `#2, #7` where `#2` was wanted.
I restored the filter, and `git diff` was empty afterwards.
F5 and F7 add no test, because neither is a coverage gap in the review.

Each commit passed `lym gate test --guards` on the packages it changed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None reached me this round.
