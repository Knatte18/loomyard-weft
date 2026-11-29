```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions and branches.

**Per function or branch: the case I ran, and whether the result is correct**

1. `ParseVerifyRun`, ok/`?` branch (`internal/runplan/verifyparse.go:112-115`), the new test row: `TestA`, then the indented `TestA/one` with its tail, then `ok b`, `? c`, `FAIL`, `ok d`, `FAIL pkg/a`.
   - Result: `pkg/a.TestA/one` with tail `a_test.go:5: boom`, and no package identity.
   - Correct.
2. Same branch, empty or zero input: an output of only `ok` lines with `passed=false`.
   - The block stays empty, no `FAIL\t` line is seen, and the result is one opaque identity.
   - Correct.
3. Same branch, a crash flag carried over: pkg/b prints `panic: x` at column 0, then `ok pkg/c`, then pkg/a prints `--- FAIL: TestA`, `FAIL`, `FAIL\tpkg/a`, and later `FAIL\tpkg/b`.
   - Base: `pkg/a.TestA`, `pkg/b`.
   - New: `pkg/a.TestA`, a spurious package identity `pkg/a` (because `crashed` is still true), then `pkg/b`.
   - Wrong.
4. Same branch, a summary flag carried over: pkg/b's bare `FAIL`, then `ok pkg/c`, then pkg/a's `--- FAIL: TestA`, `exit status 1`, `FAIL\tpkg/a`. pkg/a has no summary of its own.
   - Base: `pkg/a.TestA` plus a package identity `pkg/a`, since the binary exited without its summary.
   - New: `summarized` is true from pkg/b, so the `pkg/a` package identity is dropped.
   - Wrong: it loses an identity the base reported.
5. Same branch, headers carried over and credited to the wrong package: pkg/b prints `--- FAIL: TestB` (column 0), then `ok pkg/c`, then pkg/a prints `--- FAIL: TestA`, `FAIL`, `FAIL\tpkg/a`, and later `FAIL\tpkg/b`.
   - Base: `pkg/a.TestA`, `pkg/b`. pkg/b's test is lost, but nothing is credited to the wrong package.
   - New: `pkg/a.TestB` (a test that does not exist in pkg/a), `pkg/a.TestA`, `pkg/b`.
   - Wrong.
6. Same branch, two packages with the same test name: pkg/b prints `--- FAIL: TestA` with tail `b-out`, then `ok pkg/c`, then pkg/a prints `--- FAIL: TestA` with tail `a-out`, `FAIL`, `FAIL\tpkg/a`.
   - Base: `pkg/a.TestA` with tail `a-out`.
   - New: `addHeader`'s `b.has(name)` drops pkg/a's header, so `pkg/a.TestA` carries pkg/b's tail `b-out`.
   - Wrong: the identity gets another package's failure message.
7. Same branch, the subtest shape `lym gate test` writes: `    --- FAIL: TestA/sub` at indent 4 comes before the parent's column-0 header (`internal/gatecli/counters_test.go:212`).
   - `addHeader` drops the subtest because `has("TestA")` is false, and only the parent `TestA` is reported. This is the same before and after the diff.
   - Not something the diff changed, so it is outside this lens. The test lens owns whether the new row fits the gate's shape.
8. `failBatchFixture`, then `failBatch` → `SuspectBlobs` → `TrackedRel`, with suspect path `a/b.go`, `PaneCwd`=tempdir A and `WorktreeRoot`=tempdir B.
   - `CanonicalPath` resolves A/a/b.go through its missing-path tail handling. `PathWithin(B, A/a/b.go)` is false, so it returns ok=false before `git.IgnoredPath`. No git call, and no blob is recorded.
   - Correct.
9. The same fixture with no suspect paths (most `TestFailBatch` subtests): the loop never runs and git is never reached.
   - Correct.
10. `TestFailBatch_RecordsSuspectBlobs`, which overrides both fields with the scratch repository: its behaviour does not change.
    - Correct.

**Findings**

- **MEDIUM, design:** Carrying `crashed` and `summarized` across an ok/`?` line makes a failing package's flags change a later failing package's verdict. Case 3 adds a spurious package identity. Case 4 drops a package identity the base reported correctly.
  - Location: `internal/runplan/verifyparse.go:112-115`.
  - Evidence: `verifyparse.go:95-97` sets the flags, `:107` reads them, and `:110` resets them only on a `FAIL\t` line.
- **MEDIUM, design:** Keeping headers across ok lines now credits a failing package's headers to the next package that prints `FAIL\t`.
  - Case 5 produces a false identity, `pkg/a.TestB`. Where the base dropped such a header, it still reported the right package.
  - Case 6: `addHeader`'s dedupe by name gives a correct identity the other package's tail.
  - The new comment says "What the block holds therefore belongs to a failing package whose FAIL line is still to come". That holds only when exactly one package is failing.
  - Location: `internal/runplan/verifyparse.go:113-114`.
  - Evidence: `verifyparse.go:104-105` (`leaves` credited to `pkg`), `:154` (`has` dedupe).
- **LOW, design:** The new comment's premise does not cover column-0 `panic:` or `fatal error:` lines. Before the diff, a passing package's ok line cleared `crashed`. Now, a column-0 line of that kind that a passing package writes to stdout or stderr (a child process's output passed through, for example) carries into the next failing package as a spurious package identity.
  - Location: `internal/runplan/verifyparse.go:96-97` and `:113`.
  - Evidence: `verifyparse.go:96` matches by prefix with no regard to package.

**Tool calls**

1. `grep SuspectBlobs` in `internal/runplan/suspect.go`: needed to trace whether `failBatch` reaches git. Context lacked it.
2. `TrackedRel` and `orReal`: the next hop of the same path, to confirm the out-of-root return comes before `git.IgnoredPath`.
3. Tests that pass child stdout or stderr through, and `CanonicalPath`: to check what a passing package can write at column 0, and how a missing suspect path resolves.
4. `internal/gatecli/test_integration_test.go` around its `os.Stdout` passthrough: to see whether a passing test binary forwards child output. Inconclusive.
