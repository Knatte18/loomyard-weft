```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function or branch the diff adds or changes, I ran one concrete case and checked the result.

**Cases run**
- `claudeengine.RenewLaunchedAccount`
  - No `account.json`: `numbered` is false, so the run moves. Correct.
  - Letter B=2, launched on 1: the run moves to 2. Correct.
  - Letter C, number not registered: returns a reason plus an error, writes nothing. Correct.
  - `auto`, launched account blocked, every fallback blocked: the pick may return the launched number, which moves nothing. Correct.
  - `always` with `auto` and the same number: `settleRow` still rewrites the row and writes a pick record to the ledger, though nothing launched. Minor, see F6.
- `launchedAccountRefusal`
  - Numbered and letter-matched: passes. Correct.
  - `auto`, account not logged in: fails the check. Correct.
  - `auto`, account blocked: fails the check. Correct.
- `Runner.RenewAccount`
  - Guid not found: returns an error. Correct.
  - Engine without the account capability: renews nothing. Correct.
- `orchCLI.renewOrchAccount`
  - The renewal call fails: a warning is added and the orch is left alone. Correct.
  - Moved, then `relaunchStrand` fails at `newCreel` or `withdrawFirst`: the record already names the new account and is not restored. Defect F2.
  - Moved, then the session to resume is taken from shuttle's run state: after a refresh or distill `/clear` that state still names the session from launch time. Defect F1.
- `startOrch`, dead-watcher branch: the renewal relaunches, then a watcher is spawned. Correct.
- `startOrch`, live-watcher branch: the relaunch runs while the live watcher can run its own restart without `start.lock`. Defect F4.
- `moveAccountCmd` and `moveAccount`
  - No live strand: reports `not-running`. Correct.
  - The renewal fails: the verb exits ok with action `already-running`. Misreported, F5.
- `awaitExit`
  - pid 0: returns at once. Correct.
  - Live pid: polls for at most 30 s. Correct.
- `StartAccountMove` and `startDetached`
  - Log fails to open: returns an error. Correct.
  - Start fails: the log file is closed. Correct.
- `setPlaceAccount`
  - Invalid letter: refused before any write. Correct.
  - Config write fails: returns an error. Correct.
  - `StartAccountMove` fails after the write: the error names `beam.account` only and drops the `task_account` it wrote. Minor, F7.
  - `beam.account` also set in the worktree's local file: the write lands in the worktree layer, which the local layer overrides. Defect F3.
- `tasksAccountToKeep`
  - Prime, no `task_account`: returns the prime's own `beam.account`, else the template value. Correct.
  - Beam on the board: the head is the beam's own place, read through its own files. Correct.
  - `OwnTaskAccount` error: passed back to the caller. Correct.
- `OwnTaskAccount`
  - Empty value in the file: reads as not set. Correct.
- `refuseRunSession`
  - Name that does not parse: passes, the same as the old `TaskSlug` check. Correct.
  - Beam orch: passes. Correct.
  - darn role with a task slug: refused. Correct.
- `resolveBeamAccount`
  - Beam whose worktree is absent: `Absent` is cleared and the lookup goes up the chain. Correct.
  - Rerun with the pair already made: reads the pair's own `beam.yaml`. Correct.
  - Engine without the account capability: returns nil. Correct.
- `createSteps`
  - `ResolveAccount` fails: refused before `StartRun`, naming the rerun. Correct.

**Findings**

F1. BLOCKING, design, `internal/orchcli/start.go:759`. After a refresh or distill, `renewOrchAccount` resumes the session the orch launched with, not the one it is in now.
- The line sets `st.SessionID` to `renewal.SessionID`, which is `RunState.SessionID` from `FindRun` (`internal/shuttleengine/session.go:69`).
- Only a relaunch writes `RunState.SessionID` (`internal/shuttleengine/relaunch.go:77`, `accountrelaunch.go:271`).
- The session id that follows a `/clear` comes from the newest session signal (`sessionread.go:121,132`). The watcher records it into the orch state (`orchengine/watcher.go:454-458`), and the usage-limit relaunch resumes from that orch state (`orchcli/watch.go:252-261`).
- So the D12 and D13 relaunch brings the orch back into an old conversation and drops what the cycle handed off.
- Fix: keep the loaded `st.SessionID` when it is non-empty and `st.Strand == strand.GUID`. Fall back to `renewal.SessionID` only when it is empty, as after `adoptListedStrand`'s reset. Set `st.RunDir = renewal.RunDir` as now.

F2. BLOCKING, design, `internal/orchcli/start.go:755-762`, with `internal/shuttleengine/claudeengine/accountrenew.go:56`. When the relaunch fails, the record says the orch moved but the orch still runs on the old account.
- `RenewLaunchedAccount` rewrites `account.json` before the relaunch. If `orchengine.LoadState` fails, or `relaunchStrand` fails before `RemoveStrand` (`orchReceiver`, `newCreel` or `withdrawFirst`, `start.go:815-826`), the record stays on the new account.
- The next beam-up's check reads the new number from the record, passes, and leaves the orch where it is for good. D12 is defeated with no trace.
- Fix:
  - Have `RenewLaunchedAccount` report the record it replaced. For example, `shuttleengine.AccountRenewal` gains a `Restore func() error` that rewrites the prior `launchedAccount`.
  - Have `renewOrchAccount` call it when `LoadState` or `relaunchStrand` returns an error, joining any restore error into the returned error.

F3. MEDIUM, design, `internal/claudecli/placeaccount.go:259`. `account set` reports success while a local-layer `beam.account` keeps the orch's setting unchanged.
- `beam.account` is `CategoryNone` (`dobbyengine/config.go:183`), so the local layer may hold it.
- The config verb writes the worktree layer (`configcli.go:269`).
- `TopLevelValue` reads the layers last-first, in the order default, worktree, machine, local (`configengine/layers.go:547,628`), so a local value wins.
- The verb then returns ok, the move resolves the old value and moves nothing, and the reply still says the orch resumes on the new account.
- Fix: before writing, read the place's own setting with `configengine.TopLevelValue(configengine.Dirs{Anchor: location.AnchorPath()}, dobbyengine.ConfigSpec(), beamsetting.AccountKey)`.
  - If its path is `configengine.LocalFile(anchor, beamsetting.Module)`, refuse.
  - The refusal's way forward is `lym config beam --layer local --unset account`.
  - Unverified: that `dobbyengine.ConfigSpec` is exported to `claudecli`. I saw it called inside `dobbyengine` only.

F4. MEDIUM, design, `internal/orchcli/start.go:715-727`. Beam-up now relaunches the orch while its watcher is live, and the watcher can run its own restart at the same time.
- The watcher's usage-limit or refused-resume restart calls `relaunchOrch` without `start.lock` (`orchcli/watch.go:252-261`, `orchengine/restart.go:43-58`).
- Beam-up's renewal relaunch, and `moveAccount`'s under `start.lock`, can run alongside it. Each removes and relaunches the strand, which can end in two orch strands or a just-launched strand being removed.
- The existing relaunch path first waits for the watcher to be gone (`WaitWatcherGone`, `start.go:675`).
- Fix: stop the live watcher before a moved renewal relaunches. Or skip the relaunch while the state shows a restart in flight, and leave the account to the watcher's next restart or the next beam-up.
  - Site not fully verified: I did not read whether the watcher marks a restart in flight.

F5. LOW, design, `internal/orchcli/moveaccount.go:366-373`. When the renewal fails, the detached move exits ok with action `already-running`.
- `renewOrchAccount` turns the renewal error into a warning and returns no source (`start.go:747-750`). `moveAccount` then reports `already-running`, and the output goes only to the watch log.
- `account set` has already told the caller the orch resumes on the new account.
- Fix: in `moveAccount`, when `report.Warnings` grew during `renewOrchAccount`, return an error that holds the warning, so the child's envelope reads as failed. Or add a distinct action such as `not-moved`.

F6. NIT, design, `internal/shuttleengine/claudeengine/accountrenew.go:45-51`. With `always` set, `settleRow` writes a pick record to the ledger even when nothing moves.
- An `auto` setting resolving to the launched number still gets a pick record, and `--explain` then lists a pick that launched nothing.
- Fix: resolve without recording when the result equals the launched number. For example, call `decideRow` under the file read, and settle and record only when the number differs.

F7. LOW, consistency, `internal/claudecli/cli.go:116-119`, with `placeaccount.go:262-264`. When `StartAccountMove` fails, the refusal omits the `task_account` that was already written and committed.
- `setPlaceAccount` returns the task account and an error, but the `RunE` branch prints only `output.Err(err)`.
- Fix: name the written `beam.task_account` value in the error text when `taskAccount != ""`.

Outside my lens, for the handler: a dead orch that beam-up relaunches through `StartRelaunch` resumes on its recorded account with no check (`resolveLaunchAccount` → `recordedAccountLaunch`). It stays on a stale account until the next beam-up.

Tool calls:
1. `grep`/`sed` of `configengine/layers.go` `Layers` and `configcli.go:255-275`: my context had `TopLevelValue`'s last-first scan but not the layer order, nor which layer `--set` writes by default.

No throwaway repositories were created.
