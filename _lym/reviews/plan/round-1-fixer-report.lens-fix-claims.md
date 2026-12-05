```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added or rewrote holds against the code at HEAD (fix-claims lens).

no findings

Every claim the fix added or rewrote matches the code:
- **Card 6: env entry in `runRequest`.** `internal/farmserve/runner.go:164-165` appends `JUnitFileEnv=junitFilePath(opts.RunDir)` to the final `Set` only when `request.JUnitResults` is set. This is the code the new sentence "Batch 5 built this card's farm side to this spec" points at.
- **Card 6: `runSession` has `sendResults`, nil to send none.** True at `internal/farmserve/runsession.go:99-100`.
- **Card 6: `TestRunnerMode` has its subtest widened.** `internal/farmserve/runner_integration_linux_test.go:194,214,232` sets `JUnitFileEnv=/elsewhere` and expects `&lt;runDir&gt;/&lt;FarmRunTmpName&gt;/junit.xml`.
- **Card 6: `TestSocketWithAFarm` covers the send through card 7's relay.** `internal/farmlisten/socket_integration_linux_test.go:87-104` has a `ReceiveResults` output and sends requests with `JUnitResults`.
- **Card 8: `ReceiveResults` returning nil lets the run finish with its result, and an error ends it as an output error does.** `internal/gateslot/farmlease.go` `readRun` keeps looping on nil and returns `farmRunEnd{outputErr: err}` on an error. That error becomes the `write the farm run's output` error in `Run`.
- **Card 8: 32 MiB.** `internal/farmwire/messages.go:17` has `MaxResultsFileBytes = 32 &lt;&lt; 20`.
- **Card 8: the `doc.go` pytest paragraph and the `docs/gate-farm.md` vstest line.** Both exist as the review quoted them: `internal/gatecli/doc.go` near line 556, and `docs/gate-farm.md`'s line "A vstest tier that asks for a TRX results file, or runs more than one invocation, stays on the hub's machine too."

Throwaway repositories created: none.

Tool calls:
1. Grepped the farmserve tests for the subtest, the socket test's location, `MaxResultsFileBytes`, and the `runner.go` env span. My context did not hold the test files, `farmwire`, or `runner.go`.
2. Grepped `internal/farmlisten/socket_integration_linux_test.go` for results-chunk coverage. My context did not hold that test.
