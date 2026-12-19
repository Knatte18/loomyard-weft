# Card 29 — beam-cli-flow

**Create:**
- `internal/beamcli/cli_integration_test.go`
- `plan:internal/beamcli_test#TestCLI_EachVerbReachesItsOwnRefusal` -> `func TestCLI_EachVerbReachesItsOwnRefusal(t *testing.T)`

**Delete:**
- `internal/beamcli/create_integration_test.go`
- `internal/beamcli/land_integration_test.go`
- `internal/beamcli/start_integration_test.go`
- `internal/beamcli/dobby_integration_test.go`

**Uses:**
- `internal/beamcli/export_test.go`

**After:**
- `26-beam-rig`

**Intent:**
Add `internal/beamcli`'s one `tier1` CLI flow that reaches each verb's own refusal through a real hub (D4), folding the four refusal files.

`internal/beamcli/cli_integration_test.go` is a `tier1` file of the external package `beamcli_test`, like the four it replaces.
`TestCLI_EachVerbReachesItsOwnRefusal` is a table over the `BeamHub` and `TaskHub` templates `export_test.go` exports, each row running one verb through the command tree from its worktree:
`lym beam create` from a beam reaches its own refusal; `lym beam land` from a task pair under beam `b` runs; `lym beam start` refuses before the reconcile for a task in the beam and one in the root; `lym beam dobby` refuses a path it cannot place.
Each row asserts the verb's exit and the refusal its envelope carries, the cases the deleted tests assert today.
The deleted files hold one test each: `TestCreate_RunsFromABeamAndReachesTheVerbsOwnRefusal`, `TestLand_RunsFromATaskPair`, `TestStart_RefusesBeforeTheReconcile` and `TestDobbyCmd_RefusesAPathItCannotPlace`, each now a row.
The flow stays `tier1`, the lowest tier a real hub runs in.

**ImpactSummary:** Test-only inside `internal/beamcli`: four refusal test files fold into one `tier1` table flow; no production file or other package changes.
