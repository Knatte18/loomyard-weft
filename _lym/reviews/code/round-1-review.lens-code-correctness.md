```yaml
lens: code-correctness
outcome: reported
```

## Lens: code-correctness — no findings

Every branch the diff adds or changes, the case I ran through it, and the verdict:

1. **`verbEnv` construction** (`smoke_recordseedresume_test.go:99`). Case: the package var `skipWalkPush` (`FABRIC_SKIP_PUSH=1`, `BOARD_SKIP_PUSH=1`) plus the two entries from `loggedInAccountEnv`. The outer `append` copies into a fresh slice, so the package var is never written through and the parallel subtests cannot share it. Correct.
2. **`loggedInAccountEnv(t)` on the subtest's `t`** (`smoke_helpers_test.go:69-76`). Case: the seed write fails. `t.Fatalf` then fires on the subtest's own goroutine, which is safe. Case: the seed succeeds. It returns `HOME=&lt;tmp&gt;` and `XDG_STATE_HOME=&lt;tmp2&gt;`. Correct.
3. **The env reaching the lym subprocess** (`lymbin.go:176-177`). Case: the inherited environment already holds `HOME` and `XDG_STATE_HOME`. `cmd.Env = append(os.Environ(), extraEnv...)` puts the new values last, and `os/exec` keeps the last value of a duplicate key, so the subprocess sees the temp home. Correct.
4. **The detached driver started by `start` (ReseededJacquard) and by `resume` (Tapestry)** (`drivewiring.go:473-497`). Case: `start` spawns `lym loom drive`. `driveCmd.Env` is never set, so the driver inherits the verb's environment, including the temp `HOME` and `XDG_STATE_HOME`, and its Discussion-Write launch finds account 1 logged in. The summary's claim that "the detached driver inherits that environment" holds. Correct.
5. **`runVerb` closure, error path** (`smoke_recordseedresume_test.go:100-107`). Case: the process cannot run, so `err != nil`. It calls `t.Fatalf` with the joined args and the output, exactly as `runLymVerb` does (`smoke_helpers_test.go:254-261`). `t.Helper()` is present.
   - Case: exit code 1 with `err == nil`. It returns `(out, 1)` and the caller fails with its own message.
   - Case: `args` is empty. That cannot happen, since every call site passes `"loom", …`.
   - The timeout is `lymVerbTimeout` (60s), the same as before. Correct.
6. **The three call sites: goto, the `beforeResume` loop, resume** (lines 109, 113, 119). Case: Tapestry, whose `beforeResume` is nil, so the loop is skipped. Goto and resume run with the same `verbEnv`, so the reed tmux server and the account registry these verbs start or read all sit in the one temp home and state directory. Correct.
7. **Cleanup order against the new temp dirs.** Case: the subtest ends while the driver still runs. `t.TempDir` registers its single removal of the per-test parent directory at the subtest's first call. That first call is in the fixture or in `waitForFixtureProcessesToExit` inside `registerBootstrapTeardown`, both before `loggedInAccountEnv`. So the temp home and state directory are removed only after `killGoDriver` and the process sweep have run. No write into a directory being removed. Correct.

Tool calls:
- Grep of `lymbin.RunWithEnv` / `runUntilDone` and the `spawnGoDriver` site: my context lacked how `extraEnv` is merged and where the driver is spawned.
- `internal/loomcli/cli.go:240-256`: to follow `spawnGoDriver` to `spawnDetachedDrive`, which my context lacked.
- `internal/loomcli/drivewiring.go:465-505`: to confirm whether the detached driver's environment is set or inherited.

I created no throwaway repositories.
