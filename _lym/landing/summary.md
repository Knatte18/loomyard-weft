# At full the arbiter rules open decisions and grants a hard-cap round

At `beam.autonomy` `full`, two kinds of review stop that used to go straight to a human now get a call from the arbiter first.

- **Rulings (the `arbiter-ruling` row).** At a `decision` escalation, the arbiter rules each decision finding that the entry and its record leave open, as long as the ruling stays within the entry's goal.
  It closes the segment with `circling continue --in-scope <id>` when the ruling leaves the fixer work.
  It closes with `circling accept` when the ruling leaves no fixer work over a clean round, and always closes with `circling accept` at the hard cap.
  Each ruling leaves a note titled `Decision for <slug>: <call>` that names the arbiter as the one who ruled.
- **Extra round (the `hard-cap-extend` row).** When a round reaches its hard cap with an open BLOCKING finding, the arbiter decides whether one more round is worth it.
  If yes, `lym loom circling continue --extra-round` grants the segment its one extra round and continues below the raised cap.
  If no, the arbiter hands on, and the stop reaches the operator as before.

## What changed

- `internal/shedadapters` adds the hard-cap grant record, `hard-cap-grant.yaml` in the segment's run directory.
  `RecordHardCapGrant` writes it once, at a pending escalation, and refuses a second grant with `ErrHardCapGranted`.
  `ReadHardCapGrant` and `GrantedRounds` read it, and `CarryRecords` carries it into a new generation, so a segment gets at most one grant per run.
  The Bouncer's `atHardCap` adds the granted round, so its soft-cap window and later rounds read the raised cap.
  `EscalationFacts` gains `GrantRound`.
  `RecordInScopeContinue` accepts an escalation of any cause in a segment that holds a grant, and now returns the round's cause.
- `internal/arbiterstop` adds `ExtraRoundOpen`.
  The extra round is open when the settlement table answers lym, the round is one the Bouncer left to the operator at the hard cap, every input read, a BLOCKING finding is open and no grant exists yet.
  It also adds `AwaitsOperator`, which reads the grant over the Bouncer's awaits-operator mark: the Bouncer writes that mark at the old cap, before any grant exists.
  The driver's awaits-operator fact and `Eligibility` both use it.
  `RuleBudget` reopens a spent continue at the round where the grant was recorded.
- `lym loom circling continue` gets the `--extra-round` flag, which checks `ExtraRoundOpen`, records the grant and then the continue.
  The verb's hard-cap check adds the granted round.
  This applies to every perch, and to Harden-Bouncer's `hardener.hard_max_bounces` too.
- `loomengine.ArbiterVerdict` takes an optional `rulings` list of finding, call and optional follow-up; a hand-on carries none.
  The arbiter call refuses a resume with rulings, and hands it on with cause `precondition`, unless `stopclass` gives lym the `arbiter-ruling` row at the run's level.
  `Call.RulingNotes` builds one note per ruling.
  The note's slug comes from the slug, the row, the round and the finding id, so a relaunched arbiter rewrites the same note.
  `ArbiterOutcome.Note` becomes `Notes`, and the driver files every note before the run goes on.
  `ArbiterNote` moves out of `drive.go` into its own file and gains a `Label`; ruling notes are filed as `enhancement`.
- The arbiter prompt gets two new markers.
  `rulings` says whether the settlement table gives the arbiter its rulings.
  `extra_round` says whether the extra round is open, closed or already granted at this round.
  `loom-template-arbiter.md` gains a section for each: the closing verbs below and at the hard cap, the hand-on cases, and the extra-round judgement.
- A settle verb called from an arbiter strand records its hub event with actor `arbiter` and class `lym-settle`, through `loomengine.SettleEventDraft`, in both `loomcli` and `battencli`.
  The driver's arbiter resume gets the same class through `SettlementEventDraft`.

## Design decisions

- The arbiter's yes records the grant itself, through `--extra-round`.
  The driver never records a grant, so a grant always follows a judgement.
  If the arbiter says no, it hands on; the stop at the raised cap is still the `operator-step` relay it is today.
- Go files the ruling notes from the verdict's `rulings` key, through the same board upsert the deferred-findings note uses.
  The arbiter does not run `lym board upsert` itself.
  This keeps the note slug deterministic and lets the code, not just the prompt, enforce the settlement-table gate.
- The decision-note title prefix reaches `shedarbiter` as a `Deps` field, `DecisionNoteTitle`, so the package keeps its import allowlist and does not import `orchengine`.
- The code does not check that a ruled finding id is a decision-class finding of the round; the stencil and review hold that bound.
  The entry-goal bound is likewise held by the stencil.

## Tests

- `TestSeam_JudgeRulings` (tier 0) covers a `decision` escalation at `full`.
  An accept and an in-scope continue each resume with one decision note, which carries the arbiter, the round and the follow-up, and keeps a stable slug.
  The same resume at `halts` is handed on with cause `precondition`.
  A `budget` escalation at the hard cap, in a segment that holds a grant, continues below the raised cap.
- `TestRecordCircling` gains two cases: `--in-scope` is accepted on a `budget` escalation whose segment holds a grant, and refused on one without a grant.
- New and extended cases cover the rest:
  - `TestRecordHardCapGrant`;
  - the Bouncer's continue at a granted cap (`TestBouncer_Escalation_RecordedDecision`);
  - `RuleBudget`, `EscalationEligible`, the circling verb's `--extra-round` record and refusals;
  - the verdict reader's `rulings` key;
  - the prompt's new markers.
- None of these tests have been run yet.

## Merge danger

**Door:** one-way
**Blast radius:** arbiter

Reverting the change leaves behind every ruling note already filed and every `hard-cap-grant.yaml` already committed in a run directory.
An older binary cannot parse an arbiter verdict that carries `rulings`, because the verdict reader refuses unknown keys.
