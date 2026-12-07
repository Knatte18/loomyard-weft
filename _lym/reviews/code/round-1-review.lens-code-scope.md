```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Per change: what it traces to**
1. `internal/planparser/validate.go`: `checkGlyphMalformed` now computes `own` and calls the new `otherAlphabetsHint`. Traces to the Goal's D5 point that the glyph-malformed hint names every other row whose alphabet parses the entry, read from the table.
2. `internal/planparser/validate_test.go`: the go-only subtest becomes a go and python loop. Forced by change 1.
3. `internal/planparser/plankind.go`: adds the `slashFreeSelfNamesNoPath` field and sets it on csharp. `internal/planparser/validate.go`: `checkRenameNamespacePair` is gated on `plan.kind()`, and its comment and detail name `language: %s`. Traces to the D5 point that `checkRenameNamespacePair` runs for a plan kind whose slash-free self glyph names no path. The detail-text change is forced, since the hard-coded `csharp` was a named alphabet.
4. `internal/batcher/boundary.go`: `csharpResignTargets` becomes `resignTargets`, the `glyph.CSharp` comparison and the quarry import are dropped, and the comments are reworded. The `internal/batcher/dag.go` call site and `internal/batcher/doc.go` paragraph follow. Traces to the D5 point that the batcher's re-sign filter reads `resignsMembers` alone. The `dag.go` and `doc.go` edits are forced.
5. `internal/planparser/plankind.go`: adds the `parseMintedID` field, `parseMintedCSharpID` and `Plan.ParseMintedID`. `internal/planparser/glyphref.go`: `ParseMintedCSharpID` is deleted. `internal/planparser/targetdirs.go`: the fallback goes through `plan.ParseMintedID`. `internal/planglyph/resign.go`: `csharpResignAccepted`, `csharpResignWay` and `resignHeadMismatch` take the plan. `internal/planglyph/alphabet.go`: the `resignAccepted` and `resignWay` signatures, `resignNamesTarget`, `goResignWay` and `pythonResignWay` change. Traces to the D5 point that `ParseMintedCSharpID` moves into the csharp plan kind, with the `targetdirs.go` fallback behind the kind and `resign.go` reaching it through the kind. The `alphabet.go` signature changes are forced by the `resign.go` change.
6. `internal/planglyph/alphabetscan_enforcement_test.go` (new). Traces to the D5 point for the tier0 alphabet scan, with its exempt files listed by path. The `EveryRowAlphabetButGoIsScanned` subtest is not named in the D5 text. It keeps the scan's closed constant list complete as rows are added, so it supports the scan the Goal asks for; I count it as forced, not unrequested.
7. `internal/planparser/doc.go`: lines for `Plan.ParseMintedID`, slash-free kinds, the glyph-malformed hint and the no-named-alphabet rule. Forced by changes 1, 3 and 5.
8. `PATTERN.md` entry text and the new `## Glyph alphabets` section in `pattern/PATTERN-language-table.md`. Traces to the Goal's "The PATTERN-language-table rule text in PATTERN.md and the alphabet scan in its background", and to the declared PATTERN change.
9. `internal/lenses/sets/typescript.yaml` (new). Traces to D16 whole.
10. `internal/lenses/config_test.go`: the loop that requires the four shipped sets. Traces to D16's acceptance criterion and is forced by change 9; the existing per-layer subtest loads `lens_set: typescript`.

**Per goal point: the changes that build it**
- glyph-malformed hint: changes 1 and 2.
- `checkRenameNamespacePair` behind the plan kind: change 3.
- batcher re-sign filter: change 4.
- `ParseMintedCSharpID` into the csharp plan kind, with the `targetdirs.go` and `resign.go` callers: change 5.
- tier0 alphabet scan with exempt files by path: change 6.
- PATTERN.md rule text and the background's scan section: change 8.
- D16 TypeScript lens set: changes 9 and 10.
- "Added after Discussion (parent, 2026-12-07)", npm and vitest facts unpinned: no change. It belongs to D11, D13 and D14, which this part's `Delivers:` line leaves out, as the focus file states. No finding.
- "Added after Discussion (arbiter, 2026-12-07)", F1 Choice B: no change, for the same reason. No finding.

**Findings**
None. Every change traces to a goal point or is forced by one that does, and every goal point in this part's `Delivers:` line is built.

Outside my lens: `internal/batcher/dag.go` around lines 47 and 56 still says "C# member" and "C# re-sign" in the Batch doc comment. That belongs to the affected-set lens.

Tool calls: none. Throwaway repositories created: none.
