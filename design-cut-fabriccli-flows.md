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
