```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism on one concrete case. My tool calls were read-only, and I created no throwaway repository.

**The walk, one line per decision**

- **D1:** a click on the toggle at `halts` steps to `full` and writes `full`, and the view maps it to `auto full`. Purpose met.
- **D2:** a board entry's `run_settings` holding `autonomy: true` is rewritten to `halts` by the walk, and a stamped notice `autonomy: true` reads `halts` through the alias reader. Purpose met.
- **D3/D4:** a circling `accept` over an open BLOCKING finding, run at `off`, `halts` and `full`. Purpose not met; see finding 1.
- **D5:** `RenderRoleFile` fills the placeholder and the overview block is compared with the renderer's output. Purpose met.
- **D6:** a note under beam B whose chain sets `triage_types: [bug, enhancement]`, read through the per-task lookup. Purpose not met; see finding 2.
- **D7:** beam B's dobby, with B's orch not live, posting a line for B's note. Purpose met only if the new Post seam does not walk up the beam chain; see finding 4.
- **D8:** under `batch`, note A is listed at 60 minutes, then reaches `triage_wait_h` with no other fresh note. Purpose not met; see finding 3.
- **D8 held rule:** note N is filed on another machine and reaches the beam dobby's board after a tick that started after N's `Created`. N is held forever; see finding 5.
- **D9:** one tick with N1 at `halts` and N2 at `full` posts two lines, each stamped and asking for proposals or release by the table's verdict. Purpose met.
- **D10:** glossary lines only. Purpose met.

**Findings**

1. **BLOCKING, design.** Location: D3 table rows "accept a review round over an open BLOCKING finding or a red gate" and "past its spent budget", with D4 and its acceptance criterion.
   - Summary: one verdict, `operator`, must produce two different behaviours in Go, so a site that only asks the table cannot do what the D4 criterion asks.
   - Walk: the circling verb asks the table and gets `operator` at both `off` and `full`. Today it allows the accept at `off`, where the operator runs it, and refuses it at `full`. The criterion keeps that refusal at `full`.
   - To tell the two apart, the site must compare the level itself, which D4 forbids. The difference lives only in D3's prose: "An `operator` cell at `full` is no ask".
   - `arbiterstop.RuleBudget` reads the same `operator` cell as "closed" at both levels, so one row means two different things at two sites.
   - Evidence: `internal/loomcli/circling.go:155` refuses only at `AutonomyFull`; `internal/arbiterstop/budget.go:47`; decision-record.md:65-66, 88, 96 and 214.

2. **MEDIUM, design.** Location: D6, beam.triage_types.
   - Summary: D6's rationale says the keys are scalar, but `triage_types` is a list, and the per-task lookup returns one string.
   - Walk: the chain lookup hands back `value string`. D6 needs a list of type labels from it, and the record names no list reader or encoding.
   - Evidence: `internal/dobbyengine/tasksetting.go:286` (`LookupWithSource` returns `value string`); decision-record.md:116 and 126; support-log.md:62.

3. **MEDIUM, design.** Location: D8 trigger list.
   - Summary: a note coming due at `triage_wait_h` no longer sends a line on its own.
   - Walk: under `batch`, note A is listed at 60 minutes and so leaves the fresh set. At `triage_wait_h` none of D8's four triggers holds, because each needs a fresh note. No line marks A due until some other note triggers one.
   - Today, `postTriage` posts on a probe tick whenever a listed note is due. D8's "keeps today's rule" covers how a note is marked due, not when a line goes, and the trigger list reads as closed.
   - The orch's `full` sweep relies on every note it does not hold being listed due by that age.
   - Evidence: `internal/dobbyengine/triage.go:198-199`; `contracts/orchrole/role-autonomy.md:182-185`; decision-record.md:141-148.

4. **LOW, design.** Location: D7, "posts its lines to its own worktree's orch".
   - Summary: today's Post seam walks up the beam chain to the nearest live orch, so a beam whose orch is down would hand its notes to the prime's orch.
   - That is the very case D7's rationale forbids: an orch asked to act on a board it may not write. D7 does not say the new seam must post to its own orch alone and retry while that orch is down.
   - Evidence: `internal/beamcli/dobbyintake.go:61-62`; `internal/orchcli/notify.go:68-69` (`nearestOrchStrand` walk).

5. **MEDIUM, design.** Location: D8 held rule 3 together with D7.
   - Summary: a note that reaches the beam dobby's board only after a fetch is held forever and never triaged.
   - Walk: the rule holds a note "created before the last recorded tick started and not covered at that tick". A note filed on another machine has a `Created` time earlier than a tick that ran before the fetch brought it in. That tick did not cover it, so the next tick holds it.
   - Under `immediate`, whose purpose is "each note at once", such a note never reaches the orch.
   - Today's `chainBelow` rule has the same flaw at the prime alone. D7 spreads it to every beam, including beams whose runs sit on other machines, and the record does not mention it.
   - Evidence: `internal/dobbyengine/triage.go:161` (today's rule); decision-record.md:155.

**Tool calls**

1. `internal/beamcli/dobbyintake.go`, lines 40-140: the Post and Notes wiring and the bug-label filter, which the manifest lacked.
2. A grep of beamcli's intake wiring and `orchcli.StampAutonomy`: how a line is stamped and which dobby gets the seams.
3. `internal/beamcli/dobbydeps.go`, lines 630-650, and `orchcli.NotifyFromScoped`: the intake is wired only into the prime's dobby, and how its lines are routed.
4. A grep of the dobby config for the probe interval, plus `internal/dobbyengine/tasksetting.go`, lines 280-300: the lookup's return type. No probe bound turned up, so I raised no idle-ceiling finding.
