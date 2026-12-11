---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/raddlefile.go#releaseReplayedRaddleParts
    summary: The commit pass reads a park the commit itself added as a park that stood before, so when that park does not land (commit refused whole, or the park change lost or refused) the part reads as unparked and is released.
    fix: "In `releaseReplayedRaddleParts` (internal/boardengine/raddlefile.go), add a `parent []Task` parameter and pass `parentTasks` from `FabricReplay.Apply` (internal/boardengine/replay.go, the call after the store-file loop). Before the commit pass, build the commit's before list as a clone of `commit` (via `cloneTasks`) in which each entry's `Parked` is cleared unless the parent's entry of the same slug carries a non-empty `Parked`. Then a park counts on the commit side only when it stood in the board the commit started from. A part the commit files under a project parked in its parent still counts, which is the case the row `ADraftPartTheCommitFiledUnderAParkOriginLiftedIsReleased` pins. Add one `TestFabricReplay` row: the commit parks a draft part that the store files with `held_for_beam` set, whose project is a beam in origin, base and parent, and where the part is unparked; origin gains another machine's hold, so the commit is refused whole. Expect the part to stay draft with a zero `Released`. Unverified: that the row fails on the current code. Trace it once, with the hold fields the existing refused-whole rows use."
---

### [LOW] A park the commit added counts as a lifted park when it does not land

**Location:** `internal/boardengine/raddlefile.go#releaseReplayedRaddleParts`, called from `internal/boardengine/replay.go:614`

**Issue:** The commit pass hands `commitTasks`, the commit's after side, to `releaseUnparkedRaddleParts` as the before side. A part counts as lifted when it is parked in `loaded` and unparked in `after` (raddlefile.go:262–267). Suppose the commit adds a park to a filed draft part. If the hold check refuses the commit whole (replay.go:105–134), or merge reports the park change lost or refused, `after` keeps origin's unparked part. The pass then reads a lift that never happened, releases the part, stamps it and saves board.json. A commit refused whole should apply "none of its board.json change".

The only board state that reaches this is narrow. The part must be filed, unparked, never released and still draft on origin. That means a beam-held part whose project is already a beam, with `ReleaseRaddleParts` not yet run, since `held_for_beam` is still checked (raddlefile.go:277). The part released there is one the beam release would release anyway, but it is released against the commit's refused or lost park. So this is LOW, not the lens's MEDIUM.

## Rejected

- Root-Cause trailer missing: the board entry carries the `enhancement` label, so it asks for no bug fix and the rubric's trailer rule does not apply.
- Scope of the commit-side before list: the Goal's first sentence covers a filing and a park lift on different machines in either direction. Origin's entries alone never hold a part the commit files, so the commit pass serves the stated goal, and the commit message and change description state it.

## Focus departures

None. Every focus entry got a verdict:
- The release runs on every path, including a commit that is empty or refused whole. `store.tasks` is the saved board, and `run.applied` makes a release save and re-render.
- A slug cannot be released twice, since the second pass sees `Status` nil.
- The new `Released` guard leaves direct writes unchanged, since upsert never writes `released` onto a draft.
- An unreadable store only warns when a lift over a never-released draft is present, and `after` is untouched then.
- The doc.go edits match the code, and no stale wording about the gap is left.
- Both test rows reach the changed path and would fail without the fix, and `MkdirAll` loosens no row.
- The commit-side before list is in scope (see Rejected). F1 is the one defect it opens.
