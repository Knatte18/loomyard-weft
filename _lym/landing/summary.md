# Drop idle pack indexes and release memory before long waits

Long-lived lym processes held 61–329 MiB of anonymous memory in the readings below.
Reading the code finds one large holder in a waiting `loom step`, the dobby and the board worktree pusher:
the decoded go-git pack index of each repository they read.
`internal/gitrepo` kept that index for the life of the process and dropped only the object cache when idle.
The records repository that these processes read has 1.34M packed objects.
Its index alone is estimated at about 40 MiB, and no live profile has confirmed its share of any process's memory.

## What changes

- **An idle object store drops its pack index too.**
  When no read has looked up an object for 30 s, a store drops its pack index along with its cached objects,
  then returns the freed memory to the operating system.
  The next read that looks up an object decodes the index again.
- **A read of a ref or of the config decodes no pack index.**
  `readGoGit` now levels the index with the packs on disk at a read's first object lookup, not before every read,
  so a waiting process that polls a ref does not bring a dropped index back.
- **`gitrepo.ReleaseObjectMemory`** drops the cache and pack index of every store the process keeps, then frees the memory.
  A process calls it before a long wait.
- **A capped `gate test` call releases before it waits on its detached runner.**
  On the earlier build `2cf93d863`, the front of a `--gate card` call held 166–170 MiB while it waited,
  at every age seen from 12 to 119 s.
  Read from the code, not from a profile, that memory is what the call's git reads loaded before the wait,
  plus garbage that a process allocating nothing more does not collect within its wait.
- **The pusher and the dobby release in their waits.**
  The pusher releases before each wait, on the push-now mark or until a push falls due.
  The dobby releases once a sleep between ticks has lasted 5 s.
  A sleep an event ends sooner keeps the indexes, so events close together cost no extra decode.
- **A waiting process writes its heap report on SIGUSR1.**
  Every command marked as a waiting process handles the signal.
  It writes the start heap report's figures and in-use heap profile to its trace file's path with `.heap.json` appended,
  so a live process can be profiled without restarting it.
  Off Unix the hook does nothing.
  The trace retention sweep deletes a heap report with its trace.
- `PATTERN-gitrepo-client-boundary`, the `gitrepo` package doc and the `wait-process-live-after-figures` study
  with its index entry are updated to match.

## Figures

The figures before the change were read from `/proc/<pid>/smaps_rollup` on the installed build on 2026-12-20:

| Process | Anonymous |
|---|---|
| `beam dobby` of the main hub | 329 MiB |
| waiting `loom step` | 134–187 MiB, one at 156 MiB after 15 h |
| `loom pusher`, board worktree | 112 MiB |
| `loom pusher`, a run's worktree | 61–93 MiB |
| `gate test --gate <key>` waiting on its detached run | 188 MiB |

No figures after the change were taken, since live processes need it installed.

## Design decisions

- Dropping the index on idle trades CPU on the next object read for memory held through every wait.
  The decode was not timed on the records repository.
  The idle period stays the 30 s the object cache already used.
- A process busy reading objects keeps its index, so the working peak of a pass is not cut.
  What is cut is what stays through the wait after it.
- The pusher's memory is cut where it reads, so the cut holds wherever the pusher runs.
  Its process layout is unchanged.
- The heap bound for the step, the dobby and the pusher is one test of the shared holder,
  `TestObjectStore_ReleaseReturnsPackIndexMemory` in `internal/gitrepo`.
  Over a pack of 100,000 blobs, it requires a read to keep at least 64 bytes per object live,
  and each release to bring the live heap back within 1 MiB of where it started.
- The capped `gate test` call has its own bound, `TestFrontRun_HoldsNoPackIndexWhileItWaits` in `internal/gatecli`.
- Both tests measure the process heap, so they run without `t.Parallel`.

## To check by hand

- Causes and costs that rest on no live measurement: the pack index's share of each process (`internal/gitrepo`),
  the source of the waiting `gate test` memory (`internal/gatecli/detachfront.go`),
  and the time to decode the records repository's index again.
  Once installed, read the `Anonymous:` line of `/proc/<pid>/smaps_rollup` for each process in the table,
  at the same point of its work.
  Send SIGUSR1 to a waiting `loom step`, the dobby and a board pusher,
  and read each `.heap.json` to see what it still keeps live.
- The working memory of the dobby and the pusher is not cut (`internal/runpusher/run.go`,
  `internal/beamcli/dobbysleep.go`): on the earlier build `2cf93d863`,
  both grew back to about 210–220 MiB within two minutes of work.
  No test covers where either calls the release, and how often the dobby sleeps 5 s on a busy hub was not measured.
- The release in the waiting `gate test` front (`internal/gatecli/detachfront.go`):
  its test stands in for the detached runner, so check the release once against a real `--gate card` wait.
- Retention of heap reports (`internal/logger/retention.go`): the test covers the count bound, not the age bound.
  The SIGUSR1 hook that writes a report (`cmd/lym/heapsignal_unix.go`) has no automated test.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
