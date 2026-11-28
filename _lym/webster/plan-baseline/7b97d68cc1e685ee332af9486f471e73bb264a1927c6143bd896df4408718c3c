# Card 8 — resume-restores-detached

**Create:**
- `plan:internal/shedengine#Shed.restoreUnderRunLock` -> `func (s *Shed) restoreUnderRunLock() (StepResult, bool, error)`
- `plan:internal/landingshed#Finalize.detachedStop` -> `func (fz *Finalize) detachedStop(ctx context.Context) *ending`
- `plan:internal/loomcli#resumeRestore` -> `func resumeRestore(l *lymcwd.Location, runID string) func() error`
- `plan:internal/loomcli#TestNewShed_RestoresADetachedTaskWorktree` -> `func TestNewShed_RestoresADetachedTaskWorktree(t *testing.T)`
- `plan:internal/loomcli#TestFinalizeQueue_ResumedDetached` -> `func TestFinalizeQueue_ResumedDetached(t *testing.T)`

**Edit:**
- `internal/shedengine#Shed`
- `internal/shedengine#Shed.Run`
- `internal/shedengine#Shed.Step`
- `internal/shedengine#TestLockedCheck_RefusesUnderTheRunLock`
- `internal/shedengine/doc.go`
- `internal/loomcli#loomCLI.newShed`
- `internal/loomcli#loomCLI.wireLanding`
- `internal/loomcli#landingBranches`
- `internal/loomcli#TestWireLanding_FillsTheLandingSeamsPerRecipe`
- `internal/landingshed#Deps`
- `internal/landingshed#Finalize.Call`
- `internal/loomcli#landingDeps`
- `internal/battencli#intentionallyNil`
- `internal/testkit/envkit#LandingDeps`

**Uses:**
- `internal/shedengine#Shed.refuseUnderRunLock`
- `internal/shedengine#ReasonPreconditionUnmet`
- `internal/fabricengine#RestoreDetached`
- `internal/fabricengine#ReadDetachState`
- `internal/fabricengine#DetachState`
- `internal/fabricengine#ReadDetachMarker`
- `internal/fabricengine#Topology.PairTaskBranch`
- `internal/fabricengine#NewTopology`
- `internal/fabricengine#LoadConfig`
- `internal/fabricengine#ConfigDirs`
- `internal/fabricengine#Fabric.BuildLandingChain`
- `internal/fabricengine#Fabric.CheckoutDetached`
- `internal/fabricengine#WriteDetachMarker`
- `internal/loomcli#queueHub`
- `internal/loomcli#newQueueHub`
- `internal/loomcli/doc.go`

**Intent:** A run's resume puts a task worktree a dead leader left detached back on its branch before any row runs, and stops a resume it cannot restore (D5).

- `landingBranches` reads the task branch of a detached code checkout, so `step` and `run`, whose `wireLanding` runs before `Shed.Step` or `Shed.Run`, reach the restore instead of failing on `CurrentBranch`.
  On a detached HEAD it takes the branch the detach marker names when one stands (`fabricengine.ReadDetachMarker`), and otherwise `fabricengine.NewTopology(cfg).PairTaskBranch(location, location.WorktreeName)`, which reads the records worktree's branch when the task worktree is detached;
  cfg comes from `fabricengine.LoadConfig(fabricengine.ConfigDirs(location))`.
  A checkout on a branch resolves as today.
  `wireLanding`'s doc comment says it arms a detached task worktree.
- `Shed` gains `Restore func() error`, called by `restoreUnderRunLock` in `Run` and in `Step` right after `refuseUnderRunLock`, so every row's resume and `lym loom goto`'s next drive pass through it before any producer runs; nil means no restore.
  `restoreUnderRunLock` reads the status file first, and a status already done is left as it is, with no restore, for the done short-circuit.
  A restore error halts the run rather than refusing the drive: it persists `StateBlocked` at the current row with the reason `ReasonPreconditionUnmet + ": " + err.Error()`, so the restore's own way forward stays last, and the history unchanged.
  `Run` and `Step` return that blocked result with a nil error and call no producer.
  The driver's `preconditionUnmet` rule then hands the stop back to the parent and spawns no tackler, whose worktree snapshot would itself fail on a detached HEAD.
  `internal/shedengine/doc.go` gains a sentence that a refused restore is a blocked halt for an unmet precondition.
- `loomCLI.newShed` sets `shed.Restore` to `resumeRestore(c.location, c.runID)`, which calls `fabricengine.RestoreDetached` and logs a restore at Info.
  A clean detached worktree with the marker is checked out on its branch at whatever commit, its leftovers removed and its marker dropped.
  A dirty detached worktree, and one with no marker, return an error carrying D5's way forward when the status file's `current_producer` is any row but Finalize: the dirty paths and "clean them in the task worktree, then `lym loom resume`", or the commit and "check the task branch out in the task worktree, then `lym loom resume`".
  At Finalize the closure returns nil for them, so Finalize's own stop below makes the run Stuck as D5's criterion asks.
  Any other restore error, card 4's marker naming a deleted branch included, is returned with its own way forward.
- `Deps` gains `DetachState func() (fabricengine.DetachState, error)`, filled by `landingDeps` with `fabricengine.ReadDetachState(l)`; nil reads as not detached.
  `envkit.LandingDeps` fills it and `battencli`'s `intentionallyNil` gains `Landing.DetachState` as "loom-only seam, batten lands no branch".
- `Finalize.Call` runs `detachedStop` before step 1a2.
  A detached dirty worktree is Stuck naming its dirty paths, with the way forward "clean them in the task worktree, then `lym loom resume`".
  A detached one with no marker is Stuck naming its commit, with the way forward "check the task branch out in the task worktree, then `lym loom resume`".
  Neither moves anything.
  A detached clean one with a marker never reaches it, since the shed restore ran first; `detachedStop` returns a fail-loud wiring error naming `Shed.Restore` for it.

The card takes nothing from cards 9 or 10: it builds on card 4's detach verbs, marker and `DetachState`, card 3's `BuildLandingChain`, and card 7's `queueHub` and its changes to `Deps`, `Finalize.Call` and `landingDeps`, so it lands before the batch leader whose restore-failure stop relies on it.

Tests.
`TestLockedCheck_RefusesUnderTheRunLock`, tier0 in `package shedengine`, gains rows for the restore hook for both `Run` and `Step`, adding about 0.3 seconds to one tier0 run: the restore is called once before the producer, with the run lock held; a restore error returns a nil error, calls no producer, and leaves the status blocked at the current row with a reason that starts with `ReasonPreconditionUnmet` and ends with the restore's way forward; a done status calls no restore; a nil restore drives the producer.
`TestWireLanding_FillsTheLandingSeamsPerRecipe`, tier1 in `package loomcli`, gains two rows, each over its own hub copy since they detach the pair: over a pair detached with its marker, and over one detached with none, `wireLanding` returns nil and `Env.Landing.TaskBranch` is the pair's task branch.
`TestNewShed_RestoresADetachedTaskWorktree`, tier1 in `package loomcli`'s `landlocally_integration_test.go`, over a `hubforge` pair whose status file sits at a row other than Finalize, rows: a clean worktree detached with the marker is back on its task branch with its ref unchanged and the marker gone after the built shed's `Restore` runs; a dirty detached one returns an error naming the dirty paths and `lym loom resume`; one with no marker returns an error naming the commit; at Finalize the dirty one returns nil.
D5's criterion that a run resumed at any row is put back on its task branch first is planned in `internal/loomcli`, not `internal/landingshed`, because the resume restore is wired there.
`TestFinalizeQueue_ResumedDetached`, tier1 in card 7's `finalize_queue_integration_test.go`, over `queueHub` with the task worktree detached at a chain commit built with card 3's `BuildLandingChain`, as a leader that died mid-gate leaves it, rows: a dirty worktree is Stuck naming the dirty paths and the parent's head and the task branch ref are unchanged; one with no marker is Stuck naming the commit.

**ImpactSummary:** One new Shed hook beside LockedCheck, whose refusal is a blocked halt, with one setter in loomcli; the landing branch read learns a detached checkout for both its callers; one new Deps seam with one filler and its seam-table entries; Finalize gains one entry check.
