# Stop a running board action, and report how each action ended

A running action could only be waited out, and nobody was told when one ended.
There is now a verb that stops it, and the prime's dobby reports each action that is done, has failed or lies forgotten as a draft.
A script that installs lym no longer counts as done while the dobby still runs the old binary.

## Stop

`lym action stop <slug>` writes a stop mark with its caller into the run's record, and then ends the runner and its script.
On Windows it ends the runner's named job.

- The operator and an orch may stop an action; a run's agent is refused.
- It refuses an action whose run already has an outcome, and names that outcome.
- It refuses an action that runs on another machine, and names the machine to run it on.
- The runner reads the mark before it takes any lock, right before the script, and under the record's lock as it writes its outcome.
  A stopped run is recorded as `stopped by <caller>`, never as a success, an exit code or "not started".
- The verb writes no board. The dobby settles the action as `failed`.

## Settling

- A recorded success or failure wins over a stop mark; "not started" does not.
- A marked run whose runner still lives settles only once that runner is gone.
- The new key `replaces_lym` in `action.scripts` marks a script that installs lym.
  Its success settles once the dobby runs the installed binary, so what waited on it starts from a dobby on the new version.
  It settles at once where the dobby cannot re-exec, which covers Windows and a failed re-exec, and in any case after 30 minutes.
  The report then says that the dobby needs a restart.

## Reports

- The orch gets one line for each done action, failed action and draft that waits only for its release, at every autonomy level.
- A failed action is a relay kind of its own that gives the orch the step.
  It holds the failed step, the commit, the last 40 lines of output, the log's path and the entries still waiting.
- For a script with `operator_release`, a failure and a forgotten draft are also a knock-off to the operator.
  That knock-off holds none of the script's output, which may hold secrets.
- The start and the settling of an action are hub events, and both are important ones.
- When a hibernate or a hub pause waits for the land lock, its reason names the action that holds it.

## Design decisions

- The mark lives in the run record, not in a file of its own, so one lock orders the mark and the outcome.
- Reports are derived from the board on each tick, and the dobby's state record keeps what was told.
  A post that fails, or a dobby that restarts, therefore loses no report, and the orch and the operator are tracked apart.
- An action that settled more than an hour before a dobby first sees it is not reported.
  This keeps an upgrade or a takeover by another machine from repeating old news.
- `selfexec` gets a comparison on one reading, beside the re-exec watcher's rule of two readings.

## Tests

- `TestActionReports_TellEachStateOnce`, in the new file `internal/dobbyengine/actionreports_test.go`, is the one new top-level test.
  No test covered who is told of an action. The test count baseline of `internal/dobbyengine` is raised for it.
- `TestActionFlow_OverOneHub` gets a step that stops a runner in a process of its own,
  and one whose script renames a new file over the binary.
- The other cases are rows in existing tables.

## To check by hand

No test of this change has been run; it is built and vetted, `internal/actioncli`, `internal/actionengine` and `internal/selfexec` for Windows too.

- On Windows, the runner holds its named job and the stop ends it: `jobName` in `internal/actioncli/hub.go` and `stopAction` in `stop.go`.
- The refusal on another machine: `stoppable` in `internal/actionengine/stop.go`. No test covers it.
- The hub wiring that names the action behind a held land lock: `actionHoldingLandLock` in `internal/hibernatecli/deps.go`.
- The instruction the orch gets for a failed action, with and without `operator_release`:
  `closingStencilOf` in `internal/relayengine/item.go` and the `autonomy-action-*` stencils.

## Merge danger

**Door:** two-way
**Blast radius:** actions

An older lym refuses an `action.yaml` that sets `replaces_lym`, so remove the key before a revert.
