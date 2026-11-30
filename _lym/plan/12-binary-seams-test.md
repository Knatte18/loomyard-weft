# Card 12 — binary-seams-test

**Create:**
- `plan:cmd/lym#TestBinary_RunsFabricVerbsWithTheSeamsInstalled` -> `func TestBinary_RunsFabricVerbsWithTheSeamsInstalled(t *testing.T)`

**Uses:**
- `cmd/lym#TestInstallPauseGate_HoldsOnlyARunsOwnVerbs`
- `cmd/lym#newRoot`
- `internal/fabricengine#HubWorkspacePath`

**Intent:** Show, on a real hub, that the lym binary installs the seams this chain makes fabric depend on (D13's criterion for `cmd/lym`).
`TestPersistentPreRunE_InstallsSeams` reads the install calls in `main.go`, but the installs are skipped under `testing.Testing()`, so only the built binary runs them.

`TestBinary_RunsFabricVerbsWithTheSeamsInstalled` (tier1, parallel: it installs nothing in its own process) builds the binary with `lymbin.Build`, builds a hub with `hubforge.CopyHub`, and runs the binary in the hub's prime with `lymbin.Run`:

- `lym fabric pull`, a verb `Fabric.Pull` refuses before anything when the run-records paths are unsupplied, exits zero and prints no `run_record_paths` refusal, so the required seams are installed.
- With the hub workspace file at `HubWorkspacePath` removed first, `lym fabric reconcile`, which regenerates that file, exits zero and leaves the file written, so the workspace builder is installed; the file carries the "tasks" member only the IDE module's builder adds.

The hub has no pair, so neither verb starts a detached push.
It adds nothing to a tier0 run.

**Commit:** 12: cmd/lym: run fabric verbs through the binary to show its seams are installed
