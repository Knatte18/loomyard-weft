# Card 1 — Reed spares and restores the panes identity records bind

**Create:**
- `plan:internal/reedengine#ScanStrandIdentities` -> `func ScanStrandIdentities(socketPath string) ([]StrandIdentity, error)`
- `plan:internal/reedengine#liveRecordBindings` -> `func liveRecordBindings(records []StrandIdentity, live []LivePane) map[string]bool`
- `plan:internal/reedengine#restoreRecordBindings` -> `func restoreRecordBindings(strands []Strand, records []StrandIdentity, anchor string, live []LivePane) []string`
- `plan:internal/reedengine#Engine.serverRecordsLocked` -> `func (e *Engine) serverRecordsLocked() []StrandIdentity`

**Edit:**
- `internal/reedengine#planReconcile` -> `func planReconcile(strands []Strand, live []LivePane, windows []windowPane, policy reapPolicy, elsewhere map[string]string, recordBound map[string]bool) reconcilePlan`
- `internal/reedengine#ownWindowsHoldingNoStrand` -> `func ownWindowsHoldingNoStrand(strands []Strand, windows []windowPane, recordBound map[string]bool) []string`
- `internal/reedengine#Engine.reconcileLocked`
- `internal/reedengine#Engine.Resume`
- `internal/reedengine#Engine.AddStrandUnless`
- `internal/reedengine#Engine.reclaimDeadNameLocked`
- `internal/reedengine#TestPlanReconcile`
- `internal/reedengine#TestStrandIdentityRecords`
- `internal/reedengine/doc.go`

**Uses:**
- `internal/reedengine#StrandIdentityDir`
- `internal/reedengine#Engine.identityGUIDsLocked`
- `internal/reedengine#planResumeLaunches`
- `internal/lymdirs#ReedIdentityDirName`

**Intent:**
D3's reap and resume halves: reed.json is the tent's to write, so a strand a live identity record binds keeps its pane whatever reed.json says.

`ScanStrandIdentities` lists every record under the per-user state directory's `lymdirs.ReedIdentityDirName`, one directory per anchor as strand-identity-tent-check landed it (`StrandIdentityDir`), and answers those whose `Socket` equals socketPath.
It reads each record file without a lock, decoding through `internal/state`'s tolerant JSON read, and skips lock files, dot files of a rewrite and a record that does not decode; a missing root lists none.
It is the record scan strandbroker (card 7) calls, and the reads below call it with this engine's own server, `ServerSocketPath(e.Socket())`.

`serverRecordsLocked` is that scan for the engine's own server; a failed scan is logged at Warn and answers none, so a reap then spares no extra pane, as before this change.
`liveRecordBindings` answers the pane ids whose record binding names a pane in live, not dead, whose `PID` equals the binding's `PanePID`.

`planReconcile` takes that set as recordBound.
A pane in it is exempt from the untracked-pane reap and counts as bound for `anyBoundPresent`, beside the strands' own `PaneID`s;
`ownWindowsHoldingNoStrand` counts an own window holding a record-bound pane as held, so reconcile never ends that window.
The binding-clear loop still reads the strands' own `PaneID`s alone.
`reconcileLocked` passes `liveRecordBindings(e.serverRecordsLocked(), live)`.

`Resume` restores bindings right after `listReconcilePanesLocked` and before `reconcileLocked`, so both reconcile and `planResumeLaunches` see them.
`restoreRecordBindings` sets, for each strand whose record (by GUID, and whose `Worktree` equals anchor, this engine's anchor) binds a live pane with a matching pid, that strand's `PaneID` to the binding, and clears the same pane id from any other strand of st that claims it.
A record of another worktree restores nothing, so a GUID a tent swaps into its reed.json binds no other worktree's pane (D2's bound).
It answers the GUIDs it changed; `Resume` logs them at Info and saves with the launches that follow.
A strand a record binds live is then never relaunched over its own pane, and no other strand's launch replaces it.
A record whose pane is gone or whose pid differs restores nothing, so a cleared binding still relaunches.

The add path decides liveness from reed.json's bindings in two more places, so both restore first, over the listing each already takes:
`AddStrandUnless`'s `IfAbsent` branch before `classifyIfAbsent`, and `reclaimDeadNameLocked` before its liveness check of the holder.
A strand whose name matches a live record-bound strand is then a no-op add, never a relaunch over that pane or a reclaim that kills it.

D8: with reed.json and the records agreeing, as every session reed starts outside a tent leaves them, the spare names only panes reed.json already binds and the restore changes nothing,
so the in-process reed path of a verb with `LYM_TENTED` unset acts as before and its existing tests pass unchanged.

Tests, all tier0 and offline, adding about 0.1 s to one tier0 run:
`TestPlanReconcile` passes nil recordBound in its existing rows and gains two rows: a live pane no strand binds but recordBound names is not reaped, and an own window holding only such a pane is not ended.
`TestStrandIdentityRecords` gains a subtest: a record written by the add and bound through `bindStrandIdentityLocked` is found by `ScanStrandIdentities` for its socket and not for another socket path;
`liveRecordBindings` over that record names the pane when live holds it with the bound pid, and not when the pid differs;
and `restoreRecordBindings` over that record restores the strand's cleared `PaneID` when live holds the pane with the bound pid, restores nothing when the pid differs, and restores nothing when anchor is another worktree's.
The reap's spare guards a tented caller's own pane against a rewritten reed.json, a break that kills a working session, so it carries its rows.
The calls in `Resume` and the add path run with a live tmux server, which the existing tier2 resume and add tests drive.

`doc.go` gains the record reads of reconcile, resume and the add path beside its identity paragraph,
and its untracked-pane reap bullet, which says every pane in a reed session is Selvage or a bound strand's pane, also names a pane a live identity record binds.

**ImpactSummary:** planReconcile and ownWindowsHoldingNoStrand gain one parameter each; their only callers are reconcileLocked, planReconcile and TestPlanReconcile in reedengine; Resume, AddStrandUnless's IfAbsent branch, the dead-name reclaim and every launch's reconcile now spare or restore record-bound panes.
