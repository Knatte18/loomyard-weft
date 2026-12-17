---
round: 2
focus:
  - "Cards 2, 3, 22 and 23: card 3 declares `scankit.NetworkModuleDir` and `scankit.NetworkModulePath`. Does every card that names the module's directory or import path, including a replace target, an owner directory and a test-directory mapping, build it from those constants, as PATTERN-code-conventions requires?"
  - "Decision record D5 says lym's tests may import the module's test support and no non-test lym file does. `internal/testkit/farmkit/peers.go` is a non-test file that imports `releasekit` today, and the shared decision `farmkit-imports-the-module-kit` in `00-overview.md` and cards 14 and 21 concern it. Do the plan and the decision record agree on whether that import is allowed?"
  - "Decision record D7 has every repository-wide scan apply D4's counterparts as owners. `scankit.Walk` with no Roots walks the repository root, `lymnet/` included (`internal/testkit/scankit/scankit.go`). Does card 21 enumerate the unrooted walks as well as the rooted ones, and does each walk whose failure line names a lym owner (for example in `cmd/lym/tolerantrecords_test.go` and `cmd/lym/tierpurity_test.go`) name the module's counterpart for a module file?"
  - "Where a card's change makes a comment or package document false or leaves one missing: the tier-reader comments after card 1 admits `tiercheck.Require`, and the new package `internal/netstate` of card 11 with its line in the `docs/overview.md` package tree. Are they covered?"
  - "Card 17: is the order in which `deriveTargetSet` calls `NestedModules` and lists modules such that every fallback branch the card describes can be reached?"
  - "Cards 6 and 22: what bounds a module file that takes the unstarted command from `spawn.Command` and starts it itself, and is that bound stated?"
---
