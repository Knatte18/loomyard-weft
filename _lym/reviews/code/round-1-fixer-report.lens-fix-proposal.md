```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out.

**MEDIUM: F7's proposed condition misses a lapsed rise, and the new docs claim it is covered.**

Changed text:
- `internal/gateslot/baseline.go`, `foldPackage`: `loweredBy` is blanked only when `ended != nil`.
- The `SettleMeasurement` doc: "A baseline set afresh after a rise names no commit".
- The `CountsLoweredBy` doc: "or set the counts afresh after a stated rise".
- `internal/gateslot/doc.go`: "A baseline set afresh after a rise names no commit."

Case, traced from the code and not run:
1. A task states a rise. `RaiseBaselines` replaces the entry with only `Raise`, so `Tiers` is nil.
2. The task lands more than `BaselineRaiseHold` (14 days) later. Its gate has passed recently, so the pending measurement is still there.
3. In `foldPackage`, the rise hits `case !raise.holds(now)` and is dropped. That leaves `ended == nil` and `live` empty.
4. Each tier is `!found`, so `CountsLoweredBy` and `CPULoweredBy` name this landing, which is the one that raised the cost.
5. A branch without that landing that rises past the new, higher figure is told this landing set the baseline and to merge the parent first. That is F7's own premise, reached by another path.

The new test row (`c6`) raises and lands at the same `at`, so it covers only the unlapsed path.

No findings for the other proposals carried out.

I made no tool calls.
