---
round: 2
focus:
  - "`docs/research/bug-hunt-gate.md` preamble (outcome and status) and its index entry in `docs/research/README.md`: do they agree with each other and with which filed faults the diff fixes, as `PATTERN-research-preamble` requires?"
  - "`internal/gatecli/test_integration_test.go`, the `TestGateTest_LiveFlowsOverOneHub` group and its stand-in helper role: is there a case where a nested `lym gate test` that descends from the holding gate runs in the held slot without acquiring, beside the case where a sibling's slot is not inherited, and does each case fail if its behaviour breaks?"
  - "`internal/gatecli/doc.go`, the slot hold's Bound lines: does the stated longest hold match what `internal/gatecli/build.go` does, including `rerunCrashedBuild` and each build run's `gate.build.timeout_min`, and the tier's three runs?"
  - "The comments on `acquireSlot` in `internal/driftengine/steprun.go` and on `PlacementFacts.InheritedSlot` in `internal/gatecore/detach.go`, and any other text describing slot inheritance: do they match the rule that `Pool.Inherited` applies and that `placeCall` records?"
---
