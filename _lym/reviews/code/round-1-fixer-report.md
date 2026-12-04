---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- F1 (`contracts/orchrole/role-autonomy.md`): the full-autonomy release pass now skips a note or draft task carrying `parked`.
  The paragraph on what full leaves waiting names a parked entry, and the project-release bullet says a project with a parked draft member waits.
  The self-check added a clause to the dependency-wait exception, so a note waiting on a parked entry stays a note.
  Commits `081d79951` and `199ddaea0`.
  The gate for `internal/orchengine`, which renders this file, passed.
- F3 (`internal/boardengine/replay_test.go`): added `withParked` and the `ParkOnlyTheCommitChangedLandsOnOrigin` row to `TestFabricReplay`.
  Red-checked: with the `parkedKey` row removed from `replayFields`, the row failed (`Apply().Empty = true; want false`); the row was restored.
  Commit `28a80269f`.
- F4 (`_lym/landing/summary.md`): the design bullet now says every local write is judged and a replayed release that meets a park lands as a field merge, held by dobby.
  `lym loom validate-description` passed.
  The file lies under `_lym`, so it is edited and not committed.
- F5 (`plugins/ly/skills/board/SKILL.md`): documents `parked`, `parked_by`, the operator-only write and the two row suffixes.
  Commit `337311464`.
- F6 (`internal/battencli/dobbyreading_test.go`): the released task's entry carries a `parked` reason and `TestDobbyTasks_ReadsDependenciesAndParent` asserts its view's `Parked`.
  Red-checked: with the `view.Parked` assignment in `dobbyreads.go` dropped, the test failed (`released Parked = ""`); the line was restored and `git diff` was empty.
  Commit `e01903dfc`.

The gate for `boardengine`, `battencli` and `orchengine` passed on the final tree.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW: F1's skip left the dependency-wait exception silent on a parked entry; fixed as proposed in commit `199ddaea0`.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
F2 is decision-class and went to the parent, so this report leaves it out.
