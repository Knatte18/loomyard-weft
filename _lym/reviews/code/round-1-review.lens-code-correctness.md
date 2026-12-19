```yaml
lens: code-correctness
outcome: reported
```

The lens found no BLOCKING or MEDIUM correctness defect. It found two LOW points and one NIT, listed after the per-function cases.

**Per function and branch: the case run, and whether it is correct**

- **`sharedObjectStore`, new root** (`gogit.go:251-260`): one `*cache.ObjectLRU` is built and handed to `filesystem.NewObjectStorage`. The same pointer is stored in `store.cache`, so `Clear` reaches the cache go-git reads. go-git also passes this cache to every packfile (`object.go:228-229`) and fills it for loose objects (`object.go:450`). Correct.
- **`sharedObjectStore`, root already held**: returns the existing store and builds no second cache or timer. Correct.
- **`armIdleRelease`, first read** (`idleRelease == nil`): `time.AfterFunc(30s, s.releaseIdle)` is created under `mu`. Correct.
- **`armIdleRelease`, a later read after the timer already fired**: `Reset(30s)` arms the timer again. Correct.
- **`armIdleRelease`, a later read before it fired**: `Reset` pushes the release out by 30s. Correct.
- **`armIdleRelease`, the timer fires while a read holds `mu`**: `releaseIdle` blocks on `mu`. The read then arms a fresh 30s timer. After the read unlocks, the blocked `releaseIdle` clears the cache right after a read and runs a forced GC, and the next timer fires again 30s later. No wrong state is left, only a spurious drop and an extra collection. NIT (finding 3).
- **`readGoGit`, order of the defers**: `armIdleRelease` was deferred after `Unlock`, so it runs first, under `mu`, as its comment requires (`gogit.go:418-419`). Correct.
- **`readGoGit`, `goGit()` fails**: it returns before locking, so no timer is armed and the store is untouched. Correct.
- **`readGoGit`, the `syncErr` return path and the retry path**: the timer is armed once per `readGoGit` call, including a failed read. Correct.
- **`readGoGit`, a ref-only read** (Head, RefExists or config through `refreads.go` and `remote.go`): it looks up no object, yet still restarts the 30s idle wait. LOW (finding 1).
- **`releaseIdle`**: `Clear` runs under `mu`. `ObjectLRU` also takes its own mutex (`object_lru.go:94-99`), so the test's unlocked `cache.Get` cannot race it. `FreeOSMemory` runs after the unlock. The pack index stays. Correct as far as this code goes.
- **Cache bound of 16 MiB**: `Put` drops any object larger than `MaxSize` (`object_lru.go:54-56`). A blob or delta base over 16 MiB is never cached and is decoded again each time it is needed. Results stay right; only the cost rises. LOW (finding 2).
- **Several stores in one process**: each store has its own timer, so N stores give up to N `FreeOSMemory` calls per idle period. This is cost, not a wrong result. No finding.
- **Test block, without the drop**: after `time.Sleep(objectCacheIdle)` the commit is still in the cache, so the `Errorf` at `gogit_test.go:156-157` fires. The assertion can fail. Correct.
- **Test block, the timer and the bubble**: the store's root is a fresh `t.TempDir`, so its timer is created inside the bubble. The last `CommitParents` re-arms it inside the bubble. After `f` returns, the bubble moves its fake clock forward to fire the pending timer, and `releaseIdle` runs inside the bubble. No code outside the bubble touches that timer, because no other test shares the root. The global `objectStores` mutex is shared with parallel tests but does not block durably. Correct.
- **Test block, the first assertion**: the fixture's commit is a loose object, and `getFromUnpacked` puts it in the cache (`object.go:450`). So "cached after a read" holds. Correct.

**Findings**

1. **LOW · design** · `internal/gitrepo/gogit.go:419` (`defer store.armIdleRelease()`)
   - Summary: every `readGoGit` call restarts the idle wait, including ref and config reads that decode no object. A waiting process that reads a ref more often than every 30s never drops the objects an earlier walk decoded. It then keeps up to 16 MiB plus the collector's headroom over it.
   - Evidence: `gogit.go:411-419` arms the timer unconditionally. Ref reads also go through `readGoGit` (`refreads.go:22,37,58,74`, `remote.go:33,67,89`).
   - Not confirmed: I found no long-lived waiter that polls a ref faster than every 30s. The pusher's waits are at least `defaultInterval` (`runpusher/run.go:24`).
2. **LOW · design** · `internal/gitrepo/gogit.go:59` (`objectCacheSize = 16 * cache.MiByte`)
   - Summary: an object larger than 16 MiB, such as a large blob or delta base, is never cached. Every read that needs it decodes it again.
   - Evidence: the early return when `objSize &gt; c.MaxSize` in go-git's `plumbing/cache/object_lru.go:54-56`.
3. **NIT · design** · `internal/gitrepo/gogit.go:91-96` (`releaseIdle`)
   - Summary: when the timer fires while a read holds `mu`, the blocked `releaseIdle` clears the cache right after that read and forces a full collection. The read had just restarted the wait.
   - Evidence: `AfterFunc` callback ordering against `armIdleRelease` under `mu` (`gogit.go:81-96`, `418-419`).

**Tool calls**

- Read go-git's `plumbing/cache/object_lru.go`. My context lacked the `Put` size check and `Clear`'s locking.
- Grepped `internal/runpusher/targetreads.go` and `run.go`. My context lacked whether the pusher's wake loop reads git refs faster than every 30s.

I created no throwaway repositories.
