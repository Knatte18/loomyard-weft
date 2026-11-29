```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of commit 178799e38 (the F2–F4 changes).

1. **MEDIUM** — `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff` (`internal/gatecli/tierrun_spawn_test.go`) and `lowerGroupPriority` (`internal/gatecli/child_unix.go`): no test pins the default nice value that production uses.
   - Every production caller passes niceness 0: `request.niceness` is never set outside this test, and `runAtLowPriority` passes a literal 0.
   - Both test rows pass `niceness: own+3`, which is never 0 in the normal case.
   - So deleting the `if niceness == 0 { niceness = childNiceness }` block, or changing `childNiceness`, fails no test. With the block deleted, `setpriority(…, 0)` leaves production shells at their inherited priority, which is the original defect.
   - The old test asserted "10", which did catch this when the test process ran at nice 0. The commit's `Loosened-Check` line records the dropped assertion, but the coverage is lost outside a niced run too.
   - A row with niceness 0 that expects 10, skipped when `own >= 10`, would restore it.

2. **LOW** — same test, `niceness := min(own+3, highestNiceness)`: when `own` is -3, the requested value is 0. `lowerGroupPriority` reads 0 as "use the default" and sets 10, so the `until … -eq 0` loop runs into the timeout and the test fails on correct code.

The rest holds on the paths I traced:
- **`runAtLowPriority`:** a `Start` failure or an already cancelled context returns the error as before, and `ErrWaitDelay` still reaches `prebuildLym`'s check. `ESRCH` from a process that has already exited is only logged. Sharing one buffer for stdout and stderr is safe under `os/exec`.
- **`go list`:** the grep hits are `run.go:936` and `run.go:951`, which I did not open, and one integration test. No `.Stderr` read matched, so losing `Output()`'s captured stderr breaks nothing the search shows.
- **Signature changes:** both `runTiedChild` callers and both platform variants of `lowerGroupPriority` are updated, and `go vet` passed for the default, tier1 and Windows builds.
- **The new test against the other defects:** it fails if the priority lowering is removed, if `request.niceness` is not passed through, or if `build.go` goes back to a bare `exec.CommandContext`.

Tool calls:
- One grep for `ExitError` and `.Stderr` readers in `internal/gatecli`: my context had not searched for consumers of the `go list` error's stderr.
