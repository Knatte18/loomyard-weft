# Check a running orch's account and let account set move it

An orch found alive could keep running on an account its setting no longer names, such as `~/.claude`,
because a stored launch line replays the account it first launched under.
The only way to move it was `/login` inside the session.

## What changes

- A bring-up (`lym beam start` and the like) that finds the orch alive checks the account its run launched under against the orch's `beam.account`.
  A failing orch is relaunched with a resume on the account the setting resolves to now, carrying the transcript there.
  A run that recorded no account, or `default`, fails.
- A dead orch strand that is still listed and recorded in the orch state is checked the same way before its resume.
- `lym claude account set <letter|auto>` now works in the prime and in a beam, where it was refused.
  When that worktree's own files set no `beam.task_account`, it first writes there the account its tasks resolve to, so they keep it.
  It writes `beam.account` through `lym config beam`, which commits and pushes `beam.yaml`.
  It then starts a hidden `lym orch move-account` child, detached, and returns.
  The child waits for the verb to exit, so the orch can run the verb from its own shell, then relaunches the live orch on the new account.
  A beam below that sets no `account` of its own now follows the new value.
  The written `task_account` no longer follows a later change of the account at a place above.
- The verb refuses a prime or beam whose local override file holds a key it would write, since that value would win.
- The refusal of a task's own sessions now lets every orch session through, a beam's orch included.
- `lym beam create` drops any account row an earlier worktree of the slug left and checks the new beam's setting before it starts the run.
  It refuses a setting that resolves to no account this machine can run on.

## Design decisions

- The bring-up check asks whether the launched account is usable, not whether it is the one a pick would take now.
  Under a letter the number must be the letter's.
  Under `auto` the account must be one the hub's letters map to, registered, logged in and not blocked by a usage limit.
  This keeps an `auto` orch from relaunching each time the pick order shifts.
- The detached move after `account set` is stricter: it relaunches whenever the new setting resolves to another account,
  so `set auto` in a place can move that place's own orch even when its account is usable.
  The orch of a beam below that sets no account is only checked at its next bring-up:
  under a letter it moves from any other number, and under `auto` only from an unusable account.
- The run's account record and the worktree's account row are rewritten before the resume.
  If the relaunch fails and the orch may still be running, both are put back.
  The record of an `auto` pick made for that move stays in the ledger.
- The relaunch resumes the session the orch state holds, which follows a refresh or distill, and falls back to the run record's session.
- A check that cannot be made during a bring-up is a warning, and the orch runs or resumes on the recorded account.
  The detached move reports the same failure as an error in the orch's watch log.
- The watcher's own restart now takes `start.lock` and launches nothing when its strand was replaced or removed meanwhile,
  so it cannot race a bring-up or the move.
- `refresh` and `distill` keep the session's process, so they do not move the orch.

## To check by hand

- No test runs the detached spawn itself, since `StartAccountMove` does nothing under `go test`.
  Run `lym claude account set` from a live orch's own shell and confirm the orch resumes on the new account with its conversation.
- A new pair in a test hub started with the prime's `beam.yaml`, `task_account` included.
  Whether `lym beam create` does the same is unverified.
  If it does, such a beam would not follow a later `account set` in the prime, contrary to what `docs/reference/claude-accounts.md` says of a beam with no account of its own.
- The Windows branch of `TestMoveAccountVerb_RelaunchesOnlyOnceTheStartingProcessHasExited` (`internal/orchcli/moveaccount_integration_test.go`) was not run.
- With no orch strand listed, a bring-up resumes the orch on its recorded account unchecked,
  and only the following bring-up checks it (`startOrch`, `internal/orchcli/start.go`).
- The watcher's restart now takes `start.lock` (`restartForWatcher`, `internal/orchcli/watch.go`).
  Confirm that no path reaches it with the lock already held.
- The integration test of `account set` (`internal/claudecli/placeaccount_integration_test.go`) does not exercise the local-file refusal.

## Merge danger

**Door:** one-way
**Blast radius:** hub
