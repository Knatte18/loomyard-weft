# Card 17 — codex-sandbox-rule

**Create:**
- `internal/shuttleengine/codexengine/sandboxanswer.go`
- `internal/shuttleengine/codexengine/sandboxanswer_test.go`
- `plan:internal/shuttleengine/codexengine#sandboxAnswer` -> `type sandboxAnswer int`
- `plan:internal/shuttleengine/codexengine#sandboxExit` -> `type sandboxExit struct`
- `plan:internal/shuttleengine/codexengine#sandboxProbeAnswer` -> `func sandboxProbeAnswer(f sandboxExit) (sandboxAnswer, string)`
- `plan:internal/shuttleengine/codexengine#TestSandboxProbeAnswer` -> `func TestSandboxProbeAnswer(t *testing.T)`

**Edit:**
- `internal/shuttleengine/codexengine#runSandboxProbe`
- `internal/shuttleengine/codexengine#TestRunSandboxProbe`

**Uses:**
- `internal/shuttleengine/codexengine/doc.go`

**Intent:**
Split the sandbox probe's exit-status mapping from its exec (D2): the mapping moves out of `runSandboxProbe` (`sandbox.go`) into `sandboxProbeAnswer` in the new production file `internal/shuttleengine/codexengine/sandboxanswer.go`.

- `sandboxExit` holds plain values, since a row cannot build an `*exec.ExitError` with a set exit code without running a process:
  whether the exec failed, whether the probe's context ended, whether the error is an exit error, the exit code and the combined output.
- `sandboxProbeAnswer` returns started, cannot start, or did not run, with the trimmed output as the cause:
  a failure whose context ended, which is no exit error, or whose exit code is negative did not run;
  any other failure cannot start, carrying the output when it is not empty.
- `runSandboxProbe` keeps its signature, its exec and its logs, fills `sandboxExit` and builds the same errors as today from the answer: the did-not-run error wraps `errSandboxProbeNotRun`.

`internal/shuttleengine/codexengine/sandboxanswer_test.go` holds `TestSandboxProbeAnswer`, a `tier0` table test whose rows build `sandboxExit`: exit 0, a non-zero exit with output, one without output, a context that ended, an error that is no exit error, a negative exit code.
It runs in under 0.1 seconds of one `tier0` run.
`TestRunSandboxProbe` stays the one `tier1` exec test, cut to three rows (D5): `SandboxCannotStart`, which also pins the arguments, dir and `CODEX_HOME` the probe runs with, and `ExecutableMissing` and `ProbeSignalled`, which pin how exec reports a probe that did not run; its `SandboxStarts` row becomes the exit-0 row of the new table.

**ImpactSummary:** One unexported function delegates its exit mapping to a new pure function; its signature and its caller `Codex.launchSandboxMode` through the `sandboxProbe` seam are unchanged.
