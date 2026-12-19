---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/gitrepo/gogit.go#releaseIdle
    summary: The Goal's fixes for waiting processes are built only for go-git's object cache in processes that read git in process; no runtime headroom bound, no load-only-what-a-verb-needs change, and no process that only waits for another is stopped, and the change description declines the last outright.
    fix: "Build the rest of Goal points 2 and 3, or have the parent rule them out. (a) Goal 3: bound the Go runtime's headroom for lym's waiting processes, for example a `debug.SetMemoryLimit` or `debug.SetGCPercent` setting applied where a waiting verb (`loom step` waits, `loom drive`, `loom checklist`, `creel hook-wait`, the `--until-stop` keeper and its detached waiter, `beam dobby`, the `gate` waiters) starts its wait; no such call exists anywhere in `cmd/` or `internal/` today (grep for SetMemoryLimit, SetGCPercent, GOMEMLIMIT finds none). (b) Goal 2: fold a process that only waits for another into the process it waits on, and load only what a verb needs; the verbs' wait loops were not read for this review, so which processes fold where is unverified. Then drop the `## Not covered` bullet in `_lym/landing/summary.md` that says the change does not do this, and describe what it does instead. If the run cannot build this, the alternative is a parent ruling that narrows the Goal; the fixer cannot record one."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#Measured before the change
    summary: "The Goal's heap profiles of each process kind and its before/after anonymous-memory figures per kind and per run are missing: no kind was heap-profiled, the `gate run-detached`, `gate farm` and `gate test` kinds are absent, no per-run total is given, after figures are deferred, and the summary lowers the Goal's target from a few MB to a few tens of MB."
    fix: "Needs the parent. Goal points 1 and 5 ask for a heap profile of each long-lived kind and for anonymous memory of every kind and of one run's processes, before and after. The before figures must come from a build of the merge base 8f03d951340a4f228191de86f4ac2fc155f2f95b, and the summary's table is from an installed binary of no known commit, so the fixer cannot supply them. Choices for the parent: accept the installed-binary before figures and have the fixer take after figures and heap profiles from a build of this branch (per kind, including `gate run-detached`, `gate farm`, `gate test`, `loom checklist`, `creel hook-wait`, plus one run's total), or rule that the measurement is out of this change's scope. Either way the summary's `The target is a few tens of MB each` must be replaced by the Goal's target or by the parent's ruling."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/gitrepo/gogit.go:55
    summary: "The `objectCacheSize` comment quotes an incident measurement and misstates it: about 200 MiB was the process's anonymous memory including the collector's headroom, not objects, since go-git's default cache caps at 96 MiB; the commit's Root-Cause trailer and the summary also attribute the 216 MB heap to the cache only by elimination, with no heap profile showing the cache reached."
    fix: "In `internal/gitrepo/gogit.go`, cut the last two lines of the `objectCacheSize` doc comment (`Go's collector lets the heap grow to about twice what stays live.` and `A process that only waits then held about 200 MiB of objects it would not read again.`), leaving what the constant bounds and why it is lower than go-git's default. In `_lym/landing/summary.md`, under `## Measured before the change`, state that the cache attribution is inferred from the arena size, transcript and index sizes, not from a heap profile, unless a heap profile of a waiting `loom step` from this branch's build is added that shows go-git's object cache holding the memory. The trailer on 09dccd84 cannot be amended in place; this finding asks for nothing there."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/gogit.go:422
    summary: "Every `readGoGit` call restarts the idle wait, including ref and config reads that decode no object, so a waiter polling a ref more often than every 30 seconds never drops the objects an earlier read cached."
    fix: "In `readGoGit`, replace `defer store.armIdleRelease()` with a deferred call that arms the release only when the read looked up an object: `defer func() { if store.lookedUp { store.armIdleRelease() } }()`. `lookedUp` is set under `mu` by every `checkoutStorage` object method and reset before each attempt, and only those lookups fill the cache, so a ref-only read leaves an already scheduled release in place. Unverified: no long-lived waiter polling a ref faster than every 30 seconds was found, so the impact is a risk, not an observed leak."
  - id: F5
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/gogit.go#releaseIdle
    summary: A release whose timer fired while a read held the store's lock clears the cache and forces a full collection right after that read, though the read had just restarted the wait.
    fix: "Record the time of the last read in the store under `mu` (set in `armIdleRelease`), and in `releaseIdle`, after taking `mu`, return without clearing or calling `debug.FreeOSMemory` when less than `objectCacheIdle` has passed since it. Use `time.Now`/`time.Since`, which the synctest bubble in `TestGoGit_StandaloneRepo` fakes, so the existing assertion block keeps working; unverified that it still fails once the drop is removed."
---

### [BLOCKING] Goal points 2 and 3 built only for go-git's object cache

**Location:** `internal/gitrepo/gogit.go#releaseIdle`

**Issue:** The decision record's Goal asks to fix each long-lived process kind at its cause, including stopping processes that only wait for another and loading only what a verb needs, and to bound the Go runtime's headroom for lym's waiting processes.
The diff touches only `internal/gitrepo`: it bounds go-git's object cache and drops it after 30 idle seconds, calling `debug.FreeOSMemory` then.
That reaches only processes that read git in process.
`loom drive`, `loom checklist`, `creel hook-wait` and the `--until-stop` keeper and waiter get nothing, and the summary's `## Not covered` declines folding the waits outright.
The record carries no `Added after Discussion` entry or ruling that narrows the Goal.

### [BLOCKING] Heap profiles and before/after figures the Goal requires are missing

**Location:** `_lym/landing/summary.md#Measured before the change`

**Issue:** Goal point 1 asks for a heap profile of every long-lived kind; none was taken, and the `loom step` cause is reached by elimination.
Goal point 5 asks for anonymous memory of every kind and of one run's processes, before and after, in the change description.
The summary has before figures from an installed binary, no `gate run-detached`, `gate farm` or `gate test` figures, no per-run total, and defers after figures.
It also sets its own target, "a few tens of MB each", where Goal point 4 asks for a few MB per waiting process.
Before figures need a merge-base build the fixer cannot make, so this reaches the parent.

### [MEDIUM] Measured figure in the `objectCacheSize` comment, misstated, and the cause inferred

**Location:** `internal/gitrepo/gogit.go:55`

**Issue:** The comment says a waiting process "held about 200 MiB of objects".
The cache it replaces caps at 96 MiB; the 200 MiB was anonymous memory including the collector's headroom.
An incident figure in a doc comment is the measured-delta and history content `scribe:code-quality` excludes, and it goes stale with the next measurement.
The summary and the `Root-Cause` trailer attribute a 216 MB heap arena to the cache by subtracting transcript and pack-index sizes; no heap profile shows the command reached the cache, which the rubric's measurement rule asks for.

### [LOW] Ref-only reads restart the idle wait

**Location:** `internal/gitrepo/gogit.go:422`

**Issue:** `armIdleRelease` runs after every `readGoGit` call, and ref and config reads (`refreads.go`, `remote.go`) go through `readGoGit` without touching the cache.
A process that polls a ref more often than `objectCacheIdle` keeps its cached objects for as long as it polls.

### [NIT] Release right after a read

**Location:** `internal/gitrepo/gogit.go#releaseIdle`

**Issue:** An `AfterFunc` callback that fired while a read held `mu` blocks, then clears the cache and forces a collection right after that read, whose `Reset` had just pushed the release out.

## Rejected

- affected-set LOW, `pattern/PATTERN-gitrepo-client-boundary.md` not describing the bounded cache: the background states the boundary rule for git access; nothing it says becomes false, and `internal/gitrepo/doc.go`, which documents the store, was updated.
- correctness LOW, objects over 16 MiB never cached: results stay correct, go-git's default also skips objects over its bound, and no read-heavy path was shown to regress; the focus question on the smaller bound's cost is settled as not a defect without a measurement showing one.
- Focus on the test block: it fails without the drop (the commit is still cached after the fake sleep), the store's timer is created and re-armed only inside the bubble on a root no other test shares, and the block adds no top-level test or subtest; not a defect.
- Several stores firing `debug.FreeOSMemory` once each per idle period: a cost bounded by the number of repositories a process reads, not a wrong result.
- `doc.go`'s "holds its pack indexes and little else": read in the package doc's context, it describes what the store keeps, which the code bears out.
