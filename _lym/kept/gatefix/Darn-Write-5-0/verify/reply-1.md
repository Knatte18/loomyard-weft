Fixed: `TestLoomcliTests_StayWithinTheBuilderCallCap` (333 builder call sites, cap 324).

The new `lintStepParentMerge` step in `internal/loomcli/lintfamily_integration_test.go` made ten direct `gitkit` call sites.
It now routes its git commands through one local `git` closure and writes the overview with a local `writeOverview` helper, so it makes one call site.
The cap, the test and every case's assertions are unchanged.
Committed as `fix: cut the parent-merge lint step's fixture builder calls under the loomcli cap`.

`lym gate test --gate darn-write` then passed: tier1, vet and the tier0 guards all exited 0.
It reported no other failure.
