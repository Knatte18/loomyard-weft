---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/resetpairwarp_integration_test.go:321
    summary: "The cut deleted engine tests and assertions whose behaviour no fabriccore row decides, so flows, engine contracts and engine-built messages lost their only test, against PATTERN-fabric-core's Tests rule and the board entry's licence to delete only what the new rows cover"
    fix: "Restore each of these from the review base ae8ad96600064f94a1925095726eede770fafab9 (read the old text with `git show ae8ad966:<path>`), keeping the current file otherwise. (a) internal/fabricengine/resetpairwarp_integration_test.go TestResetPairCode_RemoteHalf: make the row at :321 run with `fabricengine.SyncOptions{SkipGit: true}` under its old name \"SkipGit does not skip the remote update\", pinning the contract destroy.go:2690 states, and restore the row \"a repository with no remote resets the checkout alone\". (b) internal/fabricengine/add_remoteleftover_integration_test.go TestRecordsBranchLive: restore the `opts` field, the row \"origin-only weft branch under SkipPush is not live\" and the `tc.opts` argument, plus its doc line, so `AddOptions.probesOrigins` (add.go:71) is pinned. (c) internal/fabricengine/config_driven_junctions_integration_test.go: restore TestHealthy_NarrowPathspecIsHealthy and its header lines, since `RepoWiredNames`'s union with the structural directories is an input to `fabriccore.JudgePairHealth`, not a row. (d) internal/fabricengine/openparent_integration_test.go TestOpenParent_PrunableParentDirRemoved: restore the assertion that the error contains `res.Branch` and its doc wording, since `no live pair for parent branch %q` is built at worktreelist.go:134. (e) internal/fabricengine/originjudge_integration_test.go TestReconcileOrigin_Snapshot: restore the replaced-history step asserting `fabriclayout.BranchRewritten`, the only real-reflog case of that state (originreconcile.go:269). (f) internal/fabricengine/pushowed_test.go: restore the rows BareTeardownRefusal, HandedOver, TakeoversError and Nil, which pin `pushFailuresOf`'s error matching. (g) internal/fabricengine/landingchain_integration_test.go TestMoveCodeTo: restore the row ATipNotDescendingFromBaseErrors. (h) internal/fabricengine/beamline_integration_test.go TestBeamLineCommits: restore the assertion that `BeamLineCommits(location, \"\")` errors naming `lym beam create`. (i) internal/fabricengine/junction_pattern_integration_test.go: restore TestStatus_ReportsOptionalJunctionUnhealthy, the only test of the `\"warp \" + reason.Detail` mapping that Status and PairComplete read (reconcile.go checkJunctionHealth). (j) internal/fabricengine/landing_integration_test.go TestPushPrimeCodeTip: restore, right after `requireOneFailedPush(...)`, the assertion that `fabricengine.PrimeCodeRefusalStands(h.Location)` returns true, nil; the remaining false-after-clear check passes an always-false body. Then raise `builderCallCap` in internal/fabricengine/builderbudget_test.go to the new total; that total is unverified, and TestEngineTests_StayWithinTheBuilderCallCap prints it when it is over the cap. Unverified: that each restored test still fails once the code it covers is broken."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/landing.go:61
    summary: "PrimeCodeRefusalStands now reads the code branch when only owed code-side records exist, so a failed branch read (a detached prime HEAD) turns the old `false, nil` into an error that reaches the landing pusher"
    fix: "In internal/fabricengine/landing.go PrimeCodeRefusalStands, collect into `codeRecords` only records with `record.Repo == fabriclayout.RepoCode && !fabriccore.IsOwedClass(record.Class)`, keep the early `return false, nil` when none is left, and keep the branch read and the `fabriccore.RefusedPushStands(codeRecords, \"\", branch)` call. Then delete the `PrimeCodeRefusalStands` bullet under `## Behaviour changes` in _lym/landing/summary.md, since the change no longer makes it."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/fabricengine
    summary: "The board entry asks to move the rules that still live only in the engine and cut the engine tests to about one real-repository test per action kind and flow shape, but rules remain in the engine and top-level engine tests only fall from 472 to 462"
    fix: "Two choices. (1) Continue in this run: move the rules the change description lists as still in the engine (origin target selection for a reconcile, the pushed-path filter of a records commit, the sibling junction census, the git output parsers, the seed-push outcome) into internal/fabriccore as table rows, then delete the engine tests those rows cover, keeping one real-repository test per action kind and flow shape. (2) Accept this change as a partial step and have the parent file the remaining moves and the test cut as a board note for a new task. The record holds no Added after Discussion entry narrowing the goal, so the choice is the parent's."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/clone_singlerepo_integration_test.go:283
    summary: "Two engine assertions were loosened with no Loosened-Check trailer while no core row holds the same behaviour"
    fix: "In internal/fabricengine/clone_singlerepo_integration_test.go TestCloneOneURL_JoinsTheNamespacedHub, put back `if !errors.Is(err, fabricengine.ErrWarpBindingMismatch) { t.Errorf(\"CloneHub over a rewritten binding error = %v; want %v\", err, fabricengine.ErrWarpBindingMismatch) }` in place of the `err == nil` check at :283. In internal/fabricengine/reconcile_migrates_markers_integration_test.go TestReconcile_RecordsMarkersOfMarkerlessWefts, put back the two `committedMarkerAt(t, primeWeft, \"HEAD\")` / `committedMarkerAt(t, pairWeft, \"HEAD\")` checks (\"sub\" and \".\") deleted before the subject loop, which pin the committed marker content. Unverified: that each restored assertion still fails once the code it covers is broken."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/boltpullfirst_integration_test.go:370
    summary: "A board write's file_written record lost its engine assertion, and the new judge-every-path-before-recording behaviour has no test"
    fix: "In internal/fabricengine/boltpullfirst_integration_test.go, subtest \"a deleted path is committed beside an added one\", restore from ae8ad966 the block that collects the `fabriclayout.KindFileWritten` targets of `rec.Snapshot().Entries()` and asserts they equal the hub-relative `notes/new.md` alone (restore the `slices` import if it was dropped). For the ordering behaviour (a failed path read leaves no partial file_written entry), add a case only if a real way to make `FileAtRevision` fail with an error other than ErrPathNotAtRevision exists in the fixtures; that way is unverified, and without one the summary's claim stays untested."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/pull_integration_test.go:546
    summary: "The doc of TestPull_ReflogJudgesUnpushedAndRewinds still says a rewound branch is refused before and after its tracking ref was fetched, but only the unfetched case remains"
    fix: "In internal/fabricengine/pull_integration_test.go:546, replace the line with `// A task branch origin rewound is refused with ErrWarpRewound, and neither side moves.`, or restore the fetched-first case from ae8ad966 so the line holds again."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/junction_pattern_integration_test.go:1
    summary: "The file header still says the file checks junction health at reconcile, status and drift, but the diff deleted its one health test"
    fix: "If F1's restore of TestStatus_ReportsOptionalJunctionUnhealthy lands, leave the header. Otherwise reword lines 1-3 of internal/fabricengine/junction_pattern_integration_test.go to name only what its remaining tests cover: junction wiring and warp pollution detection."
  - id: F8
    severity: LOW
    class: design
    origin: handler
    location: internal/fabricengine/integrateweft.go:334
    summary: "The engine keeps one-line delegates of moved rules (anchorJoin, normalizeWarpURL, warpURLTransportIdentity, listsLinkedWorktree, and the rewriteKind alias and constants), shims for internal code instead of changed call sites"
    fix: "Replace each call of `anchorJoin` (anchortarget.go, anchormove.go, anchorchange.go, integrateweft.go) with `fabriccore.AnchorJoin`; of `normalizeWarpURL` and `warpURLTransportIdentity` (codebinding.go, reconcile.go) with `fabriccore.NormalizeWarpURL` and `fabriccore.WarpURLTransportIdentity`; of `listsLinkedWorktree` (destroy.go, remove.go) with `fabriccore.WorktreeListsLinked`; and of `rewriteKind`, `rewriteNone`, `rewriteRewound` and `rewriteRewritten` (reflog.go, pull.go, pushclassified.go, originreconcile.go) with `fabriccore.RewriteKind` and its constants. Then delete the delegates and the alias block in reflog.go, and drop the design-decision bullet about kept delegates from _lym/landing/summary.md. Each file's existing fabriccore import is unverified; add it where it is missing."
  - id: F9
    severity: LOW
    class: design
    origin: handler
    location: internal/fabriccore/recordslive.go:6
    summary: "RecordsBranchLiveWithoutOrigin returns its argument unchanged, so it decides nothing and its table test pins an identity"
    fix: "Delete internal/fabriccore/recordslive.go and recordslive_test.go. In internal/fabricengine/remoteleftover.go weftLiveness, return `weftLeftover{live: localExists}` again. In internal/fabriccore/doc.go, drop the sentence \"A records branch origin is not asked about is live when it exists locally.\" and the records-liveness clause from the paragraph's opening sentence. The behaviour stays pinned by F1's restored SkipPush row."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:27
    summary: "The change description says the engine's tests lose 1239 lines and gain 197, but the range's numstat gives 1240 and 198"
    fix: "In _lym/landing/summary.md, change \"lose 1239 lines and gain 197\" to \"lose 1240 lines and gain 198\", or drop the line figures and keep the test counts."
---

### [BLOCKING] Engine tests deleted whose behaviour no core row decides

**Location:** internal/fabricengine/resetpairwarp_integration_test.go:321, and the other sites the fix lists.

**Issue:** PATTERN-fabric-core's Tests rule puts rules in the core and git effects and flows in the engine.
It deletes from the engine only "a test whose rule a core row covers".
The board entry licenses deleting only "the engine scenario tests those rows now cover", and its whole premise is that deleting the rest "would lose coverage".
Several deletions and trims remove the only test of behaviour that lives in the engine, outside every new row's inputs:

- the SkipGit contract of the remote reset (destroy.go:2690); `DecideRemoteReset` takes `skipPush` alone;
- `probesOrigins` under SkipPush; `RecordsBranchLiveWithoutOrigin` sees only `localExists`;
- `RepoWiredNames`' structural union, which is an input to `JudgePairHealth`;
- the engine-built `no live pair for parent branch %q` message;
- BranchRewritten from a real reflog: no engine test asserts that state any more;
- `pushFailuresOf`' reading of TakeoversError, a hand-over, a bare ErrPairPushRunning and nil;
- MoveCodeTo's not-descending path;
- the beam line refusal's way forward;
- Status' `"warp " + Detail` mapping;
- `PrimeCodeRefusalStands` returning true: what remains is a false-after-clear check that an always-false body passes.

The lens reports list the evidence for each.
Commit 68a29a1a4 says "its tests keep one row per reading", while four error-reading rows of TestIsPushOwed went.
This is one method gap: each deletion was matched to a row by hand, without checking the row's inputs reach the deleted assertion.
So it is filed once.

### [MEDIUM] PrimeCodeRefusalStands reads the branch for owed-only records

**Location:** internal/fabricengine/landing.go:61

**Issue:** Before, the branch was read only when a refused (non-owed) code record existed.
Now any code-side record forces `gitrepo.CurrentBranch`, which errors on a detached HEAD.
A prime with only transport or deferred records and a detached HEAD now returns an error.
That error reaches the landing pusher through `runpusher.TargetRefused`'s landing case (internal/runpusher/targetreads.go:110-111), where the old code answered "not refused".
The move into the core did not need this.
The summary records it as a behaviour change, and no commit message names it.

### [MEDIUM] Board-entry goal not reached: rules remain in the engine and the test cut falls short

**Location:** internal/fabricengine

**Issue:** The Goal asks to move "the rules that still live only in `internal/fabricengine`" and to cut the engine tests "down to about one real-repository test per action kind and one per flow shape".
The change description lists the rules still in the engine (_lym/landing/summary.md:58) and says the aim "is not reached".
A `git grep` of top-level engine tests counts 472 at the base and 462 at HEAD.
No Added after Discussion entry narrows the goal, so accepting a partial step is the parent's call.

### [LOW] Two assertions loosened without a Loosened-Check trailer

**Location:** internal/fabricengine/clone_singlerepo_integration_test.go:283

**Issue:** The join flow's `errors.Is(err, ErrWarpBindingMismatch)` became `err == nil`.
The sentinel is still pinned on the Reset flow (warpbinding_clone_integration_test.go:199) and by the tier0 mapping test, so this is LOW, but the join flow's own sentinel is no longer asserted.
The committed-marker content checks in TestReconcile_RecordsMarkersOfMarkerlessWefts were removed as well, although they pin a git effect, not a core rule.
No commit of the range carries a `Loosened-Check:` trailer.

### [LOW] Board write record lost its target assertion

**Location:** internal/fabricengine/boltpullfirst_integration_test.go:370

**Issue:** No test asserts that a deleted path is committed but not recorded as `file_written`, nor the hub-relative target, at engine level.
The kinds-only checks at :342 and :418 do not look at targets.
The summary's new ordering, judging every path before recording any, has no test either.

### [LOW] Stale doc of the reflog pull test

**Location:** internal/fabricengine/pull_integration_test.go:546

**Issue:** The doc promises a check "before and after its tracking ref was fetched".
The `fetchFirst` loop was collapsed into the unfetched case alone.
Commit 847585cbb says it kept "one real case" of the reflog surviving a fetch, but the fetched variant is the one it deleted.

### [LOW] Stale header of the junction pattern tests

**Location:** internal/fabricengine/junction_pattern_integration_test.go:1

**Issue:** The header claims health checks at reconcile, status and drift.
After TestStatus_ReportsOptionalJunctionUnhealthy was deleted, the file holds only wiring and pollution tests.

### [LOW] Engine keeps delegates of moved rules

**Location:** internal/fabricengine/integrateweft.go:334

**Issue:** anchorJoin, normalizeWarpURL, warpURLTransportIdentity, listsLinkedWorktree, and reflog.go's `rewriteKind` alias with its three constants now only forward to fabriccore.
The summary keeps them "because files outside a move still call them".
That is a shim for internal code, where the call sites should change instead.
Grep finds the callers in anchortarget.go, anchormove.go, anchorchange.go, integrateweft.go, codebinding.go, reconcile.go, destroy.go, remove.go, pull.go, pushclassified.go and originreconcile.go.

### [LOW] Identity function as a core rule

**Location:** internal/fabriccore/recordslive.go:6

**Issue:** `RecordsBranchLiveWithoutOrigin(localExists bool) bool { return localExists }` decides nothing.
Its rows assert `true → true` and `false → false`.
The engine test row it was meant to replace pinned `probesOrigins`, which this function never sees (F1).

### [NIT] Line counts in the change description

**Location:** _lym/landing/summary.md:27

**Issue:** `git diff --numstat ae8ad966..HEAD -- 'internal/fabricengine/*_test.go'` gives 198 added and 1240 deleted, not 197 and 1239.

## Rejected

- code-scope finding 5 (the new junction read-error texts, an IsLink failure giving an error text instead of the "not a junction" verdict, and cleaned paths in Healthy): these follow from sharing one junction reader between Healthy and checkJunctionHealth, which the health move uses. Every verdict text and outcome is unchanged, and the summary records the text change.
- code-tests finding 8, read-error-text part: rejected for the same reason. Its Status mapping part is kept under F1.
- code-affected-set finding F3 at MEDIUM: kept as F4 at LOW, since the Reset-flow test and TestResolveEffectiveWarpURLMapsRefusalsToSentinels still hold the sentinel.
- code-scope finding 3, code-tests findings 1-6, 9, 10 and 13, and code-affected-set finding F4: merged into F1, one method gap.
- code-scope finding 4: merged into F2.
- code-tests finding 11: merged into F4. Finding 12 and code-affected-set F1 are merged into F6.
- The deletion of TestHeadContainsWalksAgainForAnotherShaOrAMovedHead and the trimmed TestTaskBranchSlugs inputs: both are covered by pre-existing core rows (`HeadAnswerKept`, `TaskBranchSlugs`).
- `builderCallCap` falling from 2035 to 1984: this tightens the check rather than loosening it.

## Focus departures

- "builderCallCap lowered from 2035 to 1984: is this a loosened or tightened check, and does the new value match the current builder-call count?" — I settled the first half: it is a tightening, and the gate's pass shows the count is at most 1984. I did not measure the exact count. TestEngineTests_StayWithinTheBuilderCallCap reports the total only when it is over the cap, and I write no file but the review files. F1's fix raises the cap again in any case.
