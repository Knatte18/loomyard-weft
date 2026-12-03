---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/runners.go:288
    summary: add's lock-directory restore now records KindDirCreated for a reused records worktree, where the base add recorded nothing, which breaks D8's kind-for-kind mutation record
    fix: "Add a bool field to fabriccore.Action (in internal/fabriccore/action.go, beside Undo and Local), for example `Unrecorded`, documented as: the runner makes its effect without a mutation entry. Set it in AddRule's restore at internal/fabriccore/add.go:370 (`Action{Kind: ActionLockDirRestore, Path: facts.RecordsPath, Unrecorded: true}`) and leave reconcile's restore at internal/fabriccore/reconcile.go:348 unset. In runLockDirRestore (internal/fabricengine/runners.go:288), call env.rec.Append only when !action.Unrecorded, and keep returning RestoredLockDir either way. Drop the matching known-difference line from _lym/landing/summary.md."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/broadguards_test.go:38
    summary: no test drives a branch delete to a gate refusal through an exported verb, so a wrong Owner/Dirt mapping in branchOwnershipOf or branchDirtinessOf would delete a branch holding unlanded work while every flow test stays green
    fix: "Add one row to TestDestructionGate_RefusesOrActsPerCheck: a pair whose task branch holds a commit its parent lacks, removed with h.Topology.Remove(h.Location, slug, false, false, \"\"); assert that the task branch still exists and that the result's CodeBranchKeptReason (fabriclayout verbresults.go:542) is non-empty. Unverified: that Remove proceeds to the task-branch delete in that state rather than refusing earlier; read fabriccore.RefuseRemoval before building the row, and the row must fail when branchDirtinessOf maps DirtyUnlandedWork to an allowing declaration."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabriccore/removal.go:255
    summary: a failed records ActionWorktreePrune (records root unresolved) now ends the removal before the task-branch delete and hand-over, which the base reached because removeSibling read past that failure
    fix: "In Removal's handling of the worktree outcomes, treat a failed ActionWorktreePrune with Store StoreRecords as non-ending, the way the base removeSibling did: continue to removalAfterWorktrees, and make RemovalFailure skip that outcome. Add a row to TestRemoval (internal/fabriccore/removal_test.go) with that failed prune outcome and wantEnded false."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/runners.go:200
    summary: runWeftBranchResolve always consults origin, where the base add passed opts.probesOrigins(), which is false under --skip-git or --skip-push
    fix: "Add a SkipPush bool beside SkipGit in fabriccore's add facts (internal/fabriccore/add.go:113; the engine fills it from opts.SkipPush where it fills SkipGit). At add.go:364 set Local on the ActionWeftBranchResolve when facts.SkipGit or facts.SkipPush holds, and in runWeftBranchResolve pass !action.Local instead of the literal true to resolveWeftBranch."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/checkout.go:135
    summary: the board goal says the moved verbs lose their steps structs, but checkoutSteps, takeOverSteps (takeoverwrite.go:83) and discardSteps (taskbranchdiscard.go:88) remain under that name, while add and clone renamed theirs to addRead and cloneRead
    fix: "Rename checkoutSteps to checkoutRead, takeOverSteps to takeOverRead and discardSteps to discardRead (one Edit with replace_all per file), drop from each every field only an old runner used, and pass rec and sleep straight to newRunEnv where discardSteps still holds them."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/doc.go:501
    summary: doc.go says every runner of a destructive kind lives in destroy.go, but the registry runner runPendingClear deletes a file through os.Remove in pendingteardown.go
    fix: "Reword doc.go:501 to say that every runner that removes a worktree, a branch, a ref or operator content lives in destroy.go, and that a runner deleting fabric's own record file, such as the pending-teardown record, stays beside that record under the destructive guard's allowlist."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/destructiveguard_test.go:109
    summary: the allowlist reason for pendingteardown.go names clearPendingTeardown's os.Remove, but the call now sits in removePendingRecord, which runPendingClear also reaches
    fix: "Change the Why text at cmd/lym/destructiveguard_test.go:109 to name removePendingRecord's os.Remove, reached from clearPendingTeardown and the runner runPendingClear, deleting fabric's own pending-teardown record."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/fabriccore/prune_test.go:140
    summary: TestPrune_AFailedPairDoesNotStopTheNext is a narrow top-level test for one more case of the Prune rule that the table in TestPruneEntries already drives
    fix: "Move the case into TestPruneEntries as a row with two candidates, the first one's failed outcome and the steps expected after it, and delete TestPrune_AFailedPairDoesNotStopTheNext. Unverified: that the moved row still fails once groupOutcomes stops at the failed pair."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/executor.go:2
    summary: executor.go's header says the file holds the per-verb runner maps, but it holds only the runnerMap type and keepingLastError; the maps live in each verb's file
    fix: "Reword executor.go:2-3 to: It also holds the runner-map type of the verbs that do not run through the runner registry, and the wrapper that keeps the error of such a flow's last action."
---

### [MEDIUM] Add's lock-directory restore records an entry the base did not

**Location:** `internal/fabricengine/runners.go:288`

**Issue:** `runLockDirRestore` is shared by add and reconcile and always appends `KindDirCreated`.
The base add's `restoreLockDir` (add.go:802 at `aabc7b09d`) called `ensureWeftLockDirAt` and recorded nothing.
D8 holds the mutation record's entries kind for kind; the summary lists the change as a known difference, but no decision licenses it.
The board goal names exactly this case: a difference between two verbs' runners of one kind is an action field the core sets.

### [MEDIUM] No test drives a branch-delete refusal through the gate

**Location:** `internal/fabricengine/broadguards_test.go:38`

**Issue:** the declarations a branch delete runs under now come from `Owner` and `Dirt` fields the core sets, mapped in `destroy.go`.
The gate test's rows cover Unwire, Reset and Remove over a worktree path only, so a wrong mapping that lets a branch with unlanded work be deleted passes every test.
This guards against data loss.

### [LOW] A failed records prune ends a removal the base carried on

**Location:** `internal/fabriccore/removal.go:255`

**Issue:** with no sibling worktree and an unresolvable records root, the separate records prune fails and the list stops, so the task branch delete and the hand-over do not run.
The base read past that failure.

### [LOW] Add's branch resolve consults origin under skip flags

**Location:** `internal/fabricengine/runners.go:200`

**Issue:** `resolveWeftBranch` gets `true` for its origin flag, where the base passed `probesOrigins()`.
It matters only when the local branch vanishes between the probe and the resolve, but then an add under `--skip-git` reaches origin.

### [LOW] Moved verbs keep their steps structs

**Location:** `internal/fabricengine/checkout.go:135`

**Issue:** the goal asks the moved verbs to lose their steps structs; three keep the old name and shape while add and clone were renamed to readers.

### [LOW] doc.go overstates where destructive runners live

**Location:** `internal/fabricengine/doc.go:501`

**Issue:** `runPendingClear` in `pendingteardown.go` runs `os.Remove` through `removePendingRecord`, so the sentence is false as written.

### [LOW] Destructive guard reason names a moved call site

**Location:** `cmd/lym/destructiveguard_test.go:109`

**Issue:** the allowlist's audited reason points at `clearPendingTeardown`, while the `os.Remove` now lives in `removePendingRecord`.

### [NIT] Narrow prune test beside its table

**Location:** `internal/fabriccore/prune_test.go:140`

**Issue:** one case of the rule `TestPruneEntries` already drives sits in a test of its own.

### [NIT] executor.go header misstates its contents

**Location:** `internal/fabricengine/executor.go:2`

**Issue:** the header claims the per-verb runner maps, which live in the verbs' own files.

## Rejected

- Kinds with the same git effect left unmerged (records undo and records worktree remove, takeover replay and entry drop, junction unwire and remove): the goal asks for one runner per action kind, not fewer kinds, and each pair differs in its gate declarations or produced facts.
- A failed rollback prune in add no longer failing its outcome: the add's error and what it leaves are unchanged, which D8 permits.
- Takeover landing located through `NamedWorktree(hub, slug)` instead of `req.Pair`/`req.Parent`: both name the same pair, as the correctness lens traced.
- Ended-teardown mutations appended only on a nil `runRule` error: the only error source is the ended-runs read, before any teardown runs.
- Merge danger (Door two-way, Blast radius fabric): the change pushes nothing new, cmd/lym's production code is untouched, and the exported API holds, so the stated radius stands.
