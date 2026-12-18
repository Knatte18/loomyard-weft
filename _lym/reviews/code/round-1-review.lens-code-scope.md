```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the decision record's goal points and its `Added after Discussion` entry.

**Per change:**
- **C1:** the `brokerCallerRole` constant, and `newBrokerHub` now passing it to `addPairStrand` (smoke_broker_test.go:68-69, :214). This is forced by C2: the strand's role and the `keep_warm_cap_roles.&lt;role&gt;` key that `callerCap` writes must name the same role.
- **C2:** the new `callerCap` helper, which sets the caller role's cap in claude config (smoke_broker_test.go:231-238). It traces to G1 and A1: the caller role gets the loaded cap, or the 3 s cap.
- **C3:** step 3 reordered. The second start (`joinCode, joinOut`) now runs before `callerCap(brokerLoadedCap)` and the listing, and its result is checked against `run.ID` later (smoke_broker_test.go:732-748). It traces to A1: the join still ends at its 3 s cap, and the cap switches between calls.
- **C4:** the step 10 start wrapped in `callerCap(brokerKeepWarmCap)` and then `callerCap(brokerLoadedCap)` (smoke_broker_test.go:900-902). It traces to A1: the cap drops to 3 s around a start that asserts it ends at its cap. It also traces to G1: the later `reed list`, `reed status` and `reed remove` calls run on the loaded cap.

**Per decision:**
- **G1** (decision-record.md:13-15), which asks for the pass to stop depending on load without a longer wait, by moving the steps that must end on the host's answer onto `brokerLoadedCap`. Built by C2, C3 and C4.
  - After C3 and C4, every caller call that ends on the host's answer runs under `brokerLoadedCap`: step 3's listing, steps 4–9 and step 10's reed verbs.
  - The steps that wait out a cap still wait 3 s, so the idle run's time is unchanged. A longer wait happens only when a host answer is slow, which is what the Idea's second option allows.
- **G2** (decision-record.md:16), which asks that the test still pass under a full `-p` gate's load. Built by C2, C3 and C4 as code. Whether it actually passes under load is a runtime claim, outside this lens.
- **A1** (decision-record.md:23-27), which asks for no red-first test, and for the caller role to take the 30 s cap and drop to 3 s only around the starts that assert a call ends at its cap. Built by C2, C3 and C4, and the diff adds no test.
  - Before step 3, the caller runs on the hub default `keep_warm_cap` of 3 s (smoke_broker_test.go:180). Every caller call in that span asserts it ends at its cap: step 1's start with no daemon, step 2's start, and step 3's join. So the span fits the record's "only around" wording.
  - Step 2's other waits poll the host directly (`awaitCondition` and `pairReed.Status`) and make no caller call.

**Findings:** none. Every change traces to a decision or is forced by one, and every decision has a change that builds it. The diff adds no `Pattern-Departure:` trailer, and nothing needs one.

**Tool calls:** none; the inherited context held everything this lens needed.

**Throwaway repositories created:** none.
