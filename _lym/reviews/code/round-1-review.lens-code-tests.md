```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **Which files the gate config trusts.** A narrowed gate is trusted only over `.go` files outside `testdata` and files under `docs/`. A scoper with no row is never trusted. Pinned by `TestConfig_NarrowingTrusted` (`internal/gateslot/config_test.go`, the diff's new test).
2. **Unmoved parent, change beyond Go files and docs: the gate runs whole, with no `--diff`.** Pinned by `TestFinalize_NarrowsTheGateToTheDiff`, row "an unmoved parent and a change beyond Go files and docs" (`verifygate_integration_test.go`, tier1).
3. **Moved parent, change beyond Go files and docs: the gate runs whole, with no `--tier0-base`.** Pinned by `TestFinalize_NarrowsTheGateToTheDiff`, row "a merge that brought parent commits and a change beyond Go files and docs".
4. **A beam's landing never narrows.** Pinned by `TestFinalize_ChangeTrustsNarrowing`, row `BeamLanding`. Only the helper is tested; no `gateAndFix`-level row covers it, but the helper is the one place the decision is made.
5. **The landed change is read from the kept merge base to the task head, so the parent commits the merge brought are judged too.** Pinned by `TestFinalize_ChangeTrustsNarrowing`, which asserts `ChangedPaths` was asked for `base-1..task-head` (`finalize_gate_test.go:1324`). The tier1 test's `ChangedPaths` stub ignores its arguments, so it does not pin this range.
6. **A failed read falls to the whole gate, never the narrowed one.** The `ChangedPaths` failure is pinned by row `UnreadableChange`. The failures of `TaskHead`, of the config read and of a nil seam are single branches, so their missing tests are no finding.
7. **The landing deps carry the seam, read from the hub's gate config.** Pinned for the tapestry source by `TestLandingDeps_VerifyCommandReadsPlanAtCallTime`. The darn source has no test, but a missing seam there fails toward the whole gate, so it is not critical.

No loosened check: every existing row of `TestFinalize_NarrowsTheGateToTheDiff` keeps its `want` and only gains inputs.

**Findings**

- **LOW, consistency, `internal/landingshed/finalize_gate_test.go:1279-1329` (`TestFinalize_ChangeTrustsNarrowing`).** A per-helper test whose rows the public-surface test already holds. Its rows `GoFilesAndDocs`, `TemplateBesideGoFile` and `NoMergeBaseRead` repeat `TestFinalize_NarrowsTheGateToTheDiff`'s rows "a merge that brought parent commits" / "an unmoved parent and another call's pass of the tree", "… and a change beyond Go files and docs", and "a merge that brought parent commits with no merge base read" (`verifygate_integration_test.go`, rows at diff lines 254-261). The first two also repeat the rows `GoFilesAndDocs` and `TemplateBesideGoFile` of `TestConfig_NarrowingTrusted`.
  - Fix: keep only the rows that add coverage, `BeamLanding` and `UnreadableChange`, plus the range assertion. Or move those two into `TestFinalize_NarrowsTheGateToTheDiff` as rows and drop the helper test.

Tool calls:
1. One grep of the landingshed test fixtures for their `TaskHead` stubs. My context did not show what `newTestDeps` and `newFinalizeGateFixture` return for `TaskHead`, which decides whether the range assertion in finalize_gate_test.go:1324 holds.

I created no throwaway repository.
