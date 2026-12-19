# Card 19 — cli-wiring-flow

**Create:**
- `internal/webstercli/wiringflow_test.go`
- `plan:internal/webstercli#TestWiringFlow` -> `func TestWiringFlow(t *testing.T)`

**Uses:**
- `plan:internal/webstercli#newCLIRig`
- `plan:internal/webstercli#newCLIRigAtSubpath`
- `internal/clihelp#ExecuteIn`
- `plan:internal/webstercli#cliRig.run`
- `plan:internal/webstercli#cliRig.commit`
- `plan:internal/webstercli#cliRig.setConfig`
- `plan:internal/webstercli#cliRig.failCorrespondenceRecord`
- `internal/webstercli#Command`

**After:**
- `10-cli-outcome-rules`
- `16-cli-rig`

**Intent:**
Add the CLI's wiring and pre-run flow (D6) in `internal/webstercli/wiringflow_test.go`, a file of tier1 tests over the rig of card 16.

`TestWiringFlow` enters through the `lym webster` root `Command` and its pre-run, with `t.Run` steps:
a standalone run outside any hub writes nothing into its target directory;
a hub entered from the wrong place refuses;
a stale stamp reconciles the hub base;
the pre-run at a subpath-anchored hub, entered with `clihelp.ExecuteIn` at the anchor of a `newCLIRigAtSubpath` copy, resolves the plan directory under the `backend` anchor,
where `validate` over a plan whose `root:` is `backend` exits 0 and answers valid with no `path-missing` or `glyph-not-found` finding;
`fabricSync` commits the run's records from a verb at the anchor root and at nested path depths;
and with the correspondence record failing, provoked through `failCorrespondenceRecord`, `fabricSync` answers committed beside its error and the records commit is on the records branch.
Each step asserts the exit, the envelope's `ok` and keys, and the files or records commit left, never a message's text.
Each value a step needs in `fabric.yaml` or `gate.yaml` is written through `setConfig`.
The standalone and wrongly-entered-hub steps touch process-global state:

1. The standalone step redirects `XDG_STATE_HOME` and `LOCALAPPDATA` to temp directories with `t.Setenv`, sets `LYM_TRACE=1` and registers `t.Cleanup(func() { logger.SetDurableSinkDir("") })`,
   as `internal/webstercli/cli_integration_test.go`'s `TestCommand_StandalonePreRun_TargetDirectoryUnchanged` does,
   so the standalone pre-run's state tree and trace file land under the test's own state home.
2. The wrongly-entered-hub step drives `Command` through `clihelp.ExecuteIn` from a subdirectory of the rig copy's prime worktree.
   It redirects `XDG_STATE_HOME` and `LOCALAPPDATA` and asserts both stay empty, as `TestCommand_WronglyEnteredHub_Refuses` does.

So `TestWiringFlow` and those two steps do not call `t.Parallel`,
a comment at the test naming `XDG_STATE_HOME`, `LOCALAPPDATA`, `LYM_TRACE` and the logger's durable sink dir.
The other steps touch no process-global state and call `t.Parallel`, each over its own rig copy or temp directory.

It holds the wiring of `cli_integration_test.go`'s three tests, `sync_integration_test.go`'s `TestFabricSync_CommitsAtEveryRelPathDepth` and `TestFabricSync_ReportsCommittedWhenCorrespondenceRecordFails`,
and `verbs_test.go`'s `TestPersistentPreRunE_PlanDirAnchoredAtSubpath`, which the CLI's cut card deletes.

**Commit:** 19: Add the CLI's wiring and pre-run flow over a rig hub
