```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions**

The record has no plan and no `Added after Discussion` entries. The goal points come from the board entry's `## Idea`:
- G1: when a start fails on the held-board-lock deferred push, the dobby runs the board sync itself.
- G2: the dobby retries the start on its next tick.
- G3: the dobby mails the orch only when the retry fails again.

**Changes and what they trace to**

- C1, the typed cause in `boardengine`, traces to G1. It adds `ErrPushDeferred` (`internal/boardengine/ownerset.go:39-43`), wraps it in `afterOwnerPush` (`ownerplan.go:255`), and adds doc lines (`ownerplan.go:245`, `boardengine/doc.go:574-575`) and the wrap assertion in `ownerplan_test.go:490-492`. The dobby can only tell this cause apart through a type the exit code can name.
- C2, the new pass exit code, traces to G1. It adds `PassExitBoardPushDeferred = 83` (`dobbyengine/geometry.go:23-27`), the new case in `passExitCode` (`battencli/drive.go:147-148`), the doc line (`drive.go:130`), the edited comment on `PassExitCatchUpRefused` (`geometry.go:17`), and the `TestPassExitCode` row with its doc (`owner_test.go`).
- C3, the `Deps.SyncBoard` seam and its hub wiring to `boardengine.SpawnSync`, traces to G1. The seam is at `dobbyengine/loop.go:180-183` and the wiring at `beamcli/dobbydeps.go:564`.
- C4, the dobby's answer, traces to G1, G2 and G3. It covers `syncBoardForStart`, the new `firstPassExited` case and its doc (`starts.go:721-722,753,792-826`), `StartState.BoardSynced` (`state.go:181-183`) and the `updateStart` emptiness check (`starts.go:889`).
  - Sync before the retry: G1.
  - `NextTry` set to zero, so the next tick starts the task again: G2.
  - A second exit of the same entry goes to `refusedStart` and its notice: G3.
- C5, a continue pass that exits 83, is forced by C2. It adds 83 to `passExited`'s no-failure set and the owed catch-up (`passes.go:313,604,633`). Without it, an exit that was 81 before C2 would fall to `default` and count as a failing pass.
- C6, the tests in `starts_test.go:416,435-459`, is forced by C4: the sync-and-retry flow, and the row with no `SyncBoard`.
- C7, the docs in `dobbyengine/doc.go:141-142,818-820`, is forced by C2 and C4. These are the package doc lines that list the start-exit handling and the exits that owe the catch-up.
- C8, commit 1e6467981, is forced by `PATTERN-file-length`.
  - `loop.go` was at 1000 lines at the base: 931 now, plus the 73 lines moved out, minus the 4 added. The seam's 4 lines pushed it past the cap, so the helpers moved verbatim to `worktreegone.go`. Diffing the two shows only the trailing `loop` comment differs.
  - `doc.go` sits at exactly 1000 lines, so the C7 additions needed the two comment merges at `doc.go:106` and `doc.go:811`.
  - `dobbydeps.go` is in the ratchet at 1303 (`cmd/lym/filelength_test.go:31`). The added wiring line needed one line saved, which merging the `durationFromCount` doc into one line provides.

**Decisions and the changes that build them**

- G1: C1, C2, C3 and C4.
- G2: C4.
- G3: C4.

**Findings**

None. Every change traces to a goal point or is an edit a traced change forces, and every goal point has a change that builds it.

Tool calls: none. Throwaway repositories created: none.
