```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I checked pairs of decisions that act on the same state, then checked each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 × D5 (exemption must be above the default / droppable when measured at or under the default): held. The two thresholds line up.
- D1 × D6 (`Guard` keys, hub layer only / orch seeds the hub layer): held.
- D2 × D3 (a cached package carries no measurement / the re-run runs with the cache off): held. Only an uncached package can be over its budget.
- D2 × D3 (a narrowed run is checked as measured / the re-run narrows targets to the package): broken, LOW. It is not settled whether the re-run keeps the first run's test selection.
- D3 × D3 (every over-budget package is re-run / only a touched package fails): broken, MEDIUM. Untouched packages are re-run for nothing.
- D3 × D4 (re-run / finding names both times and slowest tests): broken, LOW. The record does not say which measurement the slowest-test list comes from.
- D3 × D4 (re-run inside the gate call / gate run record): broken, MEDIUM. The record does not say whether the re-run writes its own `RunRecord`.
- D4 × the existing fixer and Finalize paths (a budget-only failure never reaches a cold fixer): broken, MEDIUM. The record names no handler for a row whose gate has no calling agent.
- D3 × D5 (lower of two measurements / droppable notice): held. A re-run only happens above the ceiling.
- D3 × D6 (touched packages fail / seeded ceilings): held. The open risk on the fabric tasks covers it.
- Constraint `PATTERN-gate-slot` × D3 (the re-run is routed farm or local): held, with a LOW doubt. If the first run went to the farm and the re-run falls back to local, the call may need local slots it was not holding.

**Findings**

1. **MEDIUM — D3.** Every over-budget package gets a re-run, but only a touched one can fail.
   An untouched package over its budget gets a full re-run on every call and can only ever produce a notice. The likely case is `internal/fabricengine` at Finalize before D6 seeds it, or above its ceiling. That adds up to about 150 s per Finalize, against the `gate-time-down` aim.
   Fix: decide the touched set first, and re-run only touched over-budget packages. An untouched package gets its notice from the first measurement.
   One exception: D5's droppable check never needs a re-run, since it only fires at or under the default.

2. **MEDIUM — D4.** "Never to a cold gate fixer" covers only the card fixer, but other sites also spawn cold fixers through `gatefixer` on a failed gate.
   Those sites are the Finalize gate, the row gates (`code-burler-fix`, `harden-burler-fix`) and `webster-fix`. Finalize also reruns failed tests once before spawning a fixer (commit dea070600).
   At Finalize there is no "agent that called the gate", so a budget-only failure there has no settled destination: it could halt, go to a fixer, or be ignored.
   The acceptance bullet for D4 tests only the card fixer, so the other paths stay unpinned.
   Fix: name the destination per site kind, an agent's own call versus a row's gate (Finalize, the row verify gates). Widen the criterion to the shared fixer decision rather than `cardfixer`.

3. **MEDIUM — D3 × D2/D5.** The record does not say whether the re-run writes a gate run record of its own.
   If it does, a narrowed, green tier-N record for the tree lands in the record window:
   - `lym gate report` counts it as an extra `tier_runs`.
   - Carry logic could treat a green tier record as carryable over an unchanged tree, though it covered only the re-run packages.
   - D5 reads "an `all`-scope gate" from records, and a narrowed re-run record must not count as one.

   Fix: state that the re-run's measurements are folded into the calling tier run's single record, and that the re-run writes no record of its own.

4. **LOW — D2 × D3.** Selection of the re-run.
   D2 accepts a narrowed first measurement, but D3 says only "targets narrowed to the over-budget packages". It does not say whether the call's test filter, watch skips and covered tiers carry over.
   If the re-run runs the package whole, the two measurements cover different test sets, and "the lower of two" mixes them.
   Fix: state that the re-run repeats the first run's selection for those packages.

5. **LOW — D4 × D3.** The record does not say which run's per-test times make up the slowest-test list.
   Fix: take them from the measurement whose time counts, the lower one, so the list explains the reported figure.

6. **LOW — D3 bound.** "Bounded by the tier's timeout" is ambiguous: it does not say whether the re-run shares the first run's `timeout_min` or gets its own.
   If they share it, a slow first run can leave the re-run no time. A killed re-run must then count as what? The record does not say: no measurement, so the first time stands, or a failure.
   Fix: state the timeout and the killed-re-run outcome.

**Acceptance criteria checked against decisions**
- The tier1 D1–D4 criterion: held. It does not exercise the re-run record question from finding 3.
- The tier0 D3 judgment criterion: held.
- The D1 load criterion: held.
- The D5 criterion: held.
- The D4 criterion: too narrow, see finding 2.
- The D6 review criterion: held.
- The `PATTERN-test-speed` review criterion: held.

I made no further tool calls.
