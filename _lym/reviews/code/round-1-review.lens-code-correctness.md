```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff's changed functions, branches and error paths.

**List: function or branch, case run, result**

`internal/gitrepo/gogit.go`
- `dropHeld`, on an indexed store: it clears the cache, sets `index` to nil and sets `indexed` to false. `packs` stays stale, but `syncPacks` checks `indexed` first and rebuilds. The offset map lives inside `MemoryIndex`, so it goes too. `KeepDescriptors` and `MaxOpenDescriptors` are at their defaults, so no packfile stays open. Correct.
- `dropHeld`, on a store never indexed or whose last build failed: a no-op, and the next read builds from scratch. Correct.
- `releaseIdle`, on a stale timer (a read re-armed it while holding the lock): it returns early and the timer fires again. Correct.
- `releaseIdle`, at exactly `objectCacheIdle`: `<` is false, so it drops. Correct.
- `releaseIdle`, after `ReleaseObjectMemory` already dropped: it drops an empty store and runs one spare `FreeOSMemory`. Harmless.
- `releaseIdle`, while a read runs: `readGoGit` holds `mu` across both attempts and both `syncPacks` calls, so the drop cannot land mid-read or make `rebuilt` wrong in the retry. Correct.
- Objects that escape the lock (`CommitParents`, `CommitTree`, `CommitContains`, `PresentTrees`): only plain fields are used after the lock is released, so none needs the dropped index. Correct.
- `ReleaseObjectMemory`, with no stores: an empty loop, then a collection. Correct.
- `ReleaseObjectMemory`, with a store added after the snapshot: it is missed, as expected for a concurrent read.
- `ReleaseObjectMemory`, lock order: it releases `objectStores` before taking any `store.mu`, so it cannot deadlock.

`internal/gatecli/detachfront.go`, `front.run`
- `done` from `startOrJoin`: it returns before the release and does not wait. Correct.
- Joined run that has already ended, or a deadline already passed: one extra collection, then the same answer. Correct.
- Cancelled context: the release runs, then the existing exit path. Correct.
- `card-verify` goes through the same `runFront`, so it is covered.

`cmd/lym`
- `installHeapReportSignal`, on an unannotated command: it returns, and SIGUSR1 keeps its default action, as documented.
- `installHeapReportSignal`, on a second signal during a report: the one-slot buffer keeps it. Correct.
- `writeHeapReportBesideTrace`, with no trace file: it warns and returns. Correct.
- `writeHeapReportBesideTrace`, on a marshal or write failure: it warns with the cause and writes no "wrote" line. Correct.
- `measureHeap`, where `smaps_rollup` is unreadable: -1. Unchanged and correct.
- `heapsignal_other.go`: a no-op. Correct.

`internal/gitrepo/gogit_test.go`
- `IdleStore`: `held` is at least 2.8 MB above `before`, and the drop is detected. Correct.
- `ReleaseObjectMemory`: `before` is inflated by the first case. See finding 1.
- `writePackedBlobs`: 100,000 objects is over fast-import's unpack limit, so the pack is kept. Correct.

**Findings**

1. **LOW, design**, `internal/gitrepo/gogit_test.go:187` (diff line; the read after the release).
   - Summary: the first case leaves its index live, which loosens the second case's bound by about 3 MiB.
   - `IdleStore` ends with a `CommitParents` that decodes the 100,000-object index again. It arms the idle timer inside the synctest bubble. Time in a bubble stops when its root goroutine exits (`testing/synctest/synctest.go:43`), so that timer never fires.
   - The store stays in the global `objectStores` map with about 3 MiB of index. The second case's `before` includes it, and `ReleaseObjectMemory` then drops both stores.
   - A `ReleaseObjectMemory` that dropped the first store but left the case's own index live would end near `before`, inside the 1 MiB slack, and pass. One that drops no index still fails.
   - I derived this from the code and did not run it.
   - Fix: call `ReleaseObjectMemory()` before `before := liveHeapBytes()`, or at the end of each case.

2. **MEDIUM, consistency**, `_lym/landing/summary.md`, "What changes" and "Design decisions" (also commit `5f94e8e76`).
   - Summary: the quoted cost of decoding again, 7.5 ms per 100,000 objects and "about a tenth of a second" on the records repository, leaves out go-git's offset map, which a packed read also rebuilds after each drop.
   - `decodeObjectAt` calls `p.FindHash` for every packed object it reads (go-git `storage/filesystem/object.go`). The first `FindHash` on an index runs `genOffsetHash`, which fills a map with one entry per object (`idxfile.go`).
   - The test reads a loose HEAD commit from `newStandaloneRepo`, so it never builds that map. Both the 7.5 ms and the "about 30 bytes per object" describe the index alone.
   - The summary's "built on the first read through a delta" is also wrong: any read of a packed object builds it.
   - The drop does release the map, so the code is right. The stated CPU trade-off is understated and the memory saving probably is too.
   - Fix: have the fixture read a packed commit, then restate both figures. Otherwise say the figures exclude the offset map, and correct the delta claim.

**Outside my lens:** `<trace>.log.heap.json` does not match `traceFilePattern` (`internal/logger/retention.go:22`), so the trace sweep never deletes these reports.

**Tool calls (2)**
- `treepack.go`, `merge.go`, `blobread.go` and `gitrepo.go` spans: to see whether go-git objects returned past the lock are read lazily; my context held only the call lines.
- go-git `packfile.go` and Go's `synctest.go`: for the callers of the offset map and the end-of-bubble timer rule, neither of which was in context.

No throwaway repository was created.
