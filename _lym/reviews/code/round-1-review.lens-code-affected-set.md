```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what calls, reads, asserts or describes it, and report any member the diff leaves wrong.

**Per change, the affected set and whether it is covered**

1. **Object cache bounded to 16 MiB (`objectCacheSize`) instead of go-git's default.**
   - Every read through `readGoGit` (`ancestry.go`, `blobread.go`, `gitrepo.go`, `historyreads.go`, `merge.go`, `refreads.go`, `treereads.go`, `remote.go` and others) gets the smaller LRU. No signature or output changes, so those callers are covered.
   - `parity_test.go:808,894` and the `reindexCount` steps in `gogit_test.go` assert index builds, not the cache. Covered.
   - `doc.go:62-64` is updated. Covered.
2. **Idle release (`armIdleRelease`, `releaseIdle`, `debug.FreeOSMemory`) and the `idleRelease` field.**
   - The `gogit.go` file header and the `readGoGit` doc are updated. Covered.
   - The `objectStores` comment ("A store is kept for the life of the process") is still true, since the store stays and only its cache is dropped. Covered.
   - The `objectStore` type doc does not mention the timer. The field comments carry it, so this is acceptable.
   - `pattern/PATTERN-gitrepo-client-boundary.md`, "The go-git read helper" (lines 50-66), describes the store the process keeps and what `readGoGit` does around each read. It says nothing about the bounded cache or the idle drop and memory return that `readGoGit` now schedules. **Not covered** (finding 1).
   - `PATTERN-daemon-wakeups`: the release is a one-shot `time.AfterFunc` timer, not an unbounded wait, so the entry does not apply.
   - `PATTERN-research-preamble`: no report under `docs/research` covers this memory work. The only report that mentions RSS is `gate/septim-farm-trial-2026-12-02.md`, which is unrelated, so no preamble needs updating.
3. **New assertion block in `TestGoGit_StandaloneRepo`.**
   - The step list in the test's doc comment (`gogit_test.go:108-116`) gains its line. Covered.
   - `PATTERN-test-speed`'s test-count rule (`pattern/PATTERN-test-speed.md:410-427`) counts top-level tests and `t.Run` calls. A `synctest.Test` block adds neither, so the count holds; commit b5b0ddc8 made this change for that reason. Covered.
   - "`t.Parallel` unless process-global" (`PATTERN-test-speed.md:290`): the block uses a fresh temp-dir store and touches no shared fixture. Covered.
4. **Commit messages and trailers.**
   - 09dccd84 carries a `Root-Cause:` trailer. No `Pattern-Departure:` is needed, because no answer-key way is departed from by entry. No `Loosened-Check:` is needed, because no assertion was widened. Whether the trailer's claim is accurate belongs to the handler.
   - The directive declares no PATTERN changes, and the diff edits no `PATTERN.md` or `pattern/` file. Covered.
   - The diff changes no stencils.

**Findings**

1. LOW · consistency · `pattern/PATTERN-gitrepo-client-boundary.md:50-66`
   - Summary: the repository's rule background for the go-git read helper still describes the shared object store and `readGoGit` without the bounded object cache, the idle drop after `objectCacheIdle` and the `debug.FreeOSMemory` call that the diff adds to each read's path. `internal/gitrepo/doc.go` was updated, but this background was not.
   - Evidence: `pattern/PATTERN-gitrepo-client-boundary.md:55-60` ("one object store the process keeps", "`readGoGit` holds the store's lock…"); `internal/gitrepo/gogit.go:224-231,265-281,421-422`.
   - Fix: add a bullet to "The go-git read helper" saying that the store's decoded-object cache is bounded, and that each read restarts a wait after which the store drops the cache, keeps its pack index and returns the freed memory to the operating system.

No throwaway repositories created.

Tool calls:
1. Grepped the repository for "object cache", "object store", `FreeOSMemory` and memory-limit mentions, and grepped the timer and test-count rules in the test pattern backgrounds. The manifest held no search of docs or rules outside `internal/gitrepo`.
2. Grepped `pattern/`, `PATTERN.md` and `docs` for go-git and the store, and read the test-count section of `PATTERN-test-speed.md`. This was to find which rule documents describe the store, and the count rule the new block must keep.
3. Read the "go-git read helper" section of `PATTERN-gitrepo-client-boundary.md` and grepped `docs/overview.md`. The manifest had not read that background.
4. A grep of `docs/research` for memory reports, which failed on a shell quoting error and returned nothing.
5. The same `docs/research` grep, rerun, to settle whether the change acts on a research report under `PATTERN-research-preamble`.
