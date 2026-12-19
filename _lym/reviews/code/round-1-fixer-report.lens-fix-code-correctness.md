```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (the ratchet's landing lookup, `BranchContainsAt`, the per-figure commits in `foldPackage`, and the new tests).

One finding.

**LOW: the changed doc text overstates when a rebuilt baseline names no commit.**
- **Changed text:**
  - `internal/gateslot/baseline.go`, `SettleMeasurement` doc: "A baseline set afresh after a rise names no commit, since it may be higher than the one before."
  - `internal/gateslot/doc.go`: "A baseline set afresh after a rise names no commit."
  - The `CountsLoweredBy` field doc, in the same terms.
- **What is wrong:** the code blanks the commit only when the rise ends in that same fold (`ended != nil`). `RaiseBaselines` already drops the tiers, so two other paths rebuild a raised package's baseline and do name a commit:
  - The raising task lands without measuring the package. The rise is consumed there, and a later landing takes the `!found` path with `ended == nil`, so `CountsLoweredBy` and `CPULoweredBy` get that later commit. The same doc comment describes this case: "A raised package the measurement lacks is left with no baseline, for a later landing to set."
  - The rise lapses (`!raise.holds(now)`), and the next landing names its commit.
- **Effect:** in both cases the named baseline may be higher than the one before the rise. A branch lacking that commit can be told to merge first, although merging does not explain its rise.
- **Evidence:** `foldPackage` sets `loweredBy = ""` only inside `if ended != nil`. No row of the `TestPackageBaselines` landing subtest covers either path; `c6` covers only the raising task's own landing with a measurement.

No other findings. I traced these and they hold:
- An unknown SHA, a parent branch that does not resolve, and a missing origin record all leave the finding with its ordinary way forward.
- A rise ending in a fold with several measurements stays without a commit.
- A CPU rise is looked up under the same host it was judged against.
- The new rows separate the parent check, the per-measure selection and the ended-rise case, matching the red checks already run.

Tool calls made: none. No throwaway repository was created.
