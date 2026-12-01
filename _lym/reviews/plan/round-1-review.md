---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: handler
    location: _lym/plan/08-cross-verb-test-cut.md
    summary: The Goal's cut of the onerepository_lifecycle and droplocal tests is on no card; four of the six onerepository_lifecycle tests and every droplocal subtest but one are neither cut nor given the rule they alone guard.
    fix: "Extend card 8 (its Intent, and its targets as member glyphs, since edit-test-file refuses a test file path under **Edit:**) to judge each test of internal/fabricengine/onerepository_lifecycle_integration_test.go and internal/fabricengine/droplocal_integration_test.go that no other card touches: TestOneRepositoryOrigin_PlainArchiveTagsAreListedWithTheirMove, TestOneRepositoryPair_RecordsLiveInTheNamespace, TestOneRepositorySecondMachine_AdoptPullAndReplay, TestOneRepositoryMerge_LeavesNoRecordsOnTheCodeBranch, and TestDropLocal's subtests other than the anchor table card 3 edits. For each, either list it under **Delete:** as `internal/fabricengine_test#<Test>` (or the enclosing test under **Edit:** for a dropped subtest) with the test that holds what it asserts, or state in the Intent the rule it alone guards. Card 3's and card 7's edits of TestDropLocal and TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace stay where they are. Unverified: which of these tests another test already duplicates; the fixer reads each before deciding."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/01-trailer-and-correspondence-rules.md
    summary: Card 1 deletes every engine test that reaches trailer validation at Fabric.CommitWithTrailers and CommitEmptyWithTrailers, and the one test of Commit's invalid-tag path, whose named successor only arrives in card 2.
    fix: "In card 1's Intent, drop the sentence that removes TestCommitWithTrailers' AnInvalidTrailerCommitsNothing row and TestCommitEmptyWithTrailers' refused-trailer row (InvalidTrailerKeyIsRefused): both stay, since they alone reach ValidateTrailer through those two verbs, and both tests are already Edit targets. Replace the **Delete:** line `internal/fabricengine_test#TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted` with an **Edit:** line of the same glyph, and say in the Intent that the test now matches *fabriccore.ErrInvalidSnapshotTag with errors.As and stays, as the one engine test of a tags-only Commit refused before anything lands. Checked with validate-plan --overlay: moving that Delete to card 2 instead is refused by caller-uncovered, because card 1 deletes the engine's ErrInvalidSnapshotTag that the test names. Unverified: that each kept row still fails once the verb's validation call is removed."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/04-anchor-change-flow.md
    summary: Under runRule a failure to take the PhaseUnderLock weft write lock returns at once, so card 4's AnchorApplyRule runs no AnchorRollback where today's moveWeft rolls back and removes the move record.
    fix: "In card 4's Intent, state what Apply does when runRule for AnchorApplyRule returns the error of the weft write lock or of its lock directory (executor.go:130-134 returns before asking the rule again). Today moveWeft (anchorchange.go:436-444) runs rollback for both failures: it restores the move paths, moves .lym back, rewires the old anchor and removes the record, and Apply returns landed false. Name the path that keeps this, for example Apply running AnchorRollback's list through runRule with no lock phase on that error. Add a TestAnchorChangeFlow row, or a named engine row, that reaches it."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/04-anchor-change-flow.md
    summary: Card 4 drops TestAnchorChange's validator-rejected, reserved-segment and killed-record-target rows, which are the only tests reaching those engine branches, and its keep list leaves seven other refusal rows unnamed.
    fix: "In card 4's Intent, keep in TestAnchorChange the rows \"A target the anchor validator rejects\" (lymcwd.ValidateAnchorRel's refusal, which no core row can hold), \"A target with a reserved segment\" (the reserved list the engine builds in validateAnchorTarget) and \"A killed run's record and another target\" (resume's refusal), each asserting the refusal and an unchanged weft, not its wording. Name in the keep list the rows at anchorchange_integration_test.go:328, 366, 376, 406, 423, 432 and 440 (untracked target directory, upstream-only directory, real wired name, held lock with no record, no committed marker, untracked path, uncommitted marker change), since requireTrackedAnchorDir, the real-wired-name check and the porcelain read stay engine code. TestAnchorChange is already an Edit target."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/03-anchor-rules.md
    summary: Card 3 drops TestDropLocal's LocalWeftAheadWithAReAnchorNotYetPushed row, the one engine input that tells reset=true from reset=false, so nothing pins that refuseDropLocalAnchorChange passes reset.
    fix: "In card 3's Intent, keep the LocalWeftAheadWithAReAnchorNotYetPushed row of TestDropLocal, as the one row where upstream adds no commits, so only reset=true stops it (anchorstop.go:79-89, 136). Drop the sentence that removes it. TestDropLocal is already an Edit target."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/05-records-layout-rules.md
    summary: Card 5 moves all of TestOriginNamespaceAt's message rows to the core, leaving originNamespaceAt's origin-missing branch and recordsStoreClaim's --get-regexp key pattern with no reaching test.
    fix: "In card 5's Intent, keep the OriginRemoved and OnlyABranchMergeSettingLeft rows of TestOriginNamespaceAt (recordslayout_integration_test.go:122, 127). They assert errors.Is(err, ErrRecordsLayout) on a real store, and the core table holds the wording. They alone reach the ErrRemoteNotConfigured branch and the branch.*.merge key of the engine's config pattern (recordslayout.go:59-91, 103-105). TestOriginNamespaceAt is already an Edit target."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/06-records-reads-rules.md
    summary: Card 1 makes TrailerCommits take its positions from fabriccore.TrailerCommitsOf, while card 6 says TrailerCommits takes them from FirstParentPositions; the two cards prescribe different bodies for one function.
    fix: "Remove `internal/fabricengine#TrailerCommits` from card 6's **Edit:** list. Change card 6's FirstParentPositions bullet to name AnchoredFileFirstParentHistory as its one engine caller, since card 1's TrailerCommitsOf already computes each position as len(commits)-1-index. Checked with validate-plan --overlay: the drop adds no blocking finding."
  - id: F8
    severity: MEDIUM
    class: scope
    origin: lens:repo-invariants
    location: cmd/lym/testonlycode_linux_test.go#testOnlyCodeAllowed
    summary: The board entry's parent addition asks this close-out to settle the fabric-core chain's temporary testOnlyCodeAllowed entries; card 10 does neither, and the var's doc still describes entries of a fabric-core chain part.
    fix: "Add `cmd/lym#testOnlyCodeAllowed` to card 10's **Edit:** list (checked with validate-plan --overlay). In its Intent, state that no fabric-core chain entry stands in testOnlyCodeAllowed; internal/farmwire.Mux.Register is a farm part's and internal/fabricengine.IsPushRejected is a permanent entry. So the doc comment's temporary kind drops \"a fabric-core chain part or\" and keeps the farm parts. Also state that pattern/PATTERN-test-only-code.md holds no allowance text and needs none, so that file is not changed."
  - id: F9
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/11-remeasure-doc.md
    summary: Card 11's `lym gate test --wait --tier 1` has no target, so it runs the diff scope from the parent's merge base and not the whole tier1 run D10 asks for, and it does not say how a run happens in the parent-supplied checkout.
    fix: "In card 11's Intent, measure each side with `lym gate test --wait --tier 1 --all`, run with the parent-supplied checkout of d87a9ce24 as its working directory (through `env -C <checkout>`, never cd) and with this branch's tree as its working directory for the after side. Read each package's wall time and the run's total from the per-tier summary. Unverified: that a --all run in a detached checkout of d87a9ce24 runs with that checkout's own gate.yaml and reports per-package times."
  - id: F10
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/02-commit-flow.md
    summary: "Card 2 says a failed warp commit ends the flow but not what Commit then returns; today it is a zero CommitResult with `fabricengine: warp commit: %w`, no *PartialCommitError, no mutation and no push."
    fix: "In card 2's Intent, beside the weft-side verdicts, state that a failed warp commit makes Fabric.commit return a zero fabriclayout.CommitResult and fmt.Errorf(\"fabricengine: warp commit: %w\", the kept runner error), with no *PartialCommitError, no KindCommitCreated entry and no spawned push (commit.go:239-243). Add a CommitVerdict row for it in TestCommitFlow. TestCommit_PartialFailure_WarpCommitFails, which the card already keeps passing, holds it on a real repository."
  - id: F11
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/04-anchor-change-flow.md
    summary: Card 4 folds the refusal of an integration with no recorded tip and no fetched upstream into AnchorChangeRefusal without saying where it sits; today integrate() raises it under the lock after the unwire and rolls back.
    fix: "In card 4's Intent, place the upstream read of a resumed integration whose record holds no upstream tip. Either it is a PhaseUnderLock fact read after ActionAnchorUnwire, with a failure listing AnchorRollback as today (anchorchange.go:447-471), and the AnchorChangeRefusal bullet drops the case. Or it is a refusal before the unwire, and the card states that the unwire and rewire mutations today's path records are no longer recorded for this case."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/05-records-layout-rules.md
    summary: Card 5 deletes only the member TestOriginRefNamesAt_NamesTheRefsTheStoresOriginHolds, the one test of its file, which would leave a file of unused imports that does not compile.
    fix: "In card 5's **Delete:** list, replace `internal/fabricengine#TestOriginRefNamesAt_NamesTheRefsTheStoresOriginHolds` with `internal/fabricengine/recordslayout_refnames_integration_test.go`. Checked with validate-plan --overlay: no blocking finding."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/07-above-fabric-test-imports.md
    summary: Card 7's Intent places TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace in landing_integration_test.go; it lives in onerepository_lifecycle_integration_test.go, with its own boardkit import and InstallReplay call.
    fix: "In card 7's landing bullet, name onerepository_lifecycle_integration_test.go:283 as the home of TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace. Say that its InstallReplay call (line 290) and its boardkit import (line 25) go in that file, beside landing_integration_test.go's. The Edit glyph is already right."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/02-commit-flow.md
    summary: Card 2 moves the correspondence write out of commitWeftLocked, but recordsgit.go's file header still says a commitWeftLocked commit records the correspondence at once.
    fix: "In card 2's Intent, add that recordsgit.go's file header (lines 1-4) drops the claim that commitWeftLocked records the correspondence, since ActionCorrespondenceWrite does. No target changes: the card already edits Fabric.commitWeftLocked in that file, and redundant-file-target refuses the file path beside its member."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/01-trailer-and-correspondence-rules.md
    summary: After card 1, trailer.go holds only TaskCommitOf, but its header still says it holds fabric's helpers that format and parse the trailer.
    fix: "In card 1's Intent, add that trailer.go's file header (lines 1-4) is reworded to the one function it keeps, TaskCommitOf, with the rules in internal/fabriccore's trailer.go. No target changes: the card already edits TaskCommitOf in that file, and redundant-file-target refuses the file path beside its members."
  - id: F16
    severity: NIT
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/08-cross-verb-test-cut.md
    summary: Card 8 re-anchors the "both anchors" doc comments but misses unwireJunctionsHostileCase's, which says the link reaches outside the hub at both anchors.
    fix: "Add `internal/fabricengine_test#unwireJunctionsHostileCase` to card 8's **Edit:** list (checked with validate-plan --overlay), and say in its Intent that the doc comment above it (livestate_verbs_test.go:1206-1213) speaks of the one anchor the matrix runs."
  - id: F17
    severity: NIT
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/02-commit-flow.md
    summary: Card 2 deletes weftCommitPathspec and TestWeftCommitPathspec but leaves commitweftpaths_test.go's file header naming the wrapper.
    fix: "In card 2's Intent, add that commitweftpaths_test.go's header (line 1) drops weftCommitPathspec and names only CommitRecordsPaths' git-free early returns. No target changes: the card already deletes TestWeftCommitPathspec in that file."
---

### [BLOCKING] The cross-verb cut of onerepository_lifecycle and droplocal is on no card

**Location:** `_lym/plan/08-cross-verb-test-cut.md`

**Issue:** The decision record's Goal delivers "the cross-verb livestate, onerepository_lifecycle and droplocal tests and export_test.go reduced to what no other test guards". The added entry "The restructure cuts fabric's test code" says a kept test needs a reason.
- Card 8 cuts only the live-state matrix's root anchor and one dead alias. I checked export_test.go: `CorrIndexForTest` is the one export no other test names, so that part holds.
- `onerepository_lifecycle_integration_test.go` holds six tests. Card 5 keeps `TestOneRepositoryMerge_RefusesARecordsStoreThatLostItsFetchRefspecs` with a stated rule, and card 7 only removes an import from `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace`. The four others (lines 68, 161, 390 and 647) appear on no card, with no cut and no rule.
- `droplocal_integration_test.go`'s `TestDropLocal` has six subtests (lines 34–213). Card 3 judges one table row of one subtest.
- So the plan does not carry the Goal's reduction of two of the three named cross-verb test sets. The acceptance criterion says review raises a part whose test code barely shrinks.

### [MEDIUM] Card 1 leaves trailer and tag validation unreached at three verb entry points

**Location:** `_lym/plan/01-trailer-and-correspondence-rules.md`

**Issue:** Card 1 deletes four tests:
- the zero-`Fabric` refusal test (trailer_test.go:250, with the file);
- `TestCommitWithTrailers`' `AnInvalidTrailerCommitsNothing` (commit_integration_test.go:314);
- `TestCommitEmptyWithTrailers`' refused-trailer row (trailercommit_integration_test.go:174);
- `TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted` (commit_integration_test.go:233).

`TestTrailerRules` calls only the core validator. After the deletions, no test reaches the refusal through `Fabric.CommitWithTrailers` or `CommitEmptyWithTrailers`, or a tags-only `Commit`'s invalid tag.
The card names card 2's `TestCommitFlow` row as the successor of the last test, but that row is a different case: an invalid tag after a landed warp commit. D5 also lets a test go only in the change that adds its successor, and card 2 is a later change.
The repo-invariants lens raised the same deletion as a card-order break; it is merged here.

### [MEDIUM] Card 4 loses the rollback on a failed weft write lock

**Location:** `_lym/plan/04-anchor-change-flow.md`

**Issue:** Today `moveWeft` (anchorchange.go:436-444) calls `rollback` when the lock directory or the weft write lock cannot be taken. The rollback restores the move paths, moves `.lym` back, rewires the old anchor and removes the record.
Card 4 makes that lock `AnchorApplyRule`'s `PhaseUnderLock`. `runRule` returns a lock error before it asks the rule again (executor.go:130-134), so no `AnchorRollback` is listed. The record would stand where today it is removed, which breaks D5.

### [MEDIUM] Card 4 drops the only tests of three engine refusal branches

**Location:** `_lym/plan/04-anchor-change-flow.md`

**Issue:** Card 4 drops three rows: the validator-rejected target, the reserved-segment target and the killed-record-target row (anchorchange_integration_test.go:318, 323, 414).
- `ValidateAnchorRel` is `lymcwd`'s, so no core row can hold its refusal.
- The reserved list (names, `.lym`, `.scratch`, the hub-reserved names) stays built in the engine's `validateAnchorTarget`.
- `resume` keeps its comparison.

The card's keep list also leaves unnamed the rows at lines 328, 366, 376, 406, 423, 432 and 440, whose branches stay engine reads.

### [MEDIUM] Card 3 drops the one row that pins drop-local's reset flag

**Location:** `_lym/plan/03-anchor-rules.md`

**Issue:** `refuseDropLocalAnchorChange` passes `reset=true` (anchorstop.go:136).
Only the `LocalWeftAheadWithAReAnchorNotYetPushed` row has an upstream that adds no commits, so only it would pass with `reset=false` (anchorstop.go:79-89). The kept `OriginsTipCarriesAnotherMarker` row stops either way.
The core's reset row tests the rule, not the engine's argument.

### [MEDIUM] Card 5 leaves two originNamespaceAt branches with no reaching test

**Location:** `_lym/plan/05-records-layout-rules.md`

**Issue:** Card 5 moves `TestOriginNamespaceAt`'s four message rows to the core. The core parses the `--get-regexp` listing and words the message, but two things stay in the engine:
- the regex that selects the keys (recordslayout.go:103-105);
- the `ErrRemoteNotConfigured` branch (recordslayout.go:59-91).

The kept merge test reaches only the lost-refspec variant.

### [MEDIUM] Cards 1 and 6 prescribe two bodies for TrailerCommits

**Location:** `_lym/plan/06-records-reads-rules.md`

**Issue:** Card 1 has `TrailerCommits` call `fabriccore.TrailerCommitsOf`, which returns each commit's position `len(commits)-1-index`.
Card 6 then edits `TrailerCommits` to take positions from `FirstParentPositions`. One function gets two incompatible prescriptions.

### [MEDIUM] Card 10 skips the board entry's test-only-code close-out

**Location:** `cmd/lym/testonlycode_linux_test.go#testOnlyCodeAllowed`

**Issue:** The board entry's "Added by the parent (2026-11-27)" asks this part's PATTERN close-out to do one of two things:
- state the chain allowance in `pattern/PATTERN-test-only-code.md`;
- or check that no such entry is left and that the PATTERN text needs none.

`testOnlyCodeAllowed` holds no fabric-core chain entry today. Its doc comment (lines 47-50) still describes a temporary entry that "belongs to a fabric-core chain part", and this is the chain's last part.
Card 10 touches neither the comment nor the check. Origin is repo-invariants; the handler found the same gap against the board entry.

### [MEDIUM] Card 11's command does not measure the whole tier1 run

**Location:** `_lym/plan/11-remeasure-doc.md`

**Issue:** `lym gate test --help` says that without `--gate` the scope is the explicit targets, `--all`, `--card`, `--base` or "the diff from the merge base with the pair's parent branch".
Card 11's `lym gate test --wait --tier 1` names none of them, so it runs a diff scope. D10 asks for the whole tier1 run's wall time, before and after.
The card also does not say how the run happens in the parent-supplied checkout rather than this worktree.
I confirmed the baseline commit: `d87a9ce24` is the parent of `3fbf277ca`, the foundation part.

### [LOW] Card 2 does not state what a failed warp commit returns

**Location:** `_lym/plan/02-commit-flow.md`

**Issue:** Card 2 gives the weft-side failures' `*PartialCommitError` shape, but for a failed warp commit it says only that the flow ends.
Today that failure returns a zero result and `fabricengine: warp commit: %w` (commit.go:239-243). `runRule` reports no action failure as an error, so `Fabric.commit` must build it.
The kept `TestCommit_PartialFailure_WarpCommitFails` pins it on a real repository.

### [LOW] Card 4 does not place the no-upstream integration refusal

**Location:** `_lym/plan/04-anchor-change-flow.md`

**Issue:** Today `integrate()` reads the upstream under the lock, after `unwireAtSource`, and a missing upstream goes through `rollback` (anchorchange.go:447-471).
Card 4 lists the case among `AnchorChangeRefusal`'s plain refusals without saying where the read happens. A refusal before the unwire would record different mutations from today's.

### [LOW] Card 5 deletes the last test of a file but not the file

**Location:** `_lym/plan/05-records-layout-rules.md`

**Issue:** `recordslayout_refnames_integration_test.go` holds only `TestOriginRefNamesAt_NamesTheRefsTheStoresOriginHolds`.
Deleting the member leaves a file whose `filepath`, `gitkit` and `tiergate` imports go unused.

### [LOW] Card 7 names the wrong file for one boardkit user

**Location:** `_lym/plan/07-above-fabric-test-imports.md`

**Issue:** `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace` and its `boardkit` import are in onerepository_lifecycle_integration_test.go (lines 25, 283 and 290), not landing_integration_test.go.

### [LOW] Card 2 leaves recordsgit.go's header false

**Location:** `_lym/plan/02-commit-flow.md`

**Issue:** recordsgit.go:3-4 says a `commitWeftLocked` commit "records the correspondence at once". Card 2 moves that record to `ActionCorrespondenceWrite`.

### [LOW] Card 1 leaves trailer.go's header false

**Location:** `_lym/plan/01-trailer-and-correspondence-rules.md`

**Issue:** trailer.go:1-4 says the file holds the helpers that format and parse the trailer. After card 1 it holds only `TaskCommitOf`.

### [NIT] Card 8 misses one "both anchors" comment

**Location:** `_lym/plan/08-cross-verb-test-cut.md`

**Issue:** `unwireJunctionsHostileCase`'s doc comment (livestate_verbs_test.go:1213) says the link "reaches outside the hub at both anchors".

### [NIT] Card 2 leaves commitweftpaths_test.go's header naming the deleted wrapper

**Location:** `_lym/plan/02-commit-flow.md`

**Issue:** commitweftpaths_test.go:1 says the file tests `weftCommitPathspec`, which card 2 deletes with its test.

## Rejected

- Guard-reach F2's claim that card 2 "names no engine test" for a failed warp commit: card 2 keeps "the partial-failure tests" passing unchanged, and `TestCommit_PartialFailure_WarpCommitFails` is one of them. The rest of that finding is kept as F10, lowered to LOW.
