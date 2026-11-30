```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each function and branch the diff adds or changes against concrete inputs and failure paths.

**Per function or branch: the case I ran, and whether it is correct**

- `shedarbiter.Call.settleFresh` (internal/shedarbiter/call.go:197-288)
  - **Case:** `Prompt` fails (`parentdirective`, `editdirective`, `editScope` or the main stencil read), including a `NewerBoardCopyError`. The error returns before `WriteArbiterAttempt`, so no directory or record is left and `ListArbiterAttempts` counts nothing. Every read wraps with `%w` (prompt.go:95-97, 133-135; `parentdirective` `%w`; `editdirective` `%w`), so the type survives. **Correct.**
  - **Case:** a render input that depends on the attempt existing. `AmendmentTarget` in production is `arbiterAmendmentTarget(recipeTarget, planApproved)` (loomcli/arbiter.go:205-226). It reads the plan approval, not the attempt. `VerdictPath` is a path join on `dir` and creates nothing. **Correct.**
  - **Case:** `WriteArbiterAttempt` fails after a good render. The error returns, nothing is spawned and the order is the same as before. **Correct.**
- `sheddriver.TacklerCall.settleFresh` (internal/sheddriver/tackler.go:201-277)
  - **Case:** `RenderTacklerPrompt` fails, for example on an empty stencils dir or empty `Recipe`/`GotoRows`. It returns before `WriteTacklerAttempt`, and `Snapshot` runs before but writes nothing. The tackler read wraps with `%w` (tacklerprompt.go:66-69). **Correct.**
  - **Case:** start fails after the record. `c.handBack(attempt, CauseDied, ...)`, as before. **Correct.**
- `goDriver.handOver` refactor (drive.go:530-542)
  - **Case:** `OnDiskBuild` fails. `trackStop(untracked)` uses the same `classOf(stop,{},{})` as the base, then hands back. **Correct.**
  - **Case:** success. It delegates to `handOverTo`, whose append-failure path retracks to the same class as the base. **Correct.**
- `goDriver.handOverOnNewerBoardCopy` (drive.go:557-593)
  - **Case:** `judgeErr` is plain `errors.New`, or `HandOver` is nil (batten). Returns `(false, nil)` and the caller hands back. **Correct.**
  - **Case:** the error arrives wrapped through `Seam.Judge`, then `call.Settle`, then `Prompt`, which is the `fmt.Errorf` `%w` chain. Batten's `arbiterSeam` and both tackler wirings return the error unchanged (seam.go:21-28; drivewiring.go:324-330; battencli/drive.go:330-340). `errors.As` matches. **Correct.**
  - **Case:** `OnDiskBuild` errors. Warns and hands back. **Correct.**
  - **Case:** running and on-disk are both unlabelled (`"unknown" == "unknown"`). Hands back. **Correct.**
  - **Case:** running is `abc-modified` and on-disk is `abc`. The labels differ, so it hands over. The successor's `writtenByNewerBinary` sees an equal revision, so it does not refuse. One hand-over, and it works. **Correct.**
  - **Case:** `ReadSettleRecords` fails. Hands back with a Warn. **Correct.**
  - **Case:** `handedOver` is true under the on-disk label. Hands back. **Correct.**
  - **Case:** `holdPause` returns `ctx.Err()`. Returns `(true, err)` with nothing recorded and the stop record untouched, the same as `handOver`. **Correct.**
  - **Case:** the stop is open in the record at the key as `review-escalation`. `untracked` becomes `review-escalation` and the stop is retracked as `stale-build`. In `handOverTo`, `ensureTracked` is a no-op because the stop is already tracked at the key. The record is stamped `stale-build`. **Correct.**
  - **Case:** the stop is open as `budget-escalation`. Same as above, and `untracked` keeps `budget-escalation`. **Correct.**
  - **Case:** there is no stop record (`StopRecord.Path == ""`) or the record is unreadable. `settleStop` already tracked the stop in memory (`trackStop` sets `d.stops` even when `saveStops` is a no-op), so `untracked` takes that class. **Correct.**
  - **Case:** a long pause between the reads and the hand-over. See F1 and F2. **Not fully correct.**
- `goDriver.handOverTo` (drive.go:602-624)
  - **Case:** `AppendSettleRecord` fails on the new path. `trackStop(untracked)` restores `review-escalation`. `handBackAs`, then `ensureTracked` (no-op), then the hand-back stamped `review-escalation`, and `recordHalt` counts it under that class. **Correct.**
  - **Case:** `SpawnSuccessor` fails. The run stays parked and the exit is `ExitHandOver`, as before. **Correct.**
- `goDriver.tackle`, error branch (drive.go:715-720)
  - **Case:** `ErrTacklerResumeReturned` goes to `arbitrate`, then the arbiter's newer copy, then the hand-over. **Correct.**
  - **Case:** the tackler's own newer copy at a blocked stop. Hands over, with `untracked` the class `settleStop` tracked. **Correct.**
  - **Case:** `ErrTacklerUnavailable`. Hands back unchanged. **Correct.**
- `goDriver.arbitrate`, error branch (drive.go:807-813)
  - **Case:** newer copy after a tackler escalate. The successor's `resumeOpenAttempt` finds the tackler attempt still open, because a hand-over record is not a hand-back for `attemptClosed`. `settleExisting` then reads the escalate verdict and re-runs `arbitrate` with the case brief. Nothing is lost or respawned. **Correct.**
  - **Case:** newer copy at an awaiting review escalation. The successor finds no arbiter attempt (render-first), steps, and reaches the arbiter again on the new build. **Correct.**
- Successor bound
  - **Case:** the successor of build B hits a refusal again at the same key (a copy written by a build newer than B). On-disk equals running, so it hands back. One hand-over per stop per build. **Correct.**

**Findings**

1. **F1. LOW, class `design`.** `internal/sheddriver/drive.go:563-584`, `handOverOnNewerBoardCopy`. It reads `OnDiskBuild`, compares it with the running build and checks `handedOver`, and only then runs `holdPause`.
   - A pause can hold for a long time. If the on-disk lym is replaced during it, the hand-over record carries the old on-disk label (drive.go:604-606). The successor, spawned from `seam.Executable` (drive.go:618), is the newer binary.
   - So the build the settle record names is not the build that runs, and `handedOver`'s per-build bound is checked against a label that no driver ran.
   - If the on-disk binary became the running build during the pause, one useless hand-over is spent. The successor's own running-build check bounds it, so the D3 bound still holds.
   - `handOver` reads after `holdPause` (drive.go:531-536). The new path reverses that order.
   - Evidence: drive.go:563-584 against drive.go:530-536.
2. **F2. LOW, class `design`.** `internal/sheddriver/drive.go:582-592`. After `holdPause` returns, the new path hands over with no `recheck`.
   - A pause that starts while the judge call runs and is lifted after an orch goto or resume leaves the run moved.
   - `handOverTo`, through `handBack`, still parks the run, records halt facts on the old stop's history index (`recordHalt`) and sends the parent a notice for a stop the run has left.
   - On the rule-table path, `settleStop` holds and then rechecks before `handOver` (drive.go:456-474). The new path, reached from inside `tackle`/`arbitrate`, has only a hold.
   - Evidence: drive.go:582-592, drive.go:1315-1320, stopidentity.go:253-283.

Outside my lens: the `handOverTo` doc line "It first retracks the stop under untracked" (drive.go:599) misstates the code, which retracks only when the append fails (drive.go:607-608). That is for the comment or affected-set reviewers.

Tool calls: none. My inherited context held every definition the procedure needed.
