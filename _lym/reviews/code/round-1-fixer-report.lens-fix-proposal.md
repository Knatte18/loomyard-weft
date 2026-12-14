```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out as proposed.

**MEDIUM: F8, "waits" is shown for halts that are not waits** (`internal/hubview/inbox.go` `haltDetail` and `haltKind`; `docs/hub-view.md` "Halts others settle"; `_lym/landing/summary.md`)

The proposal assumes an empty class means a wait by design. After the fix, an empty class also covers blocked halts that need someone to act:
- **Batten-level halts.** `readHalt` reads only `records.Child`. A batten halt at Worktree-Create has no child, so the history is empty. A Land halt over a done child has a newest entry with no facts. Both show `waits at <child row or batten row>` with no chase time, although batten records its own facts on batten's record (`internal/battencli/drive.go:391`).
- **Unrecorded halts.** These are a blocked halt the driver has not yet handed back, one whose driver died first, and a precondition-unmet halt with no entry. Facts are written only by `recordHalt` (`internal/sheddriver/stopidentity.go`).

Before the fix these were read as `unnamed`, held, with a chase time. They now read `waits at …`, which is false for a blocked run. `haltKind`'s comment ("a halt that records no class, such as a wait by design") does not separate the two. The child's state does: `awaiting` versus `blocked` is available in `readHalt`.

**MEDIUM: F7, the stale-facts case survives at the same row** (`internal/viewcli/runs.go` `readHalt` and its comment)

Take a row that halted Stuck, so the driver recorded facts on its entry. The run is resumed and `Restore` refuses. `restoreUnderRunLock` (`internal/shedengine/run.go:624-645`) persists `blocked` at the same row with the history unchanged. The newest entry then has `Producer == CurrentProducer` and a non-empty `Halt`, so the old class, halt count, cause and time are shown.

The new comment says a halt "that left no entry, has an empty class", which the code does not hold in this case. The finding's premise is closed only when the earlier verdict was at another row or recorded no facts.

**LOW: F14, two hubs of one shortname cannot be told apart in the two-row tile** (`internal/hubview/templates/hubs.html`)

With the path paragraph left out, two clones that read the same shortname render identical `<h3>` lines, such as the two `one` hubs in `TestListHubs`. The same applies to a hub whose `RunsCause` text does not name its path. The header's hub picker shows paths for duplicate shortnames (`hubLinks` in `pages.go`), but the compact tile does not.

I built no breaking case for F3, F4, F5, F9, F10, F11, F12 or F13. For F12, orch sessions are shuttle runs (`internal/orchcli/cli.go:304`), so the prime read does reach them.

I created no throwaway repositories.

Tool calls:
- One `grep` over `internal/orchcli` and `internal/shuttleengine/rundir.go`, to check whether orch sessions are shuttle runs under the prime's run directory. My context did not show either.
