---
verdict: BLOCKING
findings:
  - id: F21
    severity: BLOCKING
    class: consistency
    location: _lym/plan/07-strandbroker-handler.md#Handler.facts
    summary: "Card 7's facts reads every worktree's reed engine Directory to fill Worktree.DriverGUID on every broker request. Directory loads reed.json and fails when it is unreadable, and facts returns that error, so one tent that corrupts its own reed.json blocks every caller's broker request in the hub, its orch's end included. That is the failure F2 removed from card 4, against D2 (reed.json is never read for placement) and D3 (a task editing reed.json cannot block its orch's end). The same read lets a tent-writable reed.json pick which strand Decide treats as the driver."
    fix: "Drop DriverGUID from card 6's Worktree and from the Worktree sentence in card 6's Types list. Give card 6's Record a bool field Driver. Card 7's facts, step 4, stops reading any reed engine Directory: delete the clause about the GUID of each worktree's driver strand. Where card 7 converts the identity records that ScanStrandIdentities answers into card 6's Record, it sets Driver to loomengine.IsDriverStrand(record name); card 7 already lists that function under Uses. Card 6's Decide admits a loom-resume when the target record has Driver true, its Worktree is the target worktree within the caller's scope, and its binding names a pane in Facts.Panes with the binding's pid. It refuses a target whose record has Driver false. Card 6's TestDecide row 'refused for a strand that is not the driver' builds a record with Driver false. The overview's Shared Decision 'Relaunch targets' says 'the run's driver strand, found by its record's name'. No target is added, moved or dropped, so no validate-plan overlay is needed beyond the baseline, which reports ok. Read for this fix: reed's add writes the record's Name from the strand's full name (internal/reedengine/identity.go writeStrandIdentityLocked), and loom's DriverRow tests the directory row's name with the same loomengine.IsDriverStrand (internal/loomcli/driverlaunch.go:140). Unverified: that every driver strand's record name satisfies IsDriverStrand, since I did not read the driver's NameOverride path in internal/loomcli/driverspec.go."
  - id: F22
    severity: BLOCKING
    class: consistency
    location: _lym/plan/08-loom-broker-runner.md#loomCLI.runBrokered
    summary: "Card 8's loom-driver and loom-resume lines start or wake a run's driver without the refusals the real verbs run first. `lym loom start` and `lym loom resume` both call c.refuseRestart before acting (internal/loomcli/start.go:551, internal/loomcli/resume.go:350), which refuses a run a pause covers, a run another machine owns, and a run the act rule does not let act (internal/loomcli/ownercheck.go:104-116). The card names none of them, so a brokered loom-driver or loom-resume acts on a run owned by another machine or a cancelled run. That breaks PATTERN-owner-machine (a start or resume proceeds only when no other machine owns the entry) and PATTERN-run-fsm (the act rule decides what a verb may do). The loom-resume line also runs refuseOverUnfinishedMerge, which takes a *lock.FileLock and releases it on a refusal (internal/loomcli/start.go:226-259), while the card takes no bootstrap lock for loom-resume."
    fix: "In card 8's Intent, give loom-driver and loom-resume a step after the arm and before any start or wake: the runner calls c.refuseRestart with the target run, a buffer for its output writer, and retryStart for loom-driver or retryResume for loom-resume, as start.go:551 and resume.go:350 do, and records a refusal as the failed result with the error text the buffer holds. For loom-resume the runner also takes the run's bootstrap lock (loomengine.LoomBootstrapLock(c.location), as resume.go:340-353 does) before refuseOverUnfinishedMerge, passes that lock to it, and releases it on every path out. The arm sets c.ownerOf at construction (internal/loomcli/cli.go:225) and c.shedPaths in wire, which refuseRestart reads. The line 'it runs lym loom resume's own checks' then names refuseRestart, the park marker and refuseOverUnfinishedMerge. Edit the Intent text only: no target is added or dropped, so no validate-plan overlay is needed beyond the baseline, which reports ok. Unverified: how the runner reads back the exit code that refuseRestart records through clihelp.SetExit on the context it is given; if that context carries no exit holder, the runner builds one the way clihelp.ExecuteIn does for the tier0 test."
prior:
  - id: F1
    status: resolved
    answer: "Added after Discussion (parent, 2026-12-11): loom-resume targets the live parked driver. Cards 6 and 8 and the overview's 'Relaunch targets' decision carry it; the new defects in the carried-out kind are F21 and F22."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
    answer: "Added after Discussion (parent, 2026-12-11): Identity records lie per anchor, and Added after Discussion (parent, 2026-12-11): No-tenter refusal names the lym binary."
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
---

### [BLOCKING] Card 7's facts reads every worktree's reed.json through Directory

**Location:** `_lym/plan/07-strandbroker-handler.md#Handler.facts`

**Issue:** The F1 fix added a `DriverGUID` per worktree to card 6's `Worktree`, and card 7's `facts` fills it from the first row of each worktree's reed engine `Directory` that `loomengine.IsDriverStrand` accepts.
`Directory` goes through `LoadState`, which returns `unreadableStateError` for a reed.json that does not decode (`internal/reedengine/state.go:157-169`), and through `loadOrInitStateLocked` once a session is up (`internal/reedengine/spawn.go:399-406`).
`facts` returns an error and runs for every request, so a tent that corrupts its own worktree's reed.json fails every caller's broker request in the hub.
Card 4 was fixed for F2 so that no reed.json read gates a broker request, and its `TestDaemon_Protocol` row holds it at the daemon; card 7 puts the same read back one layer down.
The record's own `Name` already says which strand is the driver, and the records are outside every tent.

### [BLOCKING] Card 8's loom-driver and loom-resume skip the verbs' restart refusals

**Location:** `_lym/plan/08-loom-broker-runner.md#loomCLI.runBrokered`

**Issue:** After the F1 and F3 fixes, `loom-driver` runs `startLLMDriverArm` and `loom-resume` runs `resumeParkedDriver` straight after an arm and a few checks.
The verbs they stand for run `c.refuseRestart` first: a pause covering the run, another machine owning it and the act rule each refuse there (`internal/loomcli/ownercheck.go:104-116`, `internal/loomcli/start.go:551`, `internal/loomcli/resume.go:350`).
A brokered start or wake of a run owned elsewhere or ended by the act rule therefore goes through, which `PATTERN-owner-machine` and `PATTERN-run-fsm` forbid.
D5 says the runner runs the kind's own code for the target whole, as a fresh process does.
The `loom-resume` line also calls `refuseOverUnfinishedMerge`, whose `*lock.FileLock` argument the card never takes.

## Rejected

- The `loom-step` line arms through `c.arm` and then calls `driverStep`, which reads `c.spec` (`internal/loomcli/drivewiring.go:422`), while `arm` returns the armed spec and only `resolvePersistentPreRun` stores it with `*c.spec = armed` (`internal/loomcli/cli.go:315`).
  Not raised: the hunk is unchanged from the plan as first written, and this round raises new findings only on changed hunks.
  The parent may want the line to say the runner stores the armed spec on `c.spec`.
- The `loom-arbiter` line runs `shedarbiter.NewCall` and `Settle` alone, while `lym loom arbiter` also reads the deferred-findings note, records a resume's rulings and files the notes (`internal/loomcli/arbiter.go:39-66`).
  Not raised for the same reason: the hunk is unchanged.
