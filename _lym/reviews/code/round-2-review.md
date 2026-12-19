---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "Goal point 3 is now built: `boundWaitingHeap` in cmd/lym/main.go sets the collector's growth target to 50 for commands marked with `clihelp.WaitingProcessAnnotation`, which the diff sets on `loom step` (shedverbs step and run), `loom drive`, `loom checklist`, `loom pusher`, `creel hook-wait`, `beam dobby`, the `gate` waiters and the daemons. Goal point 2 is still unbuilt and the record holds no ruling narrowing it, so the finding is carried for that half."
  - id: F2
    status: open
    answer: The record holds no Added after Discussion entry and no ruling since the previous round, so this held finding stays open and is carried.
  - id: F3
    status: resolved
    answer: "The `objectCacheSize` comment now states only what the constant bounds and go-git's default, and 96 MiB matches `cache.DefaultMaxSize` in go-git v5.19.1 (plumbing/cache/common.go:14). The summary says the cache attribution is inferred and that no heap profile shows it."
  - id: F4
    status: resolved
    answer: "`readGoGit` now arms the release in a deferred call only when `store.lookedUp` is set, which only the `checkoutStorage` object methods set. Ref reads such as `HeadDetached` (merge.go:280) and `HeadRef` (refreads.go:58) read only `repo.Reference` and leave a scheduled release in place."
  - id: F5
    status: resolved
    answer: "`armIdleRelease` records `lastArmed` under `mu`, and `releaseIdle` returns without clearing when less than `objectCacheIdle` has passed since then. A timer that fires while an object read holds the lock is re-armed by that read's `Reset`, so the release runs later. The assertion block in `TestGoGit_StandaloneRepo` fails without `s.cache.Clear()`, since the head commit stays cached. It also fails if the ref read at half the idle period restarted the wait, since the release would then fire after the check."
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: scope
    location: internal/gitrepo/gogit.go#releaseIdle
    summary: "Goal point 2 is still unbuilt: no process that only waits for another is stopped (`loom drive`, the `--until-stop` keeper and its detached waiter remain separate processes), and no verb loads less than before. The change description's `## Not covered` section says both outright. Goal point 3 is now built through the collector's growth target in commands marked as waiting."
    fix: "Two choices, and the parent makes the second. (a) Build Goal point 2: fold each process that only waits for another into the process it waits on (the `--until-stop` keeper and its detached waiter in `internal/shedverbs/step.go`, `loom drive` in `internal/loomcli/drivewiring.go`), and make the waiting verbs load only what they need. Then replace the `## Not covered` bullets in `_lym/landing/summary.md` that say the change does not do this (`Shrinking it means folding those waits into fewer processes, and this change does not do that.` and `No verb loads less than it did.`) with what the change does. Which wait folds into which process is unverified: the wait loops of `loom step --until-stop`, `loom drive` and the detached waiter were not read for this review. (b) Accept the gap: the run's parent rules that Goal point 2 lies outside this change, and the summary keeps its `## Not covered` bullets as they stand."
  - id: F2
    carries: F2
    severity: BLOCKING
    class: decision
    location: "_lym/landing/summary.md#Measured before the change"
    summary: "Goal points 1, 4 and 5 are still unmet. No process kind has a heap profile. `gate run-detached`, `gate farm` and `gate test` have no figures. There is no per-run total and no after figures. The before table comes from an installed binary of no named commit and mixes RSS into the anonymous-memory column for the pusher. The summary states a target of a few tens of MB each where the Goal asks for a few MB per waiting process and tens of MB per run."
    fix: "Needs the parent. Goal points 1 and 5 ask for a heap profile of each long-lived lym process kind and for the anonymous memory of every kind and of one run's processes, before and after. The before figures need a build of the merge base 8f03d951340a4f228191de86f4ac2fc155f2f95b, which the fixer cannot make, and the table's installed binary is no build of a known commit. Choices for the parent: (a) accept the installed-binary before figures and have the run take after figures and heap profiles from a build of this branch for every kind (`loom step` plain and `--until-stop`, its detached waiter, `loom drive`, `loom checklist`, `loom pusher`, `creel hook-wait`, `beam dobby`, `gate run-detached`, `gate farm`, `gate test`) plus one run's total, in anonymous memory only; or (b) rule the measurement out of this change's scope. Either way the summary's `The target is a few tens of MB each.` is replaced by the Goal's target (a few MB per waiting process, tens of MB per run) or by the parent's ruling."
---

### [BLOCKING] Goal point 2 is still unbuilt

**Location:** `internal/gitrepo/gogit.go#releaseIdle`

**Issue:** This round's fixes added `clihelp.WaitingProcessAnnotation` and `boundWaitingHeap` in `cmd/lym/main.go`, which set `debug.SetGCPercent(50)` for marked commands unless `GOGC` is set.
That delivers Goal point 3 for `loom step` (both shed verbs), `loom drive`, `loom checklist`, `loom pusher`, `creel hook-wait`, `beam dobby`, `gate test`, `gate run-detached`, `gate farm listen`, `gate card-verify` and the daemons.
Goal point 2 asks to stop keeping alive a process that only waits for another and to load only what a verb needs.
The diff does neither.
The summary's `## Not covered` section matches the diff: it says the drive, keeper and waiter processes are not folded, that `loom checklist` and `creel hook-wait` get only the lower growth target, and that no verb loads less.
The record holds no ruling that narrows the Goal.

### [BLOCKING] Heap profiles, per-kind and per-run figures, and the Goal's target are missing

**Location:** `_lym/landing/summary.md#Measured before the change`

**Issue:** The section gives before figures for `loom step`, `beam dobby`, `loom pusher`, the `--until-stop` keeper and waiter, `loom drive`, `loom checklist` and `creel hook-wait`, from "the installed binary" with no commit named.
The pusher row mixes RSS (`the others 89–133 MB RSS`) into a column headed anonymous memory.
The `gate` kinds the Goal lists have no figures, there is no per-run total, and the after figures are deferred to `## Not covered`.
The summary says "no heap profile shows it" for the cache attribution, so Goal point 1's heap profiles are absent.
`## Not covered` states the target as "a few tens of MB each", below the Goal's "a few MB" for a process that only waits.
The finding is held by the parent and no added entry settles it.

## Rejected

- The `objectCacheSize` doc comment cites go-git's 96 MiB default. The figure matches `cache.DefaultMaxSize` in the module version `go.mod` pins, the previous round's fix asked for that comparison, and it is a library contract rather than a symbol of this codebase.
- The `Root-Cause` trailer on 09dccd84 says the store "kept every object its reads had decoded", though the LRU evicts past 96 MiB. The trailer cannot change without amending a pushed commit, the cause it names is the defect the diff removes, and the incremental round raises new findings only at BLOCKING.
- `boundWaitingHeap` reads the executing command's annotations in the root's persistent pre-run, so the subcommand's own map decides. A `GOGC` set to the empty string counts as unset, which matches the Go runtime's reading.
- A timer that fires while a ref-only read holds the store's lock clears the cache once that read returns, which is the intended behaviour, since that read restarted nothing.
