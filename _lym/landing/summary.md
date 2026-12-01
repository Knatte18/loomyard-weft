# Make a dobby tick read only the runs that changed

## What changes

Every watched change used to make a dobby tick read every run again, and each read loaded `board.json` and opened go-git handles.
Those repeated reads are part of the dobby's per-tick CPU cost, which `docs/research/hub-services-cpu-profile.md` measures.
A tick now reads again only the runs whose status files changed or whose pass exited, and keeps the last listing's view of every other run.
A run listing also reads the board's entries, the owners and this machine's name once, not once per run.

- `beamcli` file watch: each watched directory now carries the run it belongs to.
  A run's directory and its pair's status directory name the run; the runs directory, `board.json`, the pause records and the hibernate request name none.
  `watchSet` records each event as a change of that run, or of every run for an unnamed directory, and `take` returns and clears what changed since its last call.
  `Deps.Watch` returns that `take` function beside the events channel.
- `dobbyengine` loop: `listRuns` replaces the direct `Deps.Runs` call in `drivePasses`.
  It lists every run on a probe tick, on a tick that owes every run a full pass, on a change that may touch every run, and when there is no kept listing to build on.
  Any other tick calls the new `Deps.RunsOf` with the named runs and merges the result into the kept listing.
  A nil `RunsOf` or a nil `take` function keeps the old behaviour of listing every run.
- `battencli`: `DobbyRuns` lists the run directories and hands them to the new `DobbyRunsOf`, which reads only the slugs it is given.
  `battenRunsWhere` takes the slugs instead of listing them.
- `pairteardown`: the new `RunListing` reads many runs as `ReadRun` does, against one reading of the board's entries, the owners and the machine name.
- `internal/dobbyengine/doc.go` and `internal/pairteardown/doc.go` describe the narrowed tick and `RunListing`.

## Design decisions

- A tick falls back to listing every run whenever the kept listing may be stale:
  after a tick that held its scheduling, after a listing that failed, and after a read that left out a run the last listing held.
  A change the watch does not see, such as a ref a fetch moved, reaches an unchanged run at the next probe tick.
- A pass exit counts as a change of its run, so the tick a finished pass wakes reads that run again.
- The watch records a change before it signals the loop, so the tick the signal wakes takes it.
- `envconfig.ReservedPrefix` is now exported, and the farm integration test's `callEnv` clears every `LYM_` variable the test process inherited so the session running the tests steers no call.
  That test also waits for the farm to connect before its first gate call and prints the gate output when the host check fails.

## To check by hand

- Reusing one go-git handle per listing is not built: `internal/pairteardown/runread.go` `NewRunListing` shares the board, owner and machine-name readings, but each fabric read still calls `gitrepo.New`.
  Building it means passing a handle into the reads the run reader makes (`taskBranchOnOrigin`, `childOnOrigin`, `parkedOnOrigin`, `codeTip`, `originParentHolds`, `localParentHolds`), and those `fabricengine` functions may change signature for every caller.
- No before and after figures for the narrowed tick are recorded: one run listing on a hub has not been measured for CPU-seconds and `git` process count, as `docs/research/hub-services-cpu-profile.md` measured it.
  The change therefore makes no claim of a measured saving.

## Merge danger

The loop's behaviour changes in `dobbyengine`; the `Deps.Watch` signature change reaches the `beamcli` wiring,
and `battencli` and `pairteardown` gain new entry points.

**Door:** two-way
**Blast radius:** dobbyengine
