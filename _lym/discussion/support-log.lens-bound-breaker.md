```yaml
lens: bound-breaker
outcome: reported
```

**Bound-breaker findings: the test-cut-landing-fabric decision record**

1. **BLOCKING, D5 (and the hubforge entry in `relevant.md`): the rig placement claim is incomplete.** The record says that because `internal/hubforge` imports `fabriccli` and `gitrepo`, only those two rigs and their flows must live in the external test package. That is wrong.
   - Evidence: `go list -deps ./internal/hubforge` also lists `internal/landingshed` and `internal/pairteardown`.
   - A `landingshed` or `pairteardown` test in the internal package that imports `hubforge` is therefore an import cycle.
   - The existing internal tier1 files of both packages, such as `pairteardown/originseams_integration_test.go`, use `gitkit` only.
   - So all four hub rigs must be external, and every flow that needs a hub must enter through exported API. Any choice in the internal-package tier0 rows that needs a hub cannot share the rig.
   - Fix: state that all four rigs are external, and correct `relevant.md`.

2. **MEDIUM, D4 and the "No test file declares a stand-in D4 removes" criterion: the removed and kept stand-ins share files and tests.** Deleting what D4 removes breaks the standing-fake tests D4 keeps. These are the counterexamples, as grep found them:
   - `fakeVerifyTree` (removed) and `waitWorld`'s git closures (removed) sit in `prreview_wait_test.go` next to `fakePullRequestAPI` (kept).
   - `recordingParentMerger` (removed) is used in `finalize_pr_test.go` and `finalize_landingrecord_test.go`, both with `fakePullRequestAPI` (kept). It is also used in `finalize_gate_test.go` with `fakeFixerSeats` and `MergeShuttle` (kept).
   - In `pairteardown`, `teardown_test.go` holds `closeRecordingAPI` (kept) on top of `fakeSubstrates` (removed).
   - The criterion and D4 conflict. `test-cut-webster`'s D3 settled the same case with "except what the tests kept as standing fakes build on".
   - Fix: add that exemption, naming these pairs.

3. **MEDIUM, D6 `landingshed` batch flow and the second auto-mode assumption: "the culprit's fixer is outside the flow" holds only if the culprit is not the run calling Finalize.**
   - `finalize_batch.go` says a failing run that is the caller's own "goes on to its fixer".
   - `failAsCulprit` "runs the fixer as after a failing gate" through `Deps.FixerSeats` (`*seatengine.Engine`), which is an LLM seat.
   - A leader that holds a fixer change is gated alone first as suspect.
   - So a flow whose leader is the culprit needs a fixer seat. Only `fakeFixerSeats` provides one, and D4 bars it from new tests.
   - Fix: D6 states the failing member is a joined, non-leader run with no fixer change, or that the flow stops before the fixer.

4. **MEDIUM, D5 and D6 for `gitrepo`: one external rig cannot serve the tests D6 keeps.**
   - `gogit_test.go` (kept) is internal (`package gitrepo`) and builds its own repositories (`newStandaloneRepo`, `newLinkedParityFixture`).
   - `pushretry_integration_test.go` is also internal.
   - An external rig cannot serve internal tests, so D5's criterion of one rig and no other builder (bar kept tier2 tests and standing fakes) breaks on the kept `gogit_test.go`.
   - Fix: exempt the internal builders of `gogit_test.go`, as webster exempted its wrapper's boundary tests, or require those tests to move to the external package.

5. **MEDIUM, D6 `landingshed` and D4: the flows' starting point uses a kept standing fake.**
   - `finalize_integration_test.go` uses `shedfake.MergeShuttle`, which D4 keeps with "no new test uses it".
   - Notes for the plan writer name this file as the start of the flows. New flow steps built on its fixture would be a new use.
   - Fix: say which `MergeShuttle` use may stay in the existing test, and that new flows reach no conflict.

6. **LOW, D9's rationale: running one package at a time does not bound the hazard it cites.** `testtiming-redundancy-memory` describes one run growing with tests × module blocks. Serialising runs stops only two runs adding up. The Open risks entry already passes the call to the parent, but the rationale overstates what serialising buys.

**Claims that held:**
- `scankit.RequireFixtureBuilderCap` counts only `hubforge` and `gitkit` calls, so `gitrepo` takes no cap.
- `testtiming` has an `-out` flag.
- `finalize.go`, `destroy.go` and `pushclassified.go` are on the length ratchet.
- `fabricengine` already has a builder cap.
- The inventory sections D11 names exist: `landingshed` and `pairteardown` in `loom-landing.md`, `fabriccli` in `fabric-batten.md`.
- `ResolvePullRequest` is in `landingshed`.
- `pairteardown` has a tier2 test file.
- A net drop in test count is expected even with three new cap tests.
- `landingcore` as a stdlib-only leaf is unchallenged.

**Tool calls:**
- `go list -deps ./internal/hubforge`: to test the import-cycle and rig-placement claim, which my context did not cover.
- Grep of which test files use which stand-in: to test whether D4's removed and kept stand-ins are separable.
- Grep of fixer calls in `finalize_batch.go` and `deps.go`: to test the auto-mode assumption that the batch flow needs no LLM.
- Grep of internal-package test files in each package that build repos: to test D5's one-rig claim against kept tests.
- Grep of the `testtiming` `-out` flag and the builder imports of internal tier1 files: to confirm the D9 command and that internal tests avoid `hubforge`.
