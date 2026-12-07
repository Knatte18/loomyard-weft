# Dead code: loomengine.RaddleAutoApproveKeyName has no caller from a main

`dead-loom-raddle-approve-keyname` · Note · enhancement, loom

Test: TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain (cmd/lym/testonlycode_linux_test.go), upkeep gate 2026-12-07, reports `internal/loomengine.RaddleAutoApproveKeyName` (internal/loomengine/keys.go) reached by no main package. Its last caller likely went with the orch role files and stopclass.RenderActionsAt that commit 382252259 (autonomy-answerer) removed. Remove the function, or give it its first production caller.