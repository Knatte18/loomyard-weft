```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry and checked whether every goal point was built.

**Decisions.** The answer key is the decision record alone. Its `## Goal` is the board entry, and its "Delivers" and "Exports" lines give these goal points. The record has no `Added after Discussion` entries.
- G1: a shuttle lookup of a run's live strands by run and role, using agentname parsing and `loomengine.ArbiterRole`, wired as a dobby seam in `internal/beamcli/dobbydeps.go`.
- G2: an arbiter attempt reader (envelope, `strand_guid`, deadline) for the pair's arbiter directory and for the batten run's own.
- G3: the arbiter stall opens after `driverStartGrace` of awake time and is chased at once.
- G4: the unsettled-halt stall for an unstamped halt is chased after `beam.halt_chase_min`.
- G5: the chase and the severe post read batten-status blocked, failed or awaiting runs from the prime's stop record and driver lock, the way `childHalt` reads the pair's.
- G6 (part of D1): the two kinds' stall records live in the dobby state record and run under both `true` and `full`.
- G7 (part of D9): the two kinds' chase lines, their awake-time intervals, and their severe post under `full` one `beam.halt_chase_min` interval after the chase.
- G8: the tier0 tests the D4 and D5 criteria name.
- G9 (Exports): the live-strand lookup, the arbiter attempt reader and the batten-run halt view.

**Per change → goal point:**
- C1. `internal/shuttleengine/livestrands.go` `LiveStrandsOf` and its test → G1, G9 (test → G8 in spirit).
- C2. `internal/battencli/dobbynotice.go`:
  - `ArbiterStrandLive` → G1, G9.
  - `ArbiterAttempts` and `stopLocation` → G2, G9.
  - `BattenRunHalt` and the `childHalt`→`recordedHalt` generalisation → G5, G9.
  - `ChildDriverLocked` → G3 and G4, which need the run's driver lock read.
  - The file-header lines → forced by these additions.
- C3. `internal/beamcli/dobbydeps.go`, the new `Arbiters`, `ArbiterLive`, `ChildDriverLock` and `BattenHalt` seams → G1 wiring, G2, G5.
- C4. `internal/dobbyengine/stopstall.go`:
  - `orphanedAttempt`, `settlingLive` and the arbiter branch of `readStopStall` → G3.
  - The unsettled branch of `readStopStall` → G4.
  - `readSevereStop` and `haltedState` → G5.
  - `stallElapsed` and `chaseDue` → G3, G4, G7.
- C5. `internal/dobbyengine/severe.go`:
  - The new stall kinds, the `SevereDeps` fields and the `StallState` docs → G6.
  - The `severeHalts` `battenHalted` widening → G5.
  - `readRunStall` ordering → G3, G4.
  - The `chaseStall` awake-time and grace changes → G3, G7.
  - The `chaseLine` and `stallPostLine` cases → G7.
- C6. `internal/dobbyengine/doc.go` → forced by C4 and C5.
- C7. `internal/dobbyengine/severe_test.go` `TestSevereHalts_ArbiterStall` and `TestSevereHalts_UnsettledHalt`, with the new harness seams → G8.
- C8. Commit `67e57a5f6`, which only re-breaks comment lines in the files above → forced; it changes no behaviour.

**Per goal point → changes:**
- G1: C1, C2, C3.
- G2: C2, C3.
- G3: C2, C4, C5.
- G4: C4, C5.
- G5: C2, C3, C4, C5.
- G6: C5. The `level.On()` gate covers both `true` and `full`.
- G7: C4, C5.
- G8: C1 test, C7.
- G9: C1, C2.

Every goal point is built and every change traces to one. The declared-wait readers and D9's precedence between severe and slow kinds are left out on purpose: the entry's "Delivers" line assigns the readers to chase-idle-gate-overrun, and it limits this part's D9 work to the chase line, the intervals and the severe post.

**Findings:**
1. NIT, scope.
   - Location: `internal/dobbyengine/severe.go` `chaseLine` (diff 003, lines 335–346).
   - Summary: the unsettled-halt chase line also gets the "a parent decision was recorded after the halt … run `lym loom resume`" suffix, which no goal point or D5/D9 text asks for.
   - Evidence: diff 003 lines 319–320 (the changed doc comment) and 335–346.
   - Rationale: the clause is plausibly a sensible extension of the halt chase. Its trace to the answer key rests only on the unseen "first action bullet's text" of D9, so it may be unrequested scope.

I made no tool calls and created no throwaway repositories.
