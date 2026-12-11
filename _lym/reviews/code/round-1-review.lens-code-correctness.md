```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran concrete cases through each changed function and error path. I found three LOW design issues and one MEDIUM, listed after the case table.

**Cases run (correct unless marked)**
- `Decide`:
  - Off-Linux, program-sender and unknown-verb calls are refused with their own rules. Correct.
  - An orch with an empty target starts in its own worktree. Correct.
  - A typed start in a parented worktree is refused with `RuleScope`. Correct.
  - A gated `loom-driver` start in a parented worktree is served. Correct.
  - A gated start with a spec or prompt is refused. Correct.
  - An ungated start with an empty prompt is refused. Correct.
  - A switch-off or no-tenter start is refused after the scope checks. Correct.
- `newCallerScope`:
  - The prime orch has an empty slug and still passes. Correct.
  - A planner role is refused. Correct.
  - An unknown worktree path is refused. Correct.
- `decideEnd` and `decideRunWideEnd`:
  - An unknown target gives `RuleTarget`. Correct.
  - A task's run-wide end gives `RuleRunWideEnd`. Correct.
  - An orch that does not parent the target is refused. Correct.
  - A stale binding gives a target with no pane. Correct.
- `decideRelaunch`:
  - `loom-resume` of a non-driver or a driver with a gone or mispid'd pane gives `RuleBinding`. Correct.
  - A replay or account move of a live-bound strand is refused. Correct.
  - A replay of a strand with a stale binding is served with no pane, and reed's `ReplayStrand` accepts it. Correct.
- `Place`:
  - Empty ancestry, a pid-0 peer, a record on another socket, a pid mismatch and two records on one pane and pid all refuse. Correct.
  - A stale record beside a matching one is ignored. Correct.
- `liveRunToJoin`:
  - It matches only live runs with no result, and checks the attempt for `loom-step`. Correct.
  - A run whose result is written while its runner is still live is not joined, so a second run starts. This is a narrow race and is accepted.
- `Handler.Serve`:
  - Placement runs before the `Gone` poll, so pid reuse is caught. Correct.
  - A nil body gives a refusal. Correct.
  - `facts()` runs before the platform check, so a non-Linux daemon returns a plain error instead of `RulePlatform`. NIT.
- `Handler.end`:
  - `StopStrand` with no run record falls to `removeStrandIfPresent`, which is safe. The later `strandListed` check then skips the second removal. Correct.
  - A mid-list failure on a run-wide end leaves the run partly ended. Accepted.
- `spawnRunner`:
  - Detach, start, reap and register are in the right order, and a failed register kills the runner. Correct.
  - A later `shuttleRunRoot` failure leaves a running, registered runner while the caller gets an error. See finding 3.
- `brokeredRuns` and `runnerLive`:
  - `runproc.List` prunes dead records, so `EndedNoResult` works. Correct.
  - A dir whose request is unreadable or whose hub differs is skipped. Correct.
  - An unreadable `result.json` aborts the whole listing. See finding 2.
- `runBrokered`:
  - Missing worktree and missing-tenter results are recorded as failed, and an unknown kind or relaunch gives a failed result. Correct.
  - `runBrokeredLoomResume`: `refuseOverUnfinishedMerge` returns false on refusal and has already released the lock, so the `!` plus `released=true` is right. Correct.
  - `refuseRestart` receives a context with no exit holder, so its `SetExit` is harmless. Correct.
- `RunAndSync` / `runBrokeredWebster`: a busy run skips the sync, and a run error plus a sync error is joined. Correct.
- `RelaunchUnderAccount`: an unknown guid and a missing run record both return refusals that name a way forward. Correct.
- Reed:
  - `restoreRecordBindings` handles a pane held by another strand, a pid mismatch and another anchor. Correct.
  - `recordPaneLocked` returns empty for a held or unbound strand. Correct.
  - `killablePaneLocked` returns empty when the pane listing fails, so a launch then replaces no pane. Accepted.
  - The `planReconcile` spare and the own-window keep are correct.
  - The `reclaimDeadNameLocked` index change is sound because the restore does not reorder `st.Strands`.
- Creel `serveBroker`: nil broker, peer error, other-area refusal, program claim and the answer write are in the right order. Correct.
- `ensureCreelWhileTenting`: a config error is returned and nothing is started. Switch off starts nothing. Switch on with a daemon answering returns nil. Correct.
- `shuttleSpecOf`: no refused field is copied. `DisplayAnchor` reaches `render.Anchor`, a closed set of three values within the session, so this is fine.

**Findings**

1. MEDIUM, class `design`: `internal/loomcli/brokerrun.go`, `requireTentedRelaunch` and `armFor`.
   - Every ungated start, replay and account relaunch goes through `c.arm(..., "start")`. `arm` sets `loomPath` and runs `refuseUnservedRecipe` on the worktree's seed recipe.
   - A target worktree whose seed names a non-loom recipe is refused: "run recipe %q is not a loom recipe" (`internal/loomcli/arm.go:154-163,268-270`). A non-loom task pair therefore cannot use the broker's plain start or relaunch.
   - The kinds only need the runner and reed, not the loom run state. The integration test only reaches `arm` through the `loom-step` refusal, so no test pins the plain path.

2. LOW, class `design`: `internal/strandbroker/handlerfacts.go`, `brokeredRuns`.
   - An unreadable `result.json` in any run directory of this hub makes `ReadRunResult` return an error. That error aborts `facts()`, so every verb for every caller fails until someone removes the file by hand.
   - Run directories are also never pruned, so each request rescans every run ever started (`handlerfacts.go:741-768`).
   - A bad run should be skipped with a Warn, like the unreadable-request case.

3. LOW, class `design`: `internal/strandbroker/handlereffects.go:554-558`.
   - If `shuttleRunRoot` fails after the runner has started and registered, `spawnRunner` returns an error. The run is live, the caller is told it failed, and a retry starts a duplicate.
   - Compute the root before `cmd.Start`.

4. LOW, class `design`: `internal/strandbroker/handler.go`, `list` and `runDirOf`.
   - `runDirOf` errors abort the whole list: a worktree that fails to resolve, or a `FindRun` error other than `ErrNoRunRecord`, fails the verb for every strand in scope.
   - A per-strand failure should leave `RunDir` empty and log, not fail the list.

**Tool calls (1)**
- One `git grep` batch, read for four things my context lacked:
  - `refuseOverUnfinishedMerge`'s return convention: false on refusal, lock released.
  - `runproc.List`'s pruning of dead records.
  - `StopStrand`'s behaviour with no run record: it removes the strand if present.
  - `render.Anchor`'s closed set of three values.

I created no throwaway repositories.
