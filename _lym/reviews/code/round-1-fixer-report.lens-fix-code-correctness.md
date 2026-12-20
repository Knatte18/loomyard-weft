```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix's changed code, lens fix-code-correctness. I made no edits and created no throwaway repository.

**1. MEDIUM: `gateStop` and `failedWithNoFailingRun` (`internal/landingshed/finalize_batchgate.go`, and the new F2 branch in `gateAndFix`)**
- **Summary:** a gate call that the task's own code makes refuse before any run is read as a farm refusal. It halts with no fixer, under a transient kind.
- **Input:** the change leaves a `//lym:guard` marker that is not above a `func Test`.
- **Trace:** `impactset/guards.go:219` returns a `GuardScanError`. `gatecli/run.go:177-181` turns a guard scan error into `output.Err` before any tier runs. The log then holds an error envelope, no summary line and no failure report, so `failedWithNoFailingRun` answers true.
- **Effect on a lone run:** before the fix, the merge fixer got this failure. Now it halts `HaltNoFailingRun` and tells the reader a farm took no run. The `computeScope` refusals at `run.go:160-166` take the same path.
- **Effect on a batch:** the held leader keeps the front of the queue and is never bisected.
- **Unverified:** which of finalize's scope forms run the guard scan (`request.guards || sc.guardStep`).

**2. MEDIUM: `finalizeOnFarm` as used by `asksForFarm` (`internal/gatecli/farmroute.go`, `farmchoice.go`)**
- **Summary:** `finalizeOnFarm` is true when `placeOn` is `""`, which is the case on a hub with the farm off or with no listen address, and in a plain worktree.
- **Input:** a `--gate finalize` call on a farm-off hub. `farmBar` returns `BarFarmOff` with `printed` false, but `printed || e.asksForFarm()` is now true. Every tier run prints a "stays on this machine" line it did not print before.
- **Contradiction:** the rewritten `asksForFarm` comment says the gate-key cases count only "in the hub's own worktree with the farm on". The code does not hold that.

**3. LOW: `internal/gatecli/farmdoc.go`, further down than the new paragraph**
- "A barred run prints why only under `--host farm`, a farm `beam.gate_host` or an upkeep call with no `--host`" now omits the finalize call.
- The list of calls that expect a farm dial ("by its `--host` or `beam.gate_host` of farm … or its upkeep key") omits it too.

**4. LOW: held entries (`Entry.Held`) against `runsDue` (`internal/landingshed/finalize_gather.go`)**
- `runsDue` skips any run that has a queue entry, live or not.
- A halted run that is resumed and running, but not yet rejoined, has a held entry with a dead owner. Another run's batch wait therefore no longer waits for it.
- Before the fix the entry was pruned, so the run was waited for.

I found no wrong results in the `Join`/`Hold`/`Prune` changes, the rerun wait, or the `placeRun` fallback branch. The red checks cover the tests the fix added.

Extra tool calls, five in all:
1. `DecideRoute` and `weighMachines`: the context held neither, and I needed them to check that a pinned run has no local candidate.
2. The `output.Err` exits and scope lines in `gatecli/run.go`: the context did not hold `run.go`'s refusal paths.
3. `run.go:150-182` and a search for parsers: needed to see how scope and guard errors end a call.
4. A search of `computeScope` and `go list` errors: needed to find refusals the code under test can cause. The next call settled it.
5. The guard marker errors in `impactset`: needed to confirm a concrete trigger that the task's code causes.
