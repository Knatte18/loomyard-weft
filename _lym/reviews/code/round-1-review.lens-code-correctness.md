```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff, read-only.

**List: function or branch, case run, result**

*Command runs*
- `gaterun.NewShellChild` (unix, windows): command `go test ./x` gives `sh -c <command>` or `cmd /C <command>`. The core-dump limit and the low priority class are still applied. This matches the old zero-Confinement branch. An empty command behaves as before. Correct.
- `gaterun.RunCommand`: env with and without a run marker, and a failed shell start. `Started` is false and `WaitErr` is set, as before. Correct.
- `gatecli.attemptBuild`: missing build dir, build step with its own env. `buildEnv` is still env plus the build's own env, and the start refusal still fires on a nil Process. Correct.
- `gatecli.worktreeBuild.run`: nil lease (inherited slot) and a slot error. `HolderEnv` keeps the inherited variable, and the slot error returns before any start. Correct.
- `gatecli.BuildWorktree`: an env config load failure is still wrapped and returned. Correct.
- `gatecli.runCommandStep`: memory limit 0, render failure. The literal keeps every remaining field. Correct.
- `gatecli.runTest` and `runRedFirst`: outside a hub, env config failure. No later step depended on the removed resolution, and `sessionEnv` is still set. Correct.
- `checkoutRedFirstCall.run` and `dotnetRedFirstCall.run`: checkout creation error returns before the removed probe's position. A good checkout goes straight to the run, as with tenting off. Correct.
- `cardTarget.runner`: outside a hub, Slots is nil and the line runs unslotted. Correct.

*Card verify and drift*
- `cardverify.Runner.runLine`:
  - A gate call keeps the shim environment and runs unslotted.
  - A raw line with nil Slots has the shim stripped and runs with the timeout.
  - A raw line with Slots gets `HolderEnv`.
  - An acquire or limits error gives the named failure, with the lease released.
  - All correct.
- `driftengine.runStep`: missing dir is refused before the start; inherited slot with nil lease keeps `InheritEnv`; a step env that sets GOFLAGS is merged by `HolderEnv`. Correct.
- `driftengine.RunCapture`:
  - `Check` error returns with no record.
  - `WriteCapture` error returns before the backup.
  - Backup error goes to `failCapture`.
  - `runStep` error gives a failed record.
  - The order is the old tenting-off order, and no state is left inconsistent. Correct.
- `driftengine.CaptureCurrent` and `RunCompare`: only the field is gone, and the slot error path is unchanged. Correct.

*Deploy, rename, format, imports*
- `hardencli.deployDevBin`: `go` missing from PATH gives the wrapped `CombinedOutput` error. The shim is stripped from the environment. Correct.
- `sandboxDeps.Deploy`: a `Deploy` error is passed through unchanged. Correct.
- `RenameCheckRunnerWithEnv`: a `vars` error returns -1 with the wrapped error and nothing run. Empty vars still append the build-server switches last. `slices.Concat` allocates, so the caller's entries are not aliased. Correct.
- `CheckRenameTools`: empty checks, run error, code -1, code 3. Each reaches its own error. Correct.
- `CheckRenameTooling`: a failed check gives one refusal wrapping both sentinels. Correct.
- `sourceformat.Tool.Run`: a quote error (`%` on Windows) returns -1 before any start. Nil Env is fine. Correct.
- `sourceformat.Step.Run`: dirty tree, zero changed files, a program failure noted. Correct.
- `unusedimports.Step.Run` and `remove`: nil Build returns its note; no groups returns nil; a failed remover adds a note and the build judges. Correct.

*Tenting and shuttle*
- `sessionPath`:
  - A `revivalPath` error is returned.
  - A `GitShimRoot` failure sets root to "" and shims are still known by their script.
  - An empty PATH gives an empty `OuterPath`, which stands for the pane's PATH, as before.
  - Correct.
- `tentConfinement`: every remaining caller passes a path from `sessionPath` or `revivalPath`, so `ShimDir` is never empty and the removed branch was unreachable. Correct.
- `Confinement.Line`: zero value, Session alone, Env with an empty value, PathPrefix with and without OuterPath. Same words as `LineWithEnv` with nil env. Correct.
- `tentSettings` and `RowTentSettings`: absent gate config returns nil, nil, and `maps.Copy` from a nil map is safe. The `ensureBeneath` error is returned. A missing host path is left out. Correct.
- `CreateAgentCache` and `restoreRequest`: both use the new two-value return correctly.
- `hubgeom.TentAccounts`: no account keeper returns a nil interface. Correct.

*Tests changed*
- `TestSandboxVerbs`: now calls `t.Parallel()`, and its file has no `t.Setenv` or `t.Chdir`, so it cannot panic. Correct.
- `TestTentReach`: the new replay rows reach `outsideTentGuards` and `checkStart` with `BoltDir` set only for `linkedBolt`. The refusal comes before `checkHostGit`, and the inside-tent row gets an empty guard. Correct by reading; not run.
- `TestRunner`, `TestRunCompare`, `TestLocalShellsGetTheGatesVariables`: the asserted variables are ones the traced code sets. Correct by reading; not run.

**Findings**

None.

**Tool calls**
1. Setenv, Chdir and Parallel uses in `internal/hardencli/cli_integration_test.go`, remaining callers of helpers such as `failCapture`, and the body of `TestTentReach`. My context held only the diff hunks of these.
2. The bodies of `RunCapture`, `runRedFirst`, and both `Step.Run` functions. My context held only their diff hunks, and the failure-path order needed the surrounding code.

No throwaway repository was created.
