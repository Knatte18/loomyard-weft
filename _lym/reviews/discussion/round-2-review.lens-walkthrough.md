```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I traced each decision's mechanism end to end on one concrete case.

**Per decision: case used, purpose met or not**
- **D1, not met (F-W2).** Case: task 1's tier1 call at load 28.9, then a flow reading 8 s is run alone with `-run`. No overlap or load rule covers that alone call.
- **D2, met.** Each critical kind maps to a named kept step:
  - guard during a gate → D4 batch flow, "parent lock released during the gate, which moves nothing"
  - landing lost and landed again → D4 lone flow, "landed commit the parent dropped, landed again"
  - held back from a push behind origin → D5 `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` (parentpush_integration_test.go:699)
  - restore that would lose a file → D4 bisect flow, "a gate leaving a file the restore refuses"
- **D3, met.** Case: the give-up after repeated rebuilds is extracted to `internal/landingshed`. Its caller still runs in the kept batch flow, and the cut branch runs only in tier0 rows.
- **D4, met.** Case: the lone-landing flow copies its own registered template and adds no run. The queue hub's stencils come from `stencilkit.Seed(t)` at finalize_queue_integration_test.go:67, which D7 replaces.
- **D5, met.** Case: two split parent push flows, each with a local-path origin. `HostOf` returns "" (hostwait.go:183-205), and the empty-host branches at hostwait.go:85, 122 and 155 return before any wait.
- **D6, not met (F-W1, F-W3).** Case: the package's 12 serial tier1 tests (11 `t.Setenv` tests plus `TestLoomVerbs_StaleStampReconcilesBeforeACirclingVerbLoads`), each at D6's 1 s, next to parallel flows at D1's 6 s.
- **D7, met.** Case: a tier1 hub takes its stencils from `seedStencilCopies`'s once-per-binary cache (hubfixture_helper_test.go:115-146). Hub-less tests keep `stencilkit.SeedInto`.
- **D8, met.** Case: a cap modelled on `internal/fabricengine/builderbudget_test.go`, which exists.
- **D9, met.** Case: the four tier2 tests are measured by D1's tier2 calls.
- **D10, met.** Case: task 1 updates the outcome in the preamble and index entry over its parent branch's text and leaves the status alone.
- **D11, partly met (F-W2).** Case: task 1's single tier1 call under "D1's command and overlap rule". D1's load rule is not named for it.

**Findings**

F-W1 — MEDIUM, design, `_lym/discussion/decision-record.md:162` (D6, carries F1's 12 s half)
- Summary: D6 bounds each serial top-level test at 1 s but sets no bound on their sum, so D1's 12 s tier1 figure is not reachable by the mechanism as written.
- Go runs top-level serial tests one after another, and the paused top-level parallel tests resume only after the last serial test returns. Package wall time is therefore at least the serial sum plus the longest parallel flow.
- The package holds 12 serial tier1 tests today, which I listed in context: the Setenv-file tests plus the circling test. At 1 s each plus one 6 s flow, that is about 18 s, against D1's 12 s.
- D6's own rationale admits "the package pays their sum either way" and bounds nothing.
- Evidence: decision-record.md:152-162 and :40-43; the serial-test listing from the Bash run in context.
- Fix: in D6, bound the serial tests' summed `--- PASS` times in D1's calls, for example at most 12 s minus D1's 6 s flow bound. Add that sum to the D6 acceptance bullet (:257-258).

F-W2 — LOW, consistency, `_lym/discussion/decision-record.md:42`
- Summary: D1's alone call (`-run` added "to the same command") and D11's single task call (:212, "command and overlap rule") skip D1's load rule. The alone call also skips the overlap rule.
- Walkthrough: at the load the record expects (11 to 36, Open risks :239), a 3 s flow can read above 6 s alone. The study saw slowdowns of up to 2.4×. D1 then forces a split that load alone caused, or a figure counts that D1's package rule would have rejected.
- Evidence: decision-record.md:35-43, :211-213, :239.
- Fix: in D1, apply the overlap and load rules to every call D1 and D11 prescribe, the `-run` alone calls included. In D11, say "D1's command, overlap rule and load rule".

F-W3 — MEDIUM, design, `_lym/discussion/decision-record.md:242` (Open risks; the deferred half of F1)
- Summary: D6's 1 s serial bound rests on serial-test times no one has measured. The risk hands the task a halt: "the bound or the Scope is reopened".
- Walkthrough: task 3 measures `TestPRReviewGateFailureMail`, which drives a creel daemon and a recorded tmux at tier1. If it reads above 1 s, the design has no path forward. This is the deferred research question the rubric flags.
- Turn 3's baseline call (support-log.md:29-31) already had per-test `--- PASS` lines, yet the record states no serial test's time.
- Evidence: decision-record.md:242-244, support-log.md:29-31, prreview_mail_integration_test.go:75.
- Fix: record each serial tier1 test's `--- PASS` time from a D1-style call, with its load, in Constraints. Then settle D6's bound against those figures, or name the test that cannot meet it and what D6 does with it, and drop the halt line from Open risks.

**Tool calls**
- Read the empty-host branches of `internal/hostwait/hostwait.go`, the stencil cache in `hubfixture_helper_test.go`, whether `builderbudget_test.go` exists, and the `stencilkit.Seed` sites. My context had only `HostOf` and none of the others.
- Read `newQueueHub`'s stencil source, to check D7's claim that the queue hub calls `stencilkit.Seed`.

I created no throwaway repositories.
