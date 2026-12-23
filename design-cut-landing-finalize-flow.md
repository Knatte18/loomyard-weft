# landingshed: real-gate steps in TestFinalize_OverRealHub, and the Finalize tests they replace

`cut-landing-finalize-flow` · Task · enhancement, landing

Decision record: [Sketch](decision-cut-landing-finalize-flow.md)

Depends on: [`test-cut-fault-study`](design-test-cut-fault-study.md), [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md), [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Part L1 of D11. Of D3 it builds the five steps of the broad test, the rows steps 1 to 3 replace, and every Finalize, pre-merge and commit-status test no later part names. The shared fixtures move to a helper file. A stand-in row this part empties in docs/research/no-fake-other-modules/loom-landing.md is updated here. The wait D11 gives for tent-out-5-rest is met.
Delivers: One flow that lands over a real hub with a real gate, and a helper file the later landingshed parts use.
Exports: No production symbol is added.

The part changes these packages:

- internal/landingshed (about 300 changed lines)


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
