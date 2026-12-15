```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions.** The decision record is the answer key, and it has no `Added after Discussion` entries. The goal points come from the `## Idea` section of the board entry:
- **G1:** every board write commits the paths it rendered under its own write lock, as `writePushed` does through `CommitWritten`.
- **G2:** the pusher only pushes.
- **G3:** `PullThenCommitWritten` commits leftover render files under the lock it holds instead of refusing.
- **G4:** Bolt never holds uncommitted renders that a later write trips on.

**Per change:**
- **C1 → G1, G4.** In `internal/boardengine/board.go`: `commitBoardFiles`, its call in `boardCriticalSectionRollingBack` under `!b.skipGit`, the `boardWriteCommitMessage` constant, and the doc comments on `Board` and the write section.
- **C2 → G3, G4.** The `BoltPullRule` leftover step in `internal/fabriccore/boltpull.go`, with `FieldBoltLeftover`, the `Leftover*` facts, `BoltLeftoverCommitMessage` and the verdict's error for a failed commit. In `internal/fabricengine/bolt.go`, the `FieldBoltLeftover` reader, `claimedUncommitted`, and the doc comments on `PullThenCommitWritten` and `Pull`.
- **C3 → forced by C2.** The commit doc for `StoreBolt` in `internal/fabriccore/action.go` and the `runCommit` case for `StoreBolt` in `internal/fabricengine/runners.go`. C2 emits an `ActionCommit` of `StoreBolt`, and these carry it out.
- **C4 → forced by C1.** `Bolt.UncommittedFiles` in `internal/fabricengine/bolt.go`, which `commitBoardFiles` calls.
- **C5 → forced by C1 and C2.** The concurrency and sync text in `internal/boardengine/doc.go`, which the two changes would otherwise leave stale.
- **C6 → forced by C1 and C2.** `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin` with its helper `uncommittedBoardFiles`, and the new rows in `TestBoltAndHubPullFlows`.

**Per decision:**
- **G1:** C1 and C4.
- **G2:** no change builds it.
- **G3:** C2 and C3.
- **G4:** C1 and C2.

**Findings**

1. **MEDIUM, class `scope`.** Location: `internal/boardengine/sync.go` (`PusherSync` → `syncBoard` → `commitDirty`), and the `internal/boardengine/doc.go` hunk at the old line 616.
   Summary: no change builds G2. The pusher still commits: `commitDirty` stages and commits everything as "board sync" under the write lock. The new doc.go text says so: "It also commits what other writers of the Bolt checkout left uncommitted."
   The change description argues the deviation under "The background pusher still commits." Its reason is that other writers start the pusher and rely on it to commit their files: `heddlecli/cli.go:189`, `cmd/lym/stencilseed.go:62`, `tendercli/deps.go:163` and `hubreconcile/walk.go:234`. My reading confirms those callers.
   Nothing in the record covers this departure: no `Pattern-Departure:` trailer, no ruling, no `Added after Discussion` entry. That makes it the writer's own departure from the amended entry.
   Evidence: decision record `## Idea`, first sentence; `sync.go` `commitDirty` (`bolt.Commit("board sync", …)`); `_lym/landing/summary.md` § Design decisions.
   Making the pusher only push would push the committing onto every other starter of the pusher, which goes beyond this entry. The sound outcome is a parent ruling to accept the departure or widen the scope, so the handler may want to class this `decision`.

I found no change that traces to no decision.

No tool calls were made, and I created no throwaway repository.
