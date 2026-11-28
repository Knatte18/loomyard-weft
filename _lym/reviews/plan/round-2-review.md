---
verdict: BLOCKING
findings:
  - id: F16
    severity: BLOCKING
    class: design
    location: _lym/plan/08-resume-restores-detached.md:61
    summary: "The resume restore is never reached on a detached task worktree: `step` and `run` call `wireLanding`, whose `landingBranches` reads `CurrentBranch` and errors on a detached HEAD before `Shed.Step` or `Shed.Run` runs."
    fix: "In card 8, add `internal/loomcli#loomCLI.wireLanding`, `internal/loomcli#landingBranches` and `internal/loomcli#TestWireLanding_FillsTheLandingSeamsPerRecipe` under **Edit:**, and `internal/fabricengine#ReadDetachMarker` and `internal/fabricengine#Topology.PairTaskBranch` under **Uses:**. State in the Intent that on a detached code checkout `landingBranches` takes the task branch from the detach marker when one stands, and otherwise from `fabricengine.NewTopology(cfg).PairTaskBranch(location, location.WorktreeName)`, which reads the records worktree's branch when the task worktree is detached (pairbranch.go:82-141); cfg comes from `fabricengine.LoadConfig(fabricengine.ConfigDirs(location))`. A checkout on a branch resolves as today. Add rows to the wireLanding test: over a pair detached with a marker, and over one detached with none, `wireLanding` returns nil and `Env.Landing.TaskBranch` is the pair's task branch. The combined `validate-plan --overlay` run with these targets passes."
  - id: F17
    severity: BLOCKING
    class: design
    location: _lym/plan/08-resume-restores-detached.md:41
    summary: "A refused restore wraps `ErrLockedCheckRefused`, so `step` reports kind `busy` and the Go driver exits with `another holder has the run`: no halt is recorded and nobody receives the way forward."
    fix: "In card 8, make a restore refusal a blocked halt instead of a drive refusal. `restoreUnderRunLock`'s error is persisted by `Run` and `Step` as `StateBlocked` at the current row, with reason `ReasonPreconditionUnmet + `: ` + err.Error()`, and returned as a blocked result with a nil error; a status already done is left as it is. `sheddriver.preconditionUnmet` (driverules.go:333-338) then hands the stop back to the parent and spawns no tackler, whose snapshot would itself fail on a detached HEAD (shedworktree.go:74). Delete the `plan:internal/shedengine#ErrRestoreRefused` Create line and the `internal/shedengine#ErrLockedCheckRefused` Edit line, drop the two-sentinel wrapping and the step-driver sentence, and have `internal/shedengine/doc.go` describe the restore halt. Replace the shed test rows: for `Run` and `Step`, a restore error calls no producer, leaves the status blocked with that reason prefix and the way forward last. The combined `validate-plan --overlay` run with these targets passes."
  - id: F18
    severity: BLOCKING
    class: design
    location: _lym/plan/07-finalize-queue-entry.md:80
    summary: "The lock-free merge runs before anything reads a `landed` outcome, including the one the new `parentMergeTip` backstop has just set; the merge moves the task head, `Join` clears `landed`, and the run merges and lands again, against D8."
    fix: "In card 7, move `internal/landingshed#Finalize.mergeUnlocked` from **Uses:** to **Edit:**. State that `mergeUnlocked` returns nil with no owner check and no merge when the run's queue entry is `landed`, its commit is an ancestor of `refs/heads/<parent>` and its `TaskHead` equals the task head; it makes that read at its start and again after `parentMergeTip` returns, since the backstop there can set the outcome. `joinQueue` then keeps `landed` and `actOnOutcome` takes the held path (D8). Make the row `a run whose landed commit is on the parent, after a later parent commit rewrote a file the run changed` start a fresh `Call` and assert that the task head is unchanged and no resolver ran. Add a tier0 row to `TestFinalize_QueueEntryAndOutcome`: a standing mark whose backstop sets this run `landed` during the lock-free tip read is followed by no merge. The combined `validate-plan --overlay` run with this move passes."
  - id: F19
    severity: BLOCKING
    class: design
    location: _lym/plan/04-fabric-detached-checkout.md:39
    summary: "`PATTERN-lym-files`: the detach marker is placed under `WorktreePath()/.lym`, not the anchor's `.lym`; on a hub with a subpath anchor that file is untracked, so `CheckoutDetached` refuses its own marker and no batch can be gated."
    fix: "In card 4's Marker paragraph, have `DetachMarkerPath(l)` join under `l.AnchorPath()` with `lymdirs.DotLymDirName`. Say that the marker reads which hold only a code worktree path (`readLocalBranch`, `pushClassified`) resolve its location with `lymcwd.ResolveWorktree` before reading the marker, and that records and Bolt paths read none. Add a row to `TestCheckoutDetached` over `hubforge.Shape{Anchor: `backend`}`: with the marker written, the checkout detaches, the tree reads clean, and `RunCommitsAhead` reads the task branch."
  - id: F20
    severity: BLOCKING
    class: design
    location: _lym/plan/11-fabric-lock-backstop.md:29
    summary: "Card 11 creates two test import cycles: `fabriccli` importing `runpusher` cycles with `runpusher`'s in-package test that imports `hubforge`, and a `package fabriccli` test cannot import `hubforge`, which imports `fabriccli`."
    fix: "In card 11, replace the `plan:internal/fabriccli#TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes` Create line with `plan:internal/fabriccli_test#TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes`, and add under **Create:** `plan:internal/fabriccli#AcquireBranchLockForTest` -> `func AcquireBranchLockForTest(ctx context.Context, location *lymcwd.Location, boltDir, verb string) (func(), error)` (written in export_test.go), `internal/fabriccli/anchorqueue_integration_test.go`, `internal/runpusher/newdeps_conditions_integration_test.go` and `plan:internal/runpusher_test#TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush` -> `func TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush(t *testing.T)`. Add **Delete:** `internal/runpusher#TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush`. In the Intent, say the test moves unchanged to the external package so that `newdeps_integration_test.go` drops its `hubforge` import, state `newdeps_conditions_integration_test.go` is tier1 in `package runpusher_test`, and put the backstop test in `anchorqueue_integration_test.go`, tier1 in `package fabriccli_test`. The combined `validate-plan --overlay` run with these targets passes."
prior:
  - id: F1
    status: resolved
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
    answer: "The refusal is now classified, as asked; the class it lands in is wrong, which F17 raises."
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
  - id: F15
    status: resolved
---

### [BLOCKING] The resume restore cannot be reached

**Location:** `_lym/plan/08-resume-restores-detached.md:61`

**Issue:** Card 8 puts the restore in `Shed.Run` and `Shed.Step`.
Before either, `step` runs `buildLoomShed` and `run` runs `loomPreRun`, and both call `wireLanding`
(`internal/loomcli/sharedbootstrap.go:409-416`, `internal/loomcli/arm.go:529`).
`landingBranches` calls `handle.CurrentBranch()` (`internal/loomcli/landingbranches.go:16`),
which returns `HEAD is detached` (`internal/gitrepo/gitrepo.go:315`).
So a task worktree a dead leader left detached fails to arm: nothing restores it,
`detachedStop` never runs, and card 9's `lym loom resume` way forward does not work.
The planned loomcli test calls the built shed's `Restore` alone, so it passes anyway.

### [BLOCKING] A refused restore reads as a busy run

**Location:** `_lym/plan/08-resume-restores-detached.md:41`

**Issue:** `shedverbs` maps `ErrLockedCheckRefused` onto `spec.StepBusyKind` (`internal/shedverbs/step.go:410-411`),
which loom sets to `KindBusy`.
The loop stops as `LoopStopBusy` (`internal/shedverbs/loop.go:459-461`),
and the driver's rule for it is `another holder has the run: exit and leave it to them`
(`internal/sheddriver/driverules.go:267-268`).
D5 asks for Stuck with a way forward.
Nothing in production reads the new `ErrRestoreRefused` sentinel.

### [BLOCKING] The lock-free merge discards a `landed` outcome

**Location:** `_lym/plan/07-finalize-queue-entry.md:80`

**Issue:** `Call` runs `mergeUnlocked`, then `joinQueue`, then `landUnderLock` (line 73).
`mergeUnlocked` skips the merge only when `parentHoldsWork` reads true.
It reads false after a later parent commit rewrote a file the landing changed, as card 7 itself says (line 84).
A squash landing leaves the parent holding commits the task branch lacks, so the merge moves the task head,
or opens a conflict session for work already landed.
`Join` then clears `landed` (card 1), and `actOnOutcome` sees no outcome.
The in-process waiter is unaffected; a resumed or re-stepped run is not.
The `parentMergeTip` backstop added this round adds a second route:
it sets `landed` and removes the mark inside the lock-free pass, ahead of the merge and the join that clear it.
Card 7's row for this case cannot pass from a fresh `Call`.

### [BLOCKING] The detach marker sits outside the anchor's `.lym`

**Location:** `_lym/plan/04-fabric-detached-checkout.md:39`

**Issue:** `PATTERN-lym-files` puts `.lym` and `_lym` as siblings under `AnchorPath()`.
Fabric excludes only `/<anchorRel>/.lym` (`internal/fabricengine/junction.go:656-658`),
so on a subpath-anchored hub `<worktree>/.lym/detach-marker` is an untracked file in the code checkout.
The leader writes the marker before its first detach, and `CheckoutDetached` refuses untracked dirt.
The planned tests use no subpath anchor.

This line did not change this round.
The incremental rule would drop the finding, and the constraints rule requires every PATTERN violation to be recorded;
the constraint wins.

### [BLOCKING] Card 11 does not compile its tests

**Location:** `_lym/plan/11-fabric-lock-backstop.md:29`

**Issue:** `queueBackstop` calls `runpusher.RecordLanding` and `runpusher.ParentTarget` from `fabriccli`.
`internal/runpusher/newdeps_integration_test.go` is `package runpusher` and imports `hubforge`, which imports `fabriccli`,
so `runpusher`'s test binary would be an import cycle.
The card also places its own test in `package fabriccli` over a `hubforge` hub, a second cycle;
every existing `hubforge` test there is `package fabriccli_test`.

## Observed outside this round's finding rule

These are not findings: each is below BLOCKING or sits on text this round did not change.

- `_lym/plan/01-landing-queue-store.md`: a mark left by a leader that died before the move names unreachable chain commits.
  Once gc prunes them, `IsAncestor` errors instead of answering false, `Backstop` keeps the mark,
  and every later lock taker fails.
- `_lym/plan/10-finalize-batch-bisection.md`: a rebuild inside `landPrefix` after a bisection is not limited
  to the passing prefix's members, so it can take the culprit back into the chain.
- `_lym/plan/07-finalize-queue-entry.md`: the held path applies to runs with no queue entry too,
  and `landHeld` never calls `dropBeamRecord`, which today's already-merged beam re-entry does.
- `_lym/plan/09-finalize-batch-leader.md`: the restore-failure Stuck has no test row.
- `_lym/plan/10-finalize-batch-bisection.md`: `recordFailure` writes nothing for a timed-out result
  (`internal/landingshed/verifygate.go:78`), so a leader culprit's fixer has no record to read in that case.
