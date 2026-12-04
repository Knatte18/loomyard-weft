```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

**Findings**

1. **MEDIUM — D8 (held set) × D6 (per-note cadence).** D8 swaps "the prime at full" for "the note's cadence not `off`", but that cannot work with the current memory.
   - The held-set rules hang on one `FullSince`/`FullLeft` pair per dobby, and `TriageTick.Level` records only the prime's level.
   - Cadence now differs from note to note over each note's chain. One dobby-wide since/left pair cannot say when a particular note's cadence left `off`.
   - So the "filed while its cadence stood at `off`" rule has no state to read.
   - Evidence: `advanceTriage` in `triage.go` reads `reading.Level` (the prime's) and the single `memory.FullSince`/`FullLeft`.

2. **MEDIUM — D8 triggers × the held set.** The triggers count "unlisted covered notes" without excluding held ones.
   - A held note is never listed, so it stays unlisted for good.
   - Once it is older than its batch minutes, or helps reach the count, it fires a line on every tick.
   - Each such line lists nothing new, and the trigger never clears.
   - Today's `postTriage` avoids this: it skips `memory.Held` before it computes `fresh`. The triggers need "unlisted and outside the held set".

3. **MEDIUM — D4 × D3.** D4 sends Go sites to the table for verdicts, but D3 has no row for several of them:
   - `ApplyAutonomy`'s forced discussion interview off (D3 has a raddle-proposal row, but no row for the discussion interview);
   - the intake gate;
   - severe posts and chases to Slack;
   - the pawl await's `Autonomous`;
   - the Slack operator-marker filter.

   Either D3 gains these rows or D4 narrows to the actions D3 lists. Otherwise "ask the table, never compare a level" cannot be followed at those sites.

4. **MEDIUM — D5 × D3.** D5 drops the role text's severe-class lists as things "the table now states", but D3 does not state all of them.
   - The orch-classified severe classes have no stop class or action row: "no settling action", "a run that cannot finish within its decision record", and the `full`-only narrowing.
   - The scope-change and cancel rows cover only part of what those lists say.
   - So the removal loses rules the table does not carry.

5. **LOW — D7 × D8 versus today's intake trigger.** Today a triage line goes right after an intake conclusion: `LineOwed` is set by the conclusion, or by a listing that started no agent.
   - D8's triggers drop that path, and D7 takes triage out of the intake wiring.
   - At `full` with `batch`, notes the intake agent files now wait up to `triage_batch_min`.
   - Neither D7 nor D8 says this is intended.

6. **LOW — D6 × D7.** D6 says `beam.triage_wait_h` "stays the prime's alone", while D7 runs triage in every beam's dobby.
   - A beam's dobby on a machine without the prime's worktree reads the prime's value only if that worktree is on its machine. The per-task lookup passes over an absent worktree, and `triage_wait_h` is not a per-task key either.
   - The record does not say which value a beam's dobby reads.

7. **LOW — D10 × D3.** The glossary line says that at `halts` "the operator still makes and releases tasks". D3 lets the orch promote a motif run's Sketch to its raddle run at `halts`, which is a promotion to a task.

8. **LOW — the "no doc names `true`" criterion × D2.** The review criterion bars any doc from naming `true` as a level. D2's refusal way forward, the template comment or the migration note may need to say that `true` became `halts`. The criterion should exempt the description of the migration.

**Pairs checked**
- D1×D2 (names and migration): held.
- D1×D5 (names in the rendered text): held.
- D2×D6 (`run_settings` rename beside the new keys): held.
- D2 alias reader × the dobby state's `TriageTick.Level`: held.
- D3×D4: broken (finding 3).
- D3×D5: broken (finding 4).
- D3×D9 (verdict picks the line's ask): held.
- D3 × PATTERN-landing: held.
- D3×D10: broken (finding 7).
- D6×D7: broken (finding 6).
- D6×D8: broken (finding 1).
- D7×D8: broken (finding 5).
- D8 × held set: broken (finding 2).
- D8×D9 (mixed line): held.
- D9 × Auto-mode lines below `full`: held.
- The D4 acceptance criterion on budget at `halts` × D3: held.
- The doc review criterion × D2: broken (finding 8).

**Tool calls:** none.
