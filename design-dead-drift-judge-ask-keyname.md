# Dead code: driftengine.JudgeAskParentKeyName has no caller from a main

`dead-drift-judge-ask-keyname` · Note · enhancement, drift

Test: TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain (cmd/lym/testonlycode_linux_test.go), upkeep gate 2026-12-07, reports `internal/driftengine.JudgeAskParentKeyName` (internal/driftengine/config.go) reached by no main package. Its last caller likely went with the orch role files and stopclass.RenderActionsAt that commit 382252259 (autonomy-answerer) removed. Remove the function, or give it its first production caller.