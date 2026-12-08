```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**
- The parent's accept or continue over a live hold records the decision and ends attempt 2. Pinned by the two new parent-over-hold rows in `TestCirclingVerb_Records` (`internal/loomcli/circling_test.go`), which assert `records`, `ended` and the `arbiter_attempt_ended` envelope key.
- When ending the attempt fails, the parent's decision stays recorded and the refusal names the deadline and `lym loom resume`. Pinned by the `TestCirclingVerb_Refusals` row "the parent's call whose end of the arbiter's attempt fails", with `wantRecords: 1`.
- An overridden attempt hands on with cause `overridden` over the resume verdict its arbiter left. Pinned by the `TestCall_Rerun` row "an overridden attempt hands on as overridden over its arbiter's resume" (`internal/shedarbiter/call_test.go:866-875`).
- An overridden attempt whose strand is gone hands on as overridden after the attach finds no arbiter. Pinned by the `TestCall_Rerun` row at `call_test.go:881-890`.
- An overridden attempt's hand-on withdraws no recorded circling decision. Nothing pins it. If this broke, the parent's own decision would be moved aside at a budget escalation the budget rules close, and its record would be lost. See F1.
- The arbiter call stops the strand itself when the mark lands before the start returns (`settleFresh`, `call.go:381-385`): no test. A break here leaves the run idle until the deadline. It loses no data and corrupts no record, so it is not critical and gets no finding.

**Narrow tests:** none. Every case the diff adds is a row in an existing table test (`TestCirclingVerb_Records`, `TestCirclingVerb_Refusals`, `TestCall_Rerun`). The two refusal rows the diff removes pinned behaviour the change replaces on purpose, so their removal is not a loosened check.

**Findings**

F1
- severity: MEDIUM
- class: design
- location: `internal/shedarbiter/call_test.go`, `TestCall_VerdictOutcomes`
- summary: No test pins that an overridden attempt's hand-on withdraws no decision. The `handOnWith` guard (`internal/shedarbiter/call.go:564-580`) is what keeps a died or timeout hand-on from calling `withdrawClosedDecision` on the parent's own decision.
- evidence: `TestCall_VerdictOutcomes` withdraws on hand-on, timeout and precondition at a budget-closed escalation, at `call_test.go:1582-1625` (`wantWithdrawn: true`), but has no row with the overridden mark. The two new `TestCall_Rerun` rows (`call_test.go:866-890`) set no budget escalation and no pending decision, so a break in the guard would leave every test green.
- fix: add one row to `TestCall_VerdictOutcomes`:
  - setup: `f.escalateOverBudget(dobbyengine.AutonomyOff, deferredBlockingRound(shedadapters.CirclingAccept))`, plus `loomengine.MarkArbiterOverridden` written during the start (through `f.fake.onStart`) or before the wait ends;
  - wait result: `Outcome: shuttleengine.OutcomeTimeout`, or a stopped run;
  - expect: `wantCause: sheddriver.CauseOverridden`, `wantWithdrawn: false`.

**Tool calls**
1. A grep of the shedarbiter tests for withdraw and overridden coverage: my context had the diff's new rows but not the existing withdrawal rows.
2. A read of `call_test.go:1521-1630`: I needed the `TestCall_VerdictOutcomes` fields and budget-withdraw setups to name the row the fix should add.

I created no throwaway repositories.
