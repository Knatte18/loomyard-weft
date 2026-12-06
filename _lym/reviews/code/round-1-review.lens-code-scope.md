```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens — trace each change in the diff to a goal point of the board entry.

**Decisions** (from the board entry under `## Goal`; the record has no `Added after Discussion` entries):
- G1: a cancelled run holds no run place, whether or not its pair is kept.
- G2: a cancelled run is not listed as running.
- G3: the dobby owes a cancelled run no pass.

**Per change:**
- C1, `runStateCancelled` and `drivenNoFurther` (`internal/dobbyengine/passes.go:24-26`, `:134-138`): the shared predicate behind G1, G2 and G3. Traced.
- C2, the `drivePasses` filter now uses `drivenNoFurther` (`passes.go:256-259`). The run is dropped from `d.runs`, so it gets no pass and its owed full pass leaves the state record (G3). It also leaves the scheduler's `runsInFlight`/`slotsTaken` count (G1). Traced.
- C3, the `heartbeat` skip (`passes.go:452`): the dobby's heartbeat line no longer names the run as driven (G2). Traced.
- C4, `runGoing` (`starts.go:314-320`): the fast lane no longer reads a cancelled run as a run going (G2). Traced.
- C5, `countsAhead` (`starts.go:609-611`): the plan-ahead bound under `beam.max_runs` no longer counts it (G1). Traced.
- C6, `BuildView` (`view.go:166-177`): the `slotRuns` filter frees the place in the view (G1), and the `runs` filter takes the run out of `lym beam status`'s run list (G2). The kept-pair collection moved ahead of the filter; that move is forced by the filter, so the kept-pair line still shows. Traced, with one forced edit.
- C7, `HubSlots` (`internal/battencli/dobbyreads.go:172`): another dobby's `beam.hub_max_runs` count leaves the run out (G1). Traced.
- C8, doc comments in `doc.go`, `view.go:26` and `:144-145`, `passes.go:238`, `starts.go:313` and `:609`, and `dobbyreads.go:132`: forced by C2–C7, which made them stale.
- C9, tests (the `starts_test.go` case, the `view_test.go` row, the `hubslots_integration_test.go` row): forced by C2, C6 and C7.

**Per decision:**
- G1: C2, C5, C6 and C7.
- G2: C3, C4 and C6.
- G3: C2.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Tool calls: none; the inherited context held everything this lens needed. No throwaway repository was created.
