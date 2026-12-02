---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/loomcli/arm.go:391
    summary: The verifySource doc still says a pawl run's Finalize call is whole unless Finalize narrows it with --diff or --tier0-base, but a pawl run carries the beam landing record seam and changeTrustsNarrowing never narrows such a landing.
    fix: "In internal/loomcli/arm.go, replace the doc line `// That run is whole unless Finalize narrows the call with `--diff` or `--tier0-base`.` with `// That run is always whole, since Finalize never narrows a beam's landing on its parent.`"
    origin: lens:code-affected-set
  - id: F2
    severity: LOW
    class: consistency
    location: internal/landingshed/finalize_gate_test.go#TestFinalize_ChangeTrustsNarrowing
    summary: Two rows of the new per-helper test repeat coverage the public-surface test TestFinalize_NarrowsTheGateToTheDiff already holds.
    fix: "In internal/landingshed/finalize_gate_test.go, TestFinalize_ChangeTrustsNarrowing, delete the rows `TemplateBesideGoFile` and `NoMergeBaseRead`: TestFinalize_NarrowsTheGateToTheDiff in verifygate_integration_test.go holds them as the rows \"a merge that brought parent commits and a change beyond Go files and docs\" and \"a merge that brought parent commits with no merge base read\". Keep `GoFilesAndDocs`, since the range assertion `base-1..task-head` runs only on a row whose want is true, and keep `BeamLanding` and `UnreadableChange`, which no other test covers. Unverified: that the remaining rows still fail once changeTrustsNarrowing is broken."
    origin: lens:code-tests
---

### [LOW] A pawl run's Finalize is described as narrowing

**Location:** `internal/loomcli/arm.go:391`
**Issue:** The `verifySource` doc says a pawl run's `finalize` call "is whole unless Finalize narrows the call with `--diff` or `--tier0-base`".
`landingDeps` sets `PullRequest.BeamRecord` only for `shedrun.RecipePawl` (`internal/loomcli/landingdeps.go:93-94`),
and `changeTrustsNarrowing` returns false whenever that seam is set (`internal/landingshed/finalize.go:1399`).
A pawl run's Finalize therefore never narrows, and the comment now describes a path that cannot happen.

### [LOW] Per-helper test rows repeat the public-surface test

**Location:** `internal/landingshed/finalize_gate_test.go#TestFinalize_ChangeTrustsNarrowing`
**Issue:** The rows `TemplateBesideGoFile` and `NoMergeBaseRead` assert the same outcome, a gate that does not narrow, that `TestFinalize_NarrowsTheGateToTheDiff` asserts through `gateAndFix` for the same inputs.
The rows `BeamLanding` and `UnreadableChange` and the range assertion on `GoFilesAndDocs` add coverage no other test holds.

## Rejected

- Focus 1 (mergedUpToDate and an empty mergeInBase): not a defect. `mergeParent` sets `mergeInBase` from `before.taskBase` at `finalize.go:1666` on both outcomes, and loom wires `MergeBase` (`landingdeps.go:364`), so a Go-only change keeps `--diff` on an unmoved parent. Only an unwired `MergeBase` or a resume past the merge loses it, which the change description states and which fails toward the whole gate.
- Focus 3 (range and failure paths): the tree diff from `mergeInBase` to the post-merge task head holds the run's change and the merged parent commits; every nil seam, read error and untrusted result returns false and runs the call as it is.
- Focus 4 (beam signal): `BeamRecord` is wired only for pawl runs, the one recipe that lands a beam. Parent-Align, the fixer path, Darn-Write and the batch gate set neither `overDiff` nor `tier0Base`, so no other path narrows.
- Focus 6 (open questions): impactset already adds every package whose tests import `internal/testkit/lymbin` when `cmd/lym` is reached, and the batch gate never narrowed, so both settle with no code change, as the change description says.
- code-scope's finding on `.go` files under `testdata` being untrusted: the entry's headline rule runs tier0 whole "when the narrowing cannot be trusted", and its Seen names tests reading testdata as the miss to stop, so the stricter row serves the rule the entry states.
- code-affected-set's NIT on "three things hold" in `landingshed/doc.go:90` and `finalize.go:1291`: the count still matches the three conditions the sentence lists, and the added conditions are stated as separate sentences after it.
- `changeTrustsNarrowing`'s nil check on `TaskHead`: harmless, and consistent with the nil checks the same file makes on `ChangedPaths`.
- Merge danger `two-way` with blast radius `landing`: the diff changes no record or config format, deletes no data and pushes nothing, and only the landing gate's call changes.
