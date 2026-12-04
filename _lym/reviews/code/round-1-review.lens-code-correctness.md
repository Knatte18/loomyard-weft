```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff to `internal/loomcli/smoke_drivingsurface_test.go`.

**What I ran through each changed function or branch, and whether it holds**

- **`scenarioEnv`** (`smoke_drivingsurface_test.go:126-129`): correct.
  - I traced it with `skipWalkPush` = `[FABRIC_SKIP_PUSH=1, BOARD_SKIP_PUSH=1]` plus `loggedInAccountEnv` = `[HOME=&lt;tmp&gt;, XDG_STATE_HOME=&lt;tmp&gt;]`.
  - It appends onto a fresh slice, so the package variable `skipWalkPush` is never changed in place.
  - `runInto` builds the child's environment as `append(os.Environ(), extraEnv...)` (`lymbin.go:203-205`), and Go's `exec` keeps the last value of a repeated key. So `HOME` and `XDG_STATE_HOME` replace the inherited values, including the package-wide `XDG_STATE_HOME` that `tmuxkit.go:590` sets.
  - `skipWalkPush` holds no `HOME` or `XDG_STATE_HOME`, so nothing undoes them.
  - When account seeding fails, `loggedInAccountEnv` calls `t.Fatalf` on the scenario's `t`. That runs on the test goroutine, so it is safe.
- **`requireNoStatusStrandAfter` with the new `env` parameter** (`:131-145`): correct. It passes `env` through to `runLoomCLIWithEnvNoFatal`, and its error path is the same as before.
- **One `env` reused by a scenario's verbs in a row** (go driver `:152-216`, resume-cannot-replace `:225-246`, llm driver `:348-375`): correct.
  - Case: three `loom step` calls in one worktree, each launch failing without a provider.
  - Each new reservation first drops the same worktree's untaken reservations (`accountreserve.go:110-121`, `withoutPending`). The scenario's ledger therefore holds at most one open reservation, below `fallback_cap: 2`, and a later verb is not held.
- **`scenarioEnv(t)` called inline at the runs-strand scenario's single `loom start`** (`:292`): correct. That scenario runs no second verb, so a fresh home per call costs nothing.
  - Its tmux server is started in-process by `eng.Up()` (`:268`), so it carries the test process's environment.
  - Account admission happens inside the `loom start` subprocess (`accountroom.go:92-118`), which runs under the scenario's env.
- **Cleanup order of the new temp dirs, failure path:** not correct. See finding 1.

**Findings**

1. MEDIUM, class `design`, location `internal/loomcli/smoke_drivingsurface_test.go:152` (and `:225`, `:292`, `:348`).
   - **Summary:** each scenario creates its temp dirs after `registerBootstrapTeardown`, so Go removes them before the teardown kills the Go driver that `loom resume` started and before the wait for fixture processes. A driver still writing into its `XDG_STATE_HOME` can make the temp-dir removal fail and fail a test that had passed.
   - **Evidence:**
     - `t.Cleanup` runs last-registered-first. `env := scenarioEnv(t)` sits at `:152` and `:225`, after `registerBootstrapTeardown` at `:150` and `:223`.
     - `registerBootstrapTeardown` registers `waitForFixtureProcessesToExit` and `killGoDriver` (`smoke_test.go:93-106`). Its own comment states this ordering concern for the hub temp dir.
     - `loom resume` starts a detached Go driver that inherits the subprocess's environment (`resume.go:161-167`). That driver keeps launching producers, and each launch writes the session ledger and account registry under `standalonestate.UserStateDir()` (`claudeengine/accountregistry.go:43`), which is now the scenario's temp dir.
     - On Linux, Go's `testing` package does not retry `TempDir` removal (`testing.go:1496-1514`). A file created during `os.RemoveAll` yields ENOTEMPTY, and the test reports `TempDir RemoveAll cleanup` as an error.
     - Before this diff those writes went to the package-wide state dir, which is removed only when the package exits.
   - **Fix:** call `scenarioEnv(t)` before `registerBootstrapTeardown` in each scenario, or right after `newWiredPairFixture`. The temp dirs are then removed after the kills and the process wait.

No throwaway repositories created.

**Tool calls**

1. Grep for `UserStateDir` callers plus Go's `testing.removeAll`: to learn which processes write the state dir, and whether `TempDir` removal retries on Linux.
2. Grep for the "a Go driver was spawned" message and the driver spawn: to find how `loom resume` starts the driver.
3. Read of `resume.go:140-168` plus a grep for `cmd.Env` in the driver spawn: to see whether the driver inherits the subprocess's environment.
4. Grep for reservation functions in `claudeengine`: to find how reservations are keyed and when they lapse.
5. Read of `accountreserve.go:73-142`: to check whether one worktree's repeated launches pile up reservations.
