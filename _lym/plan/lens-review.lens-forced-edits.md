```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens: what each card's change forces outside the members it names.

**BLOCKING — Card 4 (takeover-shed-cut): `HandOverRequest.Entry`'s type change breaks an unlisted test.**
`internal/fabricengine/codetipsettle_integration_test.go:145-147`, in `internal/fabricengine_test#TestReturnToPreviousTransition`, row `AGivenUpTipStaysOffOriginWhenTheOwingMachineHandsOver`, builds `entry := shedengine.Takeover{...}` and passes it as `fabricengine.HandOverRequest{... Entry: entry}`.
Card 4 changes `Entry` to `fabriclayout.TakeoverEntry`, and no card lists `TestReturnToPreviousTransition`.
`caller-uncovered` does not catch a struct field's type change, so the fabricengine test binary fails to compile.
Fix: list `internal/fabricengine_test#TestReturnToPreviousTransition` under card 4's `Edit`, building a `fabriclayout.TakeoverEntry`. This also drops a `shedengine` use from a fabric test (D12).

**BLOCKING — Card 4: the tests moved to `shedengine_test` depend on helpers that package cannot reach.**
The moved `TestTakeOverRun` rows set the before-push hook, the pause gate and the lock probes. Those helpers live in `internal/fabricengine/export_test.go`:
- `SetTakeoverBeforePushHookForTest` (`:805`)
- `PassingPauseGateForTest` (`:1122`)
- `LockFreeForTest` (`:1154`)
- `WeftPushLockFileForTest` (`:1148`)

`export_test.go` compiles only into fabricengine's own test binary, so no `internal/shedengine_test` file can call these.
The moved rows of both tests also run on `fabricengine_test` fixtures, which are just as unreachable:
- `newPairFixture`, `newFailureFixture`, `holdLock`, `originCommitFile`, `bareBranchTip`, `f.originCommit`, `f.primeWeft`, `statusJSON`;
- the `divergedPair` helpers, `d.fake.options` and `f.endEntryOnOrigin`.

Card 4 names no new shed-side fixture and no route for the hook, so the card cannot build as written.
A production export of the hook would break `PATTERN-test-only-code`, and a testkit kit would need its own card.
Fix, one of:
- give card 4 the shed-side fixtures and drop the rows that need fabric-internal hooks, saying what holds each;
- keep in fabricengine the rows whose assertions are fabric's git effects, as action-kind tests over bytes (D13: "`internal/fabricengine` tests that flow's git effects as action-kind tests over bytes and paths").

**MEDIUM — Card 9 (merge-rules): two re-signed members have callers no card lists.**
- `Fabric.loadMergeState` is called by `Fabric.mergeRecordExists` (`mergestate.go:174`) and by `LoadMergeStateForTest` (`export_test.go:652`).
- `Fabric.saveMergeState` is called by `SaveMergeStateForTest` (`export_test.go:646`).

Card 9 lists none of the three, so `caller-uncovered` fires on the card.
Fix: add `internal/fabricengine#Fabric.mergeRecordExists`, `internal/fabricengine#LoadMergeStateForTest` and `internal/fabricengine#SaveMergeStateForTest` under card 9's `Edit`.

**LOW — Card 9: comments in edited files that the card leaves stale.**
- The `//testtiming:keep` reason above `TestMergePaths_WeftPathVisibleUsesTheOSSeparator` (`mergepaths_test.go:237`) names `weftPathVisible`, which card 9 deletes, and the failure text at `:247` names `mergepaths.go`'s old wiring. The Intent rewrites the literal but not the reason.
- `MergeStateForTest`'s doc (`export_test.go:585`) and `SaveMergeStateForTest`'s doc (`:645`) name the unexported `mergeState`. Only `toMergeState` and `fromMergeState` are listed.
- `resolveMergeSources`' doc (`mergeguards.go:41`) says the not-fabric-managed constant "stays only because mergevocab_test.go pins the closed reason set". Card 9 moves that pin to `internal/fabriccore`'s `TestMergeReasons`.
- `mergeerrors.go`'s file comment (`:1-5`) says the file declares the closed set of guard reasons, and its const-block comment (`:18-21`) names `pinnedMergeReasons` and `TestMergeVocabulary_GuardReasonSetMatchesConstBlock`. Card 9 deletes both and moves the set, but lists neither the file nor a member whose doc holds these lines.

Fix: name the rewrites in card 9's Intent, and list `internal/fabricengine/mergeerrors.go` or the member whose doc holds the lines.

**LOW — Cards 9, 10 and 11: kept tests whose comments name members these cards delete.**
- `mergein_recovery_integration_test.go:99`, `:256` and `:453` name `concludeMergeSides`, which card 11 deletes. They sit in kept tests: `TestMergeContinue_ConcludeFailureThenRetryConcludes`, `TestMergeContinue_InvisibleLandedConclude_AdoptsInsteadOfSticking` and `TestMergeContinue_DifferentMergeLiveAtConcludeTime_IsNeverCommitted`.
- `mergecrucible_integration_test.go:360` names `concludeMergeSides`.
- `mergecrucible_integration_test.go:497` names `mergeState.bothSidesAlreadyUpToDate`, which card 9 deletes. I did not confirm whether these two sit in tests that cards 9 and 10 delete.

No card lists any of them, so they go stale.

**LOW — Card 4: the pairteardown test fixture.**
`internal/pairteardown/handover_integration_test.go:71` keeps `entry shedengine.Takeover`, and `:193` passes only `f.entry.Machine`, so it still compiles.
Card 4 states this, so nothing is missing.

Tool calls made beyond my context:
1. Grepped the repository for unlisted users of the moved engine symbols (`mergeReason*`, `mergeOutcome*`, `mergeState`, `weftPathVisible`, `concludeMergeSides` and others) and of the takeover test helpers. The pre-read held no repository-wide user list for unexported names.
2. Grepped `//lym:seam` markers, `.md` and `.go` mentions of the cut reads, and constructions of `shedengine.Takeover` and `HandOver(`. The pre-read listed callers of the exported functions only, not struct-literal users.
3. Read `pairteardown`'s handover fixture lines and `codetipsettle_integration_test.go:135-175`, to confirm whether the `shedengine.Takeover` values found reach the re-typed `Entry`.
4. Listed `codetipsettle_integration_test.go`'s test functions and ran `lym quarry resolve` on 16 glyphs from the plan. All 16 were found; I needed the enclosing test's glyph and quarry's answer on the listed glyphs.
5. Grepped constructions of `TakeoverError`, `TakeoversError` and `HandOverRequest`, `internal/lymcwd/enforcement_test.go`'s owner maps, and `internal/fabricengine/doc.go`'s shed mentions. The pre-read had no enforcement-map content.
6. Grepped pattern, docs and internal files for mentions of the guard-reason set's home and its scan. I needed the stale-doc set outside the edited files.
