---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: pattern/PATTERN-fabric-boundary.md:124
    summary: The new bullet says every primitive that moves a ref or resets an index or worktree runs outside the gate, but many such executors in destroy.go run checkPathRequest first.
    fix: "In pattern/PATTERN-fabric-boundary.md line 124, replace \"The primitives that move a ref, reset an index or a worktree, or write or remove a git dir's file run outside the gate.\" with a sentence that names only the ungated ones, for example \"Some primitives that move or delete a ref, reset an index or a worktree, or write or remove a file run outside the gate.\" Keep lines 125-136 as they are, apart from the edits F2 asks for. The gated executors this sentence must not cover are updateRemoteBranch (destroy.go:1602), resetHardTo (2191), resetKeepUnderArchive (2205), cherryPickOnto (2441), dropTakeoverEntryAndReplayOnto (2519), resetWeftToIntegrated (2535), restoreMovePathsToHead (2571), ResetParentToOrigin (2233) and DropLocal (2295)."
  - id: F2
    severity: LOW
    class: design
    origin: handler
    location: pattern/PATTERN-fabric-boundary.md:124
    summary: "The bullet's categories miss ungated primitives that the gate-scope sentence also leaves out: WriteTentFile replaces files outside a git dir (webster state.json, the host correspondence index), removeStageIndex removes a file in a stage directory, and deleteLocalRef deletes a non-branch ref."
    fix: "In pattern/PATTERN-fabric-boundary.md, widen the categories on lines 124-125 to cover these cases. The ref category becomes \"move or delete a ref\". The file category becomes \"write or remove a file below a directory the host resolved itself, such as a git dir\". Add \"a file in a host stage directory\" beside the stage directory's removal on line 125. Change the guard on line 133 to \"no-follow access below a directory the host resolved itself\". The evidence is destroy.go:1687 (WriteTentFile), called by websterengine/state.go:292 and hostmerge.go writeTentJSON; destroy.go:1750 (removeStageIndex), called by hostgit.go copyIndex; and destroy.go:1133 (deleteLocalRef), called by landing.go:230."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/destroy.go#removeStageIndex
    summary: "The bullet says each ungated primitive's doc comment names its guard, and the change description says the doc comments already do, so no code changed. removeStageIndex names none, and removeTentFile names no-follow access but not the host-resolved directory."
    fix: "Add a line to the doc comment of removeStageIndex (destroy.go:1749): \"Its caller holds the stage directory's lock.\" HostGit holds h.stageLock from makeStageDir until Close (hostgit.go). In the doc comment of removeTentFile (destroy.go:1666), say that dir is a directory the host resolved itself. Both of its callers pass one: removeMergeState passes the host-resolved gitDir, and runMergeRecordDelete passes the records git dir from mergeStatePath. Then remove the sentence \"No code changes: the doc comments of the ungated primitives already state their guard.\" from _lym/landing/summary.md's Design decisions section, or reword it to say these two doc comments now name their guard."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/destroy.go#unstageTree
    summary: The guard that the doc comments of unstageTree and removeStageDir name does not hold for every caller, so the bullet's claim that each primitive meets its named guard is false there.
    fix: "Both doc comments name a guard that one caller does not hold. For unstageTree (destroy.go:1104-1106), createWeftWorktreeDroppingRuns (forkrecords.go:42) calls it before the weft lock directory exists and holds no lock. Change the doc to \"Its caller holds the weft write lock, or runs it on a worktree it just added with no checkout.\" For removeStageDir (destroy.go:1759), makeStageDir (hostgit.go:170-171) calls it after AcquireWriteLock failed, on a directory MkdirTemp just made. Change the doc to \"the caller holds that lock, or made dir itself and failed to take it.\""
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/doc.go:53
    summary: "The fabricengine package doc and pattern/PATTERN-fabric-core.md:45-46 still say that every destroy.go executor checks containment, ownership, dirtiness and force. The changed entry contradicts this."
    fix: "In internal/fabricengine/doc.go line 53, scope the sentence to deletions. For example: \"Each executor of a path or branch deletion checks containment, ownership, dirtiness and force against live state, then acts itself; an ungated primitive meets a guard its doc comment names.\" In pattern/PATTERN-fabric-core.md lines 45-46, change \"which checks containment, ownership, dirtiness and force against live state\" to \"which runs the gate or the guard that PATTERN-fabric-boundary names for it\"."
---

The diff changes one pattern file, so this review checks its statements against `internal/fabricengine/destroy.go` and the callers of each primitive.
The diff builds both points of the board entry, the gate's scope and the rule the ungated primitives meet, and adds nothing beyond them.
Merge danger `two-way` and blast radius `docs` match a doc-only diff.

### [MEDIUM] The ungated-primitives sentence claims every ref-moving or resetting primitive is ungated

**Location:** `pattern/PATTERN-fabric-boundary.md:124`

**Issue:** The sentence names a category, not a subset: "The primitives that move a ref, reset an index or a worktree ... run outside the gate".
`updateRemoteBranch`, `resetHardTo`, `resetKeepUnderArchive`, `cherryPickOnto`, `dropTakeoverEntryAndReplayOnto`, `resetWeftToIntegrated`, `restoreMovePathsToHead`, `ResetParentToOrigin` and `DropLocal` all move a ref or reset a worktree, and each runs `checkPathRequest` before it acts.
A reader who trusts the entry would believe a new reset executor needs no gate.

### [LOW] The categories leave out ungated writers and removals that fall outside a git dir

**Location:** `pattern/PATTERN-fabric-boundary.md:124`

**Issue:** The gate-scope sentence binds path and branch deletions, and the new bullet exempts only git-dir files, the prune and the stage directory's removal.
Three ungated primitives fall into neither:
- `WriteTentFile` replaces webster's `state.json` (`websterengine/state.go:292`) and the host correspondence index, and neither is in a git dir.
- `removeStageIndex` deletes a file inside the stage directory, not the directory itself.
- `deleteLocalRef` deletes a held-records ref, which is no branch, while the category says only "move a ref".

### [LOW] Two ungated primitives' doc comments do not name the guard the bullet says they name

**Location:** `internal/fabricengine/destroy.go#removeStageIndex`

**Issue:** The bullet says each primitive's doc comment names its guard, and the change description says no code needed to change.
`removeStageIndex` names no guard; its reason sits in its caller's comment in `hostgit.go` `copyIndex`.
`removeTentFile` names no-follow access but not the host-resolved directory that line 133 makes the guard.

### [LOW] The named guard of unstageTree and removeStageDir is not held on every call path

**Location:** `internal/fabricengine/destroy.go#unstageTree`

**Issue:** `unstageTree`'s doc says its caller holds the weft write lock.
`createWeftWorktreeDroppingRuns` calls it on a worktree it just added with no checkout, before `ensureWeftLockDirAt` runs, and it holds no lock.
`removeStageDir`'s doc says the caller holds the stage lock.
`makeStageDir` calls it on the error path where `AcquireWriteLock` failed.
On both paths the target holds no work, so no data is at risk, but the bullet's "meets a guard ... and its doc comment names that guard" is false there.

### [LOW] Two other rule texts still state the old universal four-check claim

**Location:** `internal/fabricengine/doc.go:53`

**Issue:** The package doc says "Each executor there checks containment, ownership, dirtiness and force against live state", and `pattern/PATTERN-fabric-core.md:45-46` says the same of every destructive action.
The changed entry now says ref, index, worktree and git-dir-file primitives run outside that gate, so the three texts disagree.

The code-scope lens found no finding.
The correctness lens's NIT on ref deletion is folded into F2, which covers the same category gap.

## Rejected

- None.
