---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1 (`ae0553b89`): `internal/boardengine/doc.go` no longer carries the sentence on the dobby keeping one run of the project going.
- F2 and F4 (`ac233dca5`, one commit since both change `internal/dobbyengine/starts.go`):
  - `startReady` declares `tried`, skips a slug already tried, and marks a task just before `startFirstPass`.
    A candidate skipped for a run going, a pause or a backoff is never marked, so it is still weighed at its queue place.
  - `noticeDryLanes` counts a project dry on `!d.startableIn(tasks, project)` alone and drops its `projectOf` parameter.
    The notice text, the `noticeDryLanes` doc comment, `internal/dobbyengine/doc.go` and `docs/overview.md` now say a run going does not hold the notice back.
  - `passFake` gained a `failSpawn` slug set so a test can fail a spawn.
  - New `TestStartReady_FastLaneSpawnRefused` pins one spawn attempt for a lane task whose spawn fails, at `maxRuns` 3 so the retry is reachable.
  - `TestStartReady_DryFastLane` re-arms through a paused startable task of p1, wants a second notice, then wants a third while p1's only task runs.
  - Red-checked through `lym gate test --tier tier0`:
    with `|| tried[task.Slug]` removed, `TestStartReady_FastLaneSpawnRefused` failed with `first passes = [l1 a l1]; want [l1 a]`.
    With `!d.projectRunGoing(...)` restored in `noticeDryLanes`, `TestStartReady_DryFastLane` failed at the third-notice step with two notices posted.
    Both breaks were restored, and the dobbyengine and boardengine packages pass.
- F3 (`730717316`): `plugins/ly/skills/board/SKILL.md` names the `lane` field in the `project` bullet, and the queue-order line says a fast-lane project with no run going starts its ready tasks ahead of the queue, after an open front task and never past `beam.max_runs`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
