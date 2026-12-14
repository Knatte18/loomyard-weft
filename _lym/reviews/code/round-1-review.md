---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/fabricengine/merge.go#readDirty
    summary: "A tented merge-in with HEAD on an older commit passes the dirt check and reverts own-branch commits in the merge commit, because dirt is judged against HEAD while the merge moves the index from the own tip"
    fix: "In host mode (m.f.host != nil) make readDirty, which runs both before and under the write lock, refuse unless HEAD resolves to m.f.own.Tip. Read it with m.f.code.VerifyCommit(\"HEAD\"), which runs through the confined handle, and refuse with newMergeGuardError naming `git switch <own branch>` as the way forward; put the refusal text in internal/fabriccore/hostrun.go with rows in TestHostRunRules. Add a subtest to TestHostMerge_StepsActOnTheOwnBranchOnly that detaches HEAD at an ancestor of the own tip and expects the refusal with the branch unmoved. The existing ADetachedHeadStillMergesOntoTheOwnBranch detaches at the own tip and stays valid."
    origin: lens:code-correctness
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/fabricengine/hostmerge.go:223
    summary: "A link planted at the records git dir's index is not refused, so the host's unconfined git add writes through it and creates the target file anywhere the user can write"
    fix: "In refuseLinkedRecordsGitFiles add \"index\" to the git-dir list and \"config\", \"packed-refs\" and \"refs\" to the common-dir list. Also call it before the first records-side git of a host run, not only before the write lock, since status reads run earlier: at the start of onHostFabric, and for the webster reset through UseHostRecords returning its error. In moveOwnRef check \"refs/heads/\"+own.Name beside the reflog, and in ResetMoving add \"refs/remotes/origin/\"+own.Name to linkable, so a linked refs directory refuses too. Name the unchecked objects directories as a bound in internal/fabricengine/doc.go. Add a row to TestHostMerge_StepsActOnTheOwnBranchOnly that plants the records index link with plantLink. Verified on git 2.53.0 for index; that git config and packed-refs writes follow a link is not verified here."
    origin: handler
  - id: F3
    severity: BLOCKING
    class: design
    location: internal/fabricengine/hostgit.go:409
    summary: "HostGit.copyIndex removes a file outside destroy.go, against PATTERN-fabric-boundary, and the destructive guard does not ban the new no-follow removal and rename calls"
    fix: "Move the fsx.RemoveBelow call of the stage directory's index into a function in internal/fabricengine/destroy.go and call that from copyIndex. Add \"fsx.RemoveBelow(\" and \"fsx.RenameBelow(\" to destructiveGuardBannedTokens in cmd/lym/destructiveguard_test.go; grep internal/fabricengine for other callers first, which the diff does not show."
    origin: handler
  - id: F4
    severity: BLOCKING
    class: decision
    location: internal/fabricengine/destroy.go:1630
    summary: "The new destroy.go executors run none of the containment, ownership, dirtiness and force checks that PATTERN-fabric-boundary requires of every executor beyond its three named exceptions"
    fix: "Two choices for the run's parent. (a) Gate moveOwnRef, resetIndexAndWorktree, removeMergeState, removeTentFile, writeDetachedHead, replaceIndex and pushOwnBranchLeased through checkPathRequest, reading ownership without unconfined git on the tented worktree. (b) Declare a PATTERN-fabric-boundary change whose Destruction chokepoint names these host-git executors and what guards each (compare-and-swap, lease, no-follow access, confinement), and edit pattern/PATTERN-fabric-boundary.md to match. The base file already holds ungated executors beyond the three, such as switchWorktree, so (b) should name the rule they all meet."
    origin: lens:code-affected-set
  - id: F5
    severity: BLOCKING
    class: design
    location: internal/fabriccli/tented.go:17
    summary: "fabriccli gains imports of shuttleengine, shuttleengines and strandbroker and builds a shuttle runner, which PATTERN-fabric-boundary's Fabric isolation forbids"
    fix: "Replace InstallBrokerDial and brokeredRunner with one seam in fabric's vocabulary that takes a location, a step and paths and returns the host's answer bytes, its refusal text and an error. Implement it outside fabriccli, for example as an exported function in internal/creelcli that builds the runner and calls RunKindWith, and install it from cmd/lym/main.go. fabriccli must then import none of the three packages; refuse with a way forward when the seam is not installed instead of calling a nil func."
    origin: lens:code-affected-set
  - id: F6
    severity: BLOCKING
    class: design
    location: internal/fabricengine/hostmerge.go:311
    summary: "Fabric parses git's HEAD and MERGE_HEAD formats itself, which PATTERN-gitrepo-client-boundary gives to gitrepo and dotgit"
    fix: "Add exported parsers to internal/dotgit (or internal/gitrepo) that take the file's bytes: one for HEAD answering the branch or detached, one for MERGE_HEAD answering the commits. Use them in hostMergeHeads, in HostGit.ResetInPlace (hostgit.go, the \"ref:\" prefix test) and in HostHeadOnOwn, and change fabriccore.HostResetHeadRefusal to take the parsed branch name instead of the file content, updating its TestHostRunRules rows. ReadTentFile still does the no-follow read."
    origin: handler
  - id: F7
    severity: BLOCKING
    class: design
    location: internal/fabriccore/mergeflow.go:314
    summary: "The host conclude takes its merge record from Fabric state set by a reader, not from its action, against PATTERN-fabric-core's rule that an action carries every input of its runner"
    fix: "In concludeAnswer set Record: &record on the ActionMergeConclude action. In runHostMergeConclude read action.Record (WarpSource, Message, Source for the default message) and remove hostMergeState.record with its writes in checkHostRecord and runHostMergeStart. Update any fabriccore flow rows that compare the conclude action's fields."
    origin: handler
  - id: F8
    severity: BLOCKING
    class: consistency
    location: internal/creelcli/smoke_broker_hostruns_test.go:472
    summary: "Test support is duplicated across packages, against PATTERN-test-isolation: the transcript path encoding in two packages and the host-git policy install and approval in three"
    fix: "Move the shared steps into one kit under internal/testkit/: writing a Master transcript (hostResetTranscript in internal/webstercli/hostreset_test.go and the copy in seedReportHead), and installing the shipped hostgitpolicy/grants.yaml into tenting.HostGitConfigDir and approving it (fabricengine's two broadhost tests, hostreset_test.go, approveHostGitPolicy). The kit's import limits (internal/testkit/enforcement_test.go) are not verified against these helpers."
    origin: handler
  - id: F9
    severity: BLOCKING
    class: consistency
    location: internal/webstercli/hostreset_test.go:97
    summary: "The new tests write a Claude transcript line and a batch report by hand, stand-ins PATTERN-test-stand-ins forbids"
    fix: "Write the report with websterengine.WriteReport in newHostResetFixture and in seedReportHead. Take the transcript line from a recording with its source named, such as one of internal/shuttleengine/claudeengine/testdata/*.jsonl, held by the testkit kit of F8. Whether a recording there fits an audit with no writes is not verified."
    origin: handler
  - id: F10
    severity: MEDIUM
    class: design
    location: internal/fabricengine/hostgit.go:280
    summary: "A failed index or worktree reset after the swap leaves the branch and possibly origin moved, is misreported, and a re-run refuses on the leftover changes"
    fix: "For ResetModeMixed and ResetModeHard, refuse before any push or swap when the worktree's index.lock exists. When resetTo still fails and nothing was pushed, move the branch back by compare-and-swap from target to own.Tip. When it was pushed, return an error stating that origin and the branch are at target and the worktree is not reset, with the operator's way forward from a host shell (`git read-tree --reset -u HEAD` in the worktree). Make webstercli/reset.go's \"moved the remote task branch but not the checkout\" message say what actually moved. Do not put a denied git form in a webster literal."
    origin: lens:code-correctness
  - id: F11
    severity: MEDIUM
    class: design
    location: internal/fabricengine/hostreset.go#HostResetOwnBranch
    summary: "With no push, a compare-and-swap that fails surfaces as a bare update-ref error with no way forward, though D10 names the operator's host-shell reset for it"
    fix: "In HostResetOwnBranch, when ResetMoving returns an error matching gitrepo.ErrRefMoved without having pushed, wrap it with `way forward: the operator runs lym webster reset --to report-head from a host shell`. Give the same clause to resetTented's \"the recorded answer of the host's reset is unreadable\" failure in internal/webstercli/reset.go."
    origin: lens:code-scope
  - id: F12
    severity: MEDIUM
    class: design
    location: internal/fabricengine/landingchain.go:69
    summary: "Inside a tent MergeTree now deletes its objects before returning, so BuildLandingChain's commit-tree fails on the missing tree"
    fix: "In BuildLandingChain take the tree from f.code.MergeTreeStages(previous, heads[i]) (fields Tree and Clean), which writes into the repository's store; the chain writes commits there anyway. Whether a tented Finalize reaches the queue batch is not verified."
    origin: lens:code-correctness
  - id: F13
    severity: MEDIUM
    class: design
    location: internal/loomcli/brokerrun.go:185
    summary: "A tented merge --continue refused on unresolved conflicts loses the unresolved path list that the in-process verb prints"
    fix: "In runBrokeredFabricMerge, when merge returns an error and merged.Conflicts is non-empty, set the failed result's Answer to {\"unresolved\": merged.Conflicts}. In runMergeStepTented (internal/fabriccli/tented.go), when result.Error is set, decode that key and print the envelope through writeMergeEnvelope with those Conflicts and the error."
    origin: lens:code-affected-set
  - id: F14
    severity: MEDIUM
    class: consistency
    location: pattern/PATTERN-gitrepo-client-boundary.md:109
    summary: "The background still says every push transfers outside the remote-refs lock, but UpdateRemoteBranchLeasedUnderHeldLocks transfers under it"
    fix: "In the Remote-refs lock section add the one exception: UpdateRemoteBranchLeasedUnderHeldLocks transfers under the lock its caller holds, together with the push round lock."
    origin: lens:code-affected-set
  - id: F15
    severity: LOW
    class: design
    location: internal/fabricengine/hostreset.go:60
    summary: "The host reset reads origin and can refuse on it while the hub's push skip is set, where the in-process reset reads nothing"
    fix: "In HostResetOwnBranch call remoteOnlyCommitsOf only when !EnvSyncOptions().SkipPush, leaving originTip and originOnly empty otherwise, so no push is made."
    origin: lens:code-correctness
  - id: F16
    severity: NIT
    class: consistency
    location: internal/fabricengine/destroy.go:1658
    summary: "Merge state file names are literals in destroy.go and refuseLinkedRecordsGitFiles beside the constants hostmerge.go declares for three of them"
    fix: "Use mergeHeadFileName, mergeMsgFileName and mergeModeFileName in mergeStateFiles, and declare constants for MERGE_RR, AUTO_MERGE and SQUASH_MSG, used in both lists."
    origin: handler
---

# Code review, round 1

### [BLOCKING] A stale HEAD makes a tented merge-in revert own-branch work

**Location:** `internal/fabricengine/merge.go` `readDirty`, `internal/fabricengine/hostmerge.go` `runHostMergeStart` and `writeHostMerge`.
**Issue:** The dirt check is `git status`, which compares with HEAD.
The session can check out an older commit of its own branch with no code-store write, and the tree then reads clean.
`ReadTreeMove(own.Tip, …)` keeps the old index entries wherever the own tip and the source agree, and a clean merge concludes from that index in the same run.
The code-correctness fork reproduced this in a throwaway repository.
In process, the detached-head guard refuses this state; the host path sets `Detached` to false.

### [BLOCKING] The host's records git writes through a linked index

**Location:** `internal/fabricengine/hostmerge.go` `refuseLinkedRecordsGitFiles`.
**Issue:** The list omits the records git dir's `index`, which the confined session can write.
I ran git 2.53.0 with `index` a dangling link: `git add` exited 0, kept the link and created the target.
The webster reset's records commit runs that `git add` unconfined.
The index holds path names the session chooses, so it can create files outside the tent.
The record's added entry on reflogs and planted links requires each such write to be refused or named as a bound.

### [BLOCKING] A removal outside destroy.go

**Location:** `internal/fabricengine/hostgit.go` `copyIndex`.
**Issue:** `PATTERN-fabric-boundary` makes `destroy.go` the only file of the package permitted a destructive primitive.
`fsx.RemoveBelow` is one, and the guard test does not ban it, so nothing caught this.

### [BLOCKING] New executors skip the destruction gate

**Location:** `internal/fabricengine/destroy.go`.
**Issue:** `pattern/PATTERN-fabric-boundary.md` says every executor checks containment, ownership, dirtiness and force, with three named exceptions.
The diff adds executors that check none and rewords only the file header.
Card 7 prescribes them, but the constraint outranks the card.

### [BLOCKING] fabriccli learns shuttle

**Location:** `internal/fabriccli/tented.go`.
**Issue:** The constraint says fabric gains no import of shuttle's packages and that `fabriccli`'s imports from above fabric are never extended.
Card 14 prescribes the runner construction, but the constraint outranks the card.

### [BLOCKING] Fabric parses git's on-disk formats

**Location:** `internal/fabricengine/hostmerge.go`, `internal/fabricengine/hostgit.go`, `internal/fabriccore/hostrun.go`.
**Issue:** The background of `PATTERN-gitrepo-client-boundary` says fabric parses no git output, and that `gitrepo` and `dotgit` parse git's text and on-disk formats for it.

### [BLOCKING] A runner input travels outside its action

**Location:** `internal/fabriccore/mergeflow.go` `concludeAnswer`, `internal/fabricengine/hostmerge.go` `runHostMergeConclude`.
**Issue:** The conclude's second parent comes from `f.hostMerge.record`, which a reader or an earlier runner sets.
`PATTERN-fabric-core` requires the action to carry it, set by the core.

### [BLOCKING] Test support copied between packages

**Location:** `internal/creelcli/smoke_broker_hostruns_test.go`, `internal/webstercli/hostreset_test.go`, the `broadhost` tests of `internal/fabricengine`.
**Issue:** `PATTERN-test-isolation` puts support used by two or more packages in one kit and forbids per-package copies.

### [BLOCKING] Hand-written stand-ins

**Location:** `internal/webstercli/hostreset_test.go`, `internal/creelcli/smoke_broker_hostruns_test.go`.
**Issue:** `PATTERN-test-stand-ins` requires a recording for an agent session and the parser's writer or a recording for a report another module reads.
Both tests write both by hand.

### [MEDIUM] A failed worktree reset strands the reset

**Location:** `internal/fabricengine/hostgit.go` `ResetMoving`.
**Issue:** The swap happens first, and `read-tree` then fails when the session holds `index.lock`.
The branch is moved, `state.json` is not saved, and the message says the checkout alone failed or that the reset was refused.
A re-run sees the old content as tracked changes and refuses on files outside the run's own writes.

### [MEDIUM] A failed swap names no way forward

**Location:** `internal/fabricengine/hostreset.go` `HostResetOwnBranch`.
**Issue:** D10 names this refusal and requires the operator's host-shell reset as its way forward.
With no push, the error is git's alone.

### [MEDIUM] A tented landing chain loses its merged tree

**Location:** `internal/fabricengine/landingchain.go`.
**Issue:** `MergeTree`'s tree is now gone on return inside a tent, and `BuildLandingChain` commits it.
It succeeded before this change.

### [MEDIUM] The unresolved paths are dropped

**Location:** `internal/loomcli/brokerrun.go` `runBrokeredFabricMerge`.
**Issue:** `MergeContinue` returns the conflicted paths beside its error, and the runner discards them.
`internal/fabriccli/doc.go` says each tented step prints the envelope it prints in process.

### [MEDIUM] A pattern background is now false

**Location:** `pattern/PATTERN-gitrepo-client-boundary.md`.
**Issue:** The diff updated `gitrepo`'s own docs for the leased push under held locks, and not this file.

### [LOW] Push skip is ignored when reading origin

**Location:** `internal/fabricengine/hostreset.go`.
**Issue:** `DecideRemoteReset` reads nothing when the push is skipped; the host reset always lists and fetches origin.

### [NIT] Repeated git file names

**Location:** `internal/fabricengine/destroy.go`, `internal/fabricengine/hostmerge.go`.
**Issue:** The same names are written as literals and as constants.

## Rejected

- Code-affected-set F3, `lymbin`'s tenter approval exceeds the kit's `os/exec` exemption: the approval runs a copy of the built `lym` under group kill, which the exemption covers.
