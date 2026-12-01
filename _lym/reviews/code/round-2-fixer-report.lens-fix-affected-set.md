```yaml
lens: fix-affected-set
outcome: reported
```

Fix-affected-set lens: I reran the set searches for F16, F17 and F19, and found one stale sibling.

**F16 — the `"Code-Review"` literal in package loomcli (fix searched)**
- No finding. Non-test code now holds the literal only at the `codeReviewSegment` constant.
- Every other hit is in test files. Those pin the name on purpose, and the review allows that.

**F17 — config key names written as Go literals (fix searched)**
- No finding. A grep over the non-test files of `loomcli`, `gatecli` and `loomengine` finds no remaining `gate.risk` or `loom.code.*_bounces` string literal.

**F19 — keys of scope `diff` narrowed by a low-risk change (fix searched)**
- **LOW** — `internal/gatecli/scope.go:181-183`, the `computeScope` doc comment. The fix added `lowRiskChange` to the same code path as the high-risk widening.
  - The comment says a key of scope `own` takes `DeriveChangedTargets`. It does not say a low-risk change gives a scope `diff` key the same narrowing.
  - The sibling comments in `doc.go`, `template.yaml` and `docs/overview.md` were updated, so this one is stale. A reader of `computeScope` would not learn the narrowing exists.
  - Evidence: `scope.go:316-319` takes the narrow path for `ownScope || lowRiskChange(...)`, but the comment at `:181` names scope `own` only.
- **LOW** — `internal/gateslot/doc.go:140-143`. It describes what `RiskOf` ranks, and says nothing about what a low rank changes for a gate key.
  - The `high_paths` widening is not described there either, so this is consistent and I don't count it as a defect.
- The `--gate` key list in `template.yaml:18` still describes scope `diff` as the diff's changed packages plus dependents.
  - It does not mention the low-risk narrowing. The new `template.yaml` line at `:58` does, so the gap is closed.

Findings left unchecked: none.

Calls made:
- A combined grep and `Bash` search for F16, F17 and F19 sites. My context held the edits but not the other files under these keys.
- A `Read` of `internal/gateslot/doc.go:134-147`, to see whether its risk text needed the low-risk behaviour added.

Throwaway repositories created: none.
