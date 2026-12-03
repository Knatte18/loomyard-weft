---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_batch.go:143
    summary: takeBatch no longer returns the cancel error when no queue entry reaches the stands callback, so a cancelled run goes on where the old loop stopped it
    fix: "In takeBatch, right after `taken, err := takeBatchEntries(...)` and its error check, add `if err := cancelErr(ctx, finalizeName); err != nil { return nil, err }`. This restores the old outcome for a cancelled ctx when every other entry has an outcome, own is the only entry, or the batch filled before the next entry. Keep the check inside the stands callback, which stops the reads early as before."
  - id: F2
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_LeavesOutAMember
    summary: The board entry's named gap, a batch in which only one member is left out at landing while the others still land, stays untested; the new take-rule row covers only the take stage
    fix: "Add one subtest to TestFinalizeQueue_LeavesOutAMember, beside ALeaderThroughAPullRequestTakesNoMember. Build the hub with the existing `batch(t)` helper (leader one, waiting runs two and three). Give two a single judge cause with `q.recordFixerChange(\"two\")`, then call `q.requireDone(deps)`. Assert that the parent holds one.txt and three.txt and not two.txt, with `q.requireOutcome(\"three\", landingqueue.OutcomeLanded)` and `q.requireOutcome(\"two\", \"\")`. The file is tier1 already. Unverified: that recordFixerChange on two before the leader's call leaves two out at landPrefix and not earlier; the existing many-member subtest uses it the same way for `fixed`."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:31
    summary: The change description says no existing test covered a batch in which one run does not stand while the runs after it are taken, but the loomcli take subtest already does
    fix: "In _lym/landing/summary.md, replace the line `No existing test covered that case.` with `The loomcli flow test covers it with several runs passed over at once.` TestFinalizeQueue_LandsABatch/ABatchTakesAtMostItsSizeInJoinOrderAndSkipsWhoCannotJoinIt (internal/loomcli/finalize_queue_integration_test.go:1512) passes over the paused and moved runs and still takes five."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/landingshed/finalize_batch_test.go#TestJudgeBatchGate_VerdictPerResult
    summary: The MemoryPressure and ConfigRefused rows test verifytree.Result.Unjudged's own disjunction, which verifytree's tests already assert per flag; RunnerCrash alone covers judgeBatchGate's unjudged branch
    fix: "Delete the two rows `{\"MemoryPressure\", ...}` and `{\"ConfigRefused\", ...}` from the tests table of TestJudgeBatchGate_VerdictPerResult. Keep RunnerCrash and UnjudgedBesideBudget. Unverified: that the remaining rows still fail when judgeBatchGate's unjudged case is broken; RunnerCrash and UnjudgedBesideBudget both reach it."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/landingshed/finalize_batch.go:190
    summary: The doc comment of newChainBisection is garbled, reading "of a failed chain of commits landing commits"
    fix: "Replace the comment line with `// newChainBisection starts the bisection of a failed chain of the given number of landing commits.`"
---

### [LOW] Cancellation checked less often in takeBatch

**Location:** `internal/landingshed/finalize_batch.go:143`

**Issue:** The base loop called `cancelErr` first on every queue entry, so a cancelled ctx returned the cancel error, which `finalize.go:656` turns into a failing ending.
The new code checks it only inside the `stands` callback.
When no entry reaches the callback, because every other entry has an outcome, own is the only entry, or the batch filled, `takeBatch` returns members with no error.
A later ctx check still catches it, so nothing wrong lands, but the run's ending path differs.
That contradicts the summary's claim that landing behaviour does not change.

### [LOW] The board entry's one-member-left-out gap is closed only at the take stage

**Location:** `internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_LeavesOutAMember`

**Issue:** The entry's Seen section names a gap: no test runs a batch in which only one member is left out, to show that its cause alone does not stop the others landing.
The diff's `OneRunLeftOutOthersTaken` row of `TestTakeBatchEntries_TakesStandingRunsInJoinOrder` shows only that a run failing `stands` is passed over at take.
The landing-stage path, where `landPrefix` marks one member left out by `judgeMember` and the rebuilt chain lands the rest, still has no test with one member left out.
`ABatchLeavesOutEveryMemberThatCannotLandAndLandsTheRest` leaves out many members at once.
The Idea keeps loomcli's batch as the one flow test, so the case belongs there as a subtest.
It is LOW because the Idea does not ask outright for the gap to be closed.

### [LOW] Change description overstates the coverage gap

**Location:** `_lym/landing/summary.md:31`

**Issue:** The summary claims no existing test covered a batch in which one run does not stand and the runs after it are still taken.
`TestFinalizeQueue_LandsABatch/ABatchTakesAtMostItsSizeInJoinOrderAndSkipsWhoCannotJoinIt` passes over the paused and moved runs and still takes five, so the case was covered at tier1.

### [LOW] Two rows of the gate-verdict table test another package's predicate

**Location:** `internal/landingshed/finalize_batch_test.go#TestJudgeBatchGate_VerdictPerResult`

**Issue:** `MemoryPressure` and `ConfigRefused` differ from `RunnerCrash` only in which flag `verifytree.Result.Unjudged` ORs.
`internal/verifytree/verify_crash_integration_test.go:62-64` already asserts that predicate per flag, so the rows add no coverage of `judgeBatchGate`.

### [LOW] Garbled doc comment on newChainBisection

**Location:** `internal/landingshed/finalize_batch.go:190`

**Issue:** The comment reads "starts the bisection of a failed chain of commits landing commits", which does not parse.

## Rejected

- The take rule takes a `stands` callback, so it is not strictly read-free: the reads sit in the caller's callback and the rule itself does none. The summary's design note explains that the rule must stop asking once the batch is full, which a precomputed fact list cannot do.
- `judgeBatchGate` is outside the entry's scope: it is the verdict step inside the bisect rule, and `leadBatch` switching on it keeps the two sites' order identical, with no behaviour change.
- The tier0 tables compute their expectations with the code under test: every row holds literal values, and the bisection rows check out by hand.
