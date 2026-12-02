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
