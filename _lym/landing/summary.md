# Bound the object cache and heap headroom of waiting processes

Some long-lived lym processes, such as a waiting `loom step`, held hundreds of MB while doing nothing but wait.
A process that reads git objects in process keeps one go-git object store per common git directory, shared by its handles.
That store used go-git's default object cache, which keeps up to 96 MiB of decoded object content and never empties it.
Go's collector also lets the heap grow to about twice what stays live.
A process that had walked trees or history once could therefore hold that memory for the rest of its life.

## What changes

The object cache is bounded to 16 MiB of object content.
After each read that looks up an object, the store schedules a release 30 seconds out, and each later such read restarts that wait.
A read of a ref or of the config fills no cache and restarts nothing, so a waiter that polls a ref does not hold the release off.
When the release fires, the store clears its cache and calls `debug.FreeOSMemory`, which returns the freed pages to the operating system.
A read after the release decodes its objects again and is otherwise unchanged.

Some waiting commands and daemons also lower the collector's heap growth target from Go's default of 100% to 50%.
`clihelp.WaitingProcessAnnotation` marks them, and an unmarked command keeps the default even if it blocks.
A target set in `GOGC` stands.

The standalone-repository flow in `internal/gitrepo/gogit_test.go` checks the release on a fake clock:
a read caches its commit, the commit is gone from the cache once the idle period passes despite a ref read in between,
and a later read still resolves it.

## Design decisions

- The idle release is one `time.AfterFunc` timer per store, not a polling loop.
  A process that looks up no object starts no timer.
- The release keeps the pack index, since rebuilding it costs seconds of CPU on a large repository.
- `debug.FreeOSMemory` runs only after a release, so its full collection runs at most once per idle period of each store.

## Measured before the change

Anonymous memory (`/proc/<pid>/smaps_rollup`) of lym processes on one machine with eleven runs in flight, from the installed binary:

| Process kind | Anonymous memory |
|---|---|
| `loom step` waiting on an agent session | 167–227 MB each; one was at 43 MB |
| `beam dobby` | 264 MB |
| `loom pusher` for the board worktree | 299 MB |
| `loom step --until-stop` (waiter and detached keeper) | 12–15 MB each |
| `loom drive`, `loom checklist` | 12–13 MB each |
| `creel hook-wait` | 9 MB |

The other pushers held 89–133 MB of RSS.
One waiting `loom step` held a 216 MB heap arena, while its transcript was 0.56 MB and the repository's pack indexes 3.7 MB.
That the object cache and the collector's headroom over it filled the heap is inferred from those sizes.

## To check

- The aim is a few MB for a process that only waits and tens of MB for all of one run's processes.
  Nothing shows the change reaches it: there are no figures taken with the change, for any process kind or for one run.
  Once it is installed, measure a waiting `loom step`, the dobby and the pusher again and compare with the table above.
- No heap profile was taken of any long-lived process kind, so what each keeps live is not established.
  The long-lived `gate` processes and the total for one run were not measured even before the change.
- Processes that only wait for another are still kept alive:
  `loom drive`, and the `--until-stop` waiter and its detached keeper (`internal/loomcli/drivewiring.go`, `internal/shedverbs/step.go`).
  Folding those waits into fewer processes is not part of this change.
- No verb loads less than it did.
  `loom checklist` and `creel hook-wait` get only the lower growth target.

## Merge danger

**Door:** two-way
**Blast radius:** cli
