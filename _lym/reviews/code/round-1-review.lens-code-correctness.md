```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions and branches.

Each function or branch, the case I ran, and the result:

- **`runInto`, stdout and stderr the same `*bytes.Buffer`** (`lymbin.go:200-224`). Case: the echo helper writes to stderr, then stdout. `exec.Cmd` sees the two writers are the same interface value, so both streams share one pipe and the bytes arrive in the order they were written. This is the same mechanism `CombinedOutput` used. Correct.
- **`runInto`, two separate buffers.** Case: `lym loom resume` logs a WARN line and prints its envelope. Logger output goes to stderr (`internal/logger/logger.go:131-137`), and the spawned driver writes to its own log file (`internal/loomcli/drivewiring.go:493-494`), so stdout holds only the envelope. Correct.
- **`runInto`, timeout branch with a combined buffer.** Case: a ctx whose cause wraps `ErrTimeout`. `soFar` reads the buffer once because `stderr == stdout`, so no output is duplicated, and it returns -1 with the cause. Group kill is unchanged: `Setpgid` plus `Cancel` (`procgroup_linux.go:19-30`). Correct.
- **`runInto`, timeout branch with split buffers.** Same case. `soFar` is stdout followed directly by stderr, with no separator, so the last stdout line and the first stderr line can run together in the error text. This is cosmetic: `RunWithEnvSplit` still returns both streams apart, and the error is reported correctly. Not a defect.
- **`runInto`, timeout 0.** Case: `WithTimeoutCause(0)`. Start fails on the ctx that is already done, the cause is `ErrTimeout`, and it returns -1 with `ErrTimeout`, as before the change. Correct.
- **`runInto`, start failure.** Case: a binary path that does not exist. `Run` returns an error that is not an `ExitError`, so it returns -1 with the "lymbin: start" error. Correct.
- **`runInto`, non-zero exit and signal exit.** An `ExitError` returns `ExitCode()` with a nil error. A signal death returns -1 with nil, as before. Correct.
- **`runInto`, nil `extraEnv`.** `cmd.Env` stays nil and the child inherits the environment, as `RunWithEnvSplit`'s doc states. Correct.
- **`runUntilDone`.** Case: the existing group-kill test. The combined buffer is returned on every path, including timeout, matching `CombinedOutput` before. Correct.
- **`RunWithEnvSplit`.** Case: extra env `ECHO=from-split`. It returns stdout `from-split`, stderr holding the log line, 0 and nil. The deadline cause carries `ErrTimeout`, so the group kill applies. Correct.
- **The `runVerb` closure in the smoke test** (`smoke_recordseedresume_test.go:103-110`). The named results are reused by `:=` because `err` is a new variable. A start failure or timeout calls Fatalf with both streams. Correct.
- **The resume decode** (`:122-129`). Case: the archived failing run, a WARN line on stderr plus the envelope on stdout. Stdout alone is the single JSON envelope with `message` "a Go driver was spawned", so the decode succeeds. The warning is logged at WARN and the exit code was still 0 in the archived log (`verify-6.log:42074`). Correct.
- **The echo helper** (`lymbin_integration_test.go:36-39`). The stderr write comes before the stdout write, both as single unbuffered writes, so the combined order is deterministic. Correct.

Findings: none.

Tool calls:
1. `grep` of `internal/logger` for its output stream, `proc`'s group-kill setup, and the driver spawn's stdio. My context did not show which stream the logger writes to, whether the spawned driver inherits the verb's stdout, or how `ConfigureGroupKill` sets up the process group.

I created no throwaway repositories.
