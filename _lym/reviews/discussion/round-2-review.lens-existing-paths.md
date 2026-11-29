```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: I traced each state the record introduces or changes through the code paths that already write or read it.

## Paths traced

- **D11, run marker.** The runner sets `LYM_GATE_TEST_PID` to its own pid as its namespace sees it (1). A nested `lym gate test` reads it through `watchdogApplies` and `memoryGuardApplies` with `proc.IsAncestor` (run.go:173,176). Pid 1 is an ancestor of every process in the namespace, so nested guards turn off as they do locally. **Survives.**
- **D11, `TMPDIR`.** The runner hands commands a lymtemp run directory. A nested process takes that root as its own and makes a sibling run directory. `Root.Sweep` skips directories whose lock is held. **Survives.**
- **D11, final override set.** It is applied after `renderTierEnv` and `WithTestCacheOff` (tierrun.go:143,155). `runWithSlots`'s `lease.InheritEnv` (run.go:747) runs before that, so the runner's `LYM_GATE_SLOT` wins. **Survives.**
- **D11, guard settings.** `request.busyQuit`, `memoryQuit`, `samplePeriod` and `memoryGuarding` come from the caller's hub config (run.go:97–98, 173–177). Nothing in D11 or D12 sends them, and the declared `PATTERN-gate-farm` text does not list them. **Breaks** (F-B).
- **D12, prebuilt store.** `prebuildLym` takes its store from `request.prebuiltStore = exe.pool.PrebuiltDir()` (run.go:159), a directory inside the pool's slot directory. The runner's pool sits in the per-run pool sibling (D10), so the store lives and dies with the run directory. D12 instead says the binaries are kept in the RAM root by content hash. `pruneStore`'s 2 h mtime prune (prebuild.go:248) would also remove files from the same store as D13's trim. **Breaks** (F-C).
- **D12, caller-side post-run readers.** These read invocation dirs against `request.root`:
  - `emptyTierFailure` → `resolveRunDir` → `modulePathOf`/`holdsTierTest` (tierrun.go:776–806)
  - `record.RunDir` (tierrun.go:218)
  - `noTestNotice(dir)` (tierrun.go:679)

  Once D12 renders with "the farm's `tree` as the worktree root" and rewrites `dir` under `tree`, these read farm paths on the caller. `modulePathOf` then returns "", the empty-tier check silently passes, and the record stores a farm path. **Breaks** (F-A).
- **D12, narrowing.** `tierTestTargets` runs `go list` in the local dir (tierrun.go:593). It holds only if narrowing runs before the rewrite. **Survives**, provided that order holds.
- **D10, stray check.** `untrackedWorktreeFiles` runs `git ls-files --others --exclude-standard` in `tree` (strayfiles.go:21). The runner's files are siblings of `tree`, and the excludes are sent. **Survives.**
- **D17, rerun record's wait.** `report()` blanks a rerun record's `WaitStart`/`SlotsHeld` (run.go:781–784), on the premise that the rerun "waited for nothing". Under D17 the local rerun waits for its own new local lease, and that wait is dropped from the records and from the summary line's source. **Breaks**, LOW (F-D).
- **D17, lease scope.** `runWithSlots` holds one lease with `defer releaseSlot` around the whole `body` (run.go:742–746). D17's release-and-reacquire must move into the body. The record states it (F4). **Survives as decided.**
- **D15, local queue.** `queueTicket` returns nil for `PriorityOther` (priority.go:73–76), so waiters of the commonest priority hold no ticket. `Holder` carries `Tier` and `Started` but no gate key (pool.go:74–95). **Breaks** (F-E).
- **D15, detached cap.** `longWait`/`ranEveryListedTier` (detachfront.go:506–557) weigh whole calls. Under the new per-host rule a call that splits tiers across hosts counts toward neither host. Splitting is the chooser's expected case, so fewer than `longWaitMinCalls` calls qualify and the long cap stops applying. **Breaks**, LOW (F-F).
- **D6, slot keys.** `gate.slots` is `CategoryMachine` (config.go:161), as D6 says. `gate.tier_parallel` is also a machine key (config.go:162), and D12's caller renders `-p={parallel}` from it, so a Neve machine override sizes the farm's runs. **Breaks**, LOW (F-G).
- **D18, status.** `lym gate status` reads `Holders()` from the local pool's slot files. Farm holders come from the listener, as D18 decides. **Survives.**
- **Constraints, green record.** `recordPass` runs on the caller after `runWithSlots` returns a pass (run.go:696–697). The caller records the farm pass. **Survives.**

## Findings

**F-A**
- **Severity:** MEDIUM
- **Class:** design
- **Location:** `_lym/discussion/decision-record.md:228`
- **Summary:** D12 renders and rewrites invocation dirs under the farm's `tree`, but the caller-side readers still resolve dirs on the caller. `emptyTierFailure` reads `go.mod` and test files through `modulePathOf` and `holdsTierTest`; `record.RunDir` and `noTestNotice` use the same dirs. Against a farm path `modulePathOf` returns "", so the "tier ran no test, lacks its tag" failure never fires on a farm run and the record stores a farm path. The record is silent on which root these readers use.
- **Evidence:** `internal/gatecli/tierrun.go:205-218`, `:679`, `:776-806`, `:826-836`
- **Fix:** In D12, state that the caller keeps the local invocation dirs for its own post-run checks and record fields, and rewrites only the copy it sends.

**F-B**
- **Severity:** MEDIUM
- **Class:** design
- **Location:** `_lym/discussion/decision-record.md:230`
- **Summary:** D12 says the runner runs the commands "under the guards, through the same code a local attempt runs". That code takes its thresholds and on/off switches from the caller's hub config: busy-quit, memory-quit, sample period, `-bench`/`-fuzz` exemption. The runner has no hub config, and neither D11 nor D12 sends these values. The declared `PATTERN-gate-farm` list of what travels names none of them, so the farm's guards cannot equal the caller's.
- **Evidence:** `internal/gatecli/run.go:97-98`, `:173-177`; `internal/gatecli/tierrun.go:629-651`
- **Fix:** In D12, name the guard settings the caller sends with the rendered commands. Add them, by kind, to the `PATTERN-gate-farm` text.

**F-C**
- **Severity:** MEDIUM
- **Class:** design
- **Location:** `_lym/discussion/decision-record.md:234`
- **Summary:** D12 keeps prebuilt binaries "in the RAM root by content hash". The moved `prebuildLym` instead publishes into `request.prebuiltStore`, which comes from the pool's `PrebuiltDir()`. On the runner that is the per-run one-slot pool sibling (D10), so every farm run's store is deleted with its run directory and every run rebuilds `lym`. If the store is shared, `pruneStore`'s 2 h mtime prune becomes a second remover beside D13's trim, and the record is silent on it.
- **Evidence:** `internal/gatecli/run.go:159`; `internal/gatecli/prebuild.go:129-167`, `:246-266`
- **Fix:** In D12, name the runner's prebuilt store as one RAM-root directory outside the run directory, and state which of `pruneStore` and the D13 trim removes from it.

**F-D**
- **Severity:** LOW
- **Class:** design
- **Location:** `_lym/discussion/decision-record.md:303`
- **Summary:** `report()` sets a rerun record's `WaitStart` to its `Start` and clears `SlotsHeld`, assuming the rerun reuses the first attempt's lease. Under D17 the local rerun waits for a new local lease with its own Wait record, so that wait is lost from its run record.
- **Evidence:** `internal/gatecli/run.go:778-784`
- **Fix:** In D17, state that the local rerun's record carries its own lease wait.

**F-E**
- **Severity:** MEDIUM
- **Class:** design
- **Location:** `_lym/discussion/decision-record.md:279`
- **Summary:** D15 counts local waiters from the pool's priority tickets "of equal or higher priority". `queueTicket` gives `PriorityOther` no ticket, so for an Other-priority call, the commonest kind, no waiter of equal priority is ever counted. The local wait is underestimated and the chooser leans local. `Holder` also has no gate key for the per-key median of local holders.
- **Evidence:** `internal/gateslot/priority.go:73-76`, `:110-125`; `internal/gateslot/pool.go:74-95`
- **Fix:** In D15, state that every waiter, `PriorityOther` included, takes a ticket carrying tier and gate key. A rank-0 ticket outranks nobody under `outranked`. Also state that `Holder` gains the gate key.

**F-F**
- **Severity:** LOW
- **Class:** design
- **Location:** `_lym/discussion/decision-record.md:285`
- **Summary:** The per-host cap rule drops every call whose verdict tiers ran on both hosts. The chooser makes such split calls routine, so `longWait` soon finds fewer than `longWaitMinCalls` qualifying calls and the long cap stops applying. The record states no bound for this.
- **Evidence:** `internal/gatecli/detachfront.go:488-540`
- **Fix:** In D15, weigh a mixed-host call's whole span as `longWait` does today, or state the cost as a bound.

**F-G**
- **Severity:** LOW
- **Class:** design
- **Location:** `_lym/discussion/decision-record.md:228`
- **Summary:** The caller renders `{parallel}` from its own machine layer, where `gate.tier_parallel` is a machine key. A Neve override therefore sets the `-p` of farm runs. The record does not say whether that is meant.
- **Evidence:** `internal/gateslot/config.go:139,161-162`
- **Fix:** In D12, state whether a farm attempt renders `{parallel}` from the tier's own value or from the caller's machine override.

## Tool calls

1. `internal/gatecli/run.go:160-185` and the `gateslot` run-log functions: to see how the run marker and the guard decisions are read, which the manifest's spans of run.go did not cover.
2. `internal/gateslot/config.go` key categories and the `prebuiltStore` source: to check D6's slot layer claim and where the prebuilt store comes from, which the manifest lacked.
