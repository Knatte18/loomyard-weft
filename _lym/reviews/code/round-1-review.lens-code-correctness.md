```yaml
lens: code-correctness
outcome: reported
```

Task: correctness review of the functions and branches this diff adds or changes.

**Functions and branches, with the case I ran for each**

- `refuseLocalWriteBeforeSeedChild` (`internal/configcli/configcli.go:355`):
  - **`dirs.board == ""`** (a worktree of no hub): returns nil and the write goes ahead. Correct.
  - **`ReadTasks` with no `board.json`**: it returns an empty list, the index is -1, and the write passes. Correct.
  - **`ReadTasks` failing** (corrupt `board.json` or lock failure): it returns an error with no way forward. Every local write in every worktree of the hub is then refused, including the prime and runs well past Seed-Child. Finding F1 below.
  - **No entry for `WorktreeName`** (the prime, or a worktree with no board entry): passes. Correct.
  - **Slug against worktree name**: a task worktree is `fabricengine.WorktreePath(prime, slug)`, which is `HubPath/slug` (`internal/battencli/wire.go:208`, `internal/lymcwd/lymcwd.go:58`). So matching on slug is right, and `ShortName` plays no part. Correct.
  - **Status nil, `"done"`, or a word set by hand**: `RunStatusProducer` returns `running` = false, so the write passes. Correct.
  - **Status `"starting · Worktree-Create"`**: written by the claim in `internal/battencli/owner.go:228` before the worktree exists. Refused. Correct.
  - **Moving from Worktree-Create to Seed-Child**: `persist(next=Seed-Child, running)` calls `CommitStatus` after the status-file write and before Seed-Child's `Call` runs on the next step (`internal/shedengine/run.go:994-997`, `internal/battencli/commitstatus.go:257-264`). The board therefore names Seed-Child before the row does any work. Refused. Correct.
  - **Seed-Child Stuck, paused or halted**: `TransitionState` gives `halted` or `paused`, and the producer half stays Seed-Child. Refused. Correct.
  - **Seed-Child Done**: the same persist names `on_done: Open-Window`, so the board shows `· Open-Window` and the write passes, even when Open-Window's entry gate is closed. Correct.
  - **Goto or send-back to Worktree-Create or Seed-Child**: the persist names that row, the board write follows, and the write is refused. Correct.
  - **The seam's `SetBoardStatus` failing at the Seed-Child to Open-Window step**: the failure is only logged as a warning (`internal/battencli/commitstatus.go:262`), so the board stays at `· Seed-Child`. Local writes are refused after Seed-Child is Done, and the text "retry once the Seed-Child row is Done" is then false. Finding F2 below. It fails safe: nothing is lost, and the next pre-run-row transition or the inner run's own status write clears it.
- **`editOne` local branch** (`configcli.go:158`): the guard runs before `editLocal` takes its snapshot or opens the editor, so a refused edit creates no file. Correct.
- **`setModule` local branch** (`configcli.go:276`): `refuseUncountedSet` runs first, then this guard, then `setLocal`. A refused set leaves the file untouched, and the test asserts the bytes are unchanged. Correct.
- **Test loop** (`configcli_integration_test.go:107-134`): `SetRunStatus` writes each new status. The Open-Window row expects exit 0 and checks for `writer: opus`. The two refusal rows check the error text and that the file bytes are unchanged. Correct as written.

**Findings**

- **F1 — LOW, design.** `internal/configcli/configcli.go:359-362`: a board that cannot be read refuses every local-layer write in every worktree of the hub, not only task worktrees in a run's first rows, and the refusal names no way forward. Evidence: `refuseLocalWriteBeforeSeedChild` returns the `ReadTasks` error unconditionally (`configcli.go:360-361`), and `ReadTasks` fails on any load error (`internal/boardengine/parentbeam.go:43-48`). The other board read on this path, `refreshBoardAfterWrite` (`configcli.go:925-933`), only logs a warning when it fails.
- **F2 — LOW, design.** `internal/configcli/configcli.go:367-372`: when the batten seam's board-status write fails at the Seed-Child to Open-Window step, the entry keeps `· Seed-Child`. Writes are then refused after the row is Done, and the refusal says something untrue ("retry once the Seed-Child row is Done"). Evidence: `internal/battencli/commitstatus.go:261-263` logs the failure and goes on. It fails safe, with no data loss, and clears at the next pre-run-row transition or the inner run's own status write.

Tool calls:
1. Grep of `ShortName`, `WorktreeName` and the task worktree path helpers: my context did not show how a task worktree's name relates to its slug.
2. Read of `internal/battencli/wire.go:200-225` and `internal/lymcwd/lymcwd.go:45-60`: to confirm a task worktree is `HubPath/slug`, which the slug match relies on.

I created no throwaway repositories.
