# Card 8 — dobby-pass-flows

**Create:**
- `plan:internal/dobbyengine#TestPassFlow_PlansStartsNoticesAndReminds` -> `func TestPassFlow_PlansStartsNoticesAndReminds(t *testing.T)`
- `plan:internal/dobbyengine#TestIntakeTriageFlow_ConcludesAndListsAtEachLevel` -> `func TestIntakeTriageFlow_ConcludesAndListsAtEachLevel(t *testing.T)`

**Edit:**
- `internal/dobbyengine#TestStallChain_AStallGoesFromItsNudgeAndPiecerToAKnockOff`
- `internal/dobbyengine_test#TestOperatorStepHalt_HoldsTheRunAndNotesTheStepOnce`

**Uses:**
- `plan:internal/dobbyengine#newRig`
- `plan:internal/dobbyengine#withNotices`
- `plan:internal/dobbyengine#withReminders`
- `plan:internal/dobbyengine#withKnockOffs`
- `plan:internal/dobbyengine#withIntake`
- `internal/dobbyengine#newStallHarness`
- `internal/dobbyengine#NewOperatorHalt`
- `internal/dobbyengine_test#quietCreel`

**After:**
- `1-dobby-chase-rules`
- `2-dobby-stall-rules`
- `3-dobby-start-rules`
- `4-dobby-cadence-rules`
- `5-dobby-intake-triage-rules`

**Intent:**
Add `internal/dobbyengine`'s pass flows, widen the stall chain flow, and move the two `tier1` flows to `tier0` (D3, D4).
Each flow asserts that the reads, the decisions of cards 1 to 5 and the actions wire together; it never asserts a row's outcome again.

- `TestPassFlow_PlansStartsNoticesAndReminds`, `tier0`, drives `rig.tick` over `newRig` with `withNotices` and `withReminders` through one plan pass:
  a ready task starts its first pass (one spawn), a refused first pass backs off and posts one notice, a task the account seam refuses waits with no spawn, a fast-lane task starts ahead of the queue,
  a ready task waits while the hub cap is reached, while a task-limit hold stands, and while plan-ahead runs fill `MaxRuns`,
  a running run's stall notice goes once per episode, and an operator wait is reminded once its interval passes.
  It also holds what `firstPassExited` and `startReady` keep outside card 3's functions:
  a first pass an unreachable origin stopped owes the catch-up, and a second such stop after a successful catch-up is a refused start;
  a deferred board push syncs the board, and a second in a row is a refused start;
  and a fast-lane project with a run going takes no second slot ahead of the queue.
  The step wires the catch-up and `SyncBoard` fields of `Deps` with the fakes the package's tests use today.
  Each step asserts the seam calls and the state record, not the notice wording (D6).
  It adds about 0.7 s to one `tier0` run.
- `TestIntakeTriageFlow_ConcludesAndListsAtEachLevel`, `tier0`, drives `rig.tick` with `withIntake` at the halt and full levels:
  a finished intake concludes and its line goes to the orch at one level and to the autonomy module at the other,
  and a fresh note is listed by the triage step and settled by the triage agent's report.
  It adds about 0.3 s to one `tier0` run.
- `TestStallChain_AStallGoesFromItsNudgeAndPiecerToAKnockOff` opens with `tiergate.Require(t, 0)` in place of tier 1: it starts no process and no git (D4).
  It keeps its two cases and gains steps, over `newStallHarness`, for the rules card 2 leaves in the methods over `AwakeSince` and the medians cache:
  an overrun stall does not open across a machine sleep or a pause, the row sight survives a restart and a pause, a gate stall and a verify stall open past their configured bounds, and a failed medians computation keeps the previous medians.
  It is the stall chain to knock-off flow, and adds about 0.5 s to one `tier0` run.
- `TestOperatorStepHalt_HoldsTheRunAndNotesTheStepOnce`, in `knockoff_relay_test.go`, keeps its body and its `quietCreel` and opens with `tiergate.Require(t, 0)`: it runs the real run relay in process, with no process and no git.
  It adds about 0.2 s to one `tier0` run.

With both moved, no test of `internal/dobbyengine` names `tier1`; the loop flow is `tier0` too.

**ImpactSummary:** test-only; two new flow tests, one stall chain test gains steps, and it and the operator-step halt test move from `tier1` to `tier0`; no production code and no caller changes.
