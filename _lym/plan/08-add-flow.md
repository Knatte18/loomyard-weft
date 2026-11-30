# Card 8 — add-flow

**Create:**
- `plan:internal/fabriccore#FieldAddBranches` -> `const FieldAddBranches Field = "add_branches"`
- `plan:internal/fabriccore#FieldAddSource` -> `const FieldAddSource Field = "add_source"`
- `plan:internal/fabriccore#FieldAddTarget` -> `const FieldAddTarget Field = "add_target"`
- `plan:internal/fabriccore#FieldAddStores` -> `const FieldAddStores Field = "add_stores"`
- `plan:internal/fabriccore#FieldAddHead` -> `const FieldAddHead Field = "add_head"`
- `plan:internal/fabriccore#ActionWorkspaceRegenerate` -> `const ActionWorkspaceRegenerate ActionKind = "workspace_regenerate"`
- `plan:internal/fabriccore#FieldAddProbes` -> `const FieldAddProbes Field = "add_probes"`
- `plan:internal/fabriccore#FieldAddOriginRecord` -> `const FieldAddOriginRecord Field = "add_origin_record"`
- `plan:internal/fabriccore#ActionStoreGCOff` -> `const ActionStoreGCOff ActionKind = "store_gc_off"`
- `plan:internal/fabriccore#ActionTrackingDrop` -> `const ActionTrackingDrop ActionKind = "tracking_drop"`
- `plan:internal/fabriccore#ActionBranchFetch` -> `const ActionBranchFetch ActionKind = "branch_fetch"`
- `plan:internal/fabriccore#ActionStrayPathRemove` -> `const ActionStrayPathRemove ActionKind = "stray_path_remove"`
- `plan:internal/fabriccore#ActionHookInstall` -> `const ActionHookInstall ActionKind = "hook_install"`
- `plan:internal/fabriccore#ActionRecordsFastForward` -> `const ActionRecordsFastForward ActionKind = "records_fast_forward"`
- `plan:internal/fabriccore#ActionRecordsFork` -> `const ActionRecordsFork ActionKind = "records_fork"`
- `plan:internal/fabriccore#ActionAnchorRecord` -> `const ActionAnchorRecord ActionKind = "anchor_record"`
- `plan:internal/fabriccore#ActionAnchorMove` -> `const ActionAnchorMove ActionKind = "anchor_move"`
- `plan:internal/fabriccore#ActionOriginRecordWrite` -> `const ActionOriginRecordWrite ActionKind = "origin_record_write"`
- `plan:internal/fabriccore#ActionMoveRecordRemove` -> `const ActionMoveRecordRemove ActionKind = "move_record_remove"`
- `plan:internal/fabriccore#ActionRecordsWorktreeUndo` -> `const ActionRecordsWorktreeUndo ActionKind = "records_worktree_undo"`
- `plan:internal/fabriccore#ActionJunctionsUnwire` -> `const ActionJunctionsUnwire ActionKind = "junctions_unwire"`
- `plan:internal/fabriccore#SeamWorktreeMade` -> `const SeamWorktreeMade = "worktree_made"`
- `plan:internal/fabriccore#AddRefusalKind` -> `type AddRefusalKind string`
- `plan:internal/fabriccore#AddRefusalBranchExists` -> `const AddRefusalBranchExists AddRefusalKind = "branch_exists"`
- `plan:internal/fabriccore#AddRefusalSourceDirty` -> `const AddRefusalSourceDirty AddRefusalKind = "source_dirty"`
- `plan:internal/fabriccore#AddRefusalTaskPathTaken` -> `const AddRefusalTaskPathTaken AddRefusalKind = "task_path_taken"`
- `plan:internal/fabriccore#AddRefusalRecordsWorktreeNotPair` -> `const AddRefusalRecordsWorktreeNotPair AddRefusalKind = "records_worktree_not_pair"`
- `plan:internal/fabriccore#AddRefusalAdoptCheckedOut` -> `const AddRefusalAdoptCheckedOut AddRefusalKind = "adopt_checked_out"`
- `plan:internal/fabriccore#AddRefusalRecordsNotLive` -> `const AddRefusalRecordsNotLive AddRefusalKind = "records_not_live"`
- `plan:internal/fabriccore#AddRefusalTaskNotLive` -> `const AddRefusalTaskNotLive AddRefusalKind = "task_not_live"`
- `plan:internal/fabriccore#AddFacts` -> `type AddFacts struct`
- `plan:internal/fabriccore#AddRule` -> `func AddRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#AddRollback` -> `func AddRollback(snapshot Snapshot) []Action`
- `plan:internal/fabriccore#AddOutcome` -> `type AddOutcome struct`
- `plan:internal/fabriccore#AddVerdict` -> `func AddVerdict(snapshot Snapshot) AddOutcome`
- `plan:internal/fabricengine#addSteps` -> `type addSteps struct`
- `plan:internal/fabricengine#Topology.runAdd` -> `func (t *Topology) runAdd(rec *Mutations, l *lymcwd.Location, slug string, opts AddOptions) (fabriccore.Snapshot, error)`
- `plan:internal/fabricengine#AddSnapshotForTest` -> `func AddSnapshotForTest(t *Topology, l *lymcwd.Location, slug string, opts AddOptions) (fabriccore.Snapshot, fabriclayout.AddResult, error)`
- `plan:internal/fabriccore_test#TestAddFlow` -> `func TestAddFlow(t *testing.T)`
- `plan:internal/fabriccore_test#TestAddRollback` -> `func TestAddRollback(t *testing.T)`

**Extends:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#Topology.Add`
- `internal/fabricengine#moveForkedWeftToAnchor` -> `func moveForkedWeftToAnchor(rec *Mutations, fork *lymcwd.Location, slug, to, runsRootRel string, runRecordsTracked bool) error`
- `internal/fabricengine#createWeftWorktreeDroppingRuns` -> `func createWeftWorktreeDroppingRuns(rec *Mutations, l *lymcwd.Location, slug, branch, startPoint, runsRootRel string) (rootTracked bool, err error)`
- `internal/fabricengine_test#TestRunRecordVerbs_RefuseAnUnsuppliedSeam`
- `internal/fabricengine_test#TestAdd_WiresJunctionsEagerly`
- `internal/fabricengine_test#TestMutationRecord_AddRollbackOrdersCreationBeforeItsOwnDestruction`
- `internal/fabricengine_test#TestAdd_AdoptOnly`
- `internal/fabricengine_test#addCase`
- `internal/fabricengine_test#TestAddRollback_LeavesNoArchiveTag`
- `internal/fabricengine/doc.go`
- `internal/fabriccore#ActionWorktreeAdd`
- `pattern/PATTERN-shed-driver.md`

**Delete:**
- `internal/fabricengine#Topology.rollbackAdd`
- `internal/fabricengine#addWarpBranch`
- `internal/fabricengine_test#TestAddRollback_AdoptedWeftBranchSurvives`
- `internal/fabricengine_test#TestAddRollback_LiveWeftFromOrigin`
- `internal/fabricengine_test#TestAdd_TaskPathLeftoverKeptWhenPreflightRefuses`

**Uses:**
- `internal/fabricengine#refuseUnsuppliedSeams`
- `plan:internal/fabriccore#RefuseAddParent`
- `plan:internal/fabriccore#FindAdoptCheckedOut`
- `plan:internal/fabriccore#NewPairAnchor`
- `internal/fabriccore#JudgeWeftLeftover`
- `internal/fabriccore#JudgeWarpLeftover`
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabriccore_test#ranActions`
- `internal/fabricengine#runRule`
- `internal/fabricengine#resolveAddParent`
- `internal/fabricengine#refuseAdoptLocalCheckedOut`
- `internal/fabricengine#newPairAnchor`
- `internal/fabricengine#weftLiveness`
- `internal/fabricengine#judgeWarpLeftover`
- `internal/fabricengine#dropStaleOriginTracking`
- `internal/fabricengine#createGitWorktree`
- `internal/fabricengine#containedWorktreeAdd`
- `internal/fabricengine#removeWeftWorktree`
- `internal/fabricengine#removeWarpJunction`
- `internal/fabricengine#removeGitWorktree`
- `internal/fabricengine#deleteBranch`
- `internal/fabricengine#deleteRemoteBranch`
- `internal/fabricengine#resolveWeftBranch`
- `internal/fabricengine#recordAdoptedWeftAnchor`
- `internal/fabricengine#WireJunctionsWith`
- `internal/fabricengine#WriteOrigin`
- `internal/fabricengine#ReadOriginFor`
- `internal/fabricengine#CommitRecordsPaths`
- `internal/fabricengine#RemoveMoveRecord`
- `internal/fabricengine#NotifyWorktreeMade`
- `internal/fabricengine#regenerateAfterVerb`
- `internal/fabricengine#SetRunRecordPaths`
- `internal/fabricengine_test#refuseRecordsCommits`

**Intent:** Run `Topology.Add` as one core flow through `runRule`: its refusals, phase requests and action order are rules a table walks, and its rollback is the core's inverse action list over the executed actions and the pre-creation facts (D2, D3, D4, D6).
Add's reads, locks, guards, errors and mutation entries stay as today (D4, D5), with one addition: a process that has not supplied the run-records paths is refused before anything (D13).
`ActionWorktreeAdd`'s kind comment in `internal/fabriccore/action.go` names `SHA` among the fields the kind reads: the start point of a branch the add creates.

**The run-records seam.**
Add's three `shedrun.RunsRootRel()` uses go through `RunRecordPaths.RunsRootRel`, so `add.go`, `addanchor.go` and `forkrecords.go` drop `internal/shedrun`:
the reader puts the root in the facts, the core lists it among the commit's paths when the fork tracked run records, and `moveForkedWeftToAnchor` and `createWeftWorktreeDroppingRuns` take it as `runsRootRel` (their only caller is `Add`).
`pattern/PATTERN-shed-driver.md`'s "Forked branches" background stops naming `shedrun.RunsRootRel` in `fabricengine.Add`: it says `Add` drops the run-records root that fabric's run-records seam supplies in the pair's first weft commit (D7).

**Facts and phases.**
`AddFacts`, the snapshot's new `Add` field, holds the handed slug, options (`AdoptOnly`, `AdoptLocal`, `Parent`, `Anchor`, `Beam`, whether origin is probed) and the run-records root, and what each field reads, with each read's own error kept so the verdict returns today's error:

1. Before the flow, as today, `validateWorktreeSlug` runs; then `refuseUnsuppliedSeams(fabriccore.SeamRunRecordPaths)`, which reads `FieldSeams` and asks `fabriccore.RefuseUnsupplied`, refuses a process lacking the run-records paths, so the refusal comes before the teardown lock creates its lock file and records it;
   then `lockPairTeardown`, whose wait-out error is returned as today.
2. `PhasePreLock` `FieldAddBranches`: the code branch (the pair's own under `AdoptOnly`, through card 6's flow), whether it and the records branch exist locally.
   The reader then starts the origin probes, as `Add` does today: the code branch's origin tip unless a local code branch is adopted (always under `AdoptOnly`), and `weftLiveness`, each through `RetryOriginReadInTransit`; every return waits for them, a refusal included.
3. `PhaseUnderLock` `FieldAddSource`: the lock of this phase is `opts.Hold`, taken by `runRule`'s lock function and held until the flow returns, so the hold covers what is left of the probes as today, and a `Hold` error is returned before any read of it.
   Unless `AdoptOnly`: the named parent's facts (`resolveAddParent`'s reads and card 7's `RefuseAddParent`) with its dirty paths, logged as today when dirty; or the acting worktree's dirty paths, refused as `AddRefusalSourceDirty`; the fork point's empty-marker and move-record stops, each refused with today's text; and `newPairAnchor`'s answer or error.
4. `PhaseUnderLock` `FieldAddTarget`, asked only once an existing code branch without `AdoptLocal` was passed: whether the task path stands and is deletable git-ignored output (`ignoredTaskPathDeletable`).
5. `PhaseUnderLock` `FieldAddStores`, asked only once the task path was passed: the code remotes, whether the records repository exists and its root, whether the records worktree path stands and, under `AdoptOnly`, is reusable, and the adopt answer of `FindAdoptCheckedOut` when adopting, each read only once the stop before it passed, as today's code reads them in turn.
6. `PhaseUnderLock` `FieldAddHead`, asked only once those passed: the acting worktree's HEAD branch and whether it is detached or unborn (unless a parent was named or `AdoptOnly`), and the default branch when a code branch is adopted without `AdoptOnly`.
   So an add stopped early starts no git process today's code does not, as D2 asks.
7. `PhaseOrigin` `FieldAddProbes`: waits for the probes and judges the code branch's origin tip with `judgeWarpLeftover`.

`AddRule` stops in today's order: an existing code branch without `AdoptLocal` (`AddRefusalBranchExists`); a standing task path (`AddRefusalTaskPathTaken`); no code remote ("no remote configured"); no records repository (today's text naming `lym fabric clone`); a standing records worktree path not reused (`AddRefusalRecordsWorktreeNotPair`); a held branch (`AddRefusalAdoptCheckedOut`); a detached or unborn HEAD (today's text); the records probe's error, a records branch not live under `AdoptOnly` (`AddRefusalRecordsNotLive`), the code probe's error, the judge error, a code branch not live under `AdoptOnly` (`AddRefusalTaskNotLive`), as `add.go`'s `probes.Wait` block orders them; and an anchor asked over a live records branch (today's text).
A stop is no `*Refusal`, since several of today's add refusals name no way forward (the overview's "Stops that name no way forward"): the rule records the stop's kind or text in the facts and answers nothing, and `AddVerdict` returns it, which the engine maps to today's error: `*ErrBranchExists`, `*ErrSourceDirty`, `*ErrTaskPathTaken`, `*ErrRecordsWorktreeNotPair`, `*ErrAdoptLocalCheckedOut`, `*ErrNotLive`, or today's text.

**Actions.**
Once the refusals pass, the rule lists, in today's order, each as its own list where its outcome decides what follows:
`ActionStoreGCOff`, whose runner logs a failure and returns nil, as today's code goes on past it, so its outcome is done; `ActionTrackingDrop`, today's `dropStaleOriginTracking`, whose failure ends the flow before anything is made; `ActionBranchFetch` of an adopted origin code tip; `ActionStrayPathRemove`, whose runner judges the path again and refuses with `*ErrTaskPathTaken` as today; `ActionWorktreeAdd` of the code worktree (`Store` code, `Path`, `Ref`, `SHA` the parent's head), whose runner is `createGitWorktree`, keeps the created worktree's and branch's tokens for the inverse and records in the facts that it created the worktree;
`ActionHookInstall`, whose runner logs a failure and returns nil, as today; `ActionRecordsFastForward` of a behind records branch, fetched by SHA and merged in a reused worktree, or by the namespaced refspec otherwise; `ActionWeftBranchResolve` for a live records branch; then either the adopt (`ActionWorktreeAdd` of the records worktree unless reused, `ActionLockDirRestore`, `ActionAnchorRecord`, whose runner keeps the adopted anchor) or the fork (`ActionRecordsFork`, keeping whether the fork tracked run records, then `ActionAnchorMove` when an anchor is asked);
`ActionJunctionWire`, whose runner fires `beforeWire` first and wires at the pair's anchor;
under an adopted records branch, a `PhaseUnderLock` read of `FieldAddOriginRecord` (today's `ReadOriginFor`), which decides whether the record is written as today;
a failed read keeps its error in the facts and returns none to `runRule`, whose phase case returns a read error that is not a transport failure at once, with no rollback and no regeneration (`internal/fabricengine/executor.go`), and `AddRule` answers it with `AddRollback`, as for a failed action after the code worktree's add, as `add.go:729-731` rolls back today;
`ActionOriginRecordWrite` and `ActionCommit` (`Store` records, `Path` the records worktree, `Paths` the origin record and, when the fork tracked run records, the run-records root, `Message` today's subject); `ActionMoveRecordRemove` when an anchor was asked; `ActionRefDelete` on origin of an archived leftover records branch (`Origin`, `Store` records, `Ref`, `Expect` the proven tip), whose runner fires `addBeforeWeftReplaceHook` and calls `deleteRemoteBranch` with today's ownership and dirtiness; and `ActionSeamCall` of `SeamWorktreeMade`, whose runner logs a failure and returns nil, as today.
So no failure the flow goes on past reaches `runRule` as an outcome that is not done, and the first such outcome is always the failure the add returns.
Each runner is today's code for its step, through `destroy.go` where today's is (D4), and records today's entries.

**Rollback.**
The rollback is keyed on the code worktree existing, not on an outcome alone: once the code worktree add's runner has recorded that it created the worktree, a failure of that action or of any after it, or a failed origin record read, answers `AddRollback(snapshot)`, the inverse of every action run that recorded its effect, the failed one included when it recorded one.
A failed code worktree add that created nothing, as `createGitWorktree` hands back zero tokens on a failure (`destroy.go`), ends the flow with the regeneration alone and its error, as `add.go:562-564` returns with no rollback today.
The inverse list:
`ActionRecordsWorktreeUndo` (`Path` the records worktree, `Ref` the records branch to delete, empty when the branch existed before the add) when a records branch resolve, records worktree add or fork ran and the worktree was not reused;
`ActionJunctionsUnwire` of the code worktree; `ActionWorktreeRemove` of the code worktree, whose runner presents the created token; `ActionRefDelete` of the code branch when the add created it, whose runner presents the created branch token and logs a refusal or failure as today; and `ActionWorktreePrune` of the code store.
A failed inverse action ends its list, and the rule answers the inverse actions not yet run, so every one runs as today.
No inverse is listed for the dropped tracking refs, the store settings, a records fast-forward, a records branch that existed before the add, or the origin delete (`add.go`'s comments on each).
`AddVerdict` returns the stop kinds, the result and, unchanged, every error value a read kept in the facts, as `fabriccore.PullFacts.OpeningErr` holds an `error`:
the parent, status, anchor, probe, judge and origin record errors keep their type and wrapping, which `internal/fabriccli/fabric.go` relies on with `errors.As` for `*ErrRemoteLeftover`.
A failed action's error is the one `addSteps` kept, below.
Once the flow reached its first action list, every exit, a success, an early failure before the code worktree and a rollback alike, ends with `ActionWorkspaceRegenerate`, whose runner calls `regenerateAfterVerb`, logging a failure and never failing the add.
It runs inside the flow, so `opts.Hold`, the under-lock phase's lock `runRule` releases on return, is still held, as today's deferred regeneration runs before the deferred hold release.

`Topology.runAdd` drives the flow with `addSteps` as reader and runners and returns the snapshot it ended on.
`addSteps` keeps the error of the first action whose outcome is not done in a `failure error` field, set once by a wrapper around each runner and never overwritten by an inverse action's or the regeneration runner's error, since `Outcome` carries only its `Detail` text (`internal/fabriccore/action.go`) and the last action run is an inverse or the regeneration.
Whenever `AddVerdict` reports a failure, `runAdd` returns that error, with today's wrapped text and identity: `*ErrTaskPathTaken`, `ErrStrayPathKept`, `fetch warp branch %q from %q: %w`, `create worktree %q for branch %q failed: %w`, `commit parent branch record: %w`, `wire junctions: %w` and the rest;
a failed origin record read it returns as `read adopted origin record: %w`, as `add.go:729-731` does, and every other read error `AddVerdict` returns it returns as it stands.
`Add` keeps its signature and doc comment and builds today's `AddResult`.
`rollbackAdd` and `addWarpBranch` go: their steps are the inverse kinds' runners.
`AddSnapshotForTest`, in `export_test.go`, returns what `runAdd` returns with the result.

**Tests.**
`TestAddFlow` (tier0, parallel) walks `AddRule` through `checkFlow`: each phase asked in order with the hold as the under-lock phase; each stop in its order with the one before it passed, and the target, stores and head fields not asked once an earlier stop answered;
a failed branch fetch and a refused stray-path removal each ending before the code worktree with no inverse action and with the regeneration; the adopt-only, adopt-local, parent and acting-worktree paths each listing their actions; a tracking drop failure ending before anything is made; the origin record read asked only for an adopted records branch, a found record with the beam asked writing the record and one already marked writing none; the run-records root among the commit's paths only when the fork tracked it; the anchor move and its record removal; the origin delete only for an archived leftover; the regeneration listed last on every exit after the first action list and on none before it; the records probe's error ahead of the records-not-live stop and the code probe's error after it, so an adopt-only add over a dead records branch with a failed code probe stops as records not live;
a failed origin record read answering `AddRollback` and then the regeneration;
`AddVerdict`'s stop for each kind;
and `AddVerdict` returning a read's kept error as the same value (`errors.Is` on a plain error value set in the facts), for a probe error, a judge error and a failed origin record read;
the judge error's `*ErrRemoteLeftover` identity through the engine stays held by the kept `add_remoteleftover_integration_test.go` family, since the type is the engine's.
`TestAddRollback` (tier0, parallel) has a row for a failure at each action from the code worktree's add on, and for: a failed origin record read after the junctions are wired, answering the inverse of every action run; a code worktree add that fails with nothing created, answering only the regeneration; a records branch that existed before the add, kept; a records branch the add took from origin, deleted; a reused records worktree, left; an adopted code branch, kept; a code branch taken from origin, deleted; a fast-forwarded records branch, left at origin's tip; a failed inverse action followed by the rest; and the flow ending once every inverse action ran.
They add about 0.15 seconds to a tier0 run.

`TestAdd_WiresJunctionsEagerly` is the flow's seam test (D6): it runs through `AddSnapshotForTest` and asserts the phases read, the facts read on the real hub, and the actions run in order, and it asserts the add's printed mutation entries as a literal list, written against today's code (D4, D5).
`TestMutationRecord_AddRollbackOrdersCreationBeforeItsOwnDestruction` is the tier1 rollback on a real hub, and stays parallel: it keeps failing the add at the records commit through `refuseRecordsCommits`, after the code worktree, the records worktree and the junctions exist, so the records worktree's undo, the junction unwire, the code worktree's removal and the code branch's delete all run on disk.
It asserts the pair's worktrees and the created branches are gone, removed through `destroy.go` with the creating call's tokens, and the literal mutation list of the failed add, creations then their inverses, written against today's code.
`internal/ideengine`'s `TestFabricVerbsRegenerateHubWorkspace`, where card 2 moves it, reaches this rollback and the regeneration after it on a real hub in `AddFailedAfterTheCodeWorktreeStillRegenerates`: a refusing pre-commit hook fails the records commit after the code worktree, the records worktree and the junctions exist, and the regenerated file lists no folder for the failed pair.
Its assertion that `Add`'s error carries `commit parent branch record: ` fails if an inverse action's or the regeneration's error replaced the one `addSteps` kept.
`TestRunRecordVerbs_RefuseAnUnsuppliedSeam` gains an `Add` row: with `SetRunRecordPaths(nil)` the add is refused naming `run_record_paths`, and no worktree, branch, lock file or mutation entry is made.
The refusal's own rule is `RefuseUnsupplied`'s existing tier0 rows.

Deleted, with what holds each:
`TestAddRollback_AdoptedWeftBranchSurvives` and `TestAddRollback_LiveWeftFromOrigin`: the rollback rows for a records branch existing before the add, a fast-forwarded one and one taken from origin, with the tier1 rollback test for the deletes on disk.
`TestAdd_TaskPathLeftoverKeptWhenPreflightRefuses`: the flow row where a refusal comes before the stray path's removal.
`TestAdd_AdoptOnly` drops its refusal subtests that the refusal rows hold, keeping two that pin a read: an archive tag covering the records branch (the origin tag read) and a branch another worktree holds (the worktree lists).
Kept, each alone guarding an engine read, lock or effect: `TestAddRollback_AdoptedWarpBranchLocalCopyDeleted` (a code branch made with `--track -b` from origin deleted on disk with its created-branch token), `TestAdd_HoldsTheCallersLock`, `TestAdd_HubReaderBeforeWiringLeavesNoLym`, the `TestAdd_RetriesOriginProbesThatFailInTransit` family in `add_remoteleftover_integration_test.go`, `TestAdd_WeftReplaceLeaseRaceRefused`, `TestAdd_DropsStaleTrackingRef`, `TestAdd_TaskPathLeftover`, `TestAdd_TaskPathLeftoverDeleteFails`, `TestAdd_AtAnchor`, `TestAdd_AdoptLocal`, `TestAdd_ExistingBranchErrorNamesRemedy` (the kind's mapping to its typed error), `TestAdd_GitFailureCarriesGitsOwnReason`, the two run-records tests and `TestAdd_WiresSlugValidation`.

`internal/fabriccore/doc.go` gains: the flow of an add, which refuses an unsupplied process, refuses before anything is made, creates the pair's two worktrees and wires and records it, and on a failure lists the inverse of every step it ran.
`internal/fabricengine/doc.go`'s account of `Add`'s rollback names the core's inverse action list.
The test comments naming `rollbackAdd`, in `addCase` (`livestate_verbs_test.go`), `TestAddRollback_LeavesNoArchiveTag` (`remove_archive_integration_test.go`) and `mutation_record_integration_test.go`'s file comment and failure texts, name the add's inverse action list instead (`grep -n rollbackAdd internal/fabricengine/*_test.go`).

**ImpactSummary:** `Topology.Add` runs as one core flow with its rollback an inverse action list; `add.go`, `addanchor.go` and `forkrecords.go` drop `internal/shedrun`, the two re-signed helpers have `Add` as their only caller, its callers in fabriccli, beamcli and adoptcli see the same results, and three tier1 tests give way to rows.

**Commit:** 8: fabric: run add as a core flow with its rollback as the inverse action list
