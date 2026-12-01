# Have a dobby tick read again only the runs that changed

A dobby woke on every watched file change and on every exit of a pass it spawned.
Each such tick listed and judged every run again: per run, its records and act inputs with their git reads,
a pusher start check and a code-tip settle.
On a busy hub that came to bursts of about 1.2 CPU-seconds every 7 seconds.

## What changes

- **The watch says which run changed.**
  Each watched directory now carries the run it belongs to: a run's own status directory in the prime and its pair's child status directory name that run.
  `board.json`, the pause records, the runs directory and the hibernate request's directory name no run, so a change there may touch every run.
  The watch keeps what changed until the loop takes it (`dobbyengine.WatchChanges`, through the new second result of `Deps.Watch`).
- **A tick reads again only what changed.**
  A new seam, `Deps.RunsOf`, lists only the named runs.
  A tick that is not a probe tick reads through it only the runs a watch change or a pass exit named,
  and keeps the last listing's view of every other run.
  A probe tick still reads every run, as does a tick that owes every run a full pass,
  a tick after a change that may touch every run, and a tick after one that failed to list or held its scheduling.
  A nil `RunsOf`, and a watch with no change report, keep the old behaviour of a full listing on every tick.
- **One board reading per listing.**
  Reading a run's records read `board.json` twice per run, once for the entry and once for the owners,
  and resolved its parent without the dobby's cache.
  `pairteardown.RunListing` reads the board's entries, the owners and this machine's name once per listing,
  and takes the caller's parent cache.
  `battencli.DobbyRuns`, and so the overview's view of a dobby too, reads every run through one listing.
  `battencli.DobbyRunsOf` builds the views of named runs only, for the new seam.

## Design decisions

- An unchanged run's view can be up to one probe interval old on a tick that does not read it.
  Only inputs no watch sees can make it so, such as a ref a fetch moved, a lock another process took, or a pause that expires.
  Those already waited for a probe tick or an unrelated wake before this change.
  A run with a pass in flight, or one whose pass exited, is planned from a fresh view, as before.
- The cost was not profiled first: the process has no CPU profile hook, and the narrowing removes the re-judging of unchanged runs whatever the split between git reads, repository opens and board decoding.
- Repository handles are not shared across a tick's reads.
  The reads a narrowed tick still makes per unchanged run are none,
  and the code-tip and head-contains reads already answer from memos keyed on ref tips.
  A handle cache across the fabric read functions would change handle lifetimes for every caller, so it is left for a measured follow-up.

## Tests

- `TestDrivePasses_ReadsAgainOnlyTheRunsThatChanged` pins which runs a tick reads again:
  a change naming one run, a change that may touch every run, a probe tick, a tick with no change, a named run that left,
  a pass exit, and a full listing after a failed one.
- `TestOpenDobbyWatch_ReportsTheRunsThatChanged` drives the watch over real directories.
- The pair-anchor test of the watched directories now checks which run each directory names.
- `TestRunListing_ReadsEveryRunAgainstItsFirstBoltReading` pins the listing's one owners reading and that it reads what `ReadRun` reads.
- Test-isolation fixes the verification of this change needed, each in its own commit, in `internal/gatecli`'s farm tests:
  - The inner gate calls clear every `LYM_` variable the test process inherited, so the environment running the tests steers none of them.
  - `TestFarmRunMatchesLocal/PrebuiltCarriesTheCallersIdentity` prints the inner call's output when its run misses the farm.
    That output showed the call could start before the farm had connected to the listener,
    so the subtest now waits for the connection before its call.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
