---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The suffix reads \", and the tasks already started can still land\" instead of \", and its running tasks still land\": a halted run counts too, so \"running\" can be false, and a started run is never refused, so \"can still land\" holds. The method is `hasStartedTask`."
  - id: F3
    disposition: fixed-differently
    reason: "The line reads \"every age and any hours used on this page are as of then\" instead of \"the hours used\": the line stands on every board file, and many show no hours."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1: `goalStateText` in `internal/boardengine/goalview.go` adds `the budget of <slug>` for each approved project above with a used-up limit.
  `goalViewOf` and `goalStateText` take `Goals`, and the calls in `render.go`, `view.go` and `brieftask.go` pass it.
- F2 (fixed differently): a stopped goal with a task under it that has a run status adds that the started tasks can still land.
  `docs/overview.md` still holds.
- F3 (fixed differently): `renderedLine` in `internal/boardengine/render.go` now covers the hours used.
- F4: the header of `internal/boardengine/goal_test.go` and the comment of `stepProjectGoal` cover what their tests check.
- F5: the comment of `BriefTask.GoalMark` says what the field tells the reader.

No test was added or changed, so there was no red-check.
`lym gate test --guards ./internal/boardengine ./internal/boardcli ./internal/hubview` passed after the last code change.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, a halted run is called running (F2): fixed, as described under F2.
- fix-proposal, LOW, pages with no hours mention the hours used (F3): fixed, as described under F3.

## Disputed

## Deferred

## Handed to the parent

## Rulings
