---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/start.go:759
    summary: renewOrchAccount resumes the session shuttle's run record names from launch time, not the session the watcher recorded after a refresh or distill clear, so the relaunch drops the orch back into its pre-clear conversation
    fix: "In renewOrchAccount, replace `st.SessionID, st.RunDir = renewal.SessionID, renewal.RunDir` with: keep the loaded `st.SessionID` when it is non-empty and `st.Strand == strand.GUID`, and take `renewal.SessionID` only when `st.SessionID` is empty (the state adoptListedStrand just reset); always set `st.RunDir = renewal.RunDir`, whose record the renewal moved. Add a row to TestStart_LiveOrchAccountCheck in internal/orchcli/accountrenew_test.go that seeds the orch state with `SessionID: \"sess-cleared\"` on strand g1 while the fake renewal reports `SessionID: \"sess-1\"`, and asserts the started spec's ResumeSessionID is `sess-cleared` and its ResumeRunDir `/runs/g1`; the existing rows seed no SessionID and keep resuming sess-1."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/start.go:755
    summary: RenewLaunchedAccount rewrites the run's account.json before the relaunch, and a LoadState or relaunchStrand failure before the strand is removed leaves the orch on its old account under a record naming the new one, so every later check passes and the orch is never moved
    fix: "Give internal/shuttleengine/accountkeeper.go's AccountRenewal a field `Restore func() error`, which RenewLaunchedAccount in internal/shuttleengine/claudeengine/accountrenew.go sets on a move to a closure that writes back the `launchedAccount` it read (when `recorded` was false, the closure removes the record file instead; that writeLaunchedAccount cannot express a missing record is unverified, so a remove through os.Remove on filepath.Join(runDir, launchedAccountFileName) under lockPathOf is the fallback). In renewOrchAccount, when LoadState fails, or relaunchStrand fails while the old strand is still listed live (re-list through c.strands.Strands and soleOrchStrand), call renewal.Restore when it is non-nil and join its error into the returned one. Add a row to TestStart_LiveOrchAccountCheck whose creel or withdraw step fails after a moved renewal, asserting Restore ran."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/orchcli/start.go:686
    summary: "An orch with no live strand resumes on the account its run record names, with no check: after account set the move reports not-running, and the next bring-up's StartRelaunch resumes on the old account, contrary to moveAccount's doc (\"left to its next bring-up, which launches on that account\")"
    fix: "In startOrch's `orchengine.StartRelaunch` branch, when hasStrand is true, call `c.renewAccount(strand.GUID, false)` (when renewAccount is non-nil) before relaunchStrand; on a moved renewal set `st.RunDir = renewal.RunDir` so the resume reads the moved record, and on an error add the same warning renewOrchAccount adds and go on. Unverified: that shuttleengine.FindRun finds the run of a listed dead strand; read internal/shuttleengine/rundir.go:372 first. If no strand is listed, leave the branch as it is and change the doc comment of moveAccount in internal/orchcli/moveaccount.go to say the next bring-up resumes on the recorded account and the bring-up after it checks it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/watch.go:252
    summary: Beam-up and the detached move now remove and relaunch the orch strand while its watcher is live, and the watcher's own usage-limit or refused-resume restart relaunches through relaunchOrch without start.lock, so the two can race into two orch strands or remove a just-launched one
    fix: "In the relaunch closure in internal/orchcli/watch.go, acquire `lock.AcquireWriteLock(c.paths.StartLockPath)` around the restart, then reload the state with orchengine.LoadState; when the loaded Strand differs from the st.Strand the restart was asked for, release the lock and return the loaded state without relaunching. Unverified: that no caller of relaunchOrch already holds start.lock (relaunchOrch's other callers were not read), and that beam-up's WaitWatcherGone at start.go:675 only times out while the watcher waits on the lock rather than deadlocking."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/claudecli/placeaccount.go:245
    summary: account set writes beam.account to the worktree layer, but beam.account is CategoryNone and a local-layer value wins in the lookup, so the verb reports the orch moving while its setting stays unchanged
    fix: "In setPlaceAccount, before the config write, build the chain with `hubgeom.TaskSettingChain(prime, slug)` (prime from hubgeom.PrimeWithoutGit(location), slug empty for the prime and location.WorktreeName for a beam, as tasksAccountToKeep does) and call `dobbyengine.LookupOrchAccount(chain)`; when the returned place equals `configengine.LocalFile(location.AnchorPath(), beamsetting.Module)`, refuse with an error naming that file and the way forward `lym config beam --layer local --unset account`, run in the worktree. Read it through dobbyengine, not configengine.TopLevelValue, since PATTERN-config-layers lets only dobbyengine's lookup read a per-task beam setting. Unverified: that configcli accepts --unset together with --layer local."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/orchcli/moveaccount.go#StartAccountMove
    summary: The acceptance criteria's tier1 cases have no test that would catch their break; the detached child completing the relaunch after the caller exits is a no-op under go test, awaitExit and the move-account verb are untested, and Runner.RenewAccount with its orchcli wiring is never driven, only a fake
    fix: "Add a tier1 test in internal/orchcli that runs moveAccountCmd through clihelp.ExecuteIn with --after-pid naming a short-lived child process the test starts and waits on, over the start harness with a fake renewAccount, asserting the relaunch starts only after that process exits; and add a tier1 row, in internal/shuttleengine's runner tests, that drives Runner.RenewAccount over a recorded run on `default` and asserts the moved record and the RunDir and SessionID it returns. Unverified: that the start harness can run under the cobra verb, and that a runner fixture with an account-keeping engine exists in internal/shuttleengine's tests."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/claudecli/placeaccount_integration_test.go#TestSetPlaceAccount_PrimeMovesTheOrchAndKeepsTheTasksAccount
    summary: account set in a beam has no test, so a wrong chain in tasksAccountToKeep's beam branch, with its head override, would write a task_account that moves every task below the beam onto another account unnoticed
    fix: "Extend TestSetPlaceAccount_PrimeMovesTheOrchAndKeepsTheTasksAccount with a beam step: build the hub with a beam through hubforge (a Shape that makes a beam worktree; unverified that hubforge offers one, read internal/hubforge's Shape first), set beam.account in the prime to a letter, run setPlaceAccount in the beam with shuttleengine.WorktreeBeam, and assert the beam's own task_account holds the prime's letter and the beam's orch account the new value."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section calls the door two-way, but the diff's code commits and pushes beam.yaml through the config verb and deletes a slug's account row in beam create; its blast radius \"orch\" leaves out beam create and the tasks' accounts the diff can break"
    fix: "In _lym/landing/summary.md's `## Merge danger` section, set the door line to `**Door:** one-way` and the blast radius line to `**Blast radius:** hub`."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/moveaccount.go:366
    summary: When the renewal fails, renewOrchAccount turns it into a warning and the detached move exits ok with action already-running, though account set already told the caller the orch resumes on the new account
    fix: "In moveAccount, compare len(report.Warnings) before and after renewOrchAccount; when it grew, return an error carrying the new warning text instead of the already-running report, so the child's envelope in the watch log reads as failed."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/claudecli/placeaccount.go:263
    summary: When StartAccountMove fails after the config write, the error names only beam.account and drops the beam.task_account value it already wrote and committed
    fix: "In setPlaceAccount's StartAccountMove error, when taskAccount is non-empty, add to the message that beam.task_account is set to that value, named through configengine.KeyName(beamsetting.Module, beamsetting.TaskAccountKey)."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchcli/start.go:657
    summary: "startOrch's doc comment still says a live strand with a live watcher is left alone and one with a dead watcher only gets a watcher, but both branches now relaunch with a resume when the account check fails"
    fix: "In startOrch's doc comment, add that a live strand whose run's account fails the check against the orch's setting is relaunched with a resume on the account the setting resolves to now, whatever its watcher."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/claudecli/cli.go:164
    summary: "The Long help says set writes into beam.task_account the account the tasks \"ran under\", but it writes the account the tasks resolve to before the change"
    fix: "In accountSetCmd's Long text, replace \"the account its tasks ran under\" with \"the account its tasks resolve to now\"."
  - id: F13
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountrenew.go:45
    summary: With always set, settleRow writes the row and records an auto pick in the ledger even when the resolution lands on the launched number and nothing moves, so the explain view lists a pick that launched nothing
    fix: "In RenewLaunchedAccount, under always, decide the row first without recording (read the account file with readAccountFile and call c.decideRow with rowAtLaunch and c.accountSetting), return with nothing moved when its number equals launchedNumber, and only otherwise call settleRow."
---

### [BLOCKING] The relaunch resumes the launch-time session, not the orch's current one

**Location:** internal/orchcli/start.go:759

**Issue:** `renewal.SessionID` is `RunState.SessionID` from `FindRun` (`internal/shuttleengine/session.go:69`), which only a launch or relaunch writes (`relaunch.go:77`, `accountrelaunch.go:271`).
A refresh or distill clears the conversation in the same process; the new session id reaches only the orch state, through the watcher's `recordSessionID` (`internal/orchengine/watcher.go:454-458`), read from the newest session signal (`internal/shuttleengine/sessionread.go:132`).
The usage-limit relaunch D12 names as its model resumes from that orch state (`internal/orchcli/watch.go:252-261`).
Overwriting `st.SessionID` resumes the pre-clear conversation and drops what the cycle handed off, on every D12 and D13 relaunch after a cycle.

### [BLOCKING] A failed relaunch leaves account.json moved while the orch runs on

**Location:** internal/orchcli/start.go:755

**Issue:** `RenewLaunchedAccount` writes the new account into the run's record (`accountrenew.go:56`) before `renewOrchAccount` loads the state and relaunches.
`relaunchStrand` can fail at `orchReceiver`, `newCreel` or `withdrawFirst` (`start.go:815-826`) before it removes the strand.
The orch then keeps running on the old account, the record names the new one, and the next beam-up's check reads the new number and passes, so D12 is defeated with no trace.

### [MEDIUM] A dead orch resumes on its recorded account unchecked

**Location:** internal/orchcli/start.go:686

**Issue:** The `StartRelaunch` branch resumes through `resumeOrch` with `st.RunDir`, and `resolveLaunchAccount` takes the account that record names (`accountenv.go:121-126`) without any check against the setting.
`moveAccount` reports `not-running` for an orch with no live strand and its doc says the next bring-up launches on the new account; that bring-up resumes on the old one, and only the bring-up after it moves the orch.

### [MEDIUM] Relaunch under a live watcher races the watcher's own restart

**Location:** internal/orchcli/watch.go:252

**Issue:** Before the diff, beam-up relaunched only after `WaitWatcherGone` (`start.go:675`).
The new live-watcher branch and `moveAccount` remove and relaunch the strand while the watcher runs, and the watcher's restart (`orchengine/restart.go:43-58`) calls `relaunchOrch` without `start.lock`.
An operator moving the account just as the orch hits a usage limit runs both at once.

### [MEDIUM] A local-layer beam.account silently wins over account set

**Location:** internal/claudecli/placeaccount.go:245

**Issue:** `beam.account` is `CategoryNone` (`internal/dobbyengine/config.go:183`), so a worktree's local file may set it, and `configengine.TopLevelValue` reads the local layer first (`layers.go:628`).
The config verb writes the worktree layer, the verb reports the orch resuming on the new account, and the detached move resolves the unchanged local value.

### [MEDIUM] Acceptance criteria's tier1 cases have no test

**Location:** internal/orchcli/moveaccount.go#StartAccountMove

**Issue:** The D13 criterion asks for a tier1 test that the detached child completes the relaunch after the caller exits; `StartAccountMove` returns at once under `go test` (`moveaccount.go:284`), and `awaitExit` and the `move-account` verb are never run.
The D12 criterion's relaunch of an orch on `default` is covered only by a tier0 engine test and an orchcli fake; `Runner.RenewAccount` and its wiring at `orchcli/cli.go:209` are never driven.

### [MEDIUM] account set in a beam is untested

**Location:** internal/claudecli/placeaccount_integration_test.go#TestSetPlaceAccount_PrimeMovesTheOrchAndKeepsTheTasksAccount

**Issue:** Only the prime is driven; `tasksAccountToKeep`'s beam slug and its head override (`placeaccount.go:279-288`) never run, and a wrong value there moves every task below the beam.

### [MEDIUM] The change description's merge danger understates the door and radius

**Location:** _lym/landing/summary.md

**Issue:** The rubric makes a two-way door a finding when the diff deletes data or pushes outward.
The config verb's write commits beam.yaml and starts a push (the integration test sets `FABRIC_SKIP_PUSH` for that reason), and `resolveBeamAccount` drops the slug's account row.
A wrong change can break `lym beam create` and the tasks' accounts, beyond the orch.

### [LOW] A failed renewal in the detached move reports already-running

**Location:** internal/orchcli/moveaccount.go:366

**Issue:** `renewOrchAccount` swallows the renewal error into a warning (`start.go:747-750`), and `moveAccount` then reports `already-running` with an ok envelope.

### [LOW] The move-start failure hides the task account already written

**Location:** internal/claudecli/placeaccount.go:263

**Issue:** `setPlaceAccount` returns the written task account beside the error, but `RunE` prints only the error, so the operator is not told `beam.task_account` changed.

### [LOW] startOrch's doc comment is stale

**Location:** internal/orchcli/start.go:657

**Issue:** The comment says a live strand is left alone or only gets a watcher; both branches now relaunch on a failed account check.

### [NIT] The Long help says "ran under"

**Location:** internal/claudecli/cli.go:164

**Issue:** The written task account is the lookup's resolution before the change, as the docs say, not an account a session ran under.

### [NIT] An always renewal records a pick that launched nothing

**Location:** internal/shuttleengine/claudeengine/accountrenew.go:45

**Issue:** Under `auto`, `settleRow` calls `pickRow` and `recordPick` before the comparison with the launched number, so a renewal that moves nothing still leaves a pick record.

## Rejected

- code-scope F-scope-1 (the run-session refusal passes an orch in a task worktree): the refusal guards a task's own run sessions, which a beam's orch is not; D13 asks that the orch's own shell may run the verb, and the record forbids no orch from pinning a task.
- code-tests F-T1 and F-T2: the regression rows they ask for are folded into F2's and F1's fixes.

## Focus notes

Settled with no finding: the detached child is started with `Setsid`, and by the time it removes the old strand the calling verb has exited, so it is outside the descendant closure `killStrandPanes` reaps; it survives the pane's teardown, and the pane's scope it stays in is not stopped.
`tasksAccountToKeep` reads the account the tasks resolve to before the change, in the prime and in a beam, and the config verb's output stays inside the buffer, so the verb prints one envelope.
`resolveBeamAccount` reads the setting the beam's first orch launch resolves, a rerun's pair files included, and dropping the row removes only a record the next launch rewrites.
