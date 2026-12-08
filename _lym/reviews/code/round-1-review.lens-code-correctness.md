```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, run one concrete case and report the ones that go wrong.

**Per function or branch: the case I ran, and the result**

- `hubgeom.ParentOfRecorded` (`internal/hubgeom/parentof.go:54`):
  - No origin record: returns `(ParentBeam, false, nil)`. Correct.
  - A board read fails: returns `("", false, err)`. Correct.
  - Record found with an empty `ParentWorktree`: returns `("", true, nil)`. Correct.
  - Record names the main worktree by branch or by base name: returns `("", true, nil)`. Correct.
  - Record names a beam worktree: returns `(beam, true, nil)`. Correct.
  - The worktree listing fails: returns `("", false, err)`, and the caller caches nothing. Correct.
- `hubgeom.ParentOf`, now a wrapper: same answers as before for every caller. Correct.
- `DobbyParents.Of` (`internal/battencli/dobbyreads.go:63-81`):
  - A slug already in `known`: the cached answer comes back, and `boardDecided` is never consulted. Correct.
  - A slug in `boardDecided` only: the cached answer comes back. Correct.
  - An error from `ParentOfRecorded`: no cache write and the error is returned. Correct.
  - The member is board-decided `""` at tick start, and the beam's dobby makes the pair mid-tick: the prime keeps reading `""` for the rest of that tick. The next tick's `ForgetBoardAnswers` drops it, and the origin record then answers the beam and is kept for good. The effect stays inside one tick, and any refused pass it causes exits 82. Correct.
- `DobbyParents.ForgetBoardAnswers`: clears the board-decided answers under the mutex and leaves `known` alone. Correct.
- `TickStarts` wiring (`internal/beamcli/dobbydeps.go:483-488`): one shared `parents`, cleared before `drivePasses` in `tick` (`loop.go:822`). Correct.
- `DriveVerb` refusal branch (`internal/sheddriver/drive.go:599-604`):
  - `RefusalExit` 0: returns `output.Err`'s 1. Correct.
  - `RefusalExit` 82: prints the envelope and returns 82. Correct.
  - The loom lock leaves the field unset: still exits 1. Correct.
- `passExited` case `PassExitDriverLive`: sets `LastPassExit`, leaves count, error and notice untouched, owes no catch-up. Correct.
- `firstPassExited` with exit 82 and no status file (`internal/dobbyengine/starts.go:731-744`): falls to `default`, so `refusedStart` records it and notices the orch. This is the finding below.
- `driverSettles` (`internal/dobbyengine/runwatch.go:300`):
  - Lock held, state `failed`, not covered, no cancel: suppressed, and `Last`, `StatusSeen` and `ChildSeen` are left alone. When the lock frees, the reading (failed) differs from the kept running reading, so it is told. Correct.
  - The driver settles and the run returns to running at a later row: at `stops` level `watchStop` is false, so nothing is told. Correct.
  - Paused and covered under a held lock: told. Correct.
  - Cancel marker set: told. Correct.
  - State `running`: not suppressed, so child stops still go through `arbiterHoldsStop`. Correct.
  - The dobby's own pass hands back: the status write re-lists the run with the lock still held, so it is suppressed. The pass exit puts the slug in `exitsRead`, so the next `listRuns` re-probes the lock and finds it free, and the stop is told. Correct.
  - A hand pass from the orch hands back: `lockHeld` uses `lock.TryAcquireWriteLock`, a lock whose release writes no file. The kept listing therefore holds `DriverLockHeld=true` until the next probe-tick re-list (`passes.go:320`, `loop.go:733`). That matches the summary's "at most one probe interval". Correct as claimed.

**Findings**

1. LOW, class `design`, `internal/dobbyengine/starts.go:731-744`: a first pass refused by a live driver before that driver wrote the run's status file is not exempt.
   - The case: a live driver holds the run and no status file exists yet, so `claimed` is false and exit 82 falls to `default`.
   - The result: `refusedStart` records "battencli: a batten driver already drives this run" as a refused start with backoff, and `recordRefusal` notices the orch. That is against the entry's "never counts the live-driver refusal as a failure or mails the orch about it".
   - When it happens: only while the board changes between a dobby's read of a task's parent and its first pass, in the window between the other driver taking the lock and its first status write. That window is narrow.
   - Evidence: `internal/dobbyengine/starts.go:731` (`case exit.Code == PassExitCovered:` exempts only 78), `starts.go:740-744`, `starts.go:772-775`.
   - Fix: add `PassExitDriverLive` to the no-refusal case beside `PassExitCovered` in `firstPassExited`.

No other wrong result, swallowed error or inconsistent failure state found.

Tool calls:
- `sed` of `internal/dobbyengine/loop.go:715-760` and `grep` of `battencli` `lockHeld`: to check whether a released driver lock raises a watch event and how probe ticks bound a kept listing's stale `DriverLockHeld`. My context had neither the loop's probe scheduling nor the lock probe's implementation.

No throwaway repositories created.
