## Batch 01-kept-directory, attempt 1

Card 1 is committed and its card gate is green (tier0 card and guard).
The gate's cold fixer removed the `gitkit.GitStatusPorcelain` assertion that the card asks for in
`TestCommitWeft_MachineLocalArtifactsNeverEnterWeftTreeAtNestedAnchor` (`git status --porcelain` shows no `.tmp-` entry),
because that one call took `TestEngineTests_StayWithinTheBuilderCallCap` to 2002 calls, over its cap of 2001.
The `.tmp-` entry in the test's forbidden `git ls-files` list stays and still fails when the exclude line is missing.
Restoring the status assertion means raising `builderCallCap`, which is a decision for the parent.
The card gate runs tier0 only, so the tier1 fabricengine rows were not run in this batch.

Reads:
- `internal/loomcli/wiring.go` lines 93-135: statusCommitPathspec and its doc comment, where the kept directory entry sits after the usage entry
- `internal/loomcli/landingdeps.go` lines 1068-1076: commitRunStatus, which now stages the kept directory beside the status file
- `internal/fabricengine/recordsgit.go` lines 73-92: seedWeftArtifactExcludes, which seeds the kept directory's .tmp-* exclude line

## Batch 02-landing-records, attempt 1

Card 2 put the landing record and index row in a new internal/shedrun/landing.go; they reuse usageLockSuffix for their lock paths.
Card 4 put KeepLandingReport and the two kind constants in internal/shedrun/kept.go.
keepLandingReport is in internal/landingshed/fixerrun.go.
landingshed now imports shedrun, so its seam_enforcement_test.go import allowlist gained it (Loosened-Check trailer in card 4's commit).
Fixer-run test fixtures need KeptDir at <temp>/_lym/kept, or lock files land beside the copies.
fixerRunFixture.writeReport stamps each write with a later modification time, so the copy skip never fires on a rewrite.

Reads:
- `internal/landingshed/fixerrun.go` lines 262-340: fixerSession struct, check and judge, where the report copy sits after the decided early return
- `internal/landingshed/fixreview.go` lines 190-270: runFixReview, with the copy right after the session ran
- `internal/landingshed/finalize.go` lines 1478-1545: Finalize.judgeFixerChange and its fix review loop, the one runFixReview caller
- `internal/loomcli/landingdeps.go` lines 120-135: the landingshed.Deps literal landingDeps returns

## Batch 03-kept-parent-asks, attempt 1

Card 3 is committed, and card 6 is committed with a fix commit that raises builderCallCap from 2001 to 2005, as the parent approved (Loosened-Check trailer).
The batch gate (tier0 card and guard) is green; the tier1 rows were not run beyond TestFindLanding, which passed alone.
The cap counts static gitkit and hubforge call sites per test file, so a later fabricengine test costs cap headroom; TestFindLanding uses four through a step table.
ParentReviewFiles gained Kept; every ask-record writer now goes through updateParentAsks, which seeds from the copy and mirrors reports before the record.
The burlerengine test binary is a second writer process when ExpireParentAskAnchorEnv is set (testmain_test.go).
A tier1 filter is passed as `lym gate test --tier 1 <pkg> -- -run '^TestX$' -count=1`.

Reads:
- `internal/burlerengine/parentreview.go`: the ask record, its writers and ParentReviewFilesOf; every writer now calls updateParentAsks
- `internal/burlerengine/testmain_test.go`: TestMain and the child-process branch that expires an anchor's latest ask
- `internal/fabricengine/parenttips.go`: HoldsWork and the new FindLanding and CommitTime beside it
- `internal/fabricengine/builderbudget_test.go` lines 24-28: builderCallCap, the static count of gitkit and hubforge calls in the package's tests

## Batch 05-merge-returns-sha, attempt 1

Cards 5, 8 and 10 are committed; the card gates and the batch gate are green at tier0.
Card 5's `pullrequest.API.Merge` now returns (string, error); `Finalize.mergeOnGitHub` discards the SHA with `_, err :=` and card 7 records it.
Card 8's `TreeEntriesUnderDirAtRevision` is in internal/gitrepo/blobread.go; its TestHistoryReads step builds its own repository with update-index cacheinfo entries for the symlink and submodule, and passed alone at tier 1.
Card 10 edited PATTERN.md and three pattern/ backgrounds only.

Reads:
- `internal/pullrequest/client.go` lines 120-138, 434-457: the API interface's Merge method and Client.Merge
- `internal/testkit/prkit/prkit.go`: Answer and the scripted API, whose Merge returns Answer.Err
- `internal/landingshed/prreview_test.go` lines 33-38, 129-131: scriptedCall and fakePullRequestAPI.Merge
- `internal/landingshed/finalize_pr.go` lines 499-510: the one production Merge call in mergeOnGitHub's retry loop
- `internal/gitrepo/blobread.go` lines 196-226, 507-525: FilesUnderDirAtRevision and dirTreeAtRevision, which TreeEntriesUnderDirAtRevision sits beside
- `internal/gitrepo/blobread_integration_test.go` lines 43-66, 189-211: TestHistoryReads setup and its step table

## Batch 07-finalize-index-row, attempt 1

Card 7 is committed; its card gate (tier0 card and guard) is green, and tier1 of internal/loomcli, internal/landingshed,
internal/testkit/envkit and internal/battencli passed whole, TestFinalize_IndexRowOverRealParents included.
The landing record and index row logic is in the new internal/landingshed/landingrecord.go (keepTaskTip, settleLanding, writeIndexRow);
the call sites are one-line hooks in mergeParent, landUnderLock, landHeld, landPrefix, mergeOnGitHub and pushParent.
The loomcli side is the new internal/loomcli/landingindexrow.go (indexRowBase, driftVerdictWord, keptRecordPaths).
KeptRecords always lists the index row itself, since the caller writes it next; without that a resumed row would differ from the first by one entry.
The other kept records count only when they exist on disk, and each path is anchor-relative with the _lym/ prefix, as shedrun's own test writes it.
A batch member's ledger landing holds back the records commit it was marked at, so its row sits in a later commit of the records branch;
the tier1 rows read the row from the records branch head.
The hand-merge row drives the merge-in fast-forward through beforeSync, since a parent that already holds the work skips the merge-in.
The tier0 halt rows stop on a handed-over run and on an unresolved merge-in rather than a failing gate; both end before pushParent.

Reads:
- `internal/landingshed/finalize.go` lines 1578-1660: mergeParent, where keepTaskTip sits right after keepMergeInBase
- `internal/landingshed/finalize.go` lines 700-750: landUnderLock's parent-side merge and its landing hand-off, where settleLanding is called
- `internal/landingshed/finalize_queue.go` lines 131-195: landHeld and ownLandingCommit
- `internal/landingshed/finalize_pr.go` lines 473-560: mergeOnGitHub, whose merge loop now keeps the SHA GitHub returns
- `internal/loomcli/finalize_queue_integration_test.go` lines 59-160: queueHub fixture and its helpers; the new index row helpers and test sit before TestFinalizeQueue_LandsABatch

## Batch 09-report-landed, attempt 1

Card 9 is committed; its card gate (tier0 card and guard) is green, and TestLandedVerb passed alone at tier 1.
LandedRun's tag fields are TagCommit and TagTime, and Commit and Landed are the derived landing's; it also carries KeptRecords, listed through the Reader's FilesInDirAtRevision and SubdirsAtRevision.
reportengine's import allowlist gained planparser and driftengine.
keptFiles() in landed_test.go is the shared kept-copies fixture, used by TestReadSegments_CodeSubdirAndItsArchivedGeneration too.

Reads:
- `internal/reportengine/runs.go` lines 248-294: readLoomRecords and its reason rules, which ListLanded reuses to sort an unindexed tag
- `internal/reportengine/fake_test.go` lines 389-399: fullRun, tagWith and tagOver, the builders that put tags with extra files into a world
- `internal/reportengine/landings_test.go` lines 37-47: finalizeDone, finalizeStuck and exactRun, which build a run the landings join maps
- `internal/reportcli/convergence_integration_test.go` lines 35-52: the writeFile helper the landed integration test reuses
