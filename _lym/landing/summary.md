# At full, the arbiter rules decision findings and grants one extra round

At `full` autonomy the arbiter now closes a review segment on its own ruling, and a segment stuck at its hard cap with an open BLOCKING finding gets one judged extra round before the stop reaches the operator.
At `off` and `halts` the arbiter hands on as before.

## Rulings

Where the settlement table's `arbiter-ruling` row answers `lym`, the arbiter at a cause-`decision` escalation rules every decision finding that the task's goal and the recorded decisions the prompt gives it do not settle.
It rules only where the ruling keeps the task within that goal: keep or revert a change in the diff, accept a gap, or read how far a record decision reaches.

- The verdict gains an optional `rulings` list: per item a `finding` id, a `call` and an optional `follow_up`.
  `internal/shedarbiter/rulings.go` refuses a verdict that carries rulings where the table, the escalation's cause or the closed scope do not allow them.
- Each ruling files a board note titled `Decision for <slug>: <call>`, naming the arbiter as the one who ruled.
  The note's slug is derived from the run's slug, the perch, the round and the finding's id,
  so a relaunched arbiter rewrites the same note and a later round's finding gets its own.
  The driver files every note of a resume (`ArbiterOutcome.Notes`, replacing the single `Note`) before the run goes on.
- The arbiter closes the segment with the ruling in the verb's why:
  `circling continue --in-scope <id>` below the hard cap when the ruling leaves fixer work,
  `circling accept` below the hard cap when it leaves none and the round has no open BLOCKING finding and a green gate,
  and `circling accept` at the hard cap, where fixer work goes into the note's follow-up.
- It still hands on when the closing verb answers `held` or `operator`, when a ruling leaves no fixer work over an open BLOCKING finding or a red gate,
  when a verb refuses or an input does not read, when the ruling would add work outside the entry's goal,
  and when its correctness rests on an action no run agent can take.

## Extra round at the hard cap

When a round stands at its perch's hard cap with an open BLOCKING finding and the `hard-cap-extend` row answers `lym`, the arbiter judges whether one more round is worth it.

- Yes: `lym loom circling continue <slug> --extra-round` records the segment's grant and continues below the raised cap.
  No: the arbiter hands the stop on, and the run waits for its parent or the operator as before.
- The grant is a new record, `hard-cap-grant.yaml` in the segment's run directory (`internal/shedadapters/capgrant.go`).
  It is created exclusively, so a segment holds at most one grant per run, and `CarryRecords` copies it into each new generation.
  It stores the round, the time and a digest of the escalation record, which tells a carried grant from a fresh one at the same round number.
- Every cap reader adds the grant: the circling verb's cap check, the Bouncer's `atHardCap` (so its soft-cap window and later rounds),
  the arbiter's budget ruling, the driver's awaits-operator fact and the arbiter's eligibility.
  `arbiterstop.ExtraRoundOpen` and `AwaitsOperator` hold the rule.
  The Bouncer writes the awaits-operator mark at the old cap before any grant exists, so those two readers read the grant over the recorded mark.
- `--in-scope` now admits an escalation of any cause whose segment holds a grant, not only `decision`.
  A grant also reopens the budget ruling's one continue past a spent budget.
- Hard-cap grants cover every review segment.
  Harden-Bouncer reads the cap on its own path through the same reader.
- `accept-held` stays `held` at `full`: no accept passes over an open BLOCKING finding.

## Event record

Every call the arbiter takes through the circling verbs records a `lym-settle` hub event with the arbiter as actor.
`loomengine.SettleEventDraft` builds the draft, and both `loomcli` and `battencli` use it.
A grant adds ", its segment's extra round past the hard cap granted" to the event's `what`.

## Stencil

`contracts/stencils/loom/loom-template-arbiter.md` gains `## Your rulings` and `## The extra round at the hard cap`, fed by the new `{{.rulings}}` and `{{.extra_round}}` prompt fields.
It also adds the `rulings` verdict key and points the `hard-cap`, `decision` and `budget` cases at the new sections.

Closes: none.

## To check by hand

- Nothing ran against a live full-autonomy run: the extra round and the rulings are covered by unit tests only.
- `--extra-round` records the grant before the continue's other checks run (`internal/loomcli/circling.go`).
  A refusal after the grant says it stands and that a retry without the flag goes on to the continue; check that this ordering is acceptable.
- The Bouncer's escalation brief and way-forward text are written at the old cap and are not changed here (`internal/shedadapters/bouncer.go` changes only the cap reader).
  The stencil tells the arbiter to run `--extra-round` in their place, which may contradict the stencil's operator-decide step at an extra-round-eligible stop.
- The ruling notes' slug derivation is not pinned by a test of its own (`internal/shedarbiter/rulings.go`).
- The ruling notes take their title prefix from the same helper as the decision notes the task's parent records, so the two kinds share a title prefix.
- No code checks that a ruling stays inside the task's goal; the arbiter stencil and the review hold that bound.

## Merge danger

**Door:** two-way
**Blast radius:** arbiter
