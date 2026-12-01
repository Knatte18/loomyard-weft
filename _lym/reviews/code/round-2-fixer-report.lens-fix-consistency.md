```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F16 to F19 change set agrees with its surroundings (docs, comments, twins).

Findings:

1. **LOW** — `internal/gatecli/scope.go`, the `computeScope` doc comment (lines 181–183).
   - The new low-risk narrowing of a `--gate` key of scope `diff` is not in it.
   - The comment says "Under a --gate key of scope own the set is the changed packages alone".
   - It is silent on the high-risk widening and on the new `lowRiskChange` narrowing.
   - `doc.go` and `template.yaml` were updated, but this comment is the in-code twin of the same paragraph.
   - Evidence: `computeScope` now reads `if ownScope || lowRiskChange(...)`, and the comment's scope paragraph names no low-risk case.

2. **LOW** — `internal/gateslot/template.yaml:18`.
   - Line 18 still defines scope `diff` as "the packages the diff from the merge base changes and every package whose build or tests reach them".
   - Line 58 now says a low-risk change narrows those keys to the changed packages alone.
   - Line 58 reads as the exception to line 18, so it holds. A reader of line 18 alone would get the old behaviour.

3. **LOW** — `internal/gatecli/scope.go`, `withGateScope` doc (lines 112–116), and the stale `withGateScope` mention in the `highRiskChange` comment.
   - Both stay correct, so this is not a defect.
   - It is noted only because the low-risk narrowing lives in `computeScope` and not in `withGateScope`. That matches how `highRiskChange` already works, so there is no inconsistency.

Checked and consistent:
- `RiskKey`, `RiskKeyName` and `RiskLowPathsKeyName` follow the existing `RiskHighPathsKeyName` pattern.
- The new `riskbudget.go` import and `hardKey` render the same text the integration test asserts.
- `codeReviewSegment` replaces the literal in `loomSegmentPerches` and `wireLanding`.
- The remaining `"Code-Review"` literal is in the test, which the review allows.
- The `gateslot/doc.go` risk paragraph (lines 140–143) describes only ranking, not scope effects, so it needs no update.
- `docs/overview.md` and `doc.go` agree with the new behaviour.
- `taskChangePaths` keeps the old warning text exactly for the high-risk path, since `kept` is "scope own".

Tool calls made (2):
1. A grep across `internal` and `docs` for `low_paths`, `LowPaths`, `low-risk`, the `"Code-Review"` literal and `hard_max_bounces`. I needed it to find stale twins outside the edited hunks.
2. A read of `internal/gateslot/doc.go` lines 136–150, plus a grep for scope `diff` mentions. My context did not hold that file's risk paragraph.

Throwaway repositories created: none.
