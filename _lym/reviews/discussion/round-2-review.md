---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    origin: lens:bound-breaker
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:152
    summary: D6 now runs each t.Setenv step as its own serial top-level test, held to 1 s each, but nothing bounds their sum against D1's 12 s figure, and Go resumes paused parallel tests only after the last serial one returns. The serial tests' times are still unmeasured, and the fourth Open risk hands downstream a halt to reopen the bound or the Scope.
    fix: "In D6 (decision-record.md:152-162) and D1: (1) Run each serial top-level tier1 test of internal/loomcli alone now with D1's command plus -run '^<Test>$', and record each --- PASS time with the call's load and commit in ## Constraints. The set is TestDecisionAdd_ArrasRunTakesTheRecordSeedPath, TestLoomVerbs_StaleStampReconcilesBeforeACirclingVerbLoads, TestApproveDiscussion_Real, TestSeedDiscussedRecord_Real, TestEntryLabels_ReadsTheRunsBoardEntryAtEachCall, TestHubEvents_WritingVerbsRecordOneEventEach, TestNoticeSeams_StampTheNoticesTheyPost, TestNewPrePushCheckSkip, TestPRReviewGateFailureMail, TestPusherDeps_BoardPushCommitsTheBoardWrite, TestSeedAndCommitBootstrap_PinsStencilsOnTheFirstSeedOnly, and TestWiredCommitStatus_FinishedRunEntry, which is a serial parent over parallel rows. (2) In D6, add a bound on the summed --- PASS time of the serial top-level tier1 tests in D1's calls that fits D1's 12 s beside D1's 6 s flow bound, for example at most 6 s. In D1's rationale, state that the package's wall time is bounded below by that sum plus its longest parallel test. Extend the D6 acceptance bullet to state the sum and its bound. (3) Settle each test that reads above 1 s in (1) inside D6 with its figure: raise its own bound within the sum, or name how it leaves the serial set. Delete the fourth Open risks bullet (decision-record.md:242-244). (4) Replace the clause 'the package pays their sum either way' (decision-record.md:155) with a rule that serial steps over one hub shape may share one serial test and hub copy when the test stays within its bound. Unverified: the figures (1) gives, which decide whether 6 s is the right sum bound."
  - id: F2
    carries: F7
    origin: lens:walkthrough
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:35
    summary: D1's overlap rule cannot see a gate run that is still live when it is read, since a tier run record is written only when its run ends. The -run alone calls of D1 carry neither the overlap nor the load rule, and D11 (decision-record.md:212) names only the overlap rule for tasks 1 and 2.
    fix: "In D1 (decision-record.md:35-46), apply the overlap rule and the load rule to every call D1 and D11 prescribe, the -run alone calls included. State that a tier run record is written only once its run ends (internal/gatecli/run.go:865 calls gateslot.WriteRunRecord, internal/gateslot/runlog.go:236), so the overlap is read again after the longest tier timeout of gate.tiers has passed since the call ended, and a record found then that overlaps the call voids it. In D11 (decision-record.md:212), write 'with D1's command, overlap rule and load rule'. Unverified: whether a lym verb lists live gate slot holders, which would allow a check at the call's end in place of the wait."
prior:
  - id: F1
    status: open
    answer: D6 now states where the t.Setenv steps run and why, but not how their sum fits D1's 12 s. The serial times stay unmeasured behind an Open risks halt. Carried as F1.
  - id: F2
    status: resolved
    answer: D1 names the -run alone measurement for serial tests, and the D6 acceptance bullet checks the 1 s bound.
  - id: F3
    status: resolved
    answer: D4 and the acceptance bullet count twelve TestFinalizeQueue_* tests and two TestFinalize_IndexRow* tests, fourteen in all, which matches the tree.
  - id: F4
    status: resolved
    answer: D2's kind is a landing held back from a push behind origin. D5 names ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin, a step at parentpush_integration_test.go:699, and the acceptance bullet checks all four kinds.
  - id: F5
    status: resolved
    answer: D11 gives tasks 1 and 2 their own tier1 call and -run alone runs, and the acceptance bullet names that call.
  - id: F6
    status: resolved
    answer: D7 and its acceptance bullet cover only tier1 and tier2 hubs, and hub-less tests keep their own seed.
  - id: F7
    status: open
    answer: The fix names the records, their start and end, and an nproc load threshold. But a record exists only once its run ends, and the -run alone calls and D11's call skip part of the rule. Carried as F2.
  - id: F8
    status: resolved
    answer: D6 states the fold cuts only the steps whose rules move to internal/loomcore, and D3's first sentence covers D6's moves.
  - id: F9
    status: resolved
    answer: The failed entry removal is a step of D4's lone landing flow, and only the queue directory that is a file stays in the loss.
---

### [MEDIUM] D6's serial steps have no sum bound inside D1's 12 s, and their times are deferred

**Location:** `_lym/discussion/decision-record.md:152`

**Issue:** D6 keeps each `t.Setenv` step as its own serial top-level test, at most 1 s each.
Go runs top-level serial tests one after another and releases the paused top-level parallel tests only after the last serial one returns.
The package's wall time is therefore at least the serial sum plus its longest parallel flow.
`internal/loomcli` holds twelve serial tier1 tests today, the eleven listed in the fix plus the flaky-gate test D4 cuts.
`TestWiredCommitStatus_FinishedRunEntry` is a serial parent over parallel rows, which makes the twelve the fix lists.
At D6's bound that is up to about 12 s before any parallel flow D1 lets reach 6 s, against D1's 12 s median.
D1's rationale names only the longest test as the floor.
D6 says "the package pays their sum either way" but sets no limit on that sum.
Folding two serial steps over one hub shape would also save a hub copy, so the clause is not even true.
The fourth Open risks bullet admits that no call has timed these tests since `ba53a2d4d`.
It hands the task a rule to reopen the bound or the Scope.
The rubric flags that as a deferred research question, since the writer can time each test with `-run` now.
Interactions, walkthrough and bound-breaker each raised this; it is deduplicated here as the carry of round 1's F1.

### [LOW] D1's overlap and load rules miss live runs and the alone calls

**Location:** `_lym/discussion/decision-record.md:35`

**Issue:** `gateslot.WriteRunRecord` is called at `internal/gatecli/run.go:865`, after the tier run.
So a gate run of this hub still running when the call reads the records leaves no record, and the call counts.
The `-run` alone calls that settle the 6 s and 1 s bounds are "the same command" but carry neither the overlap nor the load rule.
D11's single call for tasks 1 and 2 names only the overlap rule.
At the loads the record expects, 11 to 36 on a 12-core machine, a test run alone can read high enough to force a split that load alone caused.
This is the carry of round 1's F7, whose fix the record took in part.

## Focus entries

- **D6's `t.Setenv` steps:** the record states where they run: each is its own serial top-level test, outside its family's parallel test.
  It does not state how they fit D1's 12 s figure. Carried as F1.
- **D2's four critical kinds:** each maps to a named step of a kept flow, so this entry is not a defect.
  - "A guard tripping during a gate" is D4's batch step "a parent lock released during the gate, which moves nothing".
  - "A landing lost and landed again" is D4's lone-landing step "a landed commit the parent dropped, landed again".
  - "A landing held back from a push behind origin" is D5's `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` (`parentpush_integration_test.go:699`).
  - "A restore that would lose a file" is D4's bisect step "a gate leaving a file the restore refuses".
  - The D2, D3, D4, D5 acceptance bullet checks the mapping.
- **Measuring D1's and D6's bounds:** the 6 s and 1 s bounds are both read from the `--- PASS` lines of D1's command, then confirmed alone with `-run`.
  D11 has tasks 1 and 2 read their own flows from one tier1 call of their own, and the acceptance criteria name each check.
  The gap left is the rules those alone calls run under, carried as F2.

## Rejected

- Existing-paths F-EP1, that the four steps whose only `t.Setenv` clears `agentname.StrandNameEnv` can drop it because the gate strips the variable: `gatecli.gateEnv` and `internal/cardverify/runner.go:71` do strip it, but `cmd/testtiming` builds its children's environment from `os.Environ()` unstripped (`cmd/testtiming/redundancy.go:439`, `cmd/testtiming/resources.go:141`), and PATTERN-test-speed names `cmd/testtiming` as a sanctioned runner outside the gate, so dropping the call breaks those tests there; F1's fix leaves the route open without resting on it.
- Interactions I2, the Open risk contradicting the D6 criterion, and walkthrough F-W3, the deferred serial times: the same defect as F1, merged into it.
- Bound-breaker F-BB3, the false "pays their sum either way" clause: merged into F1's fix.
- Interactions I3, walkthrough F-W2 and bound-breaker F-BB2: merged into F2, the carry of F7. As new findings they could not be raised below BLOCKING in this incremental round.
