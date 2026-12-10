# loomcli remaining tier1 tests as one broad test per family, the rig, a builder-call cap and the package figures

`ts-loomcli-families` · Task · enhancement, loom, docs

Decision record: [Sketch](decision-ts-loomcli-families.md)

Depends on: [`ts-loomcli-parent-push`](design-ts-loomcli-parent-push.md)

Filed from the Sketch `ts-loomcli-collapse`.

Takes: internal/loomcli's other tier1 tests, 68 top-level tests in 49 files (each opening with tiergate.Require(t, 1)), less the hub steps ts-loomcli-parent-push cut; the four tier2 tests in integration_parkedresume_test.go, integration_driverbootstrap_test.go, smoke_driverstrand_test.go and smoke_test.go; the stencilkit.SeedInto calls of tier1 and tier2 hubs (autonomy_integration_test.go, wiring_publish_integration_test.go, integration_driverbootstrap_test.go and any other that builds a hub), stencilpins_integration_test.go keeping its own seed; internal/fabricengine/builderbudget_test.go as the model of the cap. Of D2 it builds the step rule over the tier2 tests, per D9. Of D6 it builds the fold into families, the serial t.Setenv tests and their bounds, every step kept but those ts-loomcli-parent-push cut. Of D7 it builds every hub but the queue hubs ts-loomcli-queue-flows registered.
Delivers: One broad test per family or hub shape, each split only as D1's 6 s bound requires, each over one hub copy where its steps share one; the serial tests D6 keeps apart, each at most 1 s alone or the bound D6 lets it raise, summing at most 6 s; every tier1 and tier2 hub a copy of a registered template with its stencils from the per-binary cache; a tier0 test that fails when the package's test files hold more internal/hubforge and internal/gitkit call sites than a cap set to the count the change leaves; the four tier2 tests under D2; D1's package figures, three tier1 and three tier2 calls under its overlap and load rules with their medians, the serial times and their sum, and the traced git process count before and after; its D10 update recording the outcome of the split's work as a whole.
Exports: No production symbol: the cap constant and the counter are test-only, called by the tier0 cap test in this part; the family tests' registrations are test-only, called by the family tests in this part.

The part changes these packages:

- internal/loomcli (about 1460 changed lines)
- docs/research (about 25 changed lines)
