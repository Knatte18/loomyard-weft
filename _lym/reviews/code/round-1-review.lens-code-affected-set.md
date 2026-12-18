```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's one changed subtest forces outside the lines it touches.

**Per change, the set found:**

- **Change: the body of `TestStartCapture/an unreadable wait record keeps a queued child queued`** (`internal/driftengine/spawn_test.go:301-347`). The wait-record edits move from a goroutine into the `onQueueRead` callback, and the counters change from `atomic.Int32` to `int`.
  - **Signatures, outputs, keys, messages, file shapes:** none changed. The diff touches no production symbol, and `spawn.go` is unchanged in the range (`git diff --stat` shows one file).
  - **Test name:** unchanged. A repository-wide search finds it only in `spawn_test.go`, so no doc, stencil, fixture or ratchet list names it. Covered.
  - **The `sync/atomic` import** (`spawn_test.go:11`): still used by the sibling subtests at `spawn_test.go:251` and `spawn_test.go:353`, so the import stays valid. Covered.
  - **Shared helpers it uses:** `newSpawnFixture`, `writeQueuedWait`, `writeRunning` and `startCaptureBounded` (`spawn_test.go:31-99`). None is modified, and the other subtests still call them the same way. Covered.
  - **Callback contract relied on:** the `onQueueRead` doc (`spawn.go:104-106`) and `queuedForSlot` (`spawn.go:285-298`), which calls the callback synchronously after `gateslot.ReadWaits`. The new test relies on that ordering, and the definitions bear it out. No doc goes stale. Covered.
  - **Production behaviour cited in the new comment** (`spawn_test.go:312-314`): `maxQueueReadFailures = 3` (`spawn.go:50-52`) and `awaitStart`'s failure handling (`spawn.go:217`, `spawn.go:233-237`). The comment says the second failed read stays short of the drop limit; with 2 &lt; 3 that is consistent. Covered.
  - **Repository rules:**
    - `PATTERN-test-speed`: the subtest stays under `tiergate.Require(t, 0)` at `spawn_test.go:105`.
    - `PATTERN-test-isolation` and `PATTERN-test-only-code`: no new helper is added and no shared kit is touched.
    - `PATTERN-test-stand-ins`: same fixture seams as before.

    None is affected. Covered.
  - **Declared PATTERN changes:** the directive declares none, and the diff has no `PATTERN.md` or `pattern/` edit. Nothing to land.
  - **Commit messages and departures** (commit `7dd862eb`): it has a `Root-Cause:` trailer and no `Pattern-Departure:` or `Loosened-Check:` trailer. The diff removes no assertion: the `t.Errorf` on a failed read that comes back not queued (`spawn_test.go:318-320`) and the final assertion (`spawn_test.go:344-346`) are both kept. No trailer is needed. Covered.
  - **Stencil wording:** the diff changes no stencil. Not applicable.

**Findings:** none from this lens.

Tool calls:
1. A repository-wide grep for the changed subtest's name. My context held only `spawn_test.go`, not other docs or fixtures that might name it.

I created no throwaway repositories.
