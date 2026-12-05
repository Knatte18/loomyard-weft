# langtable ToolchainKinds and DependencyKinds are reached by no main package, so tier1 fails on main

`langtable-kinds-unreached` · Task · bug, farm · running · Code-Burler-Review

## Seen (board tidy 20261205T190407Z)

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (tier1, `cmd/lym`) fails on main since `language-table-farm` (`83bdab2c1`) landed:
`langtable.ToolchainKinds` and `langtable.DependencyKinds` (`internal/langtable/langtable.go`) are reached by no main package.
Only the registry coverage tests in `internal/farmlisten`, `internal/farmserve` and `internal/farmwire` call them.

## Idea

Give those coverage tests their list of kinds without a production function no main reaches,
for instance from a test helper beside the tests, or by having a production path that does run use the lists,
so the dead-code test passes on main again.
