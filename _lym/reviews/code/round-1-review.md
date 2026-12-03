---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/battenshed/seamchild.go#writeRunSettings
    summary: "Issue #378's ask is not met. Seed-Child, which runs while the run is starting, overwrites each local override the task's run settings name and removes every other module's <module>.local.yaml (RemoveLocalOverrides in internal/battencli/wire.go). The diff leaves that path as it was, and `lym config --layer local` still does not refuse before seeding."
    fix: "Make one of the issue's two asks hold on the Seed-Child path. Either (a) in internal/battencli/wire.go RemoveLocalOverrides and seamchild.go writeRunSettings, remove or overwrite only a local file that Seed-Child itself wrote on an earlier Call, and keep any other local file. That needs a record of what Seed-Child wrote, which does not exist today (unverified how it would be stored). Or (b) make `lym config <module> --layer local --set` refuse in a task worktree whose run has not passed Seed-Child, with a refusal that names the row to wait for and says to retry once it is Done. Keep the hub reconcile change. Unverified: that Seed-Child is what removed the override in the reported run. The run's records were not kept, and the change description's claim that the restore removed it is equally unproven."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/walk.go#reconcileWorktree
    summary: "The restore still removes an override written beside the walk in two cases: a write made between the first snapshot and the second, which ownWrites counts as the walk's own because it differs from prior and still matches wrote; and every failure before the second snapshot (ReconcileAll, filepath.Rel, accountLettersForRename, RenameWorktreeValues, the second snapshotConfig), which restores the whole prior snapshot."
    fix: "In reconcileWorktree, build the restore set from the paths the walk itself wrote, not from the difference between two snapshots. Those paths are each applied result's config file (the module's worktree file and, for cross moves, the files configsync reports writing) and the beam file when RenameWorktreeValues renamed values. For each such path, keep prior's bytes in the restore set only while the bytes on disk still equal what the walk wrote. Pass that set to failRestoringConfig and restoreConfig on every failure path after ReconcileAll returns. For a ReconcileAll error, where the written set is not returned, restore only paths whose disk bytes differ from prior and are not a <module>.local.yaml that prior recorded absent. Unverified: whether configsync.ReconcileAll's results name every file it writes, including the reinterpretation markers and template base files that snapshotConfig covers. Read configsync before choosing between the two."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/verify.go#resumeJudgeSession
    summary: "The new window restart changes no path. Every resume over a kept snapshot passes settleOpenSession first, and when its check finds nothing, recordGuardHalt already stamps CheckedAt and clears GuardHalt and EndedAt. A re-step that still finds changes halts inside settleOpenSession, before runJudgeSession, against the old window. The summary's claim that a second halt no longer spans both attempts, and the Root-Cause half 'restamped the window only for a lost snapshot', are not borne out."
    fix: "Find the path on which a re-step keeps the earlier window start, and fix it there. Two candidates read in the code: recordGuardHalt returns without writing when records.Mismatch is set (verify.go, recordGuardHalt), which leaves CheckedAt as it was; and a halt inside settleOpenSession names its changes against the old window. If neither is the cause, say in the change description and the drift commit's Root-Cause trailer that the reported halts' path could not be traced, and drop the sentence 'A second halt then no longer dates its changes against a window that spans both attempts'. Keep or drop the reorder in runJudgeSession to match. The new verify_test.go case pins resumeJudgeSession alone, so it stays valid either way."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/detachfront.go#frontDecision
    summary: "A strand-run `lym gate test` in a plain worktree of a hub (the subagent case of #379) goes through frontDecision, which still resolves the plain worktree as outside every hub. The front gets no pool, so the inherited-slot check is skipped. It reads keep-warm config from the plain worktree and reads chooseCap's records from the plain worktree's wait dir. The runner's runTest meanwhile takes the hub's slots and writes to the hub's run-log dir. registerRunner's doc, which says a call outside every hub registers nothing, no longer matches a runner that holds hub slots."
    fix: "In frontDecision, after resolveHub reports !inHub, call hubOfRepository(dir). When it finds a hub, use that location with inHub true for pool, keepWarm's fabricengine.ConfigDirs and recordsDir (runLogDirOf(hubLocation, true)), and keep dir as the call's dir. Then update registerRunner's doc comment in detachfront.go to state what a plain worktree's runner registers under the new rule, or register it like a hub call if registerRunner keys on the location's pair. Unverified: what registerRunner and callKeyDir do with a hub location for a dir outside that worktree. Read both before changing them."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/reportengine/landed.go#ListLanded
    summary: "Issue #380 asks to profile `lym report landed` and cut its time per call. The commits and the change description imply a speedup (the verb 'took minutes per call' and now 'blames nothing') but carry no before or after timing, and no profile names the cause."
    fix: "This needs a figure only a build of another commit gives, so the run's parent decides. Measure the wall time of `lym report landed` on this hub with a binary built at 65dc89da113aeea791f2d5cb84b522a1b250ff46 and with one built at HEAD, and put both figures in the #380 section of _lym/landing/summary.md. Or the parent accepts the fix without figures, and the summary drops every implied claim of a time cut."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/driftengine/judgesnapshot.go#keptAsksDir
    summary: "The doc comment of keptAsksDir and the guard section of internal/driftengine/doc.go justify the exemption by saying the kept ask copies only mirror the live ask record. burlerengine's seedParentAsks rebuilds the live record from the kept copy when the live one is missing, and restoreParentReports writes the kept report copies back to the live paths, so a write there is read back."
    fix: "In keptAsksDir's doc comment and the doc.go bound sentence 'So does an edit of the kept ask copies, which only mirror the live ask record.', replace 'only mirror' with what holds: lym's ask machinery writes the copies on every ask write, and reads them back to seed the live record when that record is missing. Also state the bound: an edit there by any process goes unseen by the guard."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section's blast radius, drift, names less than the diff can break. The diff also changes `lym gate test` resolution, `lym report landed` and hub reconcile's config restore."
    fix: "In _lym/landing/summary.md under ## Merge danger, change the line to '**Blast radius:** hub'."
---

### [BLOCKING] Seed-Child still removes local overrides set during run start (#378)

**Location:** `internal/battenshed/seamchild.go#writeRunSettings`, with `internal/battencli/wire.go` `RemoveLocalOverrides`

**Issue:** The board entry asks that worktree creation never remove a local override written after the worktree appears, or else that `lym config --layer local` refuse while creation runs.
`writeRunSettings` makes the task worktree's local layer equal the board task's run settings.
It writes each module those settings name, then removes the local file of every other registered module.
That matches the report closely: two overrides set during Worktree-Create were gone, and one set later survived.
The diff changes only hub reconcile's failed-commit restore.
The change description gives no evidence for its claim that the restore removed the override.

### [MEDIUM] Hub reconcile's restore still removes overrides written during the walk

**Location:** `internal/hubreconcile/walk.go#reconcileWorktree`

**Issue:** The second snapshot is taken after the walk's writes.
`ownWrites` treats any file that differs from `prior` and still matches `wrote` as the walk's own.
So an operator's override written while `ReconcileAll` or `RenameWorktreeValues` runs is deleted when the commit fails.
Every failure return before the second snapshot still restores the whole `prior`, which removes any override written since the first snapshot.

### [MEDIUM] The resume's new window restart changes no reachable path

**Location:** `internal/driftengine/verify.go#resumeJudgeSession`

**Issue:** Before this diff, `settleOpenSession` already ran `recordGuardHalt` with `returned=false`.
On a clean check, that stamps `CheckedAt`, clears `EndedAt` and drops the halt.
A check that still finds changes halts before `runJudgeSession`, so neither the restamp nor the reorder reaches it.
The issue's ask, that a re-step open a new judge window, therefore has no delivered change.
The description's claim about the second halt is unsupported.

### [MEDIUM] The detached front treats a plain worktree as outside every hub

**Location:** `internal/gatecli/detachfront.go#frontDecision`

**Issue:** `loadGate` maps a plain worktree to its repository's hub, but `frontDecision` still uses `resolveHub` and its no-hub fallback.
For a strand-run call, the front and its runner then disagree on the hub: pool, keep-warm config and the records dir.
The skipped inherited-slot check can make a nested call detach and wait while its enclosing run already holds the slot.

### [MEDIUM] No timing backs the `report landed` fix

**Location:** `internal/reportengine/landed.go#ListLanded`

**Issue:** The issue asks for a profile and a lower time per call.
The diff removes the blame work and the per-directory reads, but neither the commit nor the description gives a timing from before or after.
The cause of the minutes per call stays unmeasured.

### [LOW] The kept-ask exemption's stated reason is inaccurate

**Location:** `internal/driftengine/judgesnapshot.go#keptAsksDir`

**Issue:** The comment says the copies only mirror the live record, but `seedParentAsks` and `restoreParentReports` read them back into the live record and reports.

### [LOW] The blast radius names one subsystem of four

**Location:** `_lym/landing/summary.md`

**Issue:** The blast radius is `drift`, while the diff changes gate test resolution, report listing and hub reconcile too.
The `two-way` door holds: the diff changes no record format another binary reads, no config meaning, deletes no data and pushes nothing.

## Rejected

- code-tests F1 (no test pins that the resume runs before `askToRepeat`): superseded by F3. Once `settleOpenSession` has restamped the window, the order has no observable effect, so the proposed assertion would pass with the reorder reverted.
- code-scope F2 (failure paths before the commit restore the whole snapshot): merged into F2.
- code-affected-set F2 (`registerRunner` doc): merged into F4, whose fix covers that doc.
- code-correctness F3 (detached front): duplicate of F4. Kept at MEDIUM because the skipped inherited-slot check can make a nested call wait on a slot its own enclosing run holds.
