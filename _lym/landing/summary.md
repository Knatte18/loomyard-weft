# loomcli: isolate each status-strand smoke scenario's account state

`TestSmokeStatusStrandAcrossDriverSeeds` in `internal/loomcli` failed intermittently in verification runs, then passed on a rerun of the same commit.
Each scenario ran its `lym` verbs against the package's shared state directory, with no logged-in home of its own.
Other loomcli tests' failed launches leave account reservations open in that directory.
The likely cause is those reservations filling the account's fallback cap,
so `loom step` and `loom start` wait for account room past the 60s verb timeout.

Each scenario now runs its verbs in a fresh logged-in home with its own `XDG_STATE_HOME`, from `loggedInAccountEnv`.
Production code is unchanged, and only tests change.
No test can fail on the old code deterministically, since the failure depends on what the other parallel tests leave behind.

## What changes

- `smoke_drivingsurface_test.go`: a `scenarioEnv` helper builds the per-scenario environment from `skipWalkPush` plus `loggedInAccountEnv`.
  Every `lym` call in the go-driver, resume, start-beside-runs and llm-driver scenarios passes that environment.
  `requireNoStatusStrandAfter` takes it as a parameter.
  The test's doc comment states why the isolation is needed.
- `smoke_driverstrand_test.go` and `smoke_recordseedresume_test.go`: the account environment is created before `registerBootstrapTeardown`.
  Cleanup runs last-in first-out, so the temp directories are now removed after the teardown stops the processes writing there.

## Design decisions

- The fix isolates state per scenario instead of raising the timeout or serialising the tests, so the scenarios keep running in parallel.
- The two sibling tests only get the reordering, because they already ran in a logged-in home.

## To check by hand

- The ordering of `loggedInAccountEnv` before `registerBootstrapTeardown` in `smoke_drivingsurface_test.go`:
  each scenario's environment is created after its fixture is built and before the teardown is registered.
  Creating it after the teardown would remove the temp directories before the processes stop; the diff orders it the other way everywhere.
- Run `TestSmokeStatusStrandAcrossDriverSeeds` a number of times alongside the rest of `internal/loomcli`
  to confirm the flake is gone.
  Nothing here measured the flake rate before or after.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
