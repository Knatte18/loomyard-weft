# fabriccore: one walk driver, the small tables trimmed and two unused fields gone

`cut-fabriccore-small-tables` · Task · enhancement, fabric · running · Code-Burler-Review

Decision record: [Sketch](decision-cut-fabriccore-small-tables.md)

Depends on: [`test-cut-fault-study`](design-test-cut-fault-study.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Part C1 of D11. Of D7 it builds the shared helpers with one walk driver, and the add, commit, checkout, clone, reconcile, records layout, warp binding, housekeeping, health and other small tables. Of D9 it builds the fields CodeHasOrigin and SeedDropped; internal/fabriccore/pairbranch_test.go sets CodeHasOrigin too, which D9 does not name. The helpers both parts use stand in takeover_test.go today and move to the helper file here. Of D6 it holds the one assignment removed in internal/fabricengine/pairbranch.go. The wait D11 gives for tent-out-5-rest is met. The hub orch holds the task as a draft until the verdict of test-cut-fault-study is read, and changes the part first if D2 changes.
Delivers: One helper file with the walk driver the later part uses, the small tables at a row per outcome, and both fields gone.
Exports: No production symbol is added. The walk driver is a test helper of the package.

The part changes these packages:

- internal/fabriccore (about 400 changed lines)
- internal/fabricengine (about 1 changed lines)
