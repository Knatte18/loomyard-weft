```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete case through the code.

**Per-function list**

- `listRuns`, full-read branch:
  - Ran nil `RunsOf`, nil `changed` (read as `All`), `probeDue`, `owesAll`, `!listingKept` (the first tick after start, a held tick, a failed tick) and `changes.All`.
  - Each calls `Runs`. A success sets `listingKept`; an error clears it.
  - Correct.
- `listRuns`, narrowed branch with no change and no exit:
  - `named` is empty, so it returns a clone of `listedRuns` and leaves `listingKept` true.
  - Correct.
- `listRuns`, narrowed branch where `RunsOf` fails:
  - It clears `listingKept` and returns the error.
  - `drivePasses` returns before `d.exitsRead = nil`, so the exits are kept.
  - The watch changes it took are lost, but the next tick reads every run, so nothing goes stale.
  - Correct.
- `listRuns`, narrowed branch where `RunsOf` succeeds but leaves out a named run that still exists (its records, seed, parent or status are unreadable, each with a Warn):
  - `mergeListing` drops the run and `listingKept` stays true.
  - **Not correct.** See finding 1.
- `listRuns`, narrowed branch where a named run has left (seed not found):
  - The run is dropped. Correct.
- `listRuns`, narrowed branch where a named run belongs to another dobby's worktree:
  - `battenRunsWhere`'s `keep` filters it out, and it was never in the kept listing. Correct.
- `mergeListing`:
  - kept = [a, b], named = [a], fresh = [a′]: gives [a′, b]. Correct.
  - fresh empty: gives [b]. Correct.
  - fresh holds a run c that kept lacks: c goes at the end. Correct, though the order differs from a full listing's.
- `tick`, held scheduling (`moving`, `adoptHolds`, `catchingUp`):
  - It clears `listingKept` and does not call `changed`, so changes pile up.
  - The next scheduling tick reads every run and takes them. Correct.
- `tick`, an error after `drivePasses`, such as from `tearDownLeftovers`:
  - The listing is valid and stays kept. Correct.
- `daemon.run`, a `Watch` error:
  - `d.changed` stays nil, which reads as `All`. Correct.
- `watchSet.forward`:
  - An empty slug sets `changedAll`; otherwise it adds the slug to `changedRuns`.
  - It records the change before sending the signal.
  - When the buffer is full and the signal is dropped, the change still sits in the set. Correct.
- `watchSet.take`:
  - Two slugs gives sorted `Slugs` and resets the set.
  - An empty set gives `{false, nil}`. Correct.
- `dobbyWatchDirs`:
  - A run whose `pairLocation` fails gets its batten directory watched under its slug; the pair directory is left out. Correct.
- `DobbyRuns` / `DobbyRunsOf`:
  - Empty slugs give an empty view list, though the pause record and board are still read.
  - A `shedrun.List` error is returned.
  - Correct.
- `battenRunsWhere` with caller-given slugs:
  - Unchanged apart from where the slugs come from. Correct.
- `dobbyParentRuns`, `HubSlots`:
  - Each now lists the slugs itself before calling `battenRunsWhere`; behaviour unchanged. Correct.
- `NewRunListing`, `board`:
  - A slug with no entry, or a missing board file, reads as not found, as `GetTask` does.
  - A board error is cached and wrapped as "read the board entry of &lt;slug&gt;" for every run.
  - It no longer loads `board.yaml`, which is laxer than before but not wrong. Correct.
- `NewRunListing`, `owners` / `identity`:
  - `sync.OnceValues` returns one reading, error included, to every `Read` of the listing.
  - A transient error fails every run of that listing, where before it failed one run. That is the same moment's reading, so correct.
  - It feeds finding 1 on a narrowed tick.
- `RunListing.Read`:
  - Delegates to `runReader.read`. Correct.
- `dobbydeps.go` `RunsOf` seam:
  - Calls `autonomy.level` for each run read and returns err unchanged. Correct.
- `callEnv` (gatecli test):
  - With `LYM_TEST_TIER` inherited, it sets `LYM_TEST_TIER=` before `extra`, so `extra` can still set it.
  - Inherited non-LYM variables pass through. Correct.

**Findings**

1. MEDIUM, design — `internal/dobbyengine/passes.go:315-327` (`listRuns` and `mergeListing`)
   - Summary: a named run whose narrowed read leaves it out stays out of every later listing until a probe tick or another write to its own status. `listingKept` stays true.
   - Evidence, `internal/battencli/dobbyreads.go`:
     - `battenRunsWhere` (around lines 93-127) skips a run whose seed, parent or status is unreadable, with a Warn.
     - `DobbyRunsOf` (around line 351) skips a run whose records or act inputs are unreadable.
   - Evidence, `internal/dobbyengine/passes.go`:
     - `mergeListing` (lines 337-359) drops every named run that fresh lacks.
     - `listRuns` leaves `listingKept` true, and no later non-probe tick names the slug again.
   - Consequences in the meantime:
     - `recordOwed` (passes.go:450-470) deletes the run's state-record entry.
     - `runWatch` (runwatch.go:116-120) and every other reader of `d.listedRuns` skip the run.
     - `triggerFor` gets no fresh view of it.
   - Before this change, the next wake of any kind listed it again.
   - Such a read follows a change of the run's own status, so it lands while a pass writes and commits. That is the likeliest moment for a transient read failure, such as a lock or a ref mid-update.
   - The `RunListing` change sharpens this: one cached owners or identity error leaves out every named run of that read.
   - Fix: when fresh lacks a named slug that the kept listing held, set `d.listingKept = false`, so the next tick reads every run. A run that really left is then dropped by a full listing, and a run that failed transiently comes back.

Tool calls:
1. `runwatch.go` 95-140, `loop.go` `awaitWake`, `notice_probe_s` grep: to see what an unlisted run loses in `runWatch` and how the loop coalesces watch wakes. The manifest held neither.
