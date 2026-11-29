---
round: 2
focus:
  - "internal/gatecli/green.go (subtract, covered, recordInertCarried, recordPass, with): can a --gate finalize call on a tree skip a tier on any entry that no run on that exact tree produced? Trace the order where a call of another gate key or a key-less --all call carries over an inert-only diff on the same tree first, and check entries already recorded in the green record."
  - "internal/gatecli/scope.go (diffBaseGroups, computeScope) with its callers in scope.go and dotnetscope.go: when the finalize gate key has a computed scope such as diff, can a green ancestor's tree decide that a tier is skipped or narrowed?"
  - "Tests in internal/gatecli/scopes_integration_test.go: does each Finalize exact-tree behavior the diff adds have a row that would fail without it, including call order across gate keys and a repeated Finalize call on an unchanged tree?"
  - "internal/gatecli/doc.go, the code comments in internal/gatecli, docs/dotnet-hub.md and _lym/landing/summary.md: does each claim about when Finalize's gate reuses a pass match what the code does, and does any other doc of gate.inert_paths describe the carry as applying to every gate?"
---
