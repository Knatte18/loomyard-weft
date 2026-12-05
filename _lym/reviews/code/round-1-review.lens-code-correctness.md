```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each changed function and branch step by step with concrete inputs.

**Per function or branch, the case I ran and the result**
- `capgrant.go` `RecordHardCapGrant`:
  - A pending escalation at round 4 with no grant records round 4. Correct.
  - A second call returns `ErrHardCapGranted` (O_EXCL). Correct.
  - A decided round returns `ErrNotEscalated`. Correct.
  - A failed write after the O_EXCL create leaves an empty file behind. Wrong (F4).
- `ReadHardCapGrant` and `GrantedRounds`:
  - An absent file gives 0 with no error. Correct.
  - Empty YAML gives "names round 0", an error. Correct as a read.
- `grantedRounds` (warn wrapper): an unreadable grant gives 0 and a Warn. Correct.
- `Bouncer.atHardCap`:
  - Cap 4, grant held, round 4 reads false; round 5 reads true. Correct.
  - An amendment generation adds +1 to the amendment cap too. Consistent with the doc.
- Bouncer `settleUnconverged` with a continue at round 4 under a grant: `atHardCap(4)` is false, so the round goes on to round 5 and is budget-exempt. Correct.
- Bouncer `awaitsOperator` at round 5, the raised cap, with a BLOCKING finding open: the round is marked. `AwaitsOperator(full, {Round 5, GrantRound 4})` is true, so the stop is relayed to the operator. Correct.
- `arbiterstop.ExtraRoundOpen`:
  - At full with no grant, no decision, the awaits mark set and one BLOCKING finding open: open. Correct.
  - At halts: closed. Correct.
  - With `GrantRound` 3: closed. Correct.
  - With `Unreadable` set: closed. Correct.
- `arbiterstop.AwaitsOperator`:
  - Grant at this round: false. Correct.
  - Extra round open: false. Correct.
  - Unread level (`hubgeom` reads it as off): true, as before. Correct.
  - Across generations: wrong (F3).
- `CheckStop` and `Eligibility`:
  - The facts read fails: `AwaitsOperator` reads false, so the stop is eligible and the arbiter's own reads name the input. Correct.
  - A mark set at full whose level later reads halts is now refused. Before, the arbiter judged it. That is a minor behaviour change; I raise no finding.
- `RuleBudget`:
  - `ContinueSpent` with a grant at the same round: the continue opens. Correct.
  - A grant at an earlier round: the continue stays closed. Correct.
  - The `GrantRound == 0 ||` clause is redundant. Harmless.
- `circlingVerb` with `--extra-round`:
  - The grant is recorded, then the cap check reads 4 &gt;= 5, which is false, so the round is recorded. Correct.
  - The grant is recorded, then `record` refuses: an `--in-scope` id that is no decision finding, `ErrCirclingDecided`, or a cap check refusal. The grant is left without a continue. Wrong (F1).
- `grantExtraRound`:
  - An unread level is refused. Correct.
  - Malformed facts get the malformed way forward. Correct.
  - Not found gets `circlingWayNot`. Correct.
  - Closed at halts gets the hand-on text. Correct.
  - A retry after a partial grant gets the wrong way forward (F1).
- `RecordInScopeContinue`:
  - A budget escalation with a grant is admitted and returns cause budget. Correct.
  - A budget escalation with no grant gets `ErrInScopeCause`. Correct.
  - An unreadable grant returns the error. Correct.
- `extraRoundReading`:
  - No escalation gives `none`. Correct.
  - Grant at this round with the continue already recorded (`Decision` set): the reading says the continue "is still to be recorded". Wrong (F2).
- `rulingPrecondition`:
  - No rulings gives "". Correct.
  - Rulings at halts give the table verdict. Correct.
  - Rulings in batten, where no facts reader exists, give "awaits no review escalation". Correct.
- `RulingNotes`:
  - One ruling gives the title "Decision for s: call" with whitespace collapsed, and a body naming the arbiter, the round and the follow-up. Correct.
  - The slug is at most 16+8+6 characters, so within 32. Correct.
  - A failed facts read hands back through `Judge`'s error. Acceptable.
- `noteSlug` and the deferred slug: same key and same format as the base, so the slug is unchanged. Correct.
- `Seam.Judge` notes: deferred note first, then rulings. The driver files them in order, and a failed filing hands back; a relaunch rewrites the same slugs. Correct.
- `ReadArbiterVerdict` rulings:
  - Rulings on a hand-on are refused. Correct.
  - A ruling with an empty finding or call is refused. Correct.
- `SettleEventDraft`:
  - An arbiter strand records actor `arbiter` and class `lym-settle`. Correct.
  - With no strand the actor is `operator` and there is no class. Correct.
- `SettlementEventDraft`:
  - An arbiter restep gets class `lym-settle`. Correct.
  - An arbiter spawn gets no class. Correct.
- `boardNoteFiler` with an empty label: `cmp.Or` falls back to `bug`. Correct.
- `CarryRecords` carries the grant file. Correct.

**Findings**

- **F1, MEDIUM, design.** Location: `internal/loomcli/circling.go:185-189` (`circlingVerb`), with `grantExtraRound` at 266-290.
  - Summary: `--extra-round` writes the segment's one grant before the continue's own checks, so a refused continue leaves the grant recorded with no continue. Those checks are `ErrInScopeFinding` for a wrong `--in-scope` id, `ErrCirclingDecided`, or the cap check when the round is already past cap+1.
  - The refusal does not say the grant was recorded.
  - A retry with `--extra-round` is then refused with "the segment's one extra round was granted at round N … hand the stop on". The way that works is a plain `continue`, so the arbiter's own extra round turns into a hand-on.
  - Evidence:
    - `circling.go:186` grants first; `circling.go:232-235` refuses after it.
    - `extraround.go:313-314` sends a grant held at the same round to the hand-on way forward in `circlingWayExtraRound` (`circling.go:69`).
    - `TestCirclingVerb_Refusals` asserts `grants == 0` only for refusals that come before the grant.
  - Fix: validate the in-scope ids and the record preconditions before writing the grant, or undo the grant on refusal. Treat a grant already held at this round as admitted under `--extra-round`.

- **F2, LOW, design.** Location: `internal/shedarbiter/rulings.go:400-402` (`extraRoundReading`).
  - Summary: the "granted at round N, this round … `continue` runs below it" reading ignores `facts.Decision`.
  - A relaunched arbiter can meet an attempt where both the grant and the continue are already recorded. It is then told the continue is still to be recorded.
  - The verb refuses with `ErrCirclingDecided`, and the stencil (`loom-template-arbiter.md`: "Where it reads granted at this round … run `lym loom circling continue`" and "A refusal from any repair verb makes you hand on") sends the arbiter to hand on, though a resume was right.
  - Evidence: `rulings.go:400`, stencil diff lines 81 and 99.

- **F3, LOW, design.** Location: `internal/arbiterstop/extraround.go:332` (`AwaitsOperator` `grantedHere`) and `internal/arbiterstop/budget.go:253` (`RuleBudget`).
  - Summary: the grant's round is compared with the escalated round by number alone, but the grant is carried into a new generation (`settlerecord.go:275`). The Bouncer's clear path re-seeds that generation from round 1 (`bouncer.go:541-546`, `n = 0`).
  - A later generation's round whose number equals `GrantRound` therefore reads as "granted at this round":
    - `RuleBudget` reopens a continue already spent in that generation;
    - `AwaitsOperator` drops the Bouncer's operator mark;
    - `extraRoundReading` tells the arbiter the grant is fresh.
  - Fix: record the generation with the grant, or compare against a per-generation marker.

- **F4, LOW, design.** Location: `internal/shedadapters/capgrant.go:165-178` (`RecordHardCapGrant`).
  - Summary: a failed write or close after the `O_CREATE|O_EXCL` open returns an error but leaves an empty or partial `hard-cap-grant.yaml`. Every later read then fails ("names round 0").
  - Effects:
    - every `circling continue` on the segment is refused at the `grantedRounds` read (`circling.go:216-218`);
    - `--extra-round` is closed as unreadable;
    - `atHardCap` reads the cap unraised.
  - So a transient write failure loses the grant for good and blocks the segment's continues until someone deletes the file by hand.
  - Fix: write to a temp file and rename it, or remove the file on a write failure.

**Tool calls**
1. `pendingEscalation`, `budgetPrecondition` and `ReadEscalationFacts`: to trace the grant's escalation check and the budget resume check, which the manifest did not hold in full.
2. `stopclass.Decide` and `Readers.AutonomyLevel`: to check how `ExtraRoundOpen` and `AwaitsOperator` handle an unread or empty level.
3. `hubgeom.Autonomy`: to confirm an unread level comes back as off, so no `Decide` panic.
4. Every construction of `shedarbiter.Deps` and every wiring of `EscalationFacts`: to check that `DecisionNoteTitle` is never nil where rulings can pass.

I created no throwaway repository.
