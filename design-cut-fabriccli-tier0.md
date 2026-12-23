# fabriccli: trim the tier0 tests to the guards the package owns

`cut-fabriccli-tier0` · Task · enhancement, fabric · running · Code-Burler-Review

Decision record: [Sketch](decision-cut-fabriccli-tier0.md)

Depends on: [`test-cut-fault-study`](design-test-cut-fault-study.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Part F1 of D11. Of D5 it builds the tier0 rows of the kept table and the tier0 tests of the Goes list. The hub flows are left to cut-fabriccli-flows. The wait D11 gives for tent-out-5-rest is met.
Delivers: The tier0 tests hold the anchor refusals, the role guard, the remover and the other guards D5 names, and nothing else.
Exports: No production symbol is added.

The part changes these packages:

- internal/fabriccli (about 80 changed lines)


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
