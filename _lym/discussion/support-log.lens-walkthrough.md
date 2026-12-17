```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism on one concrete case and checked whether the end state meets the decision's stated purpose.

**Per-decision list**
- **D1**, case: B and D running in parallel after A. Purpose partly met. See F3: D's own scope reaches the landing seams.
- **D2**, case: the await family run alone after A. Not shown. The record doesn't name what "end the pusher as the other fixtures do" means for the await fixture (F4).
- **D3**, case: `TestFinalizeQueue_ABatchLandsItsRuns` cut to one batch landing. Met. The guards' refusals move to loomcore rows, and the 2,600 bar is plausible for four single-landing flows.
- **D4**, case: the beam member pushed through the beam's target. Met.
- **D5**, case: a `readsfamily_landing` step that calls `landingDeps(`. Broken, because D9 forbids the entry point it uses (F1).
- **D6**, case: `decisionWay*` moved and its `recordsfamily` step dropped. Met. Note that `decision.go` shrinks only if the moved code leaves the file.
- **D7**, case: the pusher tests. Met. The bar's measured pattern is not named (F5).
- **D8**, case: `HasCommit`. Its classification is wrong (F6).
- **D9**, case: wiring seams such as `driftDeps(`. These conflict with D5 (F1).
- **D10**, case: tier2 = tier1 target + tier2-only count. 10,000 + 2,643 = 12,643 ≤ 12,700, and 10,000 + 2,681 = 12,681 ≤ 12,750. The arithmetic holds, but the family bars may be measured on a different template base (F2).
- **D11**, case: an entry line of 276 characters, under the 280 cap. Met.

**Findings**

- **F1, MEDIUM, D5 against D9: D5's kept steps can't be entered the way D9 requires.**
  - The reads and wiring family tests enter through unexported constructors:
    - `seamDeps(` 6 times
    - `landingDeps(` 5
    - `parentLockDeps(` 4
    - `driftDeps(` 3
    - `aheadCheckDeps(`, `hubPeersDeps(`, `goDriverDepsFor(` once each
  - Their only cobra use is `cobra.EnableTraverseRunHooks` in `wiringfamily_serial_test.go`.
  - Under D9, keeping "one step per seam kind that reads a real path" needs one of two things:
    - a full verb flow, for example a Finalize to reach `landingDeps`, which is B's files and cost, not D's 1,100 bar;
    - or deleting the step, which contradicts "keep".
  - The record has to say which happens: either D9 admits the exported or package-level deps constructors these tests use, or D5's kept steps are verb flows with a bar that counts their cost.
- **F2, MEDIUM, D2 against the D3–D7 bars: the bars are measured alone on templates A will have enlarged.**
  - D2 folds family templates into shared shapes and lets a family add pairs "to the shared shape's registration".
  - A family run alone then builds the bigger shared template, so after A its count can rise above today's figures.
  - The bars, and D10's "about 11,700 measured alone" sum, come from the measurements taken before A.
  - Fix: A re-measures each family alone and states that as the "before" figure, or the bars are set relative to A's figures.
- **F3, LOW, D1 file ownership: D's "no shared file" claim needs a boundary rule.**
  - D owns `landingdeps.go` and the landing seam steps in `readsfamily_landing_test.go`.
  - B and C cut flows that run through those same seams.
  - D1 says B–F share no file. That holds only if B and C leave `landingdeps.go` untouched, and D3/D4 don't say so.
- **F4, MEDIUM, D2: the fixture fix is unbound.**
  - The fix says "ends the hub's `lym loom pusher` before its cleanup waits, as the other fixtures do".
  - `aheadawait_integration_test.go`, `hubfixture_helper_test.go` and `runshub_helper_test.go` contain no `waitForFixtureProcessesToExit` or pusher-stop call (grep came back empty).
  - So the mechanism the await fixture should copy is unnamed, and the record gives no cause for the leak.
  - That makes it a deferred research question: name where the other fixtures end the pusher, and why the await fixture misses it.
- **F5, LOW, D7 acceptance: two bars have no named measurement.**
  - The other criteria name their `-run` pattern. D7's "await at most 1,000" and "pusher at most 723" don't.
  - The pusher figure was measured with `TestWaitForFixtureProcesses` included, but D7's own test list leaves it out.
  - `TestLoomResumeReconcilesThenRefusesWithoutLiveDriver` moves into F, but its cost was measured in the "other" group, so no bar covers it.
- **F6, LOW, D8: the evidence for `HasCommit` and for go-git's walk cost is wrong or unpinned.**
  - D8 lists `gitrepo.Repo.HasCommit` among the "history walks". It runs `cat-file -e <rev>^{commit}`, an object-existence check, not a walk. Its pin is the "git's own judgment" bullet.
  - The go-git claim that a false answer walks the whole history is stated with no pin. It should cite `plumbing/object/merge_base.go` `Commit.IsAncestor` in go-git v5.19.1, the version in `go.mod`.

**Tool calls**
- I grepped the `readsfamily_*` and `wiringfamily_*` tests for their entry-point calls and their cobra use. My context held only the file names, not what the tests call, and D5 against D9 depends on that.
- I grepped the await, hubfixture and runshub helpers for a pusher-ending cleanup. My context didn't show how the other fixtures end the pusher, and D2 claims they do.
