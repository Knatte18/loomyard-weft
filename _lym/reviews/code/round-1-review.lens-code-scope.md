```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the decision record's goal points and its added entries.

**Decisions**
- G1 (board Goal, Idea): delete from `internal/fabricengine` what the core duplicates, meaning rule code, translating adapters and dead paths. Built by C1–C12.
- G2 (board Goal, Idea): fabric ends below its pre-restructure size. The parent's added entry "Make the confident behaviour-neutral cuts and drop the size goal" drops this goal, so no change is owed for it.
- G3 (board Goal, Idea): state the before and after counts in the change description. Built by `_lym/landing/summary.md` § Size; the accuracy of the figures is the handler's to judge.
- A1 (added entry, "No bug fixed"): needs no code and asks for no `Root-Cause:` trailer.
- A2 (added entry, "Make the confident behaviour-neutral cuts…"): built by C1–C13. Its named item "delete … PushWeft" is only partly built (see F2).

**Changes**
- C1. Dead code deleted (`FirstParentCommits` with its errors, `CodeTreeAt`, `IsPushRejected`, `TrailerCommitsOf`/`LoggedCommit`, `TeardownOutcome.ArchiveSkipped`, `IntegrateOutcome.Replayed`/`.Skipped`) → A2 and G1 (dead paths). The allowlist row, the `pushanchored`/`pushclasses` test swaps and the `trailer_test`, `teardownchild_test` and `integrateweft` test edits are forced by it.
- C2. `PushWeft` moved to `export_test.go` → A2, as a partial build (F2).
- C3. `removeWeftWorktree`'s remote branch and result struct removed → A2 ("dead remote branch").
- C4. Engine Finalize narrowing replaced by `NextFinalizeRead`/`LiveEnded`/`NarrowedSlugs` → A2 ("finalize narrowing the core already decides"). The new core exports `NarrowedSlugs`, `NextFinalizeRead` and `LiveEnded` are forced by it.
- C5. Forwarders removed (`isOwedClass`, `pushStep`, `recordsConflictWayForward`, `joinOrNone`, `unifyConflictPaths`, `mergeIn`, `parentHoldsTaskWork`, `pullLocked`, `dirtyDetail`, `cloneResetCommand`, `cloneArgs`, `syncedToUpstreamReason`, `archiveOwnerSides`, `foreignMergeStatePresent`, `junctionNames`, `trackingRefOf`, the `originRemote` const) → A2 ("forwarders"). The core exports `JoinOrNone`, `MovesLymDir` and `Rerun`, the `junctionnames_test` rename, the `mergepaths_test` rescan and the `export_test` `*ForTest` edits are forced by it.
- C6. Copied structs replaced by core types (`CloneArgs`, `pairState`, `warpProbeResult`, `originLayout`, `weftBranchCheckout`, the copies in `remoteOutcome`, `SetAsideCommit`/`ReplayOutcome` as aliases, `PullOutcome` embedding `PullResult`) → A2 ("copied structs"). The `clonerules_test`, `pull_test` and `remoteteardown_test` edits are forced by it.
- C7. Duplicated helpers merged → A2 ("duplicated helpers"). These are `keepingFirstError` and `keepingLastError` in `remove.go`, `acquirePushLock` reuse, `upstreamStateOf`, `firstParentLog`, `forEachCommitBetween`, `originRecordRunStatus`, `readJunctionFacts`/`junctionLinks`, `siblingWorktreePaths`, `cloneProbeDir`/`probeTreeHasPath`, `recordsAnchorAt`/`fetchSHAIfMissing`, `addLedgerCreatedStamps`/`recordedAmong`, `originRecordsTip`, `lastFailed`/`stopError`, `writeStampedRecord`, `recordOwedRecordsPushOnBranch`, and the reuse of `fallbackReq`→`req`.
- C8. `seedWeftArtifactExcludes` now calls `fabriccore.WithExcludeLines`, and `messageWithTrailers` calls `fabriccore.CommitWeftMessage` → G1 (rule code the core decides).
- C9. `trimNewline` replaced by `strings.TrimRight`, and the dead nil arm and `op` parameter of `wrapProbeError` removed → A2 (duplicated helper, dead path).
- C10. `pull.go` `weftDirtyPaths` replaced by `dirtyTrackedPaths`, and `hubpull.go` `movedOrCurrent` inlined → A2 (duplicated helper, forwarder).
- C11. `addadopt.go`: `refuseAdoptLocalCheckedOut` became `findAdoptLocalCheckedOut`, dropping an error built only to be unpacked again → A2 (adapter that only translates).
- C12. Doc narration trimmed in `doc.go` and the file headers of `cleanup.go`, `remove.go` and `prune.go` → A2 ("doc narration of core rules"). The same applies to the doc comments of `BeginAnchorChange`, `Clone`, `Commit`, `RecordPushFailure`, `FailedPushesOwedBy`, `RegenerateHubWorkspace`, `pushClassified`, `PushPairAnchored`, `RunCommitsAhead`, `TipsOnOrigin`, `ReturnToPreviousTransition`, `reconcileRecordsBranch`, `replayWeft`/`replayBolt`, `resolveMergeSources`, `unseedGitExclude` and `Remove`. The `Add` part of this trim does not trace (F1).
- C13. Comment-wrap commits `3e5d24480` and `cfc4369d3` → forced by C5–C12: every line they change is a comment line the cut commit wrote.

**Findings**

F1 — MEDIUM, scope, `internal/fabricengine/add.go:192-212`
The trim of `Add`'s doc comment deletes the engine's own error contract along with the narration of core rules. A2 licenses removing "doc narration of core rules" only. The deleted lines named:
- `*ErrAdoptLocalCheckedOut` under `opts.AdoptLocal`;
- `*ErrRecordsWorktreeNotPair`;
- `*ErrNotLive`, matching `ErrPairNotLive`, refused before any mutation;
- the `opts.Parent` fork and root-pair record semantics;
- the refusal of an empty fork-point marker before any mutation.

These are the engine's public error types, which callers match with `errors.As`/`errors.Is`, so they are API contract rather than core-rule narration. The summary's claim "Each symbol keeps its contract" does not hold for `Add`.
Evidence: the diff `003-internal-fabricengine-part1.diff:9-45`. Callers still match those types at `internal/battencli/readoptstop.go:30-33,109,128-131`. The types are built at `add.go:316-318`.
Fix: restore the lines naming the returned error types and "before any mutation", and keep the narration cuts.

F2 — LOW, scope, `internal/fabricengine/export_test.go:28-50`
A2 lists `PushWeft` among the dead functions to delete. The diff moves it into `export_test.go` instead, so the test lines grow and A2's named deletion is not made.
Evidence: decision-record.md:40 lists PushWeft for deletion; summary.md:46-47 gives the writer's own reason. The test callers are `onerepository_lifecycle_integration_test.go:126,490`, `mergesiblings_integration_test.go:152` and `ownerarchive_integration_test.go:171`.
`PATTERN-test-only-code` allows the move, and the summary states it openly rather than as an unrecorded parent correction. So it stays a low-severity scope deviation.
Fix: either push those tests' records through an existing production push or gitkit and delete `PushWeft`, or keep the move and have the summary name the departure from A2's list.

No change traces to no decision beyond F1. No other decision is left unbuilt.

Tool calls:
1. `git show` of the two comment-wrap commits plus a grep of `fabriccore/failedpush.go`. My context lacked whether those commits touch only lines the cut commit wrote, and whether the merge of a failed-push record is a core rule, which decides if the `RecordPushFailure` doc trim is licensed. It is a core rule.
