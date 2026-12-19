```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. I checked each refusal, stop, reset and recovery step the cards add for a next step that can succeed from the state it leaves.

**Findings**

1. **BLOCKING** (card 3, merge-rules): Making `headRefusal` an alias of `webstercore.HeadWording` breaks the build, and with it the moved refusals' way-forward wording.
   - The card says the alias lets "`reportHeadRefusal`, `acceptAuditHeadRefusal` and every literal keep compiling". That is false.
   - The engine's literals set the unexported fields `resetStep`, `rerun` and `redoMerge` (`internal/websterengine/gitwrap.go:121`, `internal/websterengine/auditledger.go:86`). A core type in another package has no such fields, and the engine could not set unexported ones.
   - Fix: list `internal/websterengine#acceptAuditHeadRefusal` and `internal/websterengine#reportHeadRefusal` on card 3 and rewrite their literals with `HeadWording`'s exported fields. Or keep `headRefusal` as the engine's own type and convert it at the core call.

2. **MEDIUM** (card 2, reset-rules): The nil-able `*ResetRefusal` results can turn every reset into a refusal.
   - `RefuseResetBatchPairing`, `RefuseResetBranch`, `RefuseReportHead` and `ForeignDirt` return `*ResetRefusal`, nil meaning go on.
   - The engine wrappers they feed return `error`: `refuseBatchPairing`, `refuseForeignBranch`, `refuseBatchStart` and `refuseReportHeadBatch` at `internal/websterengine/reset.go:277`, `:310`, `:355` and `:368`.
   - Returning a nil `*ResetRefusal` as an `error` gives a non-nil interface. `PlanReset` (`reset.go:153`, `:176`) would then refuse every reset with an empty reason and no way forward.
   - The card does not say each wrapper must test for nil before it returns.
   - It also changes `resetRefusal`'s result from `error` to `*webstercore.ResetRefusal` with no re-sign arrow.

3. **MEDIUM** (card 15, step 4): The prescribed move onto a nil-`Git` fixture cannot keep the moved tests' expected values.
   - Step 4 moves a standing-fake test that reaches `fakeGit` onto `newRealRecordFixture` or `newRecoverFixtureOver` with a nil `Git`, "with no expected value changed".
   - With a nil `Git`, `indexOver` returns the real index and a nil `fakeIndex` (`recordbatch_helper_test.go:113`, `gitfake_test.go:117`).
   - So tests that steer `fakeIndex` lose the branch they assert, because a real index over a real tree cannot produce those errors on demand:
     - `TestRecordBatch_ScopeGuardDegradesOnDeltaUnavailable` steers `deltaErr`.
     - `TestRecordBatch_BindTrace` steers `deltaErr`, `doneErr`, `bindErr` and `delta.Created`.
     - `TestRecordBatch_ParentMovedHead` reads `deltaRanges`.
   - The step names no way forward for these. They need either their `fakeIndex` kept as standing fake, or their rule held by a card-6 row first.

4. **MEDIUM** (card 22, step 2): The tier0 `git_calls` check names no next step when the figure is not 0.
   - It states "it is 0", and nothing says what to do when it is higher.
   - Kept tier0 tests may still reach git through a nil `Git` or a real-repository seed:
     - the CLI's tier0 `wiring_test.go`, whose helper `seedGitRepositoryRoot` is at `wiring_test.go:579`;
     - `TestPlanReset_HeldRunLockIsTransientBusy` and the other kept tier0 engine tests.
   - A non-zero reading would stop the run with no route. Name the step: find the test from the call's per-test record, then move it to tier1 or fold it into a flow.

5. **LOW** (card 18, cli-reset-flow): It does not say how a real hub reaches "a refusal whose records commit landed".
   - The step has to make the sync fail after the records commit lands.
   - Today that state comes from `squatCorrespondenceIndex` (`internal/webstercli/reset_test.go:257`), a hand-made block, and the card deletes the test that uses it. The card names no real-state way to reach it.
   - If the state cannot be reached, the push-after-landed-commit wiring is held only by card 9's row, and the card should say so.

6. **LOW** (card 20, cli-verify-flow): The fallback leaves a design fact to be found while the card runs.
   - Whether `configengine.Set` can set the gate tier command a case needs is not checked.
   - The rubric's research-step rule flags exactly this. Card 11's `setGateCommand` depends on the same fact.

No tool calls made.
