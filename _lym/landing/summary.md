# Plan review checks cards against their rules; stuck fix loops escalate

Plan review now checks each card against the facts and rules that govern it.
The review fix loop hands a finding it cannot close to the orch role, and a ruling that recasts cards back to Plan-Write, instead of spinning.

Closes #329
Closes #339
Closes #337
Closes #331
Closes #330
Closes #344
Closes #360
Closes #336

## What changes

**Plan review reads what a card touches.**
`loom-rubric-plan-review.md` gains checks for each case below.

- A file or test a card deletes, empties or narrows is read whole, not judged from the card's account of it.
  A test the card's list leaves out, or drops with no reason, is a finding.
  So is an unexported member's test whose new location cannot reach the member.
  A narrowed setup is read against every check of the test.
- Each card is read against the decisions in `00-overview.md`.
- The PATTERN check covers the entries that govern the paths the card touches, whether or not the plan names them,
  and the named exceptions those entries allow.
- A size goal the cards cannot reach is a finding, as is one no card's budget carries.
  One that the staying tests make unreachable is a `decision` finding that names the reachable figure.
- A card that writes a hub-wide config module is a `decision` finding, since a task session's write there is refused.

`loom-block-plan-cards.md` makes plan writing carry the matching duties.
A card that deletes or empties a test file lists every test in it and where each goes.
A card that narrows a test's setup states that every check still holds.
A task with an aggregate goal gets a plan overview that states which cards cut, each one's line budget and the tests kept.
`loom-template-plan.md` has the plan writer check such a goal before writing cards,
and send an unreachable goal or a hub-wide config write to the orch role, which records a changed goal or names who applies the write.

**A carried finding deferred twice escalates.**
The Bouncer in `internal/shedadapters` now treats a round as a stalemate when its fixer deferred a MEDIUM or BLOCKING finding that carries a finding the fixer deferred in the round before.
The check runs below the soft-cap window and only when no escalation record exists for the round.
The escalation detail names each finding and the fixer's reason.
`burler-step-fix.md` has the fixer write a deferral reason that names what would close the finding, for a reader who sees nothing else.
`orch-role.md`, the arbiter and the escalation stencils say what to do with the new stalemate:
record the decision the deferral reason asks for before a continue.
After code review has begun, a call can no longer amend the plan or the task's scope,
so `orch-role.md` has the orch role rule a re-deferred finding in scope with `lym loom circling continue <slug> --in-scope <finding-id>` when the board entry and decision record already ask for it,
and file every other call as a board note.

**A ruling that recasts cards goes back to Plan-Write.**
The fixer leaves such a ruling undone and tells the orch role once with `lym creel post --parent`, naming the finding and the parts recast.
The orch role records the ruling as an `--amends-plan` decision and runs `lym loom goto --to Plan-Write` and `lym loom resume`, never a goto onto Plan-Burler-Review.

**Review findings on aggregates and hub-wide writes.**
`burler-review-format.md` requires a finding on an aggregate, such as a net count of lines, to name the measurable bar, the starting count, the target and the verified candidates.
When the verified candidates fall short, the finding is a `decision` that offers accepting the reachable figure or keeping the bar at a stated cost.
A `fix` never asks for a write to a hub-wide config module; such a finding is a `decision` for the hub orch or the operator.
The discussion template and the discussion-review rubric apply the same hub-wide rule to the decision record.

## Design decisions

- The re-deferral check reuses the existing `stalemate` cause rather than adding a sixth, so the five legal `EscalationCause` spellings stay as they are.
  The arbiter still rules a stalemate as it rules `circling`, with an added branch for deferred findings,
  and the brief keeps its layout with a new detail text.
- `deferredBlockingFindings` now builds on a new `deferredReviewFindings`, which returns every deferred finding with its reason.
  Its behaviour for BLOCKING findings is unchanged.
- A review of either round that does not read makes the check return no detail, so the round settles as it would without it.
- `loom.review.stalemate_rounds: 0` turns off only the unchanged-rounds check.
  A re-deferred carried finding still escalates.
  The config template, `ReviewConfig`, `shedrecipe.Env` and `docs/overview.md` say so.
- The new check has no config key of its own: a finding the fixer cannot close never closes in a later round.

## To check by hand

- Whether `contracts/orchrole/orch-role.md` gives the orch role a rule for a fixer's Plan-Write hand-back that fits every place the fixer can hand one back.
- Whether the stalemate route in `orch-role.md`, `loom-template-arbiter.md` and `bouncer-template-escalation.md` names a decision verb that code review refuses once the scope is closed.
- The stencil changes are prompt text with no test that runs a model on them, so read the new rubric and fixer wording for whether each rule reads as intended.
  `internal/shedadapters/bouncer_stalemate_test.go` covers the new stalemate check.

## Merge danger

**Door:** two-way
**Blast radius:** bouncer

The radius also covers the review stencils and the meaning of `loom.review.stalemate_rounds`.
Any review loop whose fixer defers a carried MEDIUM or BLOCKING finding twice now escalates where it did not before.
