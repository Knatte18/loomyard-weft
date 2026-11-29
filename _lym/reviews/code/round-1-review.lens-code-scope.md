```yaml
lens: code-scope
outcome: reported
```

**Decisions (goal points of the amended board entry; the record has no `Added after Discussion` entries):**

- G1: Cause `budget` admitted.
- G2: `arbiterstop.Stop` carrying the run's level, named in the arbiter's prompt (Exports: the `Autonomy` field).
- G3: the arbiter's `budget` rules in D6's order, one continue per segment read from the circling decision files, refused at the hard cap.
- G4: one board note for a deferred-findings accept at Code-Review and after, filed by the driver through a seam the loomcli driver wiring backs with `internal/boardengine`, no board grant for the arbiter.
- G5: under `unattended` the Bouncer runs every perch as with `blocking_escalates`.
- G6: under `unattended` neither the arbiter at any cause nor a Finalize fix-review accept lands a round with an open BLOCKING finding or a red gate.
- G7 (Exports): `Autonomy` field on `arbiterstop.Stop`.
- Takes: the fixer report's `deferred` disposition (already parsed at base in `burlerengine/fixerreport.go:31`), `dobbyengine.LookupAutonomy` (reached through `hubgeom.Autonomy`).

**Changes → decision:**

- C1 `Eligibility` admits `budget` (+ doc, eligibility/hold-reading test rows) → G1.
- C2 `Stop.Autonomy`, `Readers.Autonomy`/`AutonomyLevel`, `CheckStop`, `NewReaders` autonomy reader, `PromptInput.Autonomy` + stencil autonomy paragraph → G2/G7.
- C3 escalation record `unreadable`/`live_red` marks, `escalationState`, `escalateWith` signature, `readEscalationHeader` → forced by G3 (the rules' unread-input and red-gate facts); test call-site updates forced by the signature change.
- C4 `ReadEscalationFacts`, `deferredBlockingFindings`, `budgetContinueSpent`, `Readers.EscalationFacts` → G3.
- C5 `RuleBudget`, `budgetPromptFacts`, `budgetPrecondition`, stencil `budget` rule block and `## Budget facts` section → G3.
- C6 `DeferredNote`, `deferredNoteSlug`, `Deps.ScopeClosed`, seam `Note`, `ArbiterSeam.FileNote`, `ArbiterNote`, driver filing/hand-back, `boardNoteFiler` → G4.
- C7 `BouncerConfig.Unattended`, `blockingEscalates()`, `Env.Unattended`, loom `wire` hookup, envkit fill, batten `intentionallyNil` row → G5.
- C8 `circlingVerb` unattended accept refusal, `unattendedAcceptHold`, Finalize refusal, `landingshed.FixReviewOpenFindings` → G6.
- C9 doc.go / package comment updates in arbiterstop, shedadapters, shedarbiter, sheddriver → forced by C1–C8.
- C10 `seam_enforcement_test.go` allowlist gaining `dobbyengine`, `shedadapters` → forced by C2/C5.

**Decisions → changes:** G1: C1. G2/G7: C2. G3: C3, C4, C5 (hard-cap refusal of the continue stays with the existing verb; the stencil hands on when it refuses). G4: C6. G5: C7. G6: C8 (+ C2 stencil paragraph). Takes: built through existing code.

**Findings**

1. MEDIUM — class `scope` — `internal/loomcli/circling.go:237-241` (`unattendedAcceptHold`) — Under `unattended` the accept verb exempts open BLOCKING ledger entries of class `decision` at a `decision` escalation, so an unattended accept (the arbiter's or anyone's) passes a round whose ledger still holds those BLOCKING entries open; the amended entry's G6 bound says nothing lands such a round "at any cause", with no class exemption, and the record carries no `Added after Discussion` entry licensing one (only the writer's change description argues it, `_lym/landing/summary.md` "Design decisions"). Evidence: `circling.go:239-240` (filter of `OpenBlockingDecisions` when cause is `decision`), test row "unattended accept of a decision escalation whose open BLOCKING findings are all decision-class" in `circling_test.go` pinning the accept; Goal Delivers line, `decision-record.md:23`.

No other change lacks a trace, and every goal point is built.

Tool calls:
- `git show` of `internal/burlerengine/fixerreport.go` at the merge base and `git diff --stat` — my context did not show whether the `deferred` disposition (the entry's Takes line) already existed at base or needed building.
