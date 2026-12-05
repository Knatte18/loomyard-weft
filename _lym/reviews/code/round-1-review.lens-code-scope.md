```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record and its `Added after Discussion` entries.

**Decisions (Goal points and added entries)**

- **G1, D3 whole.** The arbiter's ruling, the `Decision for` note naming the arbiter, `accept` / `continue --in-scope` below the hard cap and `accept` at it, and the hand-on cases.
  - Built by C5, C6 and C10.
- **G2, D4 as the 2026-12-05 entry replaces it.** At the hard cap with an open BLOCKING finding, the arbiter judges the extra round. A yes records one grant per segment per run, every cap reader reads it, and the arbiter continues below the raised cap. A no goes to the orch.
  - Built by C1, C2, C3, C4 and C6.
  - The "no goes to the orch" path is the existing arbiter hand-on, `drive.go` `arbitrate` "the arbiter handed the stop on".
- **G3, events.** Every call the arbiter takes records a hub event with actor `arbiter` and class `lym-settle`, in loomcli's and battencli's settle wiring.
  - Built by C7.
- **G4, the raised-cap stop.** It is the orch's knock-off, and the Goal hands that criterion to full-landing-rerun.
  - At the raised cap, C4 keeps the existing relay to the operator.
  - No other change here, as the Goal asks.
- **Exports.** The per-segment grant record and its reader in shedadapters.
  - Built by C1.
- **Added entry, the parent's directions frame the design.** No code asked; no change.
- **Added entry, D5 and D6 stand in place of entry rules 3 and 4.** Outside the Goal's Takes; no change, correctly.
- **Added entry, F10 (1): D9's triage agent is out of scope.** No change, correctly.
- **Added entry, notes full autonomy skips.** Belongs to other tasks; no change.
- **Added entry, D1 piecer.** Belongs to other tasks; no change.
- **Added entry, D3 stands and every cold-agent call names its actor.** Built by C7 (actor `arbiter`) and C5 (the note body names the arbiter).
- **Added entry, D4 piecer judges.** Superseded by the later D4 entry; no change, correctly.
- **Added entry, knock-off replaces severe halt.** The Goal keeps "severe halt" until full-knock-off; no change, correctly.
- **Added entries, D5 stands, D7 stands, D8 (both).** Belong to other tasks; no change.
- **Added entry, D6 tackler then arbiter then orch.** Not in the Goal's Takes; no change.
- **Added entry, D4's judgement is the arbiter's.** Built by C3, C4 and C6: the arbiter grants through `--extra-round`.

**Changes**

- **C1:** `shedadapters/capgrant.go`, `CarryRecords` carrying the grant, `EscalationFacts.GrantRound`, the `atHardCap` raise, and the doc lines in `shedadapters/doc.go` and `pattern/PATTERN-sole-parsers.md`. Traces to G2 and Exports; the pattern line is forced by C1.
- **C2:** `RecordInScopeContinue` admits any cause in a segment that holds a grant, and returns the cause. Traces to G2; the change to `recordCircling` is forced.
- **C3:** `circling continue --extra-round`, and the verb's cap check reading the grant. Traces to G2.
- **C4:** `arbiterstop.ExtraRoundOpen` and `AwaitsOperator`, the `Eligibility` refusal, the `RuleBudget` reopen, and the awaits-operator fact in `drivewiring`. Traces to G2.
- **C5:** The verdict's `rulings` key, `rulingPrecondition`, `RulingNotes`, `ArbiterOutcome.Notes`, `ArbiterNote.Label`, and the driver filing every note.
  - Traces to G1.
  - Moving `ArbiterNote` into `arbiternote.go`, with the ratchet lowered to 1374, is forced by the file-length rule.
- **C6:** The `rulings` and `extra_round` prompt markers, and the stencil's `## Your rulings` and `## The extra round at the hard cap` sections. Traces to G1 and G2.
- **C7:** `SettleEventDraft` and `SettlementEventDraft`, used in `loomcli/events.go`, `battencli/events.go`, `battencli/drive.go` and `loomcli/drivewiring.go`, plus the `hubevents/doc.go` line. Traces to G3.
- **C8:** `deferredNoteSlug` generalised into `noteSlug`. Forced by C5, which shares it.
- **C9:** `docs/overview.md` paragraph. Forced by C3.
- **C10:** `DecisionNoteTitle` as a field of `Deps`, wired from `orchengine`. Traces to G1.

No change traces to no decision. Every decision the Goal takes has at least one change that builds it.

**Findings**

1. **MEDIUM, class `scope`.** Location: `internal/shedarbiter/rulings.go`, `rulingPrecondition` (diff 010, lines 413–429).
   - **Summary:** the code takes rulings well past what D3 and D4 license.
     - It admits a resume with rulings at any review escalation at `full`, open scope included and of any cause.
     - The Goal limits rulings to "closed-scope decision findings" (D3: "at a cause-`decision` escalation").
     - D4 widens that only to an escalation at the hard cap whose segment holds a grant.
     - `rulingPrecondition` checks only the `arbiter-ruling` row and that the facts read.
     - It never calls `Deps.ScopeClosed`, which the package already has (`call.go:59-62`), and never checks the cause or the grant.
     - So at an open scope, a ruling can stand as a board note where a decision should be recorded with `lym loom decision add`.
     - It can also close a `circling`, `hard-cap` or `stalemate` escalation that no grant opened.
   - **Evidence:**
     - The row's own text is "the arbiter rules a decision finding the record does not settle, after the scope closed" (`internal/stopclass/actions.go:283`).
     - The stencil's `## Your rulings` is not gated on a closed scope either (`contracts/stencils/loom/loom-template-arbiter.md`, diff 002, lines 44–46).
   - **Fix:** in `rulingPrecondition`, refuse rulings unless `ScopeClosed(producer)` is true and the escalation's cause is `decision`, or the segment holds a grant at the escalated round. In the stencil, say the rulings apply only once the scope is closed.

One note outside my lens: on the Harden-Bouncer segment, the extra round's reviewer and fixer models clamp to the list's last entry. `burlerengine` `pickRound` clamps at `models.go:30`, while `hardenshed.Rotate` expands the lists only to `hard_max_bounces` (`hardenwiring.go:71`). Correctness is for the other lenses.

Tool calls: none. Throwaway repositories created: none.
