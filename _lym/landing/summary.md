# fabricengine: every verb reads its snapshot through the shared reader

Pull, hub pull, bolt pull, push (classified, anchored, parent tips), commit of records, merge and its lifecycle,
handover, replay, code-tip settle, anchor change and landing now read their snapshot fields through `snapshotReader`.
Each verb used to keep its own read closure or `*reads.go` reader over the older helpers.
With one reader per run, a field is read once a phase, and a pair's ahead and behind counts come from one read.

## What changes

- `fieldReader` and `snapshotRead` are gone from `executor.go`, and `runRule` takes a `*snapshotReader`.
  Each verb registers its fields on a reader built for the run, and no verb supplies a read closure.
- The per-verb readers are deleted or folded into the reader's own files:
  `codereads.go` is deleted, and `originreads.go`, `pusherreads.go` and `recordsreads.go` become
  `snapshotorigin.go`, `snapshotpushowed.go` and `snapshotrecords.go`.
- The `Fabric.warpUpstreamSHA` method is replaced by `(*pullSteps).warpUpstreamSHA(reader)`,
  which resolves the warp upstream through `snapshotReader.upstream` and still errors when the branch has none.
  The other upstream lookups go through `snapshotReader.upstream` too.
- `CodeDirAt`, `ExportCodeTreeAt` and `CodeFileAt` keep their signatures and move to `fabric.go`.
- A field whose read fetches fetches its side at most once a phase.
  It fetches again only when an answer's `Reread` names it, a rejected push and a core backoff wait included.
  A fetch of one tip by SHA or by ref stays a separate typed read outside that bound.
- The working tree's status is one `git status` per worktree, query and phase.
  `snapshotReader.status` caches it, and a phase change or an action list drops the cache.
  `snapshotReader.dirty` reads through it.
- The exported reads that no verb runs through `runRule`, the run listing's among them, use a reader built for the call.
- A detached child builds its own reader and reads its own snapshot under its own lock.
- A field asked again in a later phase is read again under that phase's lock, so the lock still guards against another
  process's change between phases.

## Design decisions

- The git commands, their order and their count may differ from before.
  What a verb leaves is unchanged: refs, worktrees, tags, junctions and files, the refusals by class and their way forward,
  the error types and sentinels callers test with `errors.Is` or `errors.As`, the locks taken, the mutation record's entries,
  the archive tag before a records-branch teardown, and the push order.
  Error message wording may differ.
- The exported names and signatures of `internal/fabricengine` stay source-compatible, and `internal/fabriccli` is untouched.
- The `doc.go` paragraph on the reader now states that every verb reads through it, with the fetch and status bounds above.

## To check

- `broadlocks_test.go` is the one test file changed.
  It extends `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited`:
  a tracked change made while `MergeIn` waits on the lock is refused as a dirty-worktree guard error,
  with HEAD and the change left as they were.
  That pins the lock's re-read of a field asked both before and under the lock.
- Run the packages that import `internal/fabricengine` and confirm they build and pass unchanged otherwise.
- The change adds no new `internal/gitrepo` read.
  Confirm `cmd/lym`'s guard tests, which list files and pinned methods, still pass after the file moves.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
