---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The withdraw runs on every hand-on of the call, not only on a resume the precondition refuses, since the arbiter's own hand-on, a timeout or a worktree problem leaves the same closed decision pending. It is skipped for an attempt that already saved its envelope, so a decision the parent records later is kept, and for a stop whose facts do not read."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed row wanting an error from a missing record is wrong: ReadFixerAttempts answers a zero record for an absent file (internal/landingshed/fixerattempts.go), so the row wants ErrNoFixReviewHalt, and an undecodable record covers the read error."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The proposed test showed that the board refuses every note the filer wrote, because it carried no type label, so the filer now files it with the label bug and the by-hand way forward names a type label."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
---

# Fixer report, round 1

## What changed

- F1: `shedadapters.WithdrawCirclingDecision` archives the pending decision.
  `shedarbiter` calls it on a hand-on over a budget decision the rules close, through the new `Deps.WithdrawCirclingDecision`.
  The "recorded decision stands" clause is gone from the question and the change description.
- F2: `lym loom arbiter` files the deferred-findings note before it prints a resume, and errors when the filing fails.
- F3: `RuleBudget` closes the accept when fewer findings are deferred than BLOCKING entries are open.
- F4: the Bouncer's `Unattended` and the circling verb's level read fail closed.
- F5: every escalation record carries both marks, and a record with neither reads as an unread input.
- F7, F9: `_lym/landing/summary.md` says `one-way` and blast radius `loom`; `lym loom validate-description` passed.
  The description also records the other behaviour changes of this round.
- F8, F11, F12, F13: the missing tests are added.
- F10: the note filer is tested and now files the note with a type label.
- F14: the live gate is read once for an escalation it causes.
- F15: a failed filing carries the note's title and body.
- F16: the fixer report records nothing that links it to its review, so the modification-time check stays and its doc comment names the checkout limit.
- F17, F18, F19, F20: role text, spec, stencil and help wording.

- Comment repair after the gate's findings: three doc comments wrapped mid-sentence now hold one sentence per line,
  in `readers_integration_test.go`, `shedadapters/circling.go` and `shedrecipe/recipe.go`.
  The change is comment text only, committed on its own.

Gate: tier 0 and tier 1 passed for the changed packages and `contracts/...` before the comment repair.
After it, tier 0 passed for `internal/shedadapters`, `internal/shedrecipe` and `internal/arbiterstop`.

The verify command then failed on `TestGofmt_ModuleFilesAreFormatted`:
one row of `internal/arbiterstop/budget_test.go`, added for F3, lacked a space.
`lym loom fmt` fixed it, committed on its own, and tier 0 passed for `internal/testkit` and `internal/arbiterstop`.

## Self-check

All four forks reported.

- fix-consistency 1 (MEDIUM, withdraw at non-budget stops): fixed as proposed, by gating on a read that says the cause is budget.
- fix-consistency 2 (LOW, "only the parent" twins): fixed.
- fix-consistency 3 (LOW, unread level in comments and refusals): fixed.
- fix-consistency 4 (LOW, arbiter stencil against the count bound): disputed, `every fix worse`.
  The stencil hands on when every entry is matched to a deferred finding and the accept is closed (`contracts/stencils/loom/loom-template-arbiter.md`, `budget` rules).
  Under the count bound that still hands on, which is the safe direction, and the budget facts name the reason the accept is closed.
  A continue there would change the stencil's stated order.
- fix-affected-set 1 (LOW, `escalateUndecided` comment): fixed.
- fix-affected-set 2 (LOW, `bouncer.go` comments): fixed.
- fix-affected-set 3 (LOW, recipe comments): fixed.
- fix-affected-set 4 (LOW, `docs/overview.md`): fixed.
- fix-code-correctness 1 (MEDIUM, withdraw bound): fixed, same change as fix-consistency 1.
- fix-code-correctness 2 (LOW, refusals state an unread level as unattended): fixed.
- fix-code-correctness 3 (LOW, fail-closed branches undriven): fixed, with a `wire` assertion and a `circling accept` row over a real hub.
- fix-proposal 1 (MEDIUM, help omits the decision exception): fixed.
- fix-proposal 2 (LOW, refusal text over an unread level): fixed, same change as fix-code-correctness 2.
- fix-proposal 3 (LOW, session driver treats a filing failure as the planned hand-off): fixed in the driver stencil.
- fix-proposal, outside its lens (no severity; weighed as LOW, a decision recorded by someone else while the arbiter runs would be withdrawn): deferred.
  A circling decision file does not record who wrote it, so the call cannot tell the two apart without a change to the record's format.

## Disputed

Empty for the review's findings.
The one disputed self-check finding is listed above.

## Deferred

No review finding is deferred.
The one deferred self-check item is listed above.

## Rulings

Empty.
