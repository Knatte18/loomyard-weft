```yaml
lens: interactions
outcome: reported
```

Task: interactions lens over the decision record's decision pairs, from inherited context.

**Pairs checked**
- D9's body, the D2 `triage-agent` row, D1's triage scope sentence, `lym-settle`'s "(D9)", the Constraints, Auto-mode, Open risks, acceptance criteria and Notes, read against the added entry "F10 (1): D9's triage agent is out of scope". Broken.
- The added entries "D5 and D6 stand…" and "The parent's directions frame the design" against Open risks bullets 1 and 2. Broken.
- D1's batching against D2's `orch-wake` row, with the event site's level and the flushing dobby's level differing. Broken.
- D3's closing verbs against the D2/stopclass rows `resume` and `accept-clean`, which are `orch` at `full`. Broken. D3's hand-on list names only `held` and `operator`.
- D3 against D4 at a `hard-cap` escalation with a grant: the arbiter continues below the raised cap, using `--in-scope` for decision findings, and the Constraint widens the cause check. Held.
- D4's grant against the driver's AwaitsOperator fact and the `operator-step` stop at the raised cap. Held: D4 names both readers, and the grant persists across a restart.
- The D4/D5 acceptance bullet against D4's actors. Broken: the driver-rule test is asked to show "the circling continue at the old cap passes", but no driver rule runs the circling verb.
- D5's re-run against ClassLanding's third-halt count and lym bound 0. Held: the re-run is taken before the class settle, and halts still count at the row.
- D5 against Scope's "Retrying a landing halt when the parent lock frees" being out of scope. Held.
- D1's `lym-settle` class against the events of D3, D4 and D5. Held: each has a run slug, so the flush scopes it by the run's parent beam.
- D1's `delivery` field against D8's digest counts. Held.
- D1's flush hub event against D8. Held, though D8 does not use the flush's id list.
- D1's new keys against the `set-triage-keys` row, which is `operator` at `full`. Held.
- D6 and D7 against D9's seating table. Held.
- The Constraint `--in-scope` against D3's below-cap in-scope rulings. Held: the bound is left to the stencil and the review.

**Findings**

1. **BLOCKING, consistency.** Location: `_lym/discussion/decision-record.md:221` (D9), with knock-on lines 41, 68, 97, 229, 233-253, 255-258, 294-297, 309, 313-315, 321, 325-328, 352-356, 364-365, 370.
   - The parent's added entry "F10 (1): D9's triage agent is out of scope" (decision-record.md:277-279) says this task builds no triage agent, no board guard, no `triage-agent` row and no glossary lines, and keeps only D9's seating table. The record still prescribes all of them.
   - Places that still prescribe the triage agent:
     - D2's `triage-agent` row (:97).
     - D9's start, record, guard and glossary paragraphs (:233-258).
     - D1's sentence on events the triage agent records (:68).
     - `lym-settle` naming D9 (:41).
     - The seating table's triage row (:229).
     - The Constraints on shuttle-provider-seam, reed-panes, dobby-runs and stencil-ownership (:294-297).
     - The D9 Auto-mode line (:309).
     - Open risks bullets 1 and 5 (:313-315, :321).
     - D1's acceptance criterion with its "one triage fold outcome" (:326).
     - Both D9 acceptance bullets (:352-356).
     - The D9 Review bullets (:364-365).
     - The intake-agent Note (:370).
   - Consequence: Plan-Write would build what the parent excluded.
   - Evidence: decision-record.md:277-279 against the lines above.

2. **MEDIUM, consistency.** Location: `_lym/discussion/decision-record.md:313-317` (Open risks bullets 1 and 2).
   - Both bullets ask the parent questions that added entries now answer: "The parent's directions frame the design" and "D5 and D6 stand in place of entry rules 3 and 4", which also says the writer drops the bullet.
   - The rubric's decision-class rule makes such a line a consistency finding whose fix drops it.
   - Evidence: decision-record.md:265-275.

3. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md:47-49, 61-64` (D1 against D2's `orch-wake`).
   - The event site decides `batched` from the `orch-wake` row at the run's level. Only "the dobby of a worktree whose level is `full`" holds a flush.
   - A task can set `beam.autonomy: full` in its `run_settings` (the `set-autonomy` row text, stopclass/actions.go:216-218) under a parent dobby at `halts`. Its landing and `lym-settle` events are then stamped `batched`, and no flush ever reports them. This breaks D1's bound "delays … by at most one interval".
   - The record also does not say which worktree's `beam.orch_wake_batched` a driver or arbiter site in a task worktree reads: its own `beam.yaml` or the flushing dobby's.
   - Evidence: decision-record.md:47-49, 61; stopclass/actions.go:216-218.

4. **MEDIUM, consistency.** Location: `_lym/discussion/decision-record.md:118-127` (D3 against D2 and stopclass).
   - D3 has the arbiter, a lym agent, run `circling continue`/`accept` and resume at `full`. The settlement table gives `resume` ("rule a circling stop") and `accept-clean` the verdict `orch` at `full`.
   - D3's hand-on list covers only a closing verb whose row answers `held` or `operator`. So the record has lym take actions whose rows say `orch`, while PATTERN-autonomy-table and the Constraint at :285 have every site obey its row.
   - Fix: state that the `arbiter-ruling` row's `lym` verdict governs the closing verb for these rulings, or change those rows.
   - Evidence: stopclass/actions.go:132-147; decision-record.md:125-127, 285.

5. **LOW, consistency.** Location: `_lym/discussion/decision-record.md:342-344` (the D4 and D5 acceptance bullet).
   - The driver-rule test is asked to cover "the circling continue at the old cap passes". The round-1 F6 fixer moved that check off the driver-rule test because that test runs neither the arbiter nor the circling verb. The check now sits in the D3 and D4 bullets (:338-341).
   - Fix: drop the clause from the driver-rule bullet.
   - Evidence: round-1 F6 fixer reason; driverules.go:280-340, where no rule records a circling decision.

Tool calls: none. No throwaway repositories created.
