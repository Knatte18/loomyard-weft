```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to a goal point of the board entry (code-scope lens).

**Goal points** (the decision record holds the board entry alone, with no `Added after Discussion` entries):
- G1: fold the per-test or per-subtest hub, pair, repository and worktree builds in `internal/hubgeom` into a few ordered flows that build each once.
- G2: reuse one fixture across steps where each step resets only what it asserts on; a failed step ends its flow.
- G3: keep every rule the deleted tests checked, as a table row or a flow step.
- G4: change no production code beyond what a shared fixture needs.
- G5: if a fold sheds little, say so and land only what clearly cuts cost.
- G6: state processes, git calls and top-level tests before and after in the change description.

**Per change:**
- C1, new `hubtemplate_integration_test.go`: one registered template, `geometryHub`, with two prime task pairs, a beam and three beam task pairs. Traces to G1. It replaces the 29 pair adds over 12 copies.
- C2, `CopyHub`/`AddPairWith` replaced by `CopyRegistered` with template slugs. Traces to G1.
  - Files: `autonomy`, `autonomyset`, `engineworktree`, `parentof`, `tasksetting`, `beammodes`, `geometry`.
  - `accountletters` built no pair before. Its switch is forced by C1: with no `CopyHub` left in the package, the binary no longer builds the "." shape template.
- C3, `TestBeamModes` folds its three sibling tests into ordered steps over one copy. Traces to G1, G2 and G3.
- C4, `TestTaskSettingChain` takes in `TestTaskSettingChain_Errors` as steps after a "Chains" group. Traces to G1, G2 and G3.
- C5, `TestGeometryOverRealHub` merges the webster and reed parent steps on one pair and reuses the template's two task pairs in its later steps. Traces to G1 and G3. The origin-record restore cleanup is forced by that pair reuse (G2).
- C6, `TestSetAutonomy` copies the hub before `boardkit.InstallReplay`. Forced by C1: PATTERN-test-isolation says a test that installs a process-global seam takes its copies first.
- C7, `writeConfigFile` moves to the end of `tasksetting_integration_test.go`. Forced by C4, since the function it sat between was merged.

**Per goal point:**
- G1: C1, C2, C3, C4, C5.
- G2: C3, C4, C5.
- G3: C3, C4, C5. Whether each kept rule still holds on the new fixture is for the correctness lens and the handler.
- G4: built. Only test files change (`git diff --stat` shows `_test.go` files only).
- G5: does not apply. The change description reports a large drop, not a small one.
- G6: built in `_lym/landing/summary.md`: processes 541→285, git calls 540→284, top-level tests 34→30.
  - The 541/540 baseline and the latest 285/284 figures match `lym gate report` tier 2 package_costs.
  - 34→30 matches the `func Test` counts at the base and at HEAD.

**Findings:** none. Every hunk traces to a goal point or is forced by one that does. Every goal point that applies is built by at least one change.

Tool calls: none. Everything came from the context I inherited.
