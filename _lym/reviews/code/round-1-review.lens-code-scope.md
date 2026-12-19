```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record and each Goal point back to the changes that build it.

**List: per change**

- **C1, bound the object cache to 16 MiB.** Covers `objectCacheSize` and `cache` in `sharedObjectStore`, at `internal/gitrepo/gogit.go:52-56` and `:254-258`. It traces to Goal 2, "free what a waiting process holds", and only for the go-git object cache.
- **C2, drop the cache when a store sits idle and return the memory to the OS.** Covers `objectCacheIdle`, the `idleRelease` field, `armIdleRelease`, `releaseIdle` and the `defer store.armIdleRelease()` in `readGoGit`, at `gogit.go:61-64, 79-96, 113`. It traces to Goal 2, "free what a waiting process holds before it waits". It also touches Goal 3, because `debug.FreeOSMemory` returns runtime headroom, but only in a process that read git and then went idle.
- **C3, the `doc.go` paragraph, the file header line and the `readGoGit` doc line.** These are forced by C1 and C2.
- **C4, the idle-drop assertion block and its step-comment line in `gogit_test.go`.** These are forced by C2.
- **Unrequested scope:** none. Neither commit carries a `Pattern-Departure:` trailer.

**List: per Goal point**

The record has no `Added after Discussion` entries and no `## Rulings`.

1. **Heap-profile each long-lived process kind:** no change builds it. The summary gives `smaps_rollup` figures but no heap profile. It reaches its cause for `loom step` only by elimination ("leaves the object cache … as what filled the heap"). The `gate run-detached`, `gate farm` and `gate test` kinds are not measured or mentioned at all.
2. **Fix each at its cause:** C1 and C2 cover the go-git cache only. "Load only what a verb needs" has no change. "Stop keeping a process alive that only waits for another" has no change either; the summary's `## Not covered` says so for `loom drive` and the `--until-stop` keeper and waiter.
3. **Bound the Go runtime's headroom for waiting processes:** no runtime bound is set, neither GOGC, GOMEMLIMIT nor `debug.SetMemoryLimit`. C2's `FreeOSMemory` runs only after a store goes idle, so a waiting process that never reads git gets nothing.
4. **Goal of a few MB per waiting process and tens of MB per run:** no change shows it. The summary sets its own target at "a few tens of MB each", and leaves processes at 12–15 MB untouched.
5. **Before and after anonymous memory, per process kind and per run:** before figures only. After figures are listed under `## Not covered`, and no per-run total is given.

**Findings**

1. BLOCKING, scope. Location: `_lym/landing/summary.md`, `## Measured before the change` and `## Not covered`. Goal 1 is not done. No process kind has a heap profile, and the cause for `loom step` is inferred by elimination. The `gate run-detached`, `gate farm` and `gate test` kinds named in the Goal are absent, and `loom checklist` and `creel hook-wait` are marked "unchanged" with no profile. Evidence: `decision-record.md:17-18` against the summary's table and its `## Not covered` bullets.
2. BLOCKING, scope. Location: `_lym/landing/summary.md`, `## Not covered`. Goal 2 is built only for the go-git object cache. "Load only what a verb needs instead of the whole hub" has no change. "Stop keeping a process alive that only waits for another" is declined outright ("this change does not do that"). There is no ruling or added entry that drops either. Evidence: `decision-record.md:19-20`; the summary's `## Not covered`, second bullet.
3. BLOCKING, scope. Location: `internal/gitrepo/gogit.go:89-96` (`releaseIdle`). Goal 3 asks to bound the Go runtime's headroom for lym's waiting processes. The diff only calls `debug.FreeOSMemory` after a gitrepo store goes idle, so processes that never read git in process get no bound: `loom drive`, `loom checklist`, `creel hook-wait` and the `--until-stop` processes. Evidence: `decision-record.md:21`; the diff's only runtime call is `gogit.go:95`.
4. BLOCKING, scope. Location: `_lym/landing/summary.md`, `## Not covered`, first bullet. Goal 5's required after figures, per process kind and for one run's processes, are not stated, and no per-run total appears before or after. Goal 4's outcome, a few MB per waiting process and tens of MB per run, is therefore unshown. The summary also lowers the target to "a few tens of MB each". Evidence: `decision-record.md:22-24` against the summary's "After figures … Once this change is installed, measure … The target is a few tens of MB each."

I made no tool calls; everything came from the inherited context. I created no throwaway repositories.
