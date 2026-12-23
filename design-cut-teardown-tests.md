# pairteardown: extend the three tier2 flows, trim the tables over fakes and drop pairRemover

`cut-teardown-tests` · Task · enhancement, landing · draft

Decision record: [Sketch](decision-cut-teardown-tests.md)

Depends on: [`test-cut-fault-study`](design-test-cut-fault-study.md), [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Parts T1 and T2 of D11, one part by the operator's decision of ten parts. Builds D4 whole. Of D9 it builds the pairRemover interface, whose one implementation is fabricengine.Topology. It states the tier1 and tier2 rows D12 asks of T1 and T2. The fake recordingRemover goes, so its row in docs/research/no-fake-other-modules/loom-landing.md, the outcome in no-fake-other-modules.md and its entry in docs/research/README.md are updated here. The wait D11 gives for tent-out-5-rest is met. The hub orch holds the task as a draft until the verdict of test-cut-fault-study is read, and changes the part first if D2 changes.
Delivers: The three tier2 flows assert what D4 adds, the tables over fakes hold only rows that guard a risk, one tier0 table covers settleClaim, and removal calls the topology directly.
Exports: No production symbol is added.

The part changes these packages:

- internal/pairteardown (about 235 changed lines)
