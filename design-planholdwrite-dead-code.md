# Dead code: boardengine.planHoldWrite is reached by no main

`planholdwrite-dead-code` · Task · enhancement, board, testkit · running · Code-Burler-Review

The upkeep gate (`lym gate test --gate upkeep`, guard tier1) fails `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in cmd/lym/testonlycode_linux_test.go:98:

`internal/boardengine/ownerplan.go:261:6: internal/boardengine.planHoldWrite is reached by no main package of the module`

`planHoldWrite` is in internal/boardengine/ownerplan.go. Its only production caller is `WriteHold` in internal/boardengine/holdwrite.go, which no main reaches either; the other callers are in ownerplan_test.go.

Remove `planHoldWrite` (and `WriteHold` with it, if it stays uncalled) together with the tests that test only them, or give it its first caller.