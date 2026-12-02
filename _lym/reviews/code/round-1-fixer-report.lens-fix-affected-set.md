```yaml
lens: fix-affected-set
outcome: reported
```

Findings: one LOW. No other hand-written `AheadScope` literal sits in the Rename old-side path.

**LOW — the same stale wording in `internal/planparser/handle.go:154`**
- Changed text: F2 rewrote the `fileUnitRuleApplies` doc comment only.
- Summary: the `handleClaims` doc comment, a few lines above, says the same thing: "a Rename to-side's unit from the RESOLVED old side". It is stale in the same way, because an ahead-created old side takes its unit from the dependency's snapshot plan. The fix did not touch it.
- Evidence: `internal/planparser/handle.go:154`. A grep for "RESOLVED old side" finds only this line and the one F2 fixed. The other "resolved old side/symbol" mentions are lowercase comments in `internal/planparser/handle_test.go:149`, `internal/planparser/validate.go:783` and `internal/planparser/validate.go:827`. They describe the same derivation, but each is a looser statement than the RESOLVED one.

**Checked, no finding**
- F1 premise (hand-written `AheadScope` stand-ins):
  - `grep "AheadScope{"` finds two test uses. `internal/planparser/ahead_test.go:84` builds a scope with only `Paths`.
  - `internal/planglyph/planglyph_test.go:547` is in `TestValidateFormat_AheadScope`, which tests validation of refs and paths, not rename derivation.
  - Neither involves a Rename old side or the `renameOldSymbol` path, so the subtest the review named was the only member of that set.
- F1 coverage: the rewritten subtest now covers both the Create-target case and the Rename New side case.

Tool calls (2):
1. A `grep` for `AheadScope{` literals and for the "RESOLVED old side" wording across Go and markdown files. My context held only the one file the fixer edited.
2. A `sed` read of `internal/planparser/handle.go` lines 150-158 and `internal/planglyph/planglyph_test.go` lines 540-550, to confirm the context of the two hits.

I created no throwaway repositories.
