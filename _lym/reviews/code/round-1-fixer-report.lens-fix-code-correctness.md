```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed for F1–F6.

No BLOCKING or MEDIUM findings. All callers of the changed signature still hold, and no other gatecli test asserts the old behaviour.

**LOW: `callRunsTest` (`internal/gatecli/cardtiers.go`), the `sc.guards` branch.**
- A card call with `--stop-on-fail` can omit a guard test that never ran.
- Example: a changed tier1 `//lym:guard` test whose tier no listed run covers, and a failing tier0 run. The loop breaks at `run.go` before the guard run, but `sc.guards[1]` still lists the test, so no unrun line is printed.
- Before this fix the line was printed. The call already exits non-zero, so the harm is small.
- Listed runs skipped by the same break are counted as run too, but that predates the fix.

**LOW: `invocationHolds` (`internal/gatecli/cardtiers.go`), the wildcard branch.**
- A `./...` run in `.` is taken to hold a nested module's packages, which `go test ./...` there does not run.
- Example: a whole run (`carry: false` or `--no-carry`) with invocation `{dir: ".", targets: ["./..."]}` and a changed test in `nested`: `base == "."` returns true, so the test is not named.
- This is not a regression, since it was not named before either. It is a remaining case of F3's premise.

The new test rows fail with their code broken, as the red-check run showed. No throwaway repositories were created.

Extra tool calls:
- Grepped the gatecli tests for assertions on the unrun line and the recording detection, because my context lacked the other test files.
- Grepped the files that import a recording kit for method helpers the new call-following would miss (I found none that matter), because my context lacked most of those files.
