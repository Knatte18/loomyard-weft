```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens over da9e70785. For each change, I traced everything that reads, asserts or describes it.

**Per change, the set found and whether it is covered**

1. **Bouncer re-bounce reason text** (`internal/shedadapters/bouncer.go:571,575`).
   - The one test that asserts it, `bouncer_seed_test.go:406`, is updated. Covered.
   - Nothing else in `internal/`, `contracts/`, `plugins/` or `docs/` holds the old text. Covered.

2. **Old test name `TestStep_StuckReasonIgnoredWhenBouncing`**, renamed in `step_test.go`.
   - It still appears in `docs/benchmarks/test-redundancy.md:2557` and in TSV/JSON data under `docs/research/speed/...`.
   - These are measurement reports, which the prose rule exempts. No finding.

3. **`HistoryEntry.Reason` now set on Stuck entries routed by OnStuck** (`run.go:449-451`, `status.go:126`).
   - The field's doc comment is updated. Covered.
   - `internal/shedengine/doc.go:19-20` is updated. Covered.
   - Readers of history entries (`samplerengine/record.go`, `reportengine`, `loomcli/checklist.go`, `sheddriver/stopcount.go`, the `loomcli/halt.go` rows, `haltnote`) branch on `RoutedTo` or `Outcome`, never on `Reason`. Covered.
   - The tolerant-records rule holds: the field is `omitempty` and decodes as empty from older files. Covered.
   - **The status-file contract, `contracts/specs/loom-status-spec.md:68-76`, is not updated.** It lists each optional key a history entry carries per kind (`routed_to`, `reroute_capped`, `stuck_cause`, `block`) and still names no `reason` key on a routed Stuck entry. See F1.

4. **Budget-halt error format**: a `; &lt;producer&gt; routed here stuck: &lt;reason&gt;` clause now sits between the row and the way forward (`run.go:442`).
   - The `ReasonBounceBudgetExhausted` doc comment is updated. Covered.
   - Every reader matches by prefix: `sheddriver/driverules.go:416`, `arbiterstop.go:222`, `loomengine/anomaly.go:113`. `landingshed.EscalateHalt` reads only Parent-Align and Finalize. Covered.
   - The halt note takes its reason from `res.Reason` or the status error (`loomcli/halt.go:137,168`), so it carries the clause. Covered.
   - Test: `TestRun_BudgetHaltNamesTheStuckThatRoutedThere` is the only exact-text assertion. Covered.
   - **`loom-status-spec.md:54-55` still describes the `error` as `"bounce budget exhausted"` followed by the resume clause, with no cause clause.** See F1.

5. **`StepResult.Reason` is non-empty on a routed Stuck that leaves the run running** (`run.go:459-461`).
   - Its doc comment is updated (`run.go:125`). Covered.
   - The step log line (`shedverbs/step.go:426`) and `StepEnvelope` `"reason"` (`step.go:137`, documented as `res.Reason`) pass it through. Covered.
   - `shedverbs/loop.go:452-455` reads `"reason"` only once `continue` is false, so a running step never becomes a stop reason. Covered.
   - `sheddriver/driverules.go:118-120` (`parseDriveStop`) reads only loop stop envelopes. Covered.
   - Line 294 (`FrictionNote: stop.Reason == ""`) is the paused arm only. Covered.
   - The `loomcli/halt.go:163` AfterStep hook writes a note only for `StateBlocked` or `StateDone`. Covered.
   - The `routedState` doc comment ("the running reason is empty", `run.go:859`) still describes `routedState` itself, which is unchanged. Covered.

6. **Repository rules, declared PATTERN changes, commit message.**
   - The directive declares no PATTERN changes. Nothing to land.
   - The commit has a `Root-Cause:` trailer and no `Pattern-Departure:` or `Loosened-Check:` trailer.
   - The renamed test's old assertion was "running, empty reason". The diff changes it to the new behaviour the record asks for. This is not a loosening, because the persisted-error assertion is kept.
   - No stencil changed.

**Findings**

- **F1**
  - severity: LOW
  - class: consistency
  - location: `contracts/specs/loom-status-spec.md:54-55,68-76`
  - summary: The status-file spec does not cover the two new persisted shapes.
    - The `history` comment lists every optional key per entry kind but has none for the `reason` a routed Stuck entry now carries.
    - The `error` comment describes the bounce-budget halt as the prefix plus the resume clause, without the new `; &lt;producer&gt; routed here stuck: &lt;reason&gt;` clause.
    - Readers of the contract learn neither. Pre-existing gap: the skipped entry's `reason` is not listed there either.
  - evidence:
    - `contracts/specs/loom-status-spec.md:53-55,70-75`, read in this lens.
    - `internal/shedengine/run.go:442,449-451` and `internal/shedengine/status.go:126-129`, as changed by the diff.
  - fix: Add two lines to the spec.
    - Under `history`: a Stuck entry whose `on_stuck` edge bounced the run carries `"reason"`, the producer's one-line reason, omitted when it named none.
    - Under `error`: the bounce-budget halt names, before its resume clause, the producer and reason of the Stuck that last routed the run to the halted row.

Outside my lens, one sentence: `foldsInto` (`run.go:804-818`) does not compare `Reason`, so a folded exempt routed Stuck keeps the older entry's reason. That belongs to the correctness lens.

No throwaway repositories created.

**Tool calls**
1. Searched for the old bouncer text, the budget-halt literal and the old test name across the repo and the `_bolt` specs: not in context.
2. Searched docs, specs and tests for the history `reason`, the running-step reason and empty-reason assertions: not in context.
3. Searched `docs/`, stencils and `_bolt` specs for status-format docs and envelope `reason` prose: no hits, so I located the repo layout.
4. Searched `contracts/`, `plugins/` and `docs/` for status-format and budget-halt texts, plus "already seeded": the contracts directory was not in context.
5. Grepped `loom-status-spec.md` for the reason, history and budget lines: needed the spec's wording.
6. Read `loom-status-spec.md:45-79`: the schema block, to confirm the per-key history listing.
