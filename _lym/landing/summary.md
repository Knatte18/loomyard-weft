# Bound gitrepo's object cache and release it when a store sits idle

Every process that reads git objects in process shares one go-git object store per common git directory.
That store used go-git's default object cache, which keeps up to 96 MiB of decoded object content and never empties it.
Go's collector also lets the heap grow to about twice what stays live.
A long-lived process that had walked trees or history once therefore kept about 200 MiB of anonymous memory for the rest of its life,
including while it did nothing but wait.

This change bounds the cache to 16 MiB of object content.
After each read the store schedules a release 30 seconds out, and each later read restarts that wait.
When the release fires, the store clears its cache and calls `debug.FreeOSMemory`, so the freed pages go back to the operating system.
The pack index stays, since rebuilding it costs seconds of CPU on a large repository.
A read after the release decodes its objects again and is otherwise unchanged.

The standalone-repository flow in `internal/gitrepo/gogit_test.go` checks the release on a fake clock:
a read caches its commit, the commit is gone from the cache once the idle period passes, and a later read still resolves it.

## Measured before the change

Anonymous memory (`/proc/<pid>/smaps_rollup`) of the lym processes on one machine with eleven runs in flight, from the installed binary:

| Process kind | Anonymous memory |
|---|---|
| `loom step` waiting on an agent session | 167–227 MB each; one was at 43 MB |
| `beam dobby` | 264 MB |
| `loom pusher` | 299 MB for the board worktree; the others 89–133 MB RSS |
| `loom step --until-stop` (keeper and detached waiter) | 12–15 MB each |
| `loom drive`, `loom checklist` | 12–13 MB each |
| `creel hook-wait` | 9 MB |

One waiting `loom step` held a 216 MB heap arena.
Its transcript was 0.56 MB and the repository's pack indexes 3.7 MB, which leaves the object cache and the collector's headroom over it as what filled the heap.
Each of these processes also maps about 40 MB of the binary as shared file pages.
That memory is counted in RSS but not in the anonymous figures.

## Design decisions

- The idle release is one timer per store that each read resets: a `time.AfterFunc`, not a polling loop.
  A process that never reads git starts no timer.
- The release clears the object cache and keeps the pack index.
  Dropping the index too would free a few MB more, but each wake of a waiting process would then pay a full index decode.
- `debug.FreeOSMemory` runs only after a release, so its full collection runs at most once per idle period of each store.

## Not covered

- After figures: the processes measured above all run the installed binary.
  Once this change is installed, measure the anonymous memory of a waiting `loom step`, the dobby and the pusher again and compare it with the table above.
  The target is a few tens of MB each.
- The processes each run keeps alive only to wait (`loom drive`, the `--until-stop` keeper and its detached waiter) still hold 12–15 MB each.
  That is close to what this binary needs just to start.
  Shrinking it means folding those waits into fewer processes, and this change does not do that.
- `loom checklist` and `creel hook-wait` are unchanged.
  No measurement here shows what they hold beyond the runtime's start-up floor.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
