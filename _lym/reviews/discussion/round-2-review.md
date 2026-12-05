---
verdict: BLOCKING
findings:
  - id: F14
    severity: BLOCKING
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:221
    summary: "The record still prescribes the cold triage agent that the parent's added entry 'F10 (1): D9's triage agent is out of scope' removed. The places are D9's start, record, guard and glossary paragraphs, the D2 `triage-agent` row, D1's triage scoping sentence and acceptance event, `lym-settle`'s (D9), four Constraints, the D9 Auto-mode line, Open risks, the D9 acceptance and Review bullets, and the intake-agent Note. Open risks bullets 1 and 2 also still ask questions that the added entries now answer, so Plan-Write would build what the parent excluded."
    fix: "In decision-record.md, reconcile the body with the three added entries. (1) D9 (:221-263): keep the heading and the seating table, but change the triage row's seat to 'the orch, on the `[dobby triage]` line, as today' with model key '—'. Strike the release-order qualifier 'other than the triage agent's own darn tasks'. Delete the paragraphs from 'When the dobby's triage cadence fires' through the glossary lines, and cut the rationale and bound down to the seating. (2) D2 (:97): delete the `triage-agent` row. (3) D1: in the `lym-settle` row (:41), change '(D3, D4, D5, D9)' to '(D3, D4, D5)', and delete the sentence 'An event the dobby's own triage agent records is scoped to that dobby's worktree, whatever its slug;' (:68), keeping the rest of that sentence about events with no slug or a slug the board no longer holds. (4) Constraints: delete the PATTERN-shuttle-provider-seam, PATTERN-reed-panes and PATTERN-dobby-runs bullets (:295-297), and drop 'triage-agent' from the PATTERN-stencil-ownership bullet (:294). (5) Auto-mode: delete the D9 line (:309). (6) Open risks: delete bullets 1, 2 and 5 (:313-317, :321). (7) Acceptance criteria: in the D1 dobby bullet (:325-332), replace 'one `lym-settle` event and one triage fold outcome' with 'two `lym-settle` events', so the mail still lists four. Replace the two D9 bullets (:352-356) with one 'Review: D9: `contracts/orchrole/role-autonomy.md` seats the calls as D9's table gives them' bullet, so D9 stays covered. Delete the 'Review: D9: glossary' bullet (:364), and cut 'and the triage agent' from the D1 and D9 doc bullet (:365). (8) Notes: delete the intake-agent line (:370). (9) Scope Out: add 'D9's cold triage agent, its board guard, `triage-agent` row and glossary lines (parent's added entry)'."
  - id: F15
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:144
    summary: "D4 keys the arbiter's granted continue, and the widened `--in-scope` check, on a `hard-cap` escalation. But at the hard cap with an open BLOCKING finding, the Bouncer escalates with cause budget. The soft-cap window counts the hard cap as open, and `blockingEscalationDetail` then escalates `EscalationBudget` (internal/shedadapters/bouncer.go:1480-1485). Cause `hard-cap` comes only from a retired continue (:1376-1381) or a round with no current findings (:1560-1561). So the case D4 exists for reaches the arbiter as a budget escalation, which D4 gives no rule (`budget-accept` is `none` at full). The grant is spent with no extra round."
    fix: "In D4 (decision-record.md:140-154), key the grant and the arbiter's rule on the round being at its hard cap with an open BLOCKING finding, whatever the escalation's cause. Name cause budget, which internal/shedadapters/bouncer.go:1480-1485 records at the hard cap when an open BLOCKING finding stands. Reword :144-147 to 'At an escalation at the hard cap whose segment holds a grant, of any cause, it runs `lym loom circling continue` below the raised cap', and 'The circling verb's in-scope check admits an escalation whose segment holds a grant, of any cause, as it admits a `decision` one'. Reword the Constraint at :300-301 the same way. In the D3 acceptance bullet (:338-339) and the D4 circling-verb bullet (:340-341), make the escalation one of cause budget at the hard cap with a grant, and refuse it without a grant. Unverified: whether the Bouncer's own `atHardCap` (used by the soft-cap window and by `awaitsOperator` at bouncer.go:1778) is the cap reader D4 means by 'the loom review loop's cap'. Name it if not."
  - id: F16
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:61
    summary: "Batched events can be stranded unreported, which breaks D1's bound of 'at most one interval'. The event site stamps `batched` from the `orch-wake` row at the run's level, while only 'the dobby of a worktree whose level is `full`' holds a flush. A task may set `beam.autonomy: full` in its `run_settings` (internal/stopclass/actions.go:216-218) under a parent dobby at `halts`, and then no flush ever lists its events. Likewise, a beam toggled off `full` stops flushing the events it had batched. D1 also does not say which worktree's `beam.orch_wake_batched` a driver or arbiter site in a task worktree reads."
    fix: "In D1 (decision-record.md:47-49 and :61), make every dobby hold the report flush, whatever its own level. Each flush lists every `batched` event of its scope that its mark does not hold, so an event batched at any level, or before a level change, is reported within one interval. Replace 'The dobby of a worktree whose level is `full` holds a report flush.' with 'Every dobby holds a report flush; it sends nothing while no `batched` event of its scope is unreported.' After 'reads `beam.orch_wake_batched`' at :49, add that the site reads the key of the run's parent beam worktree, the worktree whose dobby flushes the event, through `dobbyengine`'s per-task lookup up the project chain (PATTERN-config-layers). In the D1 acceptance bullet (:325-332), add a run at `full` through `run_settings` under a dobby at `halts` whose landing is listed in that dobby's next flush."
  - id: F17
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:120
    summary: "Below the hard cap, D3 closes every ruling with `lym loom circling continue`. A continue runs another review round and does not close the segment. A ruling that leaves no fixer work, such as keep the change or accept the gap, reaches no reviewer: the code-review stencils never read `Decision for` notes (grep finds them only in the discussion and darn stencils). The next round raises the same decision finding again, and the arbiter rules again each round up to the hard cap. That is the case of all three archived hand-ons (no BLOCKING finding, green gate), so D3 misses its own purpose."
    fix: "In D3 (decision-record.md:118-123), split the closing verb by whether the ruling leaves fixer work. A ruling that leaves fixer work closes with `lym loom circling continue --in-scope <id>`. A ruling that leaves none closes with `lym loom circling accept` when the round has no open BLOCKING finding and a green gate (the `accept-clean` case of the archived hand-ons). A no-fixer-work ruling over an open BLOCKING decision finding hands on, since `accept-held` is `held` at `full`: add it to the 'It still hands on when' list at :125-130. Update the D3 acceptance bullet (:336-337) so the cause-`decision` case with no fixer work records `accept` and resumes the run, and one with fixer work records `continue --in-scope`. Update the Review bullet for loom-template-arbiter.md (:357-359) to name both closing verbs below the cap."
prior:
  - id: F1
    status: resolved
    answer: D5 now states the typed landing-halt kind as new, sets it at each HandsBack halt, persists it beside the run's status, and the Auto-mode line reads 'the halt kinds D5 introduces'.
  - id: F2
    status: resolved
    answer: D5 takes option (b). A re-run lands only when its gate reports no package over budget, and a package over budget on both runs is handed back. A Review bullet covers landingshed/doc.go's budget-only paragraph.
  - id: F3
    status: resolved
    answer: D1 appends the landing-class event first, clears the owed line only after the append succeeds, advances the mark only after the post, and the acceptance test holds a failed-post row.
  - id: F4
    status: resolved
    answer: The flush mark holds reported ids within report.event_retention_days, and the flush lists unmarked batched events since the retention bound, citing internal/hubevents/doc.go. The fixer's restriction to `delivery` batched is sound.
  - id: F5
    status: resolved
    answer: Events with no slug, or a slug the board no longer holds, are scoped by the new `beam` field. The triage half is moot under the parent's out-of-scope entry; F14 tracks the residue.
  - id: F6
    status: outdated
    answer: D4 now names the arbiter and widens `--in-scope` at a `hard-cap` escalation, but that cause is not what the Bouncer records at the hard cap with an open BLOCKING finding. The new F15 replaces this finding.
  - id: F7
    status: resolved
    answer: D8 counts each event as batched or a wake by its new `delivery` field, and the acceptance bullet covers one wake and one batched landing.
  - id: F8
    status: outdated
    answer: The parent's added entry 'F10 (1) D9's triage agent is out of scope' removes the triage agent and its board guard from this task; F14 tracks the leftover text.
  - id: F9
    status: resolved
    answer: D3 hands on a ruling whose correctness rests on an action no run agent can take, and names only an independent follow-up in the note.
  - id: F10
    status: resolved
    answer: "Settled by the added entries 'F10 (1): D9's triage agent is out of scope', 'D5 and D6 stand in place of entry rules 3 and 4' and 'The parent's directions frame the design'."
  - id: F11
    status: resolved
    answer: D4 states that the grant covers every review segment, Harden-Bouncer's included, and lists Harden-Bouncer's cap reader among the readers of the grant.
  - id: F12
    status: resolved
    answer: D9's table qualifies release order as the round-1 fix asked. F14 removes the qualifier with the triage agent.
  - id: F13
    status: resolved
    answer: Every acceptance bullet that adds a test now names Tier 0.
---

### [BLOCKING] D9's triage agent and the settled Open risks are still in the record

**Location:** `_lym/discussion/decision-record.md:221`

**Issue:** The parent's added entry "F10 (1): D9's triage agent is out of scope" keeps D9's seating table only.
The body still prescribes the agent, its board guard, the `triage-agent` row and the glossary lines, in D9, D2, D1, Constraints, Auto-mode, Open risks, Acceptance criteria and Notes.
Open risks bullets 1 and 2 ask the parent questions that the added entries "The parent's directions frame the design" and "D5 and D6 stand in place of entry rules 3 and 4" now answer.
Plan-Write reads the body and would build what the parent excluded.

### [BLOCKING] D4's grant is keyed on an escalation cause the Bouncer does not record at the hard cap

**Location:** `_lym/discussion/decision-record.md:144`

**Issue:** At the hard cap the soft-cap window is open (`windowOpen := softCapReached || b.atHardCap(round)`).
With an open BLOCKING finding, `blockingEscalationDetail` escalates with `EscalationBudget` (`internal/shedadapters/bouncer.go:1480-1485`).
`EscalationHardCap` comes only from a retired continue at the cap (:1376-1381) or a round with no current findings (:1560-1561).
D4's arbiter rule and the widened in-scope check cover only cause `hard-cap`, so the open-BLOCKING-at-cap case reaches the arbiter as a budget escalation with no rule, and the grant buys nothing.

### [BLOCKING] Batched events are stranded when the run's level and the flushing dobby's level differ

**Location:** `_lym/discussion/decision-record.md:61`

**Issue:** The `orch-wake` row is asked at the run's level, which a task's `run_settings` can set to `full` (`internal/stopclass/actions.go:216-218`).
The flush lives only in a dobby whose own level is `full`.
A run at `full` under a beam at `halts`, or a beam toggled off `full` while events wait, leaves `batched` events that no flush lists, which contradicts D1's one-interval bound.
D1 also leaves unnamed which worktree's `beam.orch_wake_batched` a task-worktree site reads.

### [BLOCKING] D3 closes a no-fixer-work ruling with a continue, which re-runs the round instead of closing it

**Location:** `_lym/discussion/decision-record.md:120`

**Issue:** `circling continue` runs another review round.
No code-review stencil reads `Decision for` notes, so a ruling such as "accept the gap" never reaches the next reviewer, who raises the same decision finding again.
The arbiter then rules again each round up to the hard cap.
The three archived hand-ons D3 rests on had no BLOCKING finding and a green gate, so `accept` (the `accept-clean` case) is the verb that closes them.

## Rejected

Every item below is a real observation, but each is either below this incremental round's bar, which admits a new finding only at BLOCKING, or a false positive.

- interactions 2, Open risks bullets 1 and 2: merged into F14.
- interactions 3, existing-paths 2, walkthrough W1 and bound-breaker F-BB5 (which worktree's key the site reads): merged into F16.
- walkthrough W3's D4 half: merged into F17. Folding the F15 cause fix with F17's accept rule covers the granted round.
- interactions 4, the arbiter running closing verbs whose rows read `orch`: false positive. The arbiter already resumes runs at `full` today (board entry, "Seen"), and D2's `arbiter-ruling` row is the row its site asks.
- interactions 5, the driver-rule bullet still naming "the circling continue at the old cap passes": LOW. The fixer may drop the clause while editing the bullet for F15.
- bound-breaker F-BB1, existing-paths 3 and walkthrough W2, a double report when the dobby restarts between the append and the clear: a duplicate line in a report mail loses nothing and corrupts no record. MEDIUM at most.
- bound-breaker F-BB2: a double report between the post and the mark write is cosmetic in the same way. The loss on a fresh machine is the trade-off D1 states. The loss on a beam hand-over is real, but MEDIUM.
- bound-breaker F-BB4, the ended-without-landing line's class: MEDIUM.
- existing-paths 4, the kind carried only beside the status and not in the loop envelope, and goto's reset: MEDIUM. Plan-Write fixes the carrier.
- existing-paths 5, walkthrough W4 and bound-breaker F-BB6, D5 at Parent-Align: MEDIUM. `ClassLanding`'s third-halt severe case still bounds re-runs there.
- bound-breaker F-BB7, the rationale's transience claim: LOW. The stated bound holds.
- existing-paths 6, walkthrough W5 and bound-breaker F-BB8 and F-BB9, D8 reading `beam.halt_chase_min` in a finished run's worktree, and the orch settle label: MEDIUM.
