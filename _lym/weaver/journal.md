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
