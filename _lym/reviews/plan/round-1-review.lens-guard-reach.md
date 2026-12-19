```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal or branch a card adds, I traced whether a real entry point can reach it.

**Per guard, reachable or not:**
- **Card 2, typed-nil rule.** Each engine wrapper turns a nil `*webstercore.ResetRefusal` into a plain nil `error`. Reachable: every non-refusing call reaches `PlanReset`'s `err != nil` checks (`internal/websterengine/reset.go:151-272`). The rule is needed and holds.
- **Card 2, `RefuseResetBatchPairing`.** Reachable: it is the first check in `PlanReset` (`reset.go:153`).
- **Card 2, `RefuseResetBranch`.** The unknown-branch, read-error and parent-branch refusals are reachable (`reset.go:277-293`). A nil `Branch` refuses. A nil `ParentBranch` skips the parent check, as card 14 says.
- **Card 2, `RefuseResetRecordedTarget`, live-strand step.** Reachable only when `deps.Reed != nil`, the batch kind is `recovery` and a strand guid is set (`reset.go:385`). With no reed it asks for no read, as the card says. Holds.
- **Card 2, `ChooseResetTarget`, `ResetReach` and `ForeignDirt`.** All reachable in today's order (`reset.go` hunk lines 61-119). `ForeignDirt` is skipped under `Standalone` (`reset.go`, hunk line 105). Holds.
- **Card 3, `JudgeParentMerge` and `MidMergeRefusal`.** Not traced beyond the card's account; no reachability defect seen.
- **Card 9, `TentedResetRefusal`.** Reachable: the target refusal comes before the broker refusal, as in `resetTented` (`internal/webstercli/reset.go:365-370`). `resetCmd`'s `RunE` routes there on `tenting.InCodeStore` before any lock (`reset.go:89-94`). Holds.
- **Card 9, `PushesRecords`.** Reachable: it is the same three-way guard as `pushResetRecords` (`reset.go:439-441`).
- **Card 10, the `ErrNilBatcher` wiring guard.** Unreachable in production, as the card says: both wirings set `c.batcher` after `batcher.Named`'s error check (`wiring.go:144-146,257` and `329-331,385`). It is correctly a fail-loud guard with no row.
- **Card 10, the "whether a batcher is wired" fact of `ValidateScopeFacts`.** Its false state cannot occur in production; see finding 1.
- **Card 18, tented target refusal before any lock.** Reachable through the cobra verb once `tenting.InsideEnv` and `tenting.CodeStoreEnv` are set. Today's step does this (`hostreset_test.go:297-323`).
- **Card 18, the no-broker refusal of a report-head reset.** Reachable only if the rig's `websterCLI` holds a runner that is not brokered. `Brokered()` is just `r.broker != nil` (`shuttleengine/brokered.go:164`). Today's step wires the CLI before it sets the tent env (`hostreset_test.go:298-308`). Card 18 does not say whether the rig wires before or after `t.Setenv`. See finding 2.
- **Card 14, the `ParentBranch`-nil skip.** Matches the code (`reset.go:286`). Holds.

**Findings:**

1. **LOW · consistency · `_lym/plan/10-cli-outcome-rules.md` (`ValidateScopeFacts` / `ChooseValidateScope`)**
   - Summary: the core carries a "batcher wired" fact and a branch for its false state, which the card's own premise rules out.
   - Detail: the card says every wiring sets `c.batcher` or fails first. Yet its "whole plan after the batch-order check when no state and a batcher" choice keeps a no-batcher branch. Today's `if c.batcher != nil` at `validate.go:103` mirrors that branch, and no production input reaches it.
   - Fix: drop the fact from the core, or state it as a wiring invariant that takes no row.
   - Evidence: `internal/webstercli/validate.go:101-113`; `internal/webstercli/wiring.go:144-146,257,329-331,385`.

2. **MEDIUM · design · `_lym/plan/18-cli-reset-flow.md` (session-side tented step)**
   - Summary: whether "a report-head reset with no broker refuses" is reached depends on whether the CLI is wired before or after the tent env is set, and the card does not fix that order.
   - Detail: the refusal fires only when `c.runner` is nil or `!c.runner.Brokered()` (`reset.go:368`). Hub wiring builds and stores a runner (`wiring.go:221`). The current step wires first, then calls `t.Setenv` (`hostreset_test.go:298-308`). If `newCLIRig`'s hub wiring builds a brokered runner, or fails, under `tenting.InsideEnv`, the step reaches a different branch.
   - Fix: state that the step wires the rig's CLI before setting `tenting.InsideEnv` and `tenting.CodeStoreEnv`, as the current step does.
   - Evidence: `internal/webstercli/reset.go:358-370`; `internal/webstercli/hostreset_test.go:297-308`; `internal/shuttleengine/brokered.go:163-166`; `internal/webstercli/wiring.go:221,434-437`.

Tool calls:
1. `validate.go` `scopedValidate` and the batcher assignments in `wiring.go`: to check card 10's guard premise, which the manifest lacked.
2. `PlanReset`'s refusal sequence and `refuseBatchStart`/`refuseReportHeadBatch` in `reset.go`: to check card 2's guard order and the reed condition.
3. `refuseForeignBranch`, `resetCmd`'s `RunE`, `resetTented` and `pushResetRecords`: to check the reach of cards 9, 14 and 18.
4. `Runner.Brokered`, the runner assignments and the tented test step's start: to check how card 18's no-broker refusal is reached.
5. `Brokered`'s body, `setRunner` and the tail of the tented test step: the hop one beyond call 4.
6. The `setRunner` callers and the `tenting.Inside` use in `wiring.go`: to see whether hub wiring depends on the tent env.

I created no throwaway repository.
