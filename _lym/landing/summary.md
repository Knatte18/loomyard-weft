# A running orch follows its account setting, and account set moves it

An orch whose session was rebuilt from a stored launch line kept the account it first launched under,
so a change of `beam.account`, or an account that had become unusable, never reached it.
The only way to move it was `/login` inside the session.
This change makes the orch follow its setting: at every bring-up that finds it alive, and at once when the operator sets its account.

## What changes

- **Renewing a run's account (`shuttleengine`, `claudeengine`).**
  `AccountKeeper` gains `RenewLaunchedAccount(runDir, always)`, and the runner `RenewAccount(guid, always)`.
  It checks the account a run's `account.json` records against the worktree's setting.
  Under a letter the launched number must be that letter's number on this machine.
  Under `auto` the account must be one the hub's letters map to, registered, logged in and not blocked by a usage limit.
  A record with no number, `default` included, fails.
  On a failed check, or always when told so, it settles the worktree's row afresh and rewrites `account.json` to that account,
  so the resume that follows runs there and carries the transcript, the same way the usage-limit switch moves a run.
  A fresh resolution that lands on the launched number moves nothing.
- **Beam-up checks a live orch (`orchcli`).**
  When `startOrch` finds the orch strand alive, with or without a live watcher, it renews the strand's run without `always`.
  A moved run is relaunched through `relaunchStrand` as a resume of that run's session and run directory, and a watcher is spawned.
  A check that cannot be made becomes a warning and leaves the orch running.
- **`lym claude account set` in the prime or a beam (`claudecli`).**
  The verb used to refuse these worktrees.
  It now checks the value, and when the worktree's own files set no `beam.task_account`,
  it writes there the account the tasks resolve to before the change, read through `dobbyengine.LookupTaskAccount`.
  It writes that key and `beam.account` with one `lym config beam --set ... --set ...` call run in process, so the config verb commits and syncs them.
  It then calls `orchcli.StartAccountMove`, which starts the hidden `lym orch move-account --after-pid <pid>` detached,
  the same way the watcher is started, and returns.
  The child waits for the verb's process to exit, at most 30 seconds, then under `start.lock` renews the live orch with `always` and relaunches it when the account moved.
- **`lym beam create` (`beamcli`).**
  Before it starts the beam's run, create drops any account row the slug left and runs `CheckAccount` over the beam's orch setting,
  the nearest `beam.account` above it, since the pair does not exist yet.
  A setting that resolves to no usable account refuses the create with its way forward, before the run's Beam-Up launches the orch.
- `dobbyengine.OwnTaskAccount` reads whether a place's own files set `beam.task_account`, so the per-task setting is still read only through `dobbyengine`.
- The docs follow: the package docs of the changed packages, the `beam.account` template comment, and `docs/reference/claude-accounts.md`,
  which gains a section on the orch's account.

## Design decisions

- The check is of usability, not of equality with the account a pick would take now.
  Otherwise an `auto` orch would be relaunched every time the forecast order shifts.
- The renewal moves the run's account record and then resumes that run, rather than resuming with no run directory.
  The resume then reads one record, as the usage-limit relaunch does, and the transcript carry follows it.
- The detached move waits for the calling process before it relaunches.
  When the orch runs the verb through its own shell, the verb's output reaches the orch before its session is ended.
- The move renews with `always`, so `set auto` also moves an orch whose pick changed.
  It still leaves alone an orch already on the account the new setting resolves to.
- A beam orch's own session may now run `account set`: the run-session refusal passes any strand whose role is `orch`, not only the prime's.
  A task run's own sessions are still refused.
- A beam below the changed place gets no immediate relaunch.
  Its orch is moved at its next `lym beam start` when the new setting fails the check, which is the beam-up check above with no extra code.
- A refresh or distill keeps the session's process, so it does not move the account; the next launch does.

## Tests

- `TestClaude_RenewLaunchedAccount` covers the check under a letter and under `auto`: a blocked account, an unregistered number, `default`, `always`, and a refused setting that moves nothing.
- `TestStart_LiveOrchAccountCheck` covers beam-up over a live orch, with and without a live watcher.
  A failed check relaunches it as a resume of the renewed run; a passing or unreadable check leaves it alone.
- `TestMoveAccount` covers the move verb's relaunch, an orch already on its account, and an orch with no live strand.
- `TestSetPlaceAccount_PrimeMovesTheOrchAndKeepsTheTasksAccount` runs over a real hub.
  It shows that `set` in the prime changes the orch's account, keeps the tasks' account through the task account it writes once, and refuses an unregistered letter.
  The detached spawn is a no-op under test, so the child process itself is not exercised.
- The `beam create` table gains the account step before each run start, and a row for its failure.

## Merge danger

**Door:** two-way
**Blast radius:** orch
