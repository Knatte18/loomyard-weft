```yaml
lens: code-affected-set
outcome: reported
```

My lens was code-affected-set: what the diff forces outside the lines it touches.

**Per change, the set found, covered or not:**

- **New test `TestDescribeEntry_CleanGateAsksToUndoAStrayEdit`** in `internal/shedrecipe/entries_describe_integration_test.go`. No production signature, output, key, message or file shape changes.
  - Callers and readers: none. A new test has no callers.
  - Shared helpers it uses: `newDescribeTestEnv` (`entries_describe_test.go:24`), `gatesCfg` (`entries_gate_test.go:34`), `leadDoneResult` (`entries_discussionwrite_test.go:38`) and `shedfake.SeatRunner` (`shedfake.go:352`). All are used unchanged, so nothing is left stale. Covered.
  - Asserted strings come from `loomshed/cleangate.go:49` (the undo text) and `verifytree/verify.go:356` (the plain text). Neither changes, so nothing is left stale. Covered.
  - `entries_describe.go:32` already says a "clean" entry runs `loomshed.NewUndoCleanGate`, and the test agrees with it. The file header of `entries_describe_test.go` describes only that file. The new file has its own header. Covered.
  - `PATTERN-test-speed`: it calls `tiergate.Require(t, 1)` then `t.Parallel()` and uses git without tmux, which is tier1 (`pattern/PATTERN-test-speed.md:13`, `:244`). It is not a scanning, seam or guard test, so it needs no marker. Covered.
  - `PATTERN-test-isolation`: it uses hermetic git through `gitkit` and `t.TempDir` via the env helpers. Covered.
  - `PATTERN-test-only-code`: every function it adds or uses lives in `_test.go` files or testkit. Covered.
  - `PATTERN-file-length`: does not apply to a `_test.go` file. Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land.
- **Commit messages and departures:** commit `2f68f7258` has no trailers. It has no departure from the record, no loosened check and no bug fix, so none is needed. Covered.
- **Stencil wording:** no stencil changed.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. Searched `pattern/PATTERN-test-speed.md` and `pattern/PATTERN-test-isolation.md` for the tier1, marker and parallel rules, because my context held only the one-line PATTERN summaries and not these background files.
