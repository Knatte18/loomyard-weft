```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff, one concrete case per changed function, branch and error path.

**Cases run**

`internal/verifytree`
- `farmOutage.nextPause`
  - Nil wait returns 0: correct.
  - `Limit` 5m gives 2m, 3m, then 0: correct.
  - `Limit` 0 gives 0, so the first result returns: correct.
  - 4h limit gives 2, 4, 8, then 15m pauses, about 19 in all. That stays within `verifyLogKeep` = 20 logs: correct.
- `farmOutage.hold`
  - `Site.Hold` nil: the marker's directory already exists, because `runAndRecord` made it. Correct.
  - Marker write fails: the error returns, with the `waited` so far kept by the defer. Correct.
  - `Sleep` cancelled: the error wraps ctx's, the marker is removed and `d` is not counted. Correct.
- `Verify`
  - Farm fault, then a pass, a skip, a dirty tree or a real failure: returns at once with `FarmWaited` set. Correct.
  - Fault, then an operator pause: the loop goes back to the dirty check and `waitOutPause`. Control flow is correct; the time accounting is not (finding 1).
  - Error returns: the deferred `FarmWaited` is still set. Correct.
- `Result.UnjudgedStop`: `FarmWaited` 0 gives the old text, above 0 the new text. A crash after a wait gives the crash text. Correct.
- Fault detection for the issue's own case, "no peer can take the run":
  - `failPlacement` sets `farmFault`.
  - Both `awaitPeersAhead` and a halted run then print the farm fault line through `closeHalted`.
  - The new wait is reached. Correct.

`internal/loomshed`
- `NewVerifyGate`
  - Failed tests run alone meet a fault: `namedFailures` is false, so the full command runs and waits. Correct.
  - Baseline merge then a second arrival: `waited` sums both. The sum is correct; the bound is not (finding 2).
  - Error return: `Waited` is set. Correct.
  - Budget clock during a pause: finding 3.
- `redFirstGate.reportingWait` and `verify`
  - Exempt, or held on the same tree: 0. Correct.
  - Fault until the limit: terminal, with the waited time. Correct.
  - One package green and one faulted: the farm fault outranks the exit code, so the check reruns. Correct.
- `darnWrite.Call`
  - Empty reason, or an unjudged reason with no lead: gains `darnResumeWayForward`. Correct.
  - Budget reason: gains the resume step alone. Correct.

`internal/gatefixer`
- `spawnAndJudgeAgain`: pass, failure and spawn refusal all keep `failed.Waited`. Correct.
- `guarded`: several fixer rounds accumulate, and the early returns keep `result.Waited`. Correct.
- An error in `waitThenRun` drops the inner wait, but `evaluateGate` ends the run on any error, so nothing reads it. Correct.

`internal/shuttleengine`
- `evaluateGate`: `Waited` 0 changes nothing, and 2h moves the deadline by 2h. Correct alone; the overlap with a pause is finding 1.

`internal/shedadapters`
- `gateFailedReason` and `terminalGateStop`
  - Empty reason, a reason with no log lead, and a reason with a note ahead of the lead: correct.
  - Only terminal findings reach this path, and the cold fixer's reply is never appended to those. Correct.

`internal/gatecli`, `internal/gateslot`
- `renderFailureReport`: a long budget finding stays whole, and any other long line is cut. Correct.
- `IsBudgetFindingLine`: an indented line is true, an empty line false. Correct.
- `BudgetFindingLines`: the indented copy and the whole line are now equal, so they count once. Correct.

`internal/loomcli`
- `verifyWaiting`: the farm state counts from `WaitStarted`. Correct.

**Findings**

1. LOW, design, `internal/shuttleengine/wait.go:1682`
   - Summary: a farm pause that overlaps an operator pause is credited to the writer's deadline twice.
   - Case: a farm pause of 15m lies inside a hub pause. `hold` sleeps on and counts 15m, so `evaluateGate` adds 15m. The next `observePause` also adds the pause interval, which covers the same 15m.
   - Result: the deadline moves 30m for 15m lost, and up to 4h too far over a long pause.
   - Evidence: `internal/verifytree/farmwait.go:64-67`; `observePause` in `internal/shuttleengine/wait.go:419-422`; `Excluded` in `internal/pauserecord/record.go:285`, which removes overlaps only among its own intervals.

2. LOW, design, `docs/gate-farm.md:1055-1057`
   - Summary: "Once they have paused four hours in all, the row halts" is not what the code does.
   - Cause: `farmOutage` is new in each `Verify` call, so the four hours apply per call.
   - Case: the first arrival pauses 3h and ends budget-only behind its baselines. The parent merge moves the tree, and `arrive(false)` may then pause 4h more. The red-first gate has its own 4h, and so does each later arrival.
   - Reported time: the halt text names only the last call's wait, while `GateResult.Waited` holds the sum.
   - Evidence: `Verify` in `internal/verifytree/verify.go` (`outage := farmOutage{...}`); `NewVerifyGate` in `internal/loomshed/verifygate.go` (`waited += res.FarmWaited`, `arrive(false)`).

3. LOW, design, `internal/loomshed/verifygate.go:228-231`
   - Summary: the verify budget's clock runs through the farm pauses, so its notice misreports an outage.
   - Case: `darn.verify_budget_min` is 30 and the farm is gone for an hour. `clock.arm()` spans the whole `Verify` call.
   - Result: at 30m the parent reads that the gate "has run past its 30m0s budget and is at attempt 1 … no verify run has failed yet", with no word of the farm. The notice goes out once, so a real overrun after the outage sends none.
   - Evidence: `arm`, `noticeIfSpent` and `verifyBudgetNotice` in `internal/loomshed/verifybudget.go`; `internal/darnengine/template.yaml:5`.

**Tool calls**
1. `internal/gatecli/farmfault.go`, a search for the farm fault line's writers, and `internal/gateslot/farmfault.go`: my context lacked whether the issue's "no peer can take" end prints the line `Verify` looks for.
2. `redfirstrules.go`, `findClosingRuns`, and a search of `redfirst.go`, `rungate.go` and `run.go`: my context lacked how a red-first run ranks a farm fault against its exit code.
3. `failPlacement`, `closing.go`, `closeHalted` and the red-first run loop: these are the spawned gate call's side of the same question.
4. `pauserecord.Excluded`, the `SetGateWaits` callers and `waitmark.go`: my context lacked how overlapping excluded spans are counted.

I created no throwaway repository.
