# fabriccli: gather the hub tests in the add, push and sync flow and delete the rest

`cut-fabriccli-flows` · Task · enhancement, fabric

Decision record: [Sketch](decision-cut-fabriccli-flows.md)

Depends on: [`cut-fabriccli-tier0`](design-cut-fabriccli-tier0.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Part F2 of D11. Of D5 it builds the broad tests, the hub rows of the kept table and the hub tests of the Goes list, with the two unreachable-origin steps in TestCommand_PushAndSyncFlow.
Delivers: The broad tests D5 names hold the package's wiring, and the other hub scenarios are gone.
Exports: No production symbol is added.

The part changes these packages:

- internal/fabriccli (about 200 changed lines)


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
