# fabriccore: trim the push, pull, Bolt, merge, removal, teardown and takeover tables

`cut-fabriccore-push-merge` · Task · enhancement, fabric

Decision record: [Sketch](decision-cut-fabriccore-push-merge.md)

Depends on: [`cut-fabriccore-small-tables`](design-cut-fabriccore-small-tables.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Parts C2 and C3 of D11, one part by the operator's decision of ten parts, over the helper file of cut-fabriccore-small-tables. Of D7 it builds the push, pull, replay, Bolt, failed-push record, origin judge and targets, ended runs and records reads, and the merge, landing, removal, teardown, takeover and anchor tables. TestPlanBoltSquash, TestCheckSquashedChain, TestBoltSquashRule and TestRealignVerdict keep their names.
Delivers: These tables hold a row per outcome that guards a risk, and the package's cut is whole.
Exports: No production symbol is added.

The part changes these packages:

- internal/fabriccore (about 650 changed lines)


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
