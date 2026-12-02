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
