```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I traced each function and branch the diff adds or changes through concrete inputs, including empty values and failed calls.

**Per function or branch: the case I ran and the result**

- `runNotices` / `runNotice` and the `quietRuns` fill. Case: `ReadChild` is nil, so `quietRuns` stays nil and `severeHalts` returns early. Case: `ReadState` fails, so the map is already reset to empty and no idle stall opens. Case: a quiet finding fills `quietRuns[slug]` with the newest activity. Correct.
- `readRunningStalls`, row sight. Case: first sight with `Modified` zero gives `Since=now`. Case: the same row and history length keeps the recorded sight. Case: a new history length resets the sight. Correct.
- `readRunningStalls`, idle branch. Case: quiet, with no declared wait, opens the stall with `Since=now` and key `idle-<row>-<activity s>`. It is chased `HaltChaseMin` of awake time later. Correct.
- `readRunningStalls`, `DeclaredWait` error branch. Case: `keep(idle, overrun)` with a recorded idle stall that is now due. **Wrong.** The stall is chased with an empty detail (finding 1).
- `readRunningStalls`, overrun branch. Case: 59 minutes stood skips the computation. Case: 61 minutes with no phase for the row gives the 180-minute fallback. Case: a 1800 s median over 5 runs gives 90 minutes. Case: a 600 s median gives the 60-minute floor. Correct.
- `overrunBound`. Case: nil `RowPhase` gives the fallback. Case: an empty recipe gives no table, so `held` is false and the fallback applies. Case: `Runs=4` gives the fallback. Correct.
- `timingMedians`. Case: the first call with nothing kept computes and writes the state. Case: a restart with medians kept under 6 hours old reuses them. Case: medians over 6 hours old with a failed computation return the old phases, and the next try waits 30 minutes. Case: nothing kept and a failure gives nil, so the fallback applies. Case: the state write fails, so it logs and the in-memory medians are still used. Correct.
- `readStallHolds`. Case: factor 0 gives nil and counts as read. Case: `Holders` fails, so the stalls are kept and the failure is logged. Correct, but see finding 1 for the kept gate stall.
- `readGateStalls`. Case: the worktree does not resolve, so no stall opens and the recorded gate stall is dropped. Case: a hold at 52 of 52.5 minutes is skipped. Case: 53 minutes opens a stall with `Since` at the hold's start, chased at once because `chaseDue` is 0. Correct.
- `readVerifyStall`. Case: nil seam gives none. Case: a marker that is waiting or paused, or whose process is gone, gives none. Case: a running marker past `GateHoldMin` opens a stall that is chased at once. Case: a read error keeps the stall and is logged with "no verify chase", yet a kept unchased stall is still chased (finding 1). The marker path, `Dir(anchor)/marker`, matches the writers (`hubgeom/webstergeom.go:40`, `loomcli/wiring.go:968`).
- `declaredWait`. Case: a running child at a wait-reminder row or an `AwaitRows` row gives true. Case: nil `DeclaredWait` gives false. Case: an error gives `ok=false`. Case: the `runfsm.Parked` branch is unreachable (finding 3).
- `battencli.DeclaredWait`. Case: an absent worktree gives false with no error. Case: a park mark at any row gives true. Case: Raddle-Write in interactive mode with session 2, proposed session 2, no approval and no approval file gives true. Case: an approval file gives false. Case: session 0 gives false. Correct against D5.
- `battencli.VerifyRunning`. Case: a malformed marker returns the error. Case: a dead PID gives none. Correct. `marker.Started` is rewritten when the verify passes from waiting to running (`verify.go:437`), so the bound counts from the run's start.
- `readNoticeChild`, recipe read. Case: `ReadChildRecipe` fails, so it logs and the recipe stays empty. The outer `err` is not read again before `return child, true, nil`. Correct.
- `gateHolds` with `chasedHold`. Case: a chased gate stall at the hold's key skips the notice and keeps the key. Case: a failed send leaves `ChasedAt` zero, so the notice goes. Case: a pause holds the stall unchased, so the notice goes. Case: autonomy off means no stall, so the notice goes. Case: full autonomy with `ErrNoOrchStrand` skips the notice (finding 2).
- `holdsByKey`. Case: one PID holding two slots gives one hold. Correct. This is the same grouping the code had before.
- `gateHoldLine` and `gateHoldFacts` split. The notice text is unchanged. Correct.
- `chaseStall` with `slowKind`. Case: an idle or overrun stall chased under full is never posted. Case: a gate stall at 53 minutes is chased and then posted at 64 minutes. Correct.
- `stallElapsed` and `chaseDue`. Case: halt, driver and question stalls still count wall time. Case: arbiter and unsettled stalls still count awake time. Case: the new kinds count awake time. Case: gate and verify are due at 0. The existing kinds are unchanged. Correct.
- `chaseLine` and `stallPostLine` for the new kinds. Case: the gate line takes `detail`, and the post counts minutes from the hold's start. Correct when the detail is filled (see finding 1).
- `holdSevere` and `sameSevere` with the row sight. Case: a pause keeps the sight. Case: a halted child resets it, because `next` starts as `SevereState{}` with no `Row`. Correct.
- beamcli `timingMedians`. Case: nil `Seconds` reads as 0 with 0 runs, so the fallback applies. Correct. It uses `context.Background()` (finding 4).
- `reportcli.ComputeTiming` refactor. It runs the same steps in the same order, and each error is returned. Correct.

**Findings**

1. **MEDIUM**, design, `internal/dobbyengine/runstall.go` (`readRunningStalls`'s `keep`, `readVerifyStall`). After a failed read, the stall is still chased with an empty chase line, while the log says no chase goes.
   - Evidence: `keep` appends `liftStall(stall, now)` with `detail` unset (diff `runstall.go` 418–424). `StallState.detail` is "read anew on each tick and never kept" (diff `severe.go` 601–603). `severeRun` runs `chaseStall` over every entry of `next.Stalls`.
   - The chase lines are built as `%s %s %s: running at %s with every agent idle since %s…`, `%s %s %s: %s; way forward…` and `running at %s %s` (diff `severe.go` 705–713).
   - Case: an idle stall opens at T. At T+10m, `DeclaredWait` errors, so `keep(idle)` runs and `chaseStall` sends `[dobby chase] task idle-Plan-Write-…: running at Plan-Write with every agent idle since , its driver alive…`. Meanwhile the log line reads "the run's declared wait is unreadable; no idle or row-overrun chase" (diff `runstall.go` 393).
   - The same happens to a kept gate stall after a failed `Holders` read: its line reads `…gate-100|…: ; way forward`. A kept verify stall after a failed marker read, where the log reads "no verify chase" (diff `runstall.go` 500), gets the same empty line.

2. **LOW**, design, `internal/dobbyengine/gatehold.go` (`chasedHold`) together with `severe.go` (`chaseStall`). Under full autonomy, a gate chase that found no orch strand counts as sent, so the notice is skipped as well. No line about the hold goes out, though D7 says "while ... its send fails, the notice goes as today".
   - Evidence: `chaseStall` sets `ChasedAt` when `err == nil || (level == AutonomyFull && errors.Is(err, ErrNoOrchStrand))`.
   - The notice takes a separate route, `orchcli.NotifyRunFrom` (`internal/beamcli/dobbydeps.go` 603–606), which the missing strand need not block.
   - The change description calls this a deliberate choice. The severe post 10 minutes later is the only line about the hold.

3. **LOW**, design, `internal/dobbyengine/runstall.go` (`declaredWait`). The `run.Run == runfsm.Parked` branch can never be reached.
   - Evidence: `severeHalts` calls `severeRun` only when the run is driven, `driven := … && !parked(run)` (`severe.go` around line 253), and `parked` is `run.Run == runfsm.Parked` (`parked.go:28`).
   - A batten-halted run's child is not running, so `readRunningStalls` is skipped for it (diff `severe.go` 651).
   - Behaviour is still right, because parked runs get no stall at all. The branch is dead code.

4. **LOW**, design, `internal/beamcli/dobbydeps.go` (`timingMedians`, diff line 33). The computation runs with `context.Background()`, and the `TimingMedians` seam takes no ctx. Stopping the dobby therefore cannot cancel the whole-archive read or the `journalctl` call (`machineSleeps(ctx, …)` in `reportcli.ComputeTiming`) while it runs inside a probe tick.

I created no throwaway repository.

Tool calls:
1. `readNoticeChild` in full, the gate-hold `Post` wiring, `saveSevere`, and the `NewPaths` callers: to check where `err` flows after the recipe read, where the gate notice goes, and the marker path. My context held only the diff hunks.
2. `verifytree` `NewPaths`/`Dir` and the `VerifyDir` writers: to confirm that `VerifyRunning` reads the same marker path that `Verify` writes.
