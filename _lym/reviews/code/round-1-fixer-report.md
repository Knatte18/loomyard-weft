---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `releaseReplayedRaddleParts` (`internal/boardengine/raddlefile.go`) takes a `parent []Task` parameter, and `FabricReplay.Apply` (`internal/boardengine/replay.go`) passes `parentTasks`.
  The commit's before list is a `cloneTasks` copy of the commit with `Parked` cleared on each entry whose parent entry carries no park.
  A park the commit adds then counts as a standing park only when the parent held it.
  A part filed under a project parked in the parent still counts.
- The doc comments of `releaseReplayedRaddleParts` and `FabricReplay.Apply`, and `internal/boardengine/doc.go`, state the rule.
- Test: new `TestFabricReplay` row `AParkTheCommitAddsThatDoesNotLandReleasesNoDraftPart` (`internal/boardengine/replay_test.go`).
  The commit parks a draft part, origin gains another machine's hold so the commit is refused whole, and the store files the parts with `held_for_beam` under a beam project.
  The row expects both parts to stay draft with a zero `Released`.
- Red-check: with the clearing branch disabled (`if false && ...`), `lym gate test ./internal/boardengine -- -run 'TestFabricReplay$/AParkTheCommitAdds'` failed: `p1 status, released = <nil>, 2026-12-11 18:20:00 +0000 UTC; want draft and unreleased`.
  The branch was restored and the package's full gate run passed.
- Commits: the fix, a comment reword after `lym loom lint-comments` refused a wrapped line, and the `doc.go` edit from the self-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, `doc.go` still said the commit's entries alone put a part under a park. Fixed as proposed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
