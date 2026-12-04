```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens on the decision record and support log. I attacked each claim and bound and looked for a concrete counterexample.

**Findings**

1. **MEDIUM — D8 (when a line goes).** A held note keeps sending lines forever.
   - Counterexample: a note with cadence `immediate` is filed across a gap past the bound, so it goes into the held set. It is never listed, so it stays "unlisted" on every tick, and every tick meets D8's first trigger. Each tick then posts a line that lists none of the new notes.
   - The count trigger has the same flaw: held notes count toward "the unlisted covered notes number at least…".
   - Evidence: today's `postTriage` builds `fresh` only from notes outside `Held`, and needs `owed &amp;&amp; len(fresh) &gt; 0`. D8 says "unlisted" and never leaves out the held set.
   - Fix: count and trigger only on covered notes outside the held set that are not yet seen.

2. **MEDIUM — D6 with D7.** "beam.triage_wait_h … stays the prime's alone" no longer holds once every dobby triages.
   - Today `postTriage` takes `cfg.TriageWaitH` from the running dobby's own beam config (`intake.go:102`, `config.go:156`). That value is "the prime's" only because only the prime's dobby triages.
   - Under D7, a beam's dobby reads its own beam.yaml stacked over the hub default. A beam that sets the key gets its own due age, which contradicts the claim.
   - Reading the prime's file instead fails when the prime's worktree is not on the beam's owner machine.
   - Fix: say which value a beam's dobby reads, either its own, or make the key per-task over the note's chain.

3. **MEDIUM — D3, the "file a raddle proposal with no split perch" row.** The `off` cell "operator" is false today.
   - `loomengine.ApplyAutonomy` forces `auto_approve` on only when the level is `On()`. Below that, the layered `loom.raddle.auto_approve` decides, and a hub may set it `true`.
   - Counterexample: at `off`, a hub with `auto_approve: true` has lym file the proposal with no operator.
   - This breaks the claim that "the verdicts are today's … branches", and D4 cannot route this branch through a table cell that says operator.
   - Fix: make the `off` cell "the layered loom.raddle.auto_approve", or decide that `off` now overrides it, and say so.

4. **MEDIUM — D4.** The record does not say what level a branch asks the table with when the level does not read.
   - The two existing reads fail closed in opposite directions:
     - The Bouncer's reader counts an unreadable level as **full** (`loomcli/wiring.go`: "a level that does not read counts as full: the bound fails closed").
     - `hubgeom.Autonomy` counts any failure as **off**.
   - Moving every branch onto the table with one parse path could flip the Bouncer's fail-closed bound to `off`, where the table's accept verdicts no longer hold it back.
   - Fix: state the fail-safe level per action, or keep each site's choice of level explicit.

5. **MEDIUM — D9 / D5.** At `off` the orch gets a triage line but has no instructions for it.
   - The Triage section lives in `role-autonomy.md`, and that file's own gate says to read it only "while your own autonomy is on". `orch-role.md` never mentions triage (grep is empty).
   - Under the new `batch` default, an orch at `off` receives `[dobby triage]` lines asking for proposals, with no rule for handling them.
   - Fix: put the triage how-to where an orch reads it at every level, or change the read gate.

6. **MEDIUM — D2.** The alias reader covers Go code only; the orch's prose does not map the old names.
   - Halt notices are read by the orch from its prose: "A notice reading `false` is relayed…", and today "`unattended` … is settled as `full`".
   - After the rename, notices already queued or stamped `true` or `false` reach an orch whose rewritten role names only `off`, `halts` and `full`.
   - The Review criterion asks the role to name the new levels, and does not ask it to keep the old-name mapping.
   - Fix: require the "Whose value applies" paragraph to read `true` as `halts`, `false` as `off` and `unattended` as `full`.

7. **LOW — D7 upgrade path.** Bug notes under a beam that the prime's dobby already listed drop out of the due listing for good.
   - The beam's dobby starts with no triage memory. Its first triage holds every covered note ("at the first triage it takes every bug note"), and a held note "never comes due".
   - A note the prime listed as new but not yet as due is never listed due again. The orch's own sweep each turn still takes such notes at `full`; below `full` no sweep takes them.
   - Fix: say this is accepted, or seed the beam's memory.

8. **LOW — D8.** The `immediate` latency bound "at most its idle ceiling" does not cover the cases where no triage runs at all:
   - the dobby is under an adopt hold (the intake and triage step is skipped);
   - the beam's dobby is down (`lym beam start` not run);
   - a note's beam worktree is on another machine whose dobby is not running.

   The bound holds only while the beam's dobby runs and no adopt hold stands. The record should state that condition.

**Claims attacked**
- D1, single declaration in stopclass, with beamsetting and dobbyengine taking it from there: held, since stopclass imports only stdlib and beamsetting can import it.
- D2, the walk renames once and the second walk changes nothing: held, by the unattended precedent.
- D2, the bound that no layer takes an old name: held. An older build on another machine reading `halts` falls back to off, which fails safe; the record already covers this as an open risk.
- D2, the alias covers stamped notices: broken for the prose path (finding 6).
- D3, the verdicts match today: broken on the raddle row (finding 3). The other rows were spot-checked against role-autonomy.md and the subagents' notes and held.
- D3, the table is closed and a test fails on a missing cell: held.
- D4, every branch asks the table: broken on the unread-level fallback (finding 4).
- D5, the render placeholder: held. The role file's "carries no markers" comment will need editing, which is plan-level work.
- D6, triage_wait_h stays the prime's: broken (finding 2).
- D6, the hub default file takes no per-task key: held through TaskKeys and DefaultDenied.
- D7, each dobby posts to its own orch: held.
- D8, the trigger rules: broken (finding 1). The `immediate` bound: partial (finding 8). The held-set generalisation: upgrade gap (finding 7).
- D9, a line asks per level: broken at `off` (finding 5).
- Constraint on daemon wakeups, no new wait: held, since triage rides the existing tick.

**Tool calls**
- Grepped dobbyengine for TriageWaitH, `On()`, the triage call sites and the adopt gating. My context lacked how triage_wait_h is read and which level `On()` covers.
- Read `loomcli/wiring.go` around FullAutonomy and grepped `orch-role.md` for triage. My context lacked the Bouncer's fallback for an unread level and whether the orch role mentions triage outside role-autonomy.
