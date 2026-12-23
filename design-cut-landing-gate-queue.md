# landingshed: trim the gate, fixer, batch, queue and parent lock tests

`cut-landing-gate-queue` · Task · enhancement, landing

Decision record: [Sketch](decision-cut-landing-gate-queue.md)

Depends on: [`cut-landing-finalize-flow`](design-cut-landing-finalize-flow.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Parts L2 and L3 of D11, one part by the operator's decision of ten parts. Of D3 it builds the gate, verify, fixer, fix review and realign rows and the batch, queue, gather, join, pre-verify and parent lock rows, with what cut-landing-finalize-flow leaves of the verify, unlocked and pre-verify tests. The realign tests of aheadalign_test.go are not on D3's lists, so D2 decides them. Of D9 it builds queueUpkeepOrder with its step type and order test; the comment in runQueueUpkeep keeps the reason for the order. A stand-in row this part empties in docs/research/no-fake-other-modules/loom-landing.md is updated here.
Delivers: The gate, fixer, batch and lock tests hold only rows that guard a risk, and queue upkeep is two calls in a row.
Exports: No production symbol is added.

The part changes these packages:

- internal/landingshed (about 200 changed lines)


## Changes to D2

`docs/research/test-cut-fault-study.md` measured the earlier cuts and keeps the rule in D2 with these two additions.
They win over D2 and over any fate of a test that the record gives under it.

1. D2 has a fifth risk: a record or a run state is written wrong.
   A narrow test that alone guards against that stays, or its assertion moves into a kept flow.
2. A refusal is judged once per verb that must make it, not once per rule:
   a table over the pure rule does not show that a verb asks it.
   Before you delete a test of a refusal, name the kept test that drives the same refusal through the same verb.
   When a fake loses a field, do so for every test that set the field.

Where nothing kept covers such a break, add a row or an assertion to an existing flow, never a new narrow test.
