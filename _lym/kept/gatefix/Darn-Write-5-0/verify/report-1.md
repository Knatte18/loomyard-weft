These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-pause-gate/.lym/verify/verify-2.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet:
cmd/lym/filelength_test.go:118: `PATTERN-file-length` violated:
internal/battencli/arm.go: 1109 lines, past its ratchet entry of 1107; cut it to 1107 lines or fewer, or split the file
internal/beamcli/dobbydeps.go: 1139 lines, past its ratchet entry of 1137; cut it to 1137 lines or fewer, or split the file

github.com/Knatte18/loomyard/cmd/lym.TestTierPurity_UntaggedTestsSpawnNothing:
cmd/lym/tierpurity_test.go:142: gitexec exports run function RunGitContext, but bannedTokens has no "gitexec.RunGitContext" token — add it to bannedTokens in cmd/lym/tierpurity_test.go
cmd/lym/tierpurity_test.go:142: gitexec exports run function RunContext, but bannedTokens has no "gitexec.RunContext" token — add it to bannedTokens in cmd/lym/tierpurity_test.go
cmd/lym/tierpurity_test.go:142: gitexec exports run function RunWithinContext, but bannedTokens has no "gitexec.RunWithinContext" token — add it to bannedTokens in cmd/lym/tierpurity_test.go

github.com/Knatte18/loomyard/cmd/lym.TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain:
cmd/lym/testonlycode_linux_test.go:130: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-pause-gate/internal/gitexec/gitexec.go:557:6: internal/gitexec.RunWithin is reached by no main package of the module -- a function only tests call lives in a _test.go file or a test-support package, never a prod...

gate test: failed runs: guard tier0 (exit 1), guard tier1 (exit 1); the exit code is guard tier0's
