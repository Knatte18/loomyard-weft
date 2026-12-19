```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I checked each pair of the record's decisions that act on the same state, and each criterion against the decisions it touches.

**Pairs checked**
- D2 × D5 (what a moved rule's deleted tests leave behind): **broken**. D2's criterion asks for a row for every case, and D5 deletes past-finding cases with no row.
- D2 × D4 (rows and flows over the same Bouncer escalation and settle behaviour): **broken**. Each behaviour is covered twice, and both tests are required.
- D2 × D4 × D6 (the red-first gate): **broken**. The same test is both moved to `tier0` rows and kept as a `tier1` table.
- D2 shape × Scope's "no change of behaviour" × the Review: D2 criterion (Bouncer settle path): **broken**.
- D2 (sheddriver) × D5 × D4 (`TestGoDriver_Settle`'s effect assertions): **broken**, partly.
- D2 ratchet edits × D1 parallel subagents × Notes' split of `shedadapters` across cards: held. Each card lowers the one entry, and the `bouncer.go` and `drive.go` lines are separate.
- D2 × `PATTERN-test-only-code` constraint (production calls the moved function): held.
- D2 "row builds own fact struct" × D5 "lower package's answer" deletion: held.
- D3 rig × D5 helper deletion: held.
- D4 shedengine `tier1` × D5 kept takeover names (three kept, two folded): held. All five sit in `takeoverrun_integration_test.go`.
- D4 shedverbs loop table × D5 kept process-tree cases and arming test: held.
- D4 waiter flow × D5 driver-beat case: held.
- D4 envelope table × D5 split between `step_test.go` and `steprecord_test.go`: held only loosely. D4 puts "its envelope assertions in `step_test.go`", but stdout prints the short envelope by default, and D5 keeps the short key sets in `steprecord_test.go`. I raise no finding on this.
- D4 tree-sitter gate flow × D6 tiers: held. `planglyph` is already used by `tier0` files such as `gates_test.go`.
- D6 × D7 (before and after cost figures that decide D6's criterion): **broken** for the fallback path.
- D6 CPU clause × D6 criterion: held. The gate enforces the CPU check and the criterion leaves it to the gate.
- D1 criterion (no more top-level tests) × D2 new table per moved function and D4 new flows: held as a bound the plan must respect. It does not contradict them.
- D7 counts × Constraints table method: held.
- D8 × D5 kept names in the pattern files: held.

**Findings**

1. **MEDIUM**, design. Location: `_lym/discussion/decision-record.md`, the D2 acceptance criterion and D5's delete list.
   - D2's criterion asks that each moved rule's table "rows hold the cases the deleted flow tests asserted".
   - D5 deletes a past-finding test outright unless it broke before with no kept catch, and its rationale cites the test-economy rule ("a case gets its own test only when it broke before or guards something critical").
   - For a flow-only rule whose test is a past-finding or narrow case, the two contradict: D2's criterion requires a row for it, and D5 and the rule say drop it.
   - The criterion asks per case, which the rule's "need not hold a row for every item" does not admit. That would keep most of the cut tests as rows.
   - Evidence: decision-record.md lines 196–197 against lines 113 and 132; loom-fragment-test-economy.md lines 18–22.
   - Fix: the D2 criterion asks for rows for the cases a row of that rule must keep, meaning the ones that broke before or guard something critical, plus enough rows to cover the rule's branches. It drops "the cases the deleted flow tests asserted".

2. **MEDIUM**, design. Location: decision-record.md, D2 × D4, `shedadapters`.
   - D2 moves the Bouncer's escalation, soft-cap, hard-cap, stalemate and settle/clear/re-entry rules into `tier0` rows.
   - D4 also asks for a Bouncer flow "through escalation to a settle".
   - Neither decision says which assertions the flow keeps (wiring and effects only) and which go to the rows. That leaves both tests covering the same outcome, against "no two tests cover the same behaviour".
   - Evidence: decision-record.md lines 51–52 and 79; loom-fragment-test-economy.md line 11.
   - Fix: D4 states that a flow asserts only the effects and records the rows cannot see, and never a decision a D2 row holds.

3. **MEDIUM**, consistency. Location: decision-record.md, D2 `loomshed` family × D4 `loomshed` `tier1` × D6.
   - D2 lists "the red-first verdict per label, record and exit code" as a family to move to a `tier0` table. That is the name of the existing `tier1` test `TestRedFirstGate_VerdictPerLabelRecordAndExitCode`.
   - D4 keeps "one table each for the clean gate and the red-first gate" at `tier1`.
   - D6 says a rule a `tier1` test proves that a row can hold moves to `tier0`.
   - The record never says which red-first cases stay at `tier1`, so the same verdicts are asked for at both tiers.
   - Evidence: decision-record.md lines 54, 86–87 and 139; internal/loomshed/redfirstgate_test.go:18–19.
   - Fix: D4's red-first `tier1` table holds only what needs real git (the hold and final-on-held-tree cases at lines 310 and 349). The per-label verdict goes to D2's row.

4. **MEDIUM**, design. Location: decision-record.md, D2's shape (fact struct in, decision out, caller keeps reads and effects) × Scope "no change of behaviour" × the Review: D2 criterion "only extracts the decision and calls it".
   - In `settleUndecided`, reads and effects are interleaved and the reads are lazy:
     - The `LiveRed` seam is called only on the auto-accept branch.
     - `recordAutoAccept` writes before `acceptRound`.
     - `blockingEscalationDetail` reads the ledger only when the window is open.
     - `softCapRule` reads the previous round's decision and ledger only when `round >= 2` and the decision is a continue, and escalates on each read error.
     - `escalateRecording` calls the `OnHalt` effect before the lazy `state()` read.
   - Filling one fact struct up front either changes which reads run and which errors escalate, or cannot be a single facts-in, decision-out call.
   - The criterion's "only extracts" then cannot hold together with D2's shape, and the record names no bound for that case.
   - Evidence: internal/shedadapters/bouncer.go:1426–1467, 1489–1541 and 1662–1697.
   - Fix: D2 states the rule for lazy or interleaved reads: a fact holds a read's result together with its error and is read only on the branch that read it before, or the decision is split into ordered stages. Where neither keeps the behaviour, the rule stays tested by its flow.

5. **MEDIUM**, design. Location: decision-record.md, D2 `sheddriver` × D5 × D4 `sheddriver` flow.
   - D2 turns each `TestGoDriver_Settle` case into a `decideDrive` row.
   - That test pins, per row, "the seams it calls in order, the settle records it appends, how the run ended and what a hand-back leaves on disk". These are effects a `decideDrive` row cannot assert.
   - Its no-group rows pin `PATTERN-shed-driver`'s "a nil group only removes rows".
   - D5 then deletes the narrow cases. D4's single loop flow covers one re-step, tackler, arbiter and hand-back path.
   - The settle-record writes and the no-group seam behaviour lose their test. Settle records are run state, which the test-economy rule counts as critical.
   - Evidence: internal/sheddriver/drive_test.go:67–69 and 263; decision-record.md lines 59–60 and 99; pattern/PATTERN-shed-driver.md lines 45–49.
   - Fix: D4's sheddriver flow table keeps a no-group row per optional group, plus the settle-record and hand-back on-disk assertions. D2 moves only the decision cases.

6. **LOW**, design. Location: decision-record.md, D7's fallback × the D6 criterion.
   - D6's pass is decided from D7's before figures.
   - D7's fallback for a package whose before call "left no such row" is to state "its newest `tier1` row instead".
   - Under `--slug test-cut-shed`, `package_costs` latest shows no rows before this run's calls (checked: every `latest` was null). The hub-wide row is the Constraints table's figure, "of unknown source".
   - A fallback package's D6 comparison therefore rests on a figure of unknown source, or on none.
   - Evidence: decision-record.md lines 150–152 and 176; the `lym gate report --slug test-cut-shed` output in context.
   - Fix: D7 makes the before call one the cache cannot answer, so every package leaves a row. Otherwise it names the fallback's source and how D6 judges against it.

Tool calls:
1. Grepped `internal/loomshed/redfirstgate_test.go` and `cleangate_integration_test.go` for test names and tiers. The manifest had the file names but not which red-first tests exist or their tier.

No throwaway repository was created.
