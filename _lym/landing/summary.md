# Let the parent's circling call override a live arbiter hold

A run's parent can now settle a review escalation while the run's arbiter still judges it.
Before, `lym loom circling accept` and `continue` refused every caller but the arbiter while its in-flight marker stood,
so a run whose parent already had a settled answer sat idle up to the arbiter's deadline, about half an hour in the reported case.

Closes #412

## What changes

- **Circling verbs** (`internal/loomcli/circling.go`).
  At a Bouncer row the verbs take any caller other than the run's arbiter strand as the run's parent, which outranks the arbiter.
  The parent's call over a live hold records its decision, then ends the arbiter's attempt:
  it writes an `overridden` mark in the attempt directory, re-reads the in-flight marker, and stops the arbiter's strand.
  The run's driver then hands the stop on at once instead of at the deadline.
  The arbiter's own call still passes only while its attempt holds the stop.
  The JSON result names `arbiter_attempt_ended` for an attempt the call ended,
  or `arbiter_concluded_first` for one that had already concluded on its own.
- **Arbiter call** (`internal/shedarbiter/call.go`).
  An attempt that carries the `overridden` mark ends as a hand-on with the new cause `overridden` (`sheddriver.CauseOverridden`), whatever verdict its arbiter left.
  That hand-on withdraws no recorded decision, since the decision on record is the parent's own, and its question tells the parent to resume the run on it.
  A mark that lands after the start but before the strand is recorded makes the call stop the strand once the start returns.
  A later call that finds a live strand of an overridden attempt stops it instead of attaching and waiting.
- **Arbiter records** (`internal/loomengine/arbiter.go`) gain `MarkArbiterOverridden` and `ArbiterOverridden`.
- **Shuttle runner** (`internal/loomcli/looparm.go`): `pairShuttleRunner` is split out of `stepStopRunner` so the circling verb can stop a strand.
- **Orch role text** (`contracts/orchrole/role-run-calls.md`, `role-chases.md`) tells the orch to record a settled answer over a live hold and run `lym loom resume` once the stop's hand-on arrives.
  A hand-on with cause `overridden`, or the arbiter's own hand-on after `arbiter_concluded_first`, is no fault.

## Design decisions

- Of the two remedies the issue proposes, this takes the first: the parent's call overrides the hold.
  The other, an arbiter that first checks whether its findings are settled on the branch, is not built.
- The verb records first and ends the attempt second.
  An arbiter conclusion can land between the two, and at a budget escalation the budget rules close, it withdraws a pending decision.
  So the verb reads the decision again after every override:
  - gone after the arbiter's own `resume` conclusion: the resume applied it, and the call succeeds;
  - gone otherwise: the call refuses and names `lym loom circling <verb> <slug>` to record it again;
  - gone after a failed end: the call refuses, naming both outcomes and `lym loom status`;
  - unreadable: the call refuses and asks for a re-run;
  - standing after a failed end: the call refuses, says the decision stays recorded, and names the attempt's deadline.
- The verbs check no parent identity: any caller that is not the run's arbiter strand counts as the parent.
- The `overridden` mark and cause are read only by the same binary's circling verb and arbiter call,
  so a revert leaves at most an ignored mark file and an unknown cause string in an old envelope.

## Tests

- `TestCirclingVerb_Records`: the parent's accept and continue over a live hold,
  a call after an attempt that concluded first and left the decision standing, and one whose decision the arbiter's resume applied.
- `TestCirclingVerb_Refusals`: a failed end of the attempt, a decision withdrawn by an attempt that concluded first or was still concluding,
  a failed end whose decision is no longer pending, and a decision that does not read.
  The old rows that expected a refusal under the hold are replaced.
- `TestCall_Rerun`: an overridden attempt hands on as `overridden` over its arbiter's resume verdict,
  and a live strand of an overridden attempt is stopped without an attach.
- `TestCall_VerdictOutcomes`: an overridden attempt's hand-on keeps a decision the budget rules close.

## To check by hand

- An arbiter conclusion that lands between the parent's record and the override can withdraw the parent's fresh decision
  (`internal/loomcli/circling.go`, `circlingVerb`):
  confirm the re-read after the override reports a withdrawn or applied decision truthfully at a budget-closed escalation.
- A strand the arbiter records after the parent's first marker read could run on after the override
  (`internal/loomcli/circling.go`, `endArbiterAttemptAt`; `internal/shedarbiter/call.go`, `settleExisting`):
  confirm that strand is stopped.
- The guard that keeps an overridden hand-on from withdrawing the parent's decision (`internal/shedarbiter/call.go`, `handOnWith`):
  confirm the new `TestCall_VerdictOutcomes` row fails with that guard removed.
- The orch role text on a held stop (`contracts/orchrole/role-run-calls.md`, `role-chases.md`):
  confirm both tell the orch to record over a live hold rather than wait for the deadline.
- The orch role text's fault paragraph (`contracts/orchrole/role-run-calls.md`):
  confirm `overridden`, and the hand-on after `arbiter_concluded_first`, are named as no fault.
- No end-to-end run exercised an override against a live arbiter strand; try one on a run escalated at a Bouncer row.

## Merge danger

**Door:** two-way
**Blast radius:** arbiter

A mistake here breaks the arbiter call and every `lym loom circling accept` and `continue` at a Bouncer row,
which now ends the arbiter's attempt and has new refusals and result keys.
