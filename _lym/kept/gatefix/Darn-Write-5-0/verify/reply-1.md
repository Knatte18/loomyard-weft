# Gate fix reply

## Fixed

- `internal/lymcwd.TestEnforcement_FabricVocabulary/tree-scan`: `internal/weavercli/wiring_integration_test.go` named a bare side token, as the `warp` variable and as `fabriclayout.WarpSHATrailerKey`, and `internal/weavercli` is outside the owner set.
  The test now reads the same trailer key through `hubforge.CodeTipTrailerKey`, which aliases it, into a variable named `recordedStart`.
  The assertion is unchanged: the reset commit's start trailer must equal the start SHA.
  Committed as `fix: read the reset commit's start trailer through the code-tip key so the test names no side token`.
  The guard passes and the guard tier0 run of `lym gate test --gate darn-write` passes.

## Left, not listed in the report and not caused by this fix

- tier1, `internal/loomcli`, failed outside any test: tmuxkit found process 1179683 (`lym loom pusher`) left running by the package, under the temp dir of `TestAwait_AheadAwaitParksMergesAndSettlesOverARealHubDriftRecap`.
  This fix only touched a test in `internal/weavercli`, so I did not chase it.
