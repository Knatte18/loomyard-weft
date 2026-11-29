```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points of the decision record, which has no `Added after Discussion` entries.

**Decisions (the Goal's points)**
- **G1** (`failbatch-test-needs-git`, Seen and Idea): `TestFailBatch` must pass in a tree with no `.git`. The Idea says how: the test builds the git repository it needs in its own temp directory.
- **G2** (`verify-parse-interleaved`, What to do ¶1): take the failing identities from something that survives interleaving. The entry names two ways: the failure report `lym gate test` prints (or its structured per-run results), or the gate writing each test binary's output as one contiguous block.
- **G3** (`verify-parse-interleaved`, What to do ¶2): add a parser case with another package's `ok` line between a `--- FAIL:` header and its package's `FAIL` line.

**Changes and what they trace to**
- **C1**, `internal/websterengine/batchfail_helper_test.go:16-42`: the fixture sets `PaneCwd` to the reports dir and `WorktreeRoot` to a fresh `t.TempDir()`, and gets a doc comment. Traces to G1.
- **C2**, `internal/runplan/verifyparse.go:66,113-115,131`: an `ok` or `?` line no longer resets `packageBlock` and only moves `blockStart`. The `ParseVerifyRun` and `packageBlock` doc comments change with it. Traces to G2.
- **C3**, `internal/websterengine/verifyparse_test.go:84-95`: a new row with `ok`, `?`, `FAIL` and `ok` lines between `TestA/one` and `FAIL\tpkg/a`. Traces to G3.
- **Commit `0c81585ec`** re-wraps the C2 comment. It is forced by C2.

**Each decision and what builds it**
- **G1**: C1 meets the outcome (no git call), but not the way the Idea gives (see F2).
- **G2**: C2 only, and C2 is neither of the named ways (see F1).
- **G3**: C3.

No change in the diff is unrequested scope.

**Findings**

**F1**
- Severity: BLOCKING. Class: scope.
- Location: `internal/runplan/verifyparse.go:112-115`.
- Summary: G2 is not built. The diff keeps the positional parser and only stops resetting it on `ok` and `?` lines. It does not read the gate's failure report or structured results, and it does not make each binary's output contiguous.
- Consequences:
  - The misattribution the Goal lists as its third Effect stays. More headers now survive to be credited to the next `FAIL` line, and `summary.md`'s Open risks admits this.
  - In the gate's own log shape, the `lym gate test` failing subtest is still not named. That shape puts the indented `    --- FAIL: TestA/sub` before its parent's column-0 header (`internal/gatecli/counters_test.go:212`). `addHeader` drops the subtest because `!b.has(name[:slash])` (`verifyparse.go:150`).
- Departure trailer: no commit in the range carries a `Pattern-Departure:` trailer for this. The only reason given is `_lym/landing/summary.md:29`, "the verify command need not be the gate", and that is the writer's own claim, not a licensed departure.
- Evidence: `decision-record.md:61-64`; `verifyparse.go:112-115,150`; `counters_test.go:208-212`; `git log` of the range.

**F2**
- Severity: LOW. Class: scope.
- Location: `internal/websterengine/batchfail_helper_test.go:34-38`.
- Summary: G1's Idea asks the test to build its own git repository. The fixture instead avoids git: a pane cwd outside a temp worktree root.
- Why LOW: it meets the Seen outcome, and the repo's tier0 rule (no process spawned) plausibly favours this way.
- Departure trailer: none names the departure. Only `summary.md:28` explains it.
- Evidence: `decision-record.md:13`; `batchfail_helper_test.go:34-38`; commit `5be451b09` message.

Tool calls: none. The reading manifest held everything this lens needed.
