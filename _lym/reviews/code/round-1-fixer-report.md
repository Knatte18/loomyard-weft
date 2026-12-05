---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The review proposed a generation identity on the grant, or `At` compared with the escalation's time. The generation number does not change on the Bouncer's clear path, which carries the generation record as it is, so it cannot tell the two generations apart. A file modification time is rewritten by a checkout, which would misread a same-generation grant as carried. The grant records the SHA-256 of the escalation record it was recorded over, and `EscalationFacts.GrantCarried` reports that the round's escalation record differs from it."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The review asked for both notes in `wantFiledNotes` at drive_test.go:631 and :640. The driver's loop returns on the first filing failure (drive.go:838-842), so the failing row at :640 files only the first note and keeps `[budgetNote]`. Only the row at :631 lists both notes, in order."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Fixer report, round 1

Every finding is fixed.
`lym loom validate-description` passes after the F14 edit.
`_lym/landing/summary.md` is under `_lym`, so its edit is in the working tree and in no commit.
The tier0 gate over the six changed packages passes: no test failed.
`lym loom lint-comments` passes.

## What changed

- F1, F2, F3, F6, F7, F8 share files and went in one commit, with a follow-up commit from the self-check.
  - F1: `grantExtraRound` returns the round it recorded and whether it recorded one.
    A grant the round already holds, with no decision recorded and the level still granting the round, stands: a retried `--extra-round` goes on to the continue.
    A refusal after this call recorded the grant says the grant was granted at round N and stands, and names the re-run without `--extra-round`.
    `TestCirclingVerb_Refusals` has the new row, and its blanket `f.grants != 0` check became a per-row `wantGrants`.
    The `continue` help text says a standing grant goes on to the continue.
  - F2: `rulingPrecondition` refuses rulings unless the cause is `decision` or the extra round was granted at this round, and unless the task's scope is closed.
    The stencil's `## Your rulings` says so.
    `TestSeam_JudgeRulings` has a scope-open row and a hard-cap-without-grant row, and each hand-on row names its reason.
  - F3: the arbiter stencil says the brief's decide step and the parent notice yield to the verb below it where the extra round is open.
  - F6: `TestSeam_JudgeRulings` carries two rulings, asserts two distinct slugs, and asserts both repeat on the second `Judge`.
  - F7: `extraRoundReading` reads "granted at round N, this round, and its continue is recorded: write the resume verdict" once a decision is recorded.
    The stencil says to write the `resume` verdict and run no verb then.
    `TestCall_SpawnPath` has a row for it.
  - F8: `EscalationFacts.GrantedHere` replaces every `GrantRound != 0 && GrantRound == Round` site in `AwaitsOperator`, `RuleBudget`, `extraRoundReading`, `rulingPrecondition` and the circling verb.
    `GrantCarried` is set from the grant's recorded escalation digest.
    Rows in `TestReadEscalationFacts`, `TestRuleBudget` and `TestEscalationEligible` pin it.
- F4: the discussion template, `darn-template-write.md`, both `darn-fragment-make-change` files and the discussion review rubric say a note whose body opens `The arbiter of run` is no parent decision.
  `lym board list` shows titles only, so the stencils name `lym board get` for reading the body.
- F5: `TestSettlementEventDraft` and a non-parallel `TestSettleEventDraft` in `internal/loomengine/arbiter_test.go`.
- F9: `RecordHardCapGrant` removes the grant file when its write or close fails.
  No test: no seam fails a write on a file the function itself creates, so this is not red-checked.
- F10: `orch-role.md` names the ruling notes and the extra round.
- F11: a row in `TestLoomArbiterSeam_AwaitsOperator` at autonomy full with the mark set, an open BLOCKING finding and no grant.
- F12: `withNote` carries a second note, and the row at :631 lists both.
- F13: dropped `AnotherCauseInASegmentHoldingAGrantIsAdmitted` with its `grant` field and setup.
- F14: `**Blast radius:** loom`.

## Red-checks

Each test below was run through `lym gate test --tier tier0` with the code it covers broken, and failed.

- `TestCirclingVerb_Refusals/a_refused_continue_after_the_extra_round_was_granted_says_the_grant_stands`: the grant-stands suffix removed from `refuse`.
- `TestSeam_JudgeRulings`, scope-open row and hard-cap row: the scope check and the cause check each disabled.
  The two-ruling rows failed with the finding id dropped from the slug key.
- `TestSettleEventDraft/ArbiterStrand`, `NumberedArbiterStrand`, and `TestSettlementEventDraft/ArbiterSpawn`: the strand branch disabled and the restep test widened to every arbiter settle.
- `TestGoDriver_Settle/an_arbiter_resume_carrying_a_note_files_that_note_once_before_the_run_goes_on`: the loop cut to one note.
- `TestLoomArbiterSeam_AwaitsOperator/a_marked_round_at_full_with_an_open_BLOCKING_finding_and_no_grant_has_its_extra_round_open`: the seam reverted to the mark alone.
- `TestRuleBudget/a_grant_carried_into_a_later_generation's_round_of_the_same_number_leaves_a_spent_continue_closed`: `GrantedHere` without its `GrantCarried` clause.
- `TestReadEscalationFacts/a_grant_recorded_over_an_escalation_since_rewritten_is_carried`: `GrantCarried` forced false.
- `TestEscalationEligible/pending_budget_whose_grant_at_the_same_round_number_was_carried_from_an_earlier_generation`: `AwaitsOperator` reading the round numbers alone.
- `TestCall_SpawnPath/awaiting_at_a_budget_escalation_whose_extra_round_was_granted_and_continue_recorded_says_so`: the decision branch of `extraRoundReading` disabled.

Each break was restored, and `git diff` showed only the intended changes before the commit.

## Self-check

Four forks returned a report, one per lens, saved as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness, MEDIUM: `GrantCarried` rests on file modification times. Fixed with the escalation digest.
- fix-code-correctness, LOW: no test of the consumers of a carried grant, nor of the "continue is recorded" reading. Fixed: rows in `TestEscalationEligible` and `TestCall_SpawnPath`.
- fix-consistency, LOW: the `continue` help text says the flag needs no grant yet. Fixed.
- fix-consistency, LOW: `loom-rubric-discussion-review.md` reads any `Decision for` note as an answer. Fixed.
- fix-proposal, MEDIUM: the same modification-time finding. Merged with the first, fixed.
- fix-proposal, LOW: the stands path skips the level's table verdict. Fixed: it holds only where the verdict is `lym`.
- fix-proposal, LOW: the note rule needs the note body, which `lym board list` does not show. Verified, fixed with `lym board get`.
- fix-proposal, LOW: the colon after the added clause in the two fragments reads as if the note runs none of them. Fixed: the clause is parenthesised.
- fix-affected-set, MEDIUM: the discussion review rubric twin. Merged with the consistency finding, fixed.
- fix-affected-set, LOW: the `continue` help text. Merged with the consistency finding, fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None reached me this round.
