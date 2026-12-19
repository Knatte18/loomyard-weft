```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked the pairs of decisions that act on the same state, and each criterion and constraint against the decisions it touches.

**Findings**

1. **BLOCKING — D4 against D6 and D7: the standing fakes D4 keeps are built on the stand-ins it deletes.**
   - In `pairteardown`, `closeRecordingAPI` is a kept standing fake. It lives only in `teardown_test.go`, which drives `Teardown` through `fakeSubstrates`. D4 deletes `fakeSubstrates`.
   - In `landingshed`, the kept `fakeFixerSeats`, `fakePRSessions` and `fakePullRequestAPI` tests run over `newFinalizeGateFixture` and `waitWorld`. Those fixtures use the git closures, `recordingParentMerger` and `fakeVerifyTree`, all of which D4 deletes. The inventory rows list the same test files for both kinds.
   - So D4's delete list breaks the tests D4 keeps. Either the kept tests are deleted with no flow to replace them, or the delete never happens.
   - Fix: say what webster's D3 says. The deleted stand-ins stay where a kept standing fake builds on them, and no new test uses them. Then the criterion "No test file declares a stand-in D4 removes" names that exception.

2. **MEDIUM — D4 against D7: a kept standing-fake test can be deleted by D7.**
   - D4 says a choice those tests reach "becomes a D2 or D3 row, so the standing fake keeps only the wiring".
   - D7 deletes any test "when a row … covers its rule". Once the rows exist, D7 lets the LLM and GitHub wiring tests go, and nothing then holds that wiring. No flow covers PR, fixer or conflict paths (D6).
   - Fix: state that the standing-fake tests D4 keeps are not deleted under D7, and name them, as webster D5 and D6 did.

3. **MEDIUM — D6 (`landingshed` queue batch flow) against D4 and the auto-mode assumption: no stated way to stop before the culprit's fixer.**
   - `PATTERN-landing` says the culprit "is fixed by its own fixer", and an entry gets `failed` "before its run's own fixer … runs".
   - A Finalize driven through the exported API on a failing gate goes on to the fixer. That needs `fakeFixerSeats`, which D4 bars from new tests, or a real LLM.
   - The record names no seam, config value or return point that ends the flow before the fixer. The assumption "the culprit's fixer is outside the flow" is unsupported, and I found no fixer on/off or cap key in `internal/landingshed/config.go`.
   - Fix: research and name the stopping point, or move the bisection outcome to `landingcore` rows and drop the failing-member step from the flow.

4. **MEDIUM — D9 against itself (shared `-out` file plus per-package tags).**
   - Every run writes to the one file `.scratch/test-redundancy-test-cut-landing-fabric.md`.
   - Per `cmd/testtiming/main.go`, a `-pkg` run with an existing report at `-out` splices into it rather than overwriting. The splice refuses a tag set that differs from the report header (`requireSameTags`, cited in the webster record).
   - The first run creates the header with `tier0,tier1`. A later run on `pairteardown`, which holds a tier2 test, adds `tier2` and is refused. If the first run carries `tier2`, every later `tier0,tier1` run is refused instead.
   - Fix: one `-out` file per package (for example `test-redundancy-test-cut-landing-fabric-&lt;pkg&gt;.md`), or one tag set for all runs.

5. **MEDIUM — D5 and its criterion against D6 (`gitrepo`): the kept internal-package test can't use the rig.**
   - D5 puts `gitrepo`'s rig in the external test package and requires "one rig file and no other … repository builder".
   - D6 keeps `internal/gitrepo/gogit_test.go`, which is `package gitrepo`. It builds repositories with its own `newStandaloneRepo` and `newLinkedParityFixture` and cannot import an external rig.
   - The criterion then fails, or forces a rewrite of a kept test.
   - Fix: exempt the internal tests the cut keeps and their builders, as webster D4 exempted its wrapper tests.

6. **MEDIUM — D9 against the plan-writer note: parallel batches can overlap redundancy runs.**
   - The note hands the other packages "in parallel, each handed to its own subagent".
   - D7 sends each deletion card to work from the redundancy list, and D9 says runs never overlap. Nothing says when the reports run, so parallel deletion cards would each start their own run.
   - Fix: the reports for all packages run one after another in an earlier batch, before the parallel deletion cards, and those cards read the saved report.

7. **LOW — D1 against D3: `fabriccore` is "a fold only" yet gains rows.**
   - D1 says `fabriccore` takes "a fold only". D3 moves `fabriccli`'s and `fabricengine`'s rules into `fabriccore` with new rows.
   - Fix: reword D1 so `fabriccore` gets a fold of its own tests plus the rows D3 sends it.

**Pairs checked**
- D2 against `PATTERN-landing` (`ResolvePullRequest` stays): held.
- D2 against the file-length constraint on `finalize.go`: held, since moving rules out shrinks the file.
- D3 (`fabriccli` rules into `fabriccore`) against the `PATTERN-leaf-packages` import set: held, since the facts are plain data.
- D3 (`gitrepo` classifiers) against `PATTERN-gitrepo-client-boundary`: held.
- D4 against D6 and D7: broken (findings 1 and 2).
- D4 against D6's queue flow: broken (finding 3).
- D5 against D6 (`gitrepo` kept tests): broken (finding 5).
- D5 against D7 caps: held, since the cap is measured after the cut.
- D6 against the test-count constraint: held, since the cuts outnumber the new flows and the caps.
- D7 (`fabricengine` cap lowered) against D3 (engine rule moves): held.
- D7 (no `gitrepo` cap) against D5: held.
- D8 before runs against D9 and the batch order: held.
- D8 against D2: held, `landingcore` reports after figures only.
- D9 against itself: broken (finding 4).
- D9 against the plan note: broken (finding 6).
- D10 against D2 (leaf import test): held.
- D11 against the `loom-plan` open risk: held.
- D1 against D3: broken (finding 7).
- `fabriccore` single-case fold criterion against D3: held.

**Tool calls made**
1. Read the package clause of `gitrepo/parity_test.go` and `gogit_test.go`, and the `-out` splice handling in `cmd/testtiming`. My context didn't have the test package names or how `-out` behaves.
2. Grepped `landingshed/config.go` for a fixer cap or switch, and the `pairteardown` test files that use `fakeSubstrates` and `closeRecordingAPI`. My context didn't say whether a fixer can be switched off or which files share the fakes.
