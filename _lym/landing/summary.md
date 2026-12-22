# Drop idle pack indexes and release memory before long waits

Long-lived lym processes held 100–330 MiB of anonymous memory while they waited.
Most of what a waiting `loom step`, the dobby and the board worktree pusher keep live is the decoded go-git pack index of each repository they read.
`internal/gitrepo` kept that index for the life of the process and dropped only the object cache when idle.
The index holds about 30 bytes per packed object, measured below.
The records repository the dobby, the pushers and the steps read has 1.34M packed objects, so its index alone keeps about 40 MiB live.
go-git's offset-to-name map, built on the first read through a delta, comes on top of that,
and the collector's growth target of 50% adds headroom over the whole.

## What changes

- **An idle object store drops its pack index too.**
  When no read has looked up an object for 30 s, a store now drops its pack index along with its cached objects,
  then returns the freed memory to the operating system.
  The next read decodes the index again.
  The new heap test decoded the index of 100,000 objects in 7.5 ms,
  so a read after an idle spell pays about a tenth of a second on the records repository.
- **`gitrepo.ReleaseObjectMemory`** drops the cache and pack index of every store the process keeps, then frees the memory.
  A process calls it before a long wait.
- **A capped `gate test` call releases before it waits on its detached runner.**
  The front held 166–170 MiB through its whole wait.
  That memory was what its tree-identity and cap reads loaded, plus garbage that a process allocating nothing more does not collect within its wait.
  It now calls `ReleaseObjectMemory` right before the wait, which also forces a collection.
- **A waiting process writes its heap report on SIGUSR1.**
  Every command marked as a waiting process now handles SIGUSR1.
  It writes the start heap report's figures and in-use heap profile to its trace file's path with `.heap.json` appended.
  So the memory a live long-lived process keeps can be profiled without restarting it.
  Off Unix the hook does nothing.
  `startHeapReport` is renamed `heapReport` and `measureStartHeap` is renamed `measureHeap`, since both reports use them.
- `PATTERN-gitrepo-client-boundary`'s go-git read helper section, the `gitrepo` package doc and the `wait-process-live-after-figures` study's preamble and index entry say the same.

## Figures

The live figures before the change were read from `/proc/<pid>/smaps_rollup` on the installed build on 2026-12-20:

| Process | Anonymous |
|---|---|
| `beam dobby` of the main hub | 329 MiB |
| waiting `loom step` | 134–187 MiB, one at 156 MiB after 15 h |
| `loom pusher`, board worktree | 112 MiB |
| `loom pusher`, a run's worktree | 61–93 MiB |
| `gate test --gate <key>` waiting on its detached run | 188 MiB |

After figures for live processes need this change installed, so none were taken.
`TestObjectStore_ReleaseReturnsPackIndexMemory` gives the before and after for the holder the change cuts.
After a read of a repository whose pack holds 100,000 blobs, the index held 3,023–3,027 KiB live.
After the idle release, the live heap went from 1,605 KiB before the read to 1,612 KiB.
After `ReleaseObjectMemory`, the live heap was 1,623 KiB, within the test's 1 MiB of its own figure before the read.

## Design decisions

- Dropping the index on idle trades a short decode on the next read for tens of megabytes held through every wait.
  The decode time measured above makes the trade cheap.
  The 30 s idle period stays the one the object cache already used.
- A process busy reading objects keeps its index until it goes idle.
  So the dobby and the board pusher still hold their working peak while they work, and drop it once a wait lasts past 30 s.
  Their working peak itself is not cut here.
- The pusher's work is cut where it reads, in `internal/gitrepo`, so the cut holds wherever the pusher runs.
  The pusher's process layout is left as it is.
- The heap bound for every kind is the one shared holder's test in `internal/gitrepo`.
  The new top-level test `TestObjectStore_ReleaseReturnsPackIndexMemory` covers an area no test of the package covered: how much heap a store holds.
  It measures the process heap, so it runs without `t.Parallel`.

## To check by hand

- Once the change is installed, read the `Anonymous:` line of `/proc/<pid>/smaps_rollup` for each kind in the table above, at the same point of its work.
- Send SIGUSR1 to a waiting `loom step`, the dobby and a board pusher.
  Read the in-use profile in each `<trace file>.heap.json` to name what each still keeps live.
  The SIGUSR1 hook has no automated test.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
