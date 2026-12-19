# Card 14 — fabriccli-rig-flows

**Create:**
- `internal/fabriccli/broadrig_test.go`
- `internal/fabriccli/pairlife_integration_test.go`
- `plan:internal/fabriccli_test#copyCLIHub` -> `func copyCLIHub(t *testing.T) *hubforge.Hub`
- `plan:internal/fabriccli_test#runFabricVerb` -> `func runFabricVerb(t *testing.T, dir string, args ...string) (map[string]any, int)`
- `plan:internal/fabriccli_test#TestCommand_PairLifeFlow` -> `func TestCommand_PairLifeFlow(t *testing.T)`

**Edit:**
- `internal/fabriccli_test#beamHub`
- `internal/fabriccli_test#beamPairSlug`
- `internal/fabriccli_test#TestCommand_Anchor`

**Uses:**
- `internal/fabriccli#Command`
- `internal/fabriccli_test#TestCommand_MergeScenario`
- `internal/hubforge#CopyHub`
- `internal/hubforge#CopyRegistered`
- `internal/hubforge#AddPair`
- `internal/hubforge#CloneSecond`
- `internal/gitkit#CommitFile`
- `internal/configengine#Set`
- `internal/fabricengine/broadrig_test.go`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `13-fabriccore-anchor-remove-rules`

**Intent:**
Give `internal/fabriccli` its one rig (D5) and the flows D6 names; card 22 deletes the narrow tests these cover.

The rig, `internal/fabriccli/broadrig_test.go`, is an untagged support file of the external test package `fabriccli_test`, since `internal/hubforge` depends on `fabriccli` (D5).
`beamHub` and `beamPairSlug` move into it from `hubtemplates_integration_test.go`, which holds nothing else and is deleted;
their callers in `anchor_integration_test.go` and `hubpull_integration_test.go` keep calling them by name, since the rig is in the same `fabriccli_test` package.
`copyCLIHub` copies the package's plain pair hub template through `hubforge.CopyHub`, built once per test binary;
`runFabricVerb` runs a `lym fabric` verb through the exported `fabriccli.Command` in a directory and returns its envelope and exit code.
Card 22 moves the remaining hub and repository builders of the package's test files into the rig or deletes them.

Flows, each a tier1 test of `fabriccli_test` that enters through the verbs with `t.Run` steps and asserts outcomes and repository state, never message text (D6):

- `TestCommand_PairLifeFlow` (new, in `internal/fabriccli/pairlife_integration_test.go`, a `tier1` file of `fabriccli_test`): a pair's life through the verbs, clone, add, reconcile, sync status, push, remove and cleanup `--remote`,
  with the remove verdict's ended and stopped cases and the reconcile-for-remove unreachable case reached through real hub state.
  It holds the steps of `TestCommand_CloneFlow`, `TestCommand_AddAndReconcileOverOneHub`, `TestCommand_PushAndSyncFlow`, `TestCommand_RemoveScenario` and `TestCommand_CleanupRemoveScenario` that card 22 deletes.
- The merge scenario's envelope and exit code: `TestCommand_MergeScenario` is already that flow and stays as it is.
- An anchor change through the verbs and its queue: `TestCommand_Anchor` gains steps for the refusals card 13 moved that real state reaches,
  a foreign owner through the board, an unfinished run and a held driver lock, and the landing queue mark of `TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes`.
  The mark steps name each parent shape of that test's table that they reach through the verb.
  A standing move record is no step: only a failed apply or finish leaves one, which no real hub state reaches, so card 13's `TestAnchorOwnerRefusal` rows hold its exemption.
  A refusal whose fact only reed, a dobby, hibernation, the relay or a gate answers stays with `TestChangeAnchor`'s standing-fake rows (D4).

`internal/fabriccli/requiredseams_integration_test.go` stays (D6).
`TestCommand_PairLifeFlow` raises the package's count before its cut card: run `lym gate baseline raise github.com/Knatte18/loomyard/internal/fabriccli --reason <why>` naming it and its subtest calls, and add the line to the figures file (D8).

**ImpactSummary:** Test-only inside internal/fabriccli: a new rig file takes the beam template, one pair-life flow is added and the anchor flow gains steps; production code is untouched.

**Commit:** 14: Add fabriccli's rig, its pair-life flow and the anchor flow's steps
