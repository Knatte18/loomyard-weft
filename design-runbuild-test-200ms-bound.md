# TestRunBuild/AFailedBuildIsNotRerun fails under load on a 200 ms build bound

`runbuild-test-200ms-bound` · Note · bug, gate, testkit

## What happened

`TestRunBuild/AFailedBuildIsNotRerun` in `internal/gatecli/tierrun_test.go` failed one of seven whole-package calls of the test-speed study of 2026-12-10 (call A01 of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md`), at a 1-minute load of 16.6:

```
tierrun_test.go:309: runBuild() stderr = "lym gate test: build timeout: build exceeded timeout_min 200ms; ...
```

The row expects a build that fails, not one that times out. Its timeout unit is 200 ms of real time around a real shell, which a loaded machine reaches.

## Why it matters

`pattern/PATTERN-test-speed.md` says no test compares a measured real time to a bound a loaded machine can reach. The test is tier0, so every gate that touches `internal/gatecli` runs it.

## Way forward

Give the rows that must not time out a bound far past what load adds, a minute, and keep the short unit only for the row that must time out.