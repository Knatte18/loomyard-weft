```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens over the F1 doc edit in `arm.go` and the F2 row deletions in `finalize_gate_test.go`.

No findings.

- F1: a repo-wide grep for "unless Finalize narrows" and "whole unless" in `internal` and `docs` finds no twin of the old `verifySource` sentence. The one hit, in `docs/research/loom/lym-state-map-2026-11-15.md:241`, is about `reconcile` and unrelated. The new line agrees with the review's evidence: `landingDeps` wires `BeamRecord` only for pawl, and `changeTrustsNarrowing` returns false when it is set.
- F2: the test's doc comment now says "A beam's landing and a change that cannot be read never narrow." That matches the remaining rows `BeamLanding` and `UnreadableChange`. The deleted rows `TemplateBesideGoFile` and `NoMergeBaseRead` have their coverage in `TestFinalize_NarrowsTheGateToTheDiff`, per the review. The package comment in `finalize_gate_test.go` and the other tests make no claim about these rows.
- I created no throwaway repositories.

Tool calls:
1. `grep -rn "unless Finalize narrows\|whole unless"` over `internal` and `docs`, to find twins of the changed `arm.go` sentence, because my context held no search of those trees.
