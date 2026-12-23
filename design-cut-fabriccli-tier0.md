# fabriccli: trim the tier0 tests to the guards the package owns

`cut-fabriccli-tier0` · Task · enhancement, fabric · draft

Decision record: [Sketch](decision-cut-fabriccli-tier0.md)

Depends on: [`test-cut-fault-study`](design-test-cut-fault-study.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Part F1 of D11. Of D5 it builds the tier0 rows of the kept table and the tier0 tests of the Goes list. The hub flows are left to cut-fabriccli-flows. The wait D11 gives for tent-out-5-rest is met. The hub orch holds the task as a draft until the verdict of test-cut-fault-study is read, and changes the part first if D2 changes.
Delivers: The tier0 tests hold the anchor refusals, the role guard, the remover and the other guards D5 names, and nothing else.
Exports: No production symbol is added.

The part changes these packages:

- internal/fabriccli (about 80 changed lines)
