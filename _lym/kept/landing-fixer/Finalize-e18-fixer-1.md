verdict: fixed

## Parent changes

## Fixes

- `74c792fa2` fixes `TestCLIForm_EveryCommand`: the `lym fabric remove` Long page is back to 1999 bytes, under the 2000-byte cap, because the own-branch paragraph is dropped from it; the package doc in `internal/fabriccli/doc.go` already carries that paragraph. `removeFields` sets its optional string keys from one map instead of one if block per key, so `internal/fabriccli/fabric.go` drops to 1128 lines, under its ratchet entry of 1132.
- `1bee0206b` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `seedPushCause` moves from `internal/fabricengine/destroy.go` to `internal/fabricengine/cloneflow.go`. It only words a seed push failure and runs no destructive primitive. `destroy.go` drops to 2971 lines, under its entry of 2986, and the ratchet entries of both files are lowered to their new counts. An earlier try moved `ResetParentToOrigin` to `landing.go` instead, but `TestNoDestructiveBypass_FabricengineProductionSource` refused its `.ResetKeep(` outside `destroy.go`, so that move was undone before the commit.
- Not fixed: a tier-2 run of `./cmd/lym` also fails `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` on `internal/hubevents.ReadSpan`, which no main package calls. `ReadSpan` came from `main` at the task base `7c522b881`, and this task's diff never touches `internal/hubevents`. The landing gate never ran that test and does not name it, so finalize mode leaves it alone. It needs a fix on `main`. Every other test in `./cmd/lym`, `./internal/fabriccli` and `./internal/fabricengine` passes at tier 2.
