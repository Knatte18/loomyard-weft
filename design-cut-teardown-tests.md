# pairteardown: extend the three tier2 flows, trim the tables over fakes and drop pairRemover

`cut-teardown-tests` · Task · enhancement, landing · running · Code-Burler-Review

Decision record: [Sketch](decision-cut-teardown-tests.md)

Depends on: [`test-cut-fault-study`](design-test-cut-fault-study.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Parts T1 and T2 of D11, one part by the operator's decision of ten parts. Builds D4 whole. Of D9 it builds the pairRemover interface, whose one implementation is fabricengine.Topology. It states the tier1 and tier2 rows D12 asks of T1 and T2. The fake recordingRemover goes, so its row in docs/research/no-fake-other-modules/loom-landing.md, the outcome in no-fake-other-modules.md and its entry in docs/research/README.md are updated here. The wait D11 gives for tent-out-5-rest is met.
Delivers: The three tier2 flows assert what D4 adds, the tables over fakes hold only rows that guard a risk, one tier0 table covers settleClaim, and removal calls the topology directly.
Exports: No production symbol is added.

The part changes these packages:

- internal/pairteardown (about 235 changed lines)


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
